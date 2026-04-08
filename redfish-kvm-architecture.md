# Redfish KVM Architecture Design

> **Architectural Design for KVM Support via Redfish APIs**
>
> This document defines a high-level design for KVM (Keyboard, Video, Mouse) over Redfish in the DMT Console. KVM is currently available only through integrated DMT APIs; this design adds native Redfish `ComputerSystem.GraphicalConsole` support.
>
> **Reference**: [DMT Architecture Overview](https://device-management-toolkit.github.io/docs/2.28/Reference/architectureOverview/#keyboard-video-mouse-kvm-control)

## Related Documents[TODO]

- **Redfish KVM API Specification** - Detailed API specifications and protocol translation - TODO
- **Redfish KVM Implementation Guide** - Implementation phases and testing strategies - TODO
- **Redfish KVM Performance Guide** - Performance considerations and optimization - TODO

## Executive Summary

### Problem Statement

The DMT Console currently supports KVM only through integrated DMT APIs. Redfish support is required for ecosystem interoperability and standard management workflows.

### Solution Overview

This design uses a dual-path approach:

**Control Path**: Industry-standard Redfish `ComputerSystem` APIs (`/redfish/v1/Systems/{SystemId}` with `GraphicalConsole`) for KVM capability discovery and status visibility.

**Data Path**: KVM-IP streaming over WebSocket using the standardized endpoint `wss://{ConsoleHost}/kvm/0/`.

The solution integrates with Intel AMT over two transport paths:
- **CIRA** (Client Initiated Remote Access): for devices behind NAT/firewalls that initiate an outbound tunnel to the Console Service.
- **Direct LAN**: for devices reachable over the local network without a CIRA tunnel. TLS is configurable per device (`UseTLS` flag).

Redfish control operations are kept separate from WebSocket streaming operations in both transport paths.

## Proposed Architecture

### High-Level Design

The architecture follows a layered approach with clear separation between Redfish control callers, KVM streaming clients, and AMT device communication:

```mermaid
graph TD
    subgraph L1[Client]
        CTRLCLIENT[Control Caller<br/>curl or Redfish tools]
        STREAMCLIENT[KVM Streaming Client]
    end

    subgraph L3[Console]
        CONSOLE[Console Service]
        KVMGATEWAY[KVM Stream Gateway]
        STREAMBACKEND[KVM Stream Backend]
    end

    subgraph L4[AMT Edge Node]
        AMTEN[AMT EN]
    end

    CTRLCLIENT <-->|Redfish control calls and responses| CONSOLE
    STREAMCLIENT <-->|Video frames and input events| KVMGATEWAY
    KVMGATEWAY <-->|Session auth and routing| CONSOLE
    KVMGATEWAY <-->|Stream context and data| STREAMBACKEND
    CONSOLE <-->|CIRA WS-Management| AMTEN
    STREAMBACKEND <-->|Video frames and input forwarding| AMTEN

    classDef client fill:#fff3e0
    classDef proxy fill:#c8e6c9
    classDef core fill:#e3f2fd
    classDef edge fill:#ffecb3

    class CTRLCLIENT client
    class STREAMCLIENT client
    class KVMGATEWAY proxy
    class STREAMBACKEND proxy
    class CONSOLE core
    class AMTEN edge
```

#### Component Descriptions

**Client Layer**:
Client Layer defines who initiates Redfish control operations and who consumes real-time KVM streaming.

**Control Path**:
- **Redfish Control Caller**: `curl` commands or Redfish tools used for control-plane operations (for example capability/status checks and control actions)

**Data Path (3 options)**:
- **New KVM Client**: Dedicated client focused on real-time KVM stream consumption over WebSocket data path
- **Existing UI Toolkit React App Client**: Existing browser-based UI toolkit app using Redfish APIs for KVM control and streaming workflow.
- **redfish-management-client**: Standard management tools(if any) that can consume Redfish control APIs and launch KVM streaming workflows

**DMT Console - Redfish KVM Components**:
- **Redfish KVM APIs**: Control-plane endpoints for `ComputerSystem.GraphicalConsole` operations.
- **Redfish KVM Controller**: Maps Redfish requests to internal use cases.
- **KVM Session Coordinator**: Tracks session lifecycle and policy state.
- **KVM Stream Gateway**: WebSocket data-plane relay for KVM frames and input events; handles stream auth, token validation, and session routing.
- **KVM Stream Backend**: Internal stream attachment and protocol bridge layer between KVM Stream Gateway and AMT channel forwarding.

**Core Services (Shared Infrastructure)**:
- **CIRA Connection Service**: Maintains persistent encrypted connections to AMT devices through NAT/firewalls
- **WS-Management Client**: go-wsman-messages library integration for AMT protocol communication
- **Authentication Service**: User authentication, session validation, and role-based access control

**Device Layer**:
- **Intel AMT Device**: Target devices with AMT firmware supporting KVM redirection via CIRA and WS-Management protocols

### KVM Streaming Architecture

#### External API Contract (Client-Facing)

1. **Session Authentication (Control Plane)**
    - `POST /redfish/v1/SessionService/Sessions/`
    - Client obtains session credentials (for example `X-Auth-Token`) before protected Redfish and KVM stream access.

2. **Capability Discovery (Control Plane)**
    - `GET /redfish/v1/Systems/{SystemId}`
    - Client checks `GraphicalConsole.ServiceEnabled`, session limits, and supported connect types.

3. **Direct WebSocket Stream Establishment (Data Plane)**
    - WebSocket upgrade to `wss://{ConsoleHost}/kvm/0/`
    - No `Connect` action is used.
    - The `X-Auth-Token` from step 1 is presented directly for stream authentication:
        - Preferred: `Authorization: Bearer <X-Auth-Token>`
        - Browser-compatible fallback: `Sec-WebSocket-Protocol: <X-Auth-Token>`
    - The KVM Stream Gateway validates the token against the active Redfish session — no separate token exchange is needed.

4. **Session Termination**
    - Client closes WebSocket, or server terminates stream on timeout/policy/error.

#### Internal Adapter Model (Implementation-Facing)

The Redfish stream endpoint acts as the external contract boundary. Backend implementations can realize this contract through their own transport integration.

- **KVM stream implementation profile**:
    - Frontend/WebSocket entry is standardized as `wss://{ConsoleHost}/kvm/0/`.
    - Backend stream bridge connects WebSocket traffic to the KVM backend channel (for example VNC/RFB service endpoint).
    - `GraphicalConsole` remains exposed on `Systems` for capability checks.

This preserves implementation flexibility while presenting one consistent Redfish Systems workflow to clients.

#### Stream Lifecycle Sequence

```mermaid
sequenceDiagram
    participant Client as Client
    participant KVMProxy as KVM Stream Gateway
    participant ConsoleService as Console Service
    participant Backend as KVM Stream Backend
    participant AMTEN as AMT EN

    Note over Client,AMTEN: Step 1 - Session Authentication

    Client->>ConsoleService: POST /redfish/v1/SessionService/Sessions/
    ConsoleService-->>Client: Session token/credentials (X-Auth-Token)

    Note over Client,AMTEN: Step 2 - Capability Discovery

    Client->>ConsoleService: GET /redfish/v1/Systems/{SystemId}
    ConsoleService->>AMTEN: WS-Man GET IPS_KVMRedirectionSettingData
    AMTEN-->>ConsoleService: Is5900PortEnabled, OptInPolicy, SessionTimeout
    ConsoleService->>AMTEN: WS-Man GET AMT_RedirectionService
    AMTEN-->>ConsoleService: EnabledState, ListenerEnabled
    ConsoleService->>AMTEN: WS-Man GET CIM_KVMRedirectionSAP
    AMTEN-->>ConsoleService: KVM protocol (VNC-RFB), SAP state
    ConsoleService-->>Client: 200 OK (GraphicalConsole details)

    Note over Client,AMTEN: Step 3 - WebSocket Stream Establishment

    Client->>KVMProxy: WebSocket connect to wss://{ConsoleHost}/kvm/0/ with X-Auth-Token
    KVMProxy->>ConsoleService: Validate X-Auth-Token against active Redfish session
    KVMProxy->>Backend: Attach stream context for /kvm/0/ session
    Backend->>AMTEN: WS-Man AMT_RedirectionService::RequestStateChange(32771)
    AMTEN-->>Backend: Redirection service enabled
    Backend->>AMTEN: WS-Man CIM_KVMRedirectionSAP::RequestStateChange(2)
    AMTEN-->>Backend: KVM SAP enabled, VNC-RFB channel ready
    KVMProxy-->>Client: WebSocket session established

    Note over Client,AMTEN: Step 4 - Real-time Streaming

    loop High-Performance Real-time Streaming
        AMTEN->>KVMProxy: Video frame data (VNC-RFB)
        KVMProxy->>Client: Stream frame data
        Client->>KVMProxy: Input events (keyboard/mouse)
        KVMProxy->>AMTEN: AMT input command forwarding
    end

    Note over Client,AMTEN: Step 5 - Session Cleanup

    Client->>KVMProxy: Close WebSocket
    KVMProxy->>Backend: Tear down stream
    Backend->>AMTEN: WS-Man IPS_KVMRedirectionSettingData::TerminateSession()
    AMTEN-->>Backend: Session terminated
    Backend-->>Client: WebSocket close
```

---

### AMT Control Modes & KVM Exposure

Intel AMT control mode affects KVM behavior exposed through Redfish APIs:

#### ACM (Admin Control Mode)
**KVM Exposure**: Full administrative access without user consent.
- **Redfish API Behavior**: `GET /redfish/v1/Systems/{SystemId}` exposes `GraphicalConsole` capability and status for immediate KVM readiness checks.
- **WebSocket Connection**: Establishes instantly without user interaction on target device
- **Use Case**: Enterprise-managed devices with full remote access rights.

```mermaid
sequenceDiagram
    participant Client as Client
    participant KVMProxy as KVM Stream Gateway
    participant ConsoleService as Console Service
    participant Backend as KVM Stream Backend
    participant AMTEN as AMT EN
    
    Client->>ConsoleService: GET /redfish/v1/Systems/{SystemId}
    ConsoleService->>AMTEN: Query GraphicalConsole capability (WS-Management)
    AMTEN-->>ConsoleService: KVM capable and available
    ConsoleService-->>Client: 200 OK (GraphicalConsole)
    
    Note over Client,AMTEN: No user consent required
    
    Client->>KVMProxy: WebSocket connect to wss://{ConsoleHost}/kvm/0/ with X-Auth-Token
    KVMProxy->>ConsoleService: Validate X-Auth-Token against active Redfish session
    KVMProxy->>Backend: Attach stream context for /kvm/0/ session
    Backend->>AMTEN: Establish KVM session bridge
    AMTEN-->>Backend: Display stream active
    Backend-->>KVMProxy: Stream active
    KVMProxy-->>Client: Stream active
    
    Note over Client: Full KVM control granted
```

#### CCM (Client Control Mode)  
**KVM Exposure**: Requires explicit user consent on target device.
- **Redfish API Behavior**: `GET /redfish/v1/Systems/{SystemId}` exposes `GraphicalConsole` capability and current service status; user-consent workflows are enforced by backend policy.
- **WebSocket Connection**: Remains in pending state until user accepts KVM request on device screen
- **Use Case**: User-owned devices with limited administrative access.

```mermaid
sequenceDiagram
    participant Client as Client
    participant KVMProxy as KVM Stream Gateway
    participant ConsoleService as Console Service
    participant Backend as KVM Stream Backend
    participant AMTEN as AMT EN
    participant LocalUser as Local User
    
    Client->>ConsoleService: GET /redfish/v1/Systems/{SystemId}
    ConsoleService->>AMTEN: Query GraphicalConsole and consent policy
    AMTEN->>LocalUser: Display consent prompt on screen
    AMTEN-->>ConsoleService: KVM pending user consent
    ConsoleService-->>Client: 200 OK (GraphicalConsole + consent state)
    
    Note over LocalUser: User must accept KVM request<br/>within timeout period
    
    LocalUser->>AMTEN: Accept KVM Request
    AMTEN-->>ConsoleService: KVM Enabled
    ConsoleService-->>Client: Task Complete
    
    Client->>KVMProxy: WebSocket connect to wss://{ConsoleHost}/kvm/0/ with X-Auth-Token
    KVMProxy->>ConsoleService: Validate X-Auth-Token against active Redfish session
    KVMProxy->>Backend: Attach stream context for /kvm/0/ session
    Backend->>AMTEN: Establish KVM session bridge
    AMTEN-->>Backend: Display stream active
    Backend-->>KVMProxy: Stream active
    KVMProxy-->>Client: Stream active
    
    Note over Client: KVM control granted after consent
```

#### Redfish API Mode Detection & Handling

**Mode Detection**: `GET /redfish/v1/Systems/{SystemId}` is the primary endpoint for KVM capability checks, with OEM control-mode details optionally surfaced by implementation. The schema version shown below is illustrative; compatible later `ComputerSystem` versions may be used by implementations.
```json
{
        "@odata.type": "#ComputerSystem.v1_27_0.ComputerSystem",
    "Id": "AMT-{DeviceGUID}",
    "Model": "Intel AMT",
    "PowerState": "On",
    "Status": {"State": "Enabled"},
    "GraphicalConsole": {
        "ServiceEnabled": true,
        "Port": 5900,
        "MaxConcurrentSessions": 4,
        "ConnectTypesSupported": ["KVMIP"]
        },
    "Oem": {
        "Intel": {
            "AMT": {
                "ControlMode": "ACM",
                "UserConsentRequired": false
            }
        }
    }
}
```

**Dynamic Behavior**: `GraphicalConsole` behavior in the `ComputerSystem` resource adapts based on detected mode
- **ACM Mode**: Immediate enable/disable operations
- **CCM Mode**: Asynchronous operations with Task monitoring for user consent

---

## Open Items

1. **Finalize canonical external stream path**
    - Proposed path: `wss://{ConsoleHost}/kvm/0/`.
    - Decision needed: confirm this as the only client-facing Redfish KVM WebSocket endpoint.


## Next Steps

For implementation details, refer to:
- [Redfish KVM API Specification](redfish-kvm-api-specification.md)
- [Redfish KVM Implementation Guide](redfish-kvm-implementation.md)
- [Redfish KVM Performance Guide](redfish-kvm-performance.md)

---

## References

### Architectural Standards

1. **Clean Architecture**
   - URL: https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html
   - Scope: Foundational architecture principles and dependency rules

2. **DMTF Redfish Specification v1.22.0** 
   - URL: https://www.dmtf.org/standards/redfish
   - Scope: Core standard for KVM resource definitions

3. **ComputerSystem Graphical Console Schema**
    - URL: https://redfish.dmtf.org/schemas/v1/ComputerSystem.json
    - Scope: `GraphicalConsole` capability specification

### Implementation Resources

4. **Device Management Toolkit Console**
   - Repository: https://github.com/device-management-toolkit/console/tree/redfish
   - Scope: Actual repository with redfish implementation

5. **Intel AMT WS-Management Messages**
   - Repository: https://github.com/open-amt-cloud-toolkit/go-wsman-messages
   - Scope: AMT communication framework (external dependency)

---

**Document Classification**: High-Level Architecture Design  
**Scope**: Redfish KVM Feature Architecture Overview  
**Status**: Design Phase - Architecture Foundation  
**Target Audience**: System Architects, Technical Leads, Product Engineering  
**Architecture Pattern**: Clean Architecture with SOLID Principles  

*Document Version: 0.3 - Modular Documentation*  
*Last Updated: 7 April 2026*  
*Next Review: May 2026*