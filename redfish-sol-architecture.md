# Redfish SOL Architecture

> **Architectural Design for Intel AMT Serial Over LAN (SOL) over Redfish — ComputerSystem SerialConsole and WebSocket Streaming**
>
> Covers Redfish `SerialConsole` modeling for host serial access and the WebSocket streaming pathway for live SOL sessions.
>
> **Reference**: [DMT Architecture Overview](https://device-management-toolkit.github.io/docs/2.32/Reference/architectureOverview/)

## Executive Summary

The DMT Console currently provides SOL only through proprietary DMT RESTful APIs, limiting integration to purpose-built clients and blocking use with standard Redfish management tooling. This architecture adds Redfish-standard SOL support to remove that barrier — any Redfish-capable management platform or tool can discover capabilities and establish a live SOL session against a managed Intel AMT device without proprietary API dependencies.

### Solution Overview

Redfish standards define SOL support through the `SerialConsole` object for capability and service state — but do not prescribe how the live stream is established or secured. Given this, the solution is structured as two loosely coupled, independent planes: this makes the integration expectations explicit for third-party management software integrating the DMT Console Redfish implementation, and enables them to embed a streaming client directly into their manageability software. The Data Plane intentionally reuses the existing DMT Redirect infrastructure (`RedirectRoutes` / `Redirector`) — no new streaming path is introduced; only the Redfish Control Plane and token-based authentication are added on top.

**Control Plane** — Redfish `ComputerSystem` API over HTTPS:

- Use `ComputerSystem.SerialConsole` as a property on `GET/PATCH /redfish/v1/Systems/{SystemId}` for SOL capability and state.
- Discover supported protocols, service status, and concurrency limits.
- Enable/disable SOL service through Redfish resource updates.
- Use `SerialConsole.WebSocket.ConsoleURI` as the Redfish-provided WebSocket entry point for client setup.
- **TODO**: Confirm whether CCM mode requires a user consent flow for SOL — verify against AMT firmware behavior and align with the KVM consent model if applicable.

**Data Plane** — Live SOL stream over WebSocket:

- Reuse existing endpoint `/relay/webrelay.ashx`.
- Client constructs URL from Console base URL and supplies query parameters `host={SystemId}` and `mode=sol`.
- Authentication is provided in `Sec-WebSocket-Protocol` with a short-lived redirection token.
- Stream is bidirectional text/byte relay between client terminal and AMT redirection channel.

**DMT Console** — Protocol bridge between the two planes:

- Translates Redfish control requests into AMT WS-Man calls (`AMT_RedirectionService`).
- Relays SOL serial frames over CIRA (for devices behind NAT/firewalls that establish an outbound tunnel) or Direct LAN (for locally reachable devices; TLS configurable per device via `UseTLS`).

#### Overall Solution flow

```mermaid
sequenceDiagram
    autonumber
    participant SOLClient as Streaming Client
    participant Client as Redfish Client (control)
    participant ConsoleService as DMT Console
    participant AMTEN as AMT Device

    Note over Client,ConsoleService: Step 1 - Session Authentication

    Client->>ConsoleService: POST /redfish/v1/SessionService/Sessions/
    ConsoleService-->>Client: 201 Created — X-Auth-Token + session URI

    Note over Client,AMTEN: Step 2 - SerialConsole Capability Discovery

    Client->>ConsoleService: GET /redfish/v1/Systems/{SystemId}
    rect rgb(240, 248, 255)
        Note over ConsoleService,AMTEN: WS-Man read path:<br/>GET AMT_RedirectionService → EnabledState, ListenerEnabled<br/>plus platform policy and limits mapping
    end
    ConsoleService-->>Client: 200 OK — `SerialConsole` (WebSocket) + `Oem.Intel.AMT` (ControlMode, SOLStatus) + `Actions.Oem` target for `GenerateRedirectionToken`

    alt SerialConsole.WebSocket.ServiceEnabled=false (from Step 2)
        Note over Client,ConsoleService: Step 3 - Enable SOL (required when disabled)

        Client->>ConsoleService: PATCH /redfish/v1/Systems/{SystemId} {"SerialConsole":{"WebSocket":{"ServiceEnabled":true}}}
        rect rgb(240, 248, 255)
            Note over ConsoleService,AMTEN: WS-Man write path:<br/>RequestAMTRedirectionServiceStateChange(ider=false, sol=true)<br/>SetAMTRedirectionService(listenerEnabled=true)
        end
        ConsoleService-->>Client: 200 OK — SerialConsole.WebSocket.ServiceEnabled: true
    else SerialConsole.WebSocket.ServiceEnabled=true
        Note over Client: Step 3 skipped — SOL already enabled
    end

    Note over SOLClient,ConsoleService: Step 4 - Obtain Redirection Token

    SOLClient->>ConsoleService: POST /redfish/v1/Systems/{SystemId}/Actions/Oem/IntelComputerSystem.GenerateRedirectionToken
    ConsoleService-->>SOLClient: 200 OK — RedirectionToken {token, expirationTime}

    Note over SOLClient,ConsoleService: Step 5 - WebSocket Stream Establishment

    SOLClient->>ConsoleService: WebSocket Upgrade: GET /relay/webrelay.ashx?host={SystemId}&mode=sol + Sec-WebSocket-Protocol: {RedirectionToken}
    rect rgb(240, 248, 255)
        Note over ConsoleService,AMTEN: WS-Man commands to open SOL session:<br/>AMT_RedirectionService::RequestStateChange(enableSOL=true) → SOL redirection channel open
    end
    ConsoleService-->>SOLClient: 101 Switching Protocols — WebSocket tunnel open

    Note over SOLClient,AMTEN: Step 6 — Live SOL Session (text relay over /relay/webrelay.ashx)

    loop Until user closes terminal
        SOLClient->>ConsoleService: WebSocket binary: keyboard input
        ConsoleService->>AMTEN: Relay serial input frame — AMT Redirection Protocol TCP (port 16994/16995)
        AMTEN->>ConsoleService: Serial console output frame
        ConsoleService-->>SOLClient: WebSocket binary: terminal output
    end

    loop Periodic token refresh (before RedirectionToken expires)
        SOLClient->>ConsoleService: POST /redfish/v1/Systems/{SystemId}/Actions/Oem/IntelComputerSystem.GenerateRedirectionToken
        ConsoleService-->>SOLClient: 200 OK — RedirectionToken {newToken, expirationTime}
    end

    Note over SOLClient,AMTEN: Step 7 — Session Termination

    SOLClient->>ConsoleService: Close terminal — WebSocket close frame (code 1000)
    rect rgb(240, 248, 255)
        Note over ConsoleService,AMTEN: AMT_RedirectionService session terminated
    end
    ConsoleService-->>SOLClient: WebSocket close acknowledged

    alt Optional: Client wants to disable SOL after session ends
        Note over Client,ConsoleService: Step 8 - Disable SOL (optional — cleanup)

        Client->>ConsoleService: PATCH /redfish/v1/Systems/{SystemId} {"SerialConsole":{"WebSocket":{"ServiceEnabled":false}}}
        rect rgb(240, 248, 255)
            Note over ConsoleService,AMTEN: WS-Man write path:<br/>RequestAMTRedirectionServiceStateChange(ider=false, sol=false)<br/>SetAMTRedirectionService(listenerEnabled depends on other active redirection modes)
        end
        ConsoleService-->>Client: 200 OK — SerialConsole.WebSocket.ServiceEnabled: false
    else SOL remains available for future sessions
        Note over Client: Step 8 skipped — SOL stays enabled for reuse
    end
    SOLClient->>SOLClient: Clear token from memory
```

## High-Level Design

The architecture follows a layered approach with clear separation between Redfish control callers, SOL streaming clients, and AMT device communication:

```mermaid
graph TD
    subgraph L1[Client]
        CTRLCLIENT[Redfish Control Client<br/><i>curl / Redfish tools</i>]
        STREAMCLIENT[SOL Streaming Client<br/><i>Terminal emulator or browser terminal</i>]
    end

    subgraph L3[Console]
        REDFISH[Redfish SOL Component<br/><i>proposed SerialConsole handlers</i>]
        RELAY[SOL Stream Gateway<br/><i>WebSocket relay service</i>]
        BACKEND[Redirection Backend<br/><i>AMT redirection bridge</i>]
    end

    subgraph L4[AMT Edge Node]
        AMTEN[AMT EN]
    end

    CTRLCLIENT <-->|ComputerSystem GET/PATCH with SerialConsole| REDFISH
    STREAMCLIENT <-->|WebSocket serial frames| RELAY
    REDFISH <-->|session/token/context| RELAY
    RELAY <-->|route by host/mode| BACKEND
    REDFISH <-->|WS-Man config queries/updates| AMTEN
    BACKEND <-->|redirection transport frames| AMTEN

    classDef client fill:#fff3e0
    classDef proxy fill:#c8e6c9
    classDef core fill:#e3f2fd
    classDef edge fill:#ffecb3

    class CTRLCLIENT client
    class STREAMCLIENT client
    class REDFISH core
    class RELAY proxy
    class BACKEND proxy
    class AMTEN edge
```

#### Component Descriptions

**Client Layer**:
Client Layer defines who initiates Redfish control operations and who establishes live SOL streaming.

**Control Path**:

- **Redfish Control Client**: `curl` commands or Redfish tools used for control-plane operations (capability discovery and SOL enable/disable).

**Data Path**:

- **SOL Streaming Client**: Terminal emulator or browser-based terminal that reads `SerialConsole.WebSocket.ConsoleURI` as the ready-to-use WebSocket URL (the server populates it as `wss://{ConsoleHost}/relay/webrelay.ashx?host={SystemId}&mode=sol`), presents the `RedirectionToken` in `Sec-WebSocket-Protocol`, and handles bidirectional serial frame relay.
- **DMT UI Toolkit React App Client**: Existing [browser-based UI toolkit app](https://device-management-toolkit.github.io/docs/2.32/Tutorials/uitoolkitReact/) adapted to use the Redfish APIs for SOL streaming workflow.

**DMT Console Components**:
- **Redfish SOL Component** (proposed): Adds `SerialConsole` resource handling and action orchestration.
- **SOL Stream Gateway**: Existing WebSocket entry at `/relay/webrelay.ashx` with JWT validation in `Sec-WebSocket-Protocol`.
- **Redirection Backend**: Existing AMT-side connect/send/listen/close bridge over CIRA or direct LAN.

**Device Layer**:
- **Intel AMT Device**: Exposes redirection capabilities and listener state via WS-Man services.

## Current Console Baseline (As-Is)

The following capabilities already exist and are reused by this SOL design:

1. **WebSocket relay endpoint**
    - `GET /relay/webrelay.ashx?host={guid}&mode={mode}`
    - Handles WebSocket upgrade, token validation, and session routing by `host` and `mode` query parameters.

2. **Handshake authentication model**
    - Short-lived JWT validated from `Sec-WebSocket-Protocol` header on every WebSocket upgrade request.

3. **SOL and other redirection state control over AMT**
    - Reads and writes AMT redirection feature state via WS-Man (`AMT_RedirectionService`).
    - Issues `AMT_RedirectionService::RequestStateChange` to toggle SOL and other redirection modes independently.

4. **No Redfish SerialConsole resource currently implemented**
    - `SerialConsole` schema/handlers are not yet present in the current Redfish implementation.

## Redfish SOL API Flow (Proposed)

1. **Session Authentication (Control Plane)**
    - `POST /redfish/v1/SessionService/Sessions/`
    - Client obtains `X-Auth-Token` and a session URI before accessing any protected Redfish or SOL stream endpoint.

2. **SerialConsole Capability Discovery (Control Plane)**
    - `GET /redfish/v1/Systems/{SystemId}`
    - Client checks `SerialConsole.WebSocket.ServiceEnabled` and `MaxConcurrentSessions`.
    - OEM SOL state is read from `SerialConsole.Oem.Intel.AMT`: `ControlMode` (ACM/CCM) and `SOLStatus`.
    - The `GenerateRedirectionToken` OEM action target is advertised under `Actions.Oem`.

3. **SOL Service Control (Control Plane — conditional based on SOLStatus)**
    - Required when `SerialConsole.WebSocket.ServiceEnabled=false`: `PATCH /redfish/v1/Systems/{SystemId}` with `SerialConsole.WebSocket.ServiceEnabled=true` enables the SOL listener.
    - Optional when `SerialConsole.WebSocket.ServiceEnabled=true`: SOL is available; proceed to Step 4.
    - `PATCH /redfish/v1/Systems/{SystemId}` with `SerialConsole.WebSocket.ServiceEnabled=false` can be called after session termination to stop accepting new SOL connections (cleanup step).

4. **Generate Redirection Token (Control Plane)**
    - `POST /redfish/v1/Systems/{SystemId}/Actions/Oem/IntelComputerSystem.GenerateRedirectionToken`
    - Called by the streaming client using the `X-Auth-Token` from Step 1.
    - Returns a short-lived `RedirectionToken` and its `ExpirationTime`; used for WebSocket authentication instead of the session token.
    - During active SOL streaming, fetch a fresh token before expiration to keep the session authenticated.
    - **TODO**: Confirm whether user consent is required before obtaining the token for CCM mode — pending resolution of the CCM consent flow question above.
    - Note: The Redfish `ComputerSystem` model does not define a standard `SerialConsole.Connect` action; token issuance is provided through an Intel OEM action.

5. **Direct WebSocket Stream Establishment (Data Plane)**
    - WebSocket upgrade to the registered route `/relay/webrelay.ashx`
    - Construct the full client URL from the Console base URL:
      - `ws://{ConsoleHost}/relay/webrelay.ashx` when Console TLS is disabled
      - `wss://{ConsoleHost}/relay/webrelay.ashx` when Console TLS is enabled
    - Include query parameters: `?host={SystemId}&mode=sol`
    - The `RedirectionToken` from Step 4 is presented in `Sec-WebSocket-Protocol: <RedirectionToken>` for authentication.

6. **Session Termination**
    - Client closes WebSocket with a close frame (code 1000), or the server terminates the stream on timeout, policy change, or error.
    - Optionally disable SOL via `PATCH /redfish/v1/Systems/{SystemId}` setting `SerialConsole.WebSocket.ServiceEnabled=false`.

## Redfish API Examples (Proposed Contract)

### SOL State Discovery

```http
GET /redfish/v1/Systems/{SystemId}
X-Auth-Token: {token}
```

```json
{
    "@odata.type": "#ComputerSystem.ComputerSystem",
    "Id": "AMT-{DeviceGUID}",
    "Model": "Intel AMT",
    "PowerState": "On",
    "Status": { "State": "Enabled" },
    "SerialConsole": {
        "MaxConcurrentSessions": 1,
        "WebSocket": {
            "ServiceEnabled": true,
            "ConsoleURI": "wss://{ConsoleHost}/relay/webrelay.ashx?host={SystemId}&mode=sol",
            "Interactive": true
        },
        "Oem": {
            "Intel": {
                "AMT": {
                    "ControlMode": "ACM",
                    "SOLStatus": "Enabled"
                }
            }
        }
    },
    "Actions": {
        "Oem": {
            "#Oem.Intel.AMT.GenerateRedirectionToken": {
                "target": "/redfish/v1/Systems/{SystemId}/Actions/Oem/IntelComputerSystem.GenerateRedirectionToken"
            }
        }
    }
}
```

### Generate Redirection Token — `POST #Oem.Intel.AMT.GenerateRedirectionToken`

Called by the streaming client before establishing the WebSocket connection. **TODO**: Confirm whether a consent gate applies for CCM mode before this call is valid.

```http
POST /redfish/v1/Systems/{SystemId}/Actions/Oem/IntelComputerSystem.GenerateRedirectionToken
X-Auth-Token: {token}
Content-Type: application/json

{}
```

Response (`200 OK`):

```json
{
    "RedirectionToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "ExpirationTime": "2026-04-10T12:30:45Z"
}
```

> Use `RedirectionToken` in `Sec-WebSocket-Protocol` header for the WebSocket upgrade.
> During long-running sessions, call this action again before `ExpirationTime` and continue refreshing periodically.

### Token refresh during live SOL session

```http
POST /redfish/v1/Systems/{SystemId}/Actions/Oem/IntelComputerSystem.GenerateRedirectionToken
X-Auth-Token: {token}
Content-Type: application/json

{}
```

```json
{
    "RedirectionToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...new...",
    "ExpirationTime": "2026-04-10T12:45:45Z"
}
```

### Enable WebSocket serial console (Step 3 — when disabled)

```http
PATCH /redfish/v1/Systems/{SystemId}
X-Auth-Token: {token}
Content-Type: application/json

{
    "SerialConsole": {
        "WebSocket": {
            "ServiceEnabled": true
        }
    }
}
```

Response (`200 OK`):

```json
{
    "SerialConsole": {
        "WebSocket": {
            "ServiceEnabled": true
        }
    }
}
```

### WebSocket Upgrade (data plane)

```http
GET /relay/webrelay.ashx?host={SystemId}&mode=sol HTTP/1.1
Host: {ConsoleHost}
Connection: Upgrade
Upgrade: websocket
Sec-WebSocket-Version: 13
Sec-WebSocket-Key: {base64-random}
Sec-WebSocket-Protocol: {RedirectionToken}
```

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Protocol: {RedirectionToken}
```

### Disable WebSocket serial console (optional cleanup)

```http
PATCH /redfish/v1/Systems/{SystemId}
X-Auth-Token: {token}
Content-Type: application/json

{
    "SerialConsole": {
        "WebSocket": {
            "ServiceEnabled": false
        }
    }
}
```

## Dynamic Behavior

> **TODO**: Confirm whether SOL requires user consent in CCM mode — behavior to be verified against AMT firmware.

| `ControlMode` | `SerialConsole.WebSocket.ServiceEnabled` | Client action |
|---|---|---|
| `ACM` | `true` | Get token (Step 4), then open WebSocket to `SerialConsole.WebSocket.ConsoleURI` |
| `CCM` | `true` | Get token (Step 4), then open WebSocket to `SerialConsole.WebSocket.ConsoleURI` |
| `Any` | `false` | Enable SOL first via PATCH (Step 3), then proceed to Step 4 |

## References

### Architectural Standards

1. **Clean Architecture**
   - URL: https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html
   - Scope: Foundational architecture principles and dependency rules

2. **DMTF Redfish Specification v1.22.0**
   - URL: https://www.dmtf.org/standards/redfish
   - Scope: Core standard for SerialConsole resource definitions

3. **DMTF Redfish Schema Catalog**
    - URL: https://redfish.dmtf.org/schemas/
    - Scope: Redfish schema catalog for `ComputerSystem` and `SerialConsole` related models

### Implementation Resources

4. **AMT User Consent Behavior (Intel)**
    - URL: https://software.intel.com/sites/manageability/AMT_Implementation_and_Reference_Guide/default.htm?turl=WordDocuments%2Fuserconsent.htm
    - Scope: Confirms SOL does not require user consent in CCM; consent applies only to privileged actions such as BIOS boot changes

5. **Device Management Toolkit Console**
    - Repository: https://github.com/device-management-toolkit/console/tree/redfish
    - Scope: Actual repository with Redfish implementation

6. **Intel AMT WS-Management Messages**
   - Repository: https://github.com/open-amt-cloud-toolkit/go-wsman-messages
   - Scope: AMT communication framework (external dependency)

---
