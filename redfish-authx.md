# Redfish Authorization and Authentication support in DMT

## Requirements Overview

Redfish Authentication and Authorization requires compliance with the DMTF Redfish Specification, specifically sections on Authentication and Authorization as described below:

1. [DSP0266 - 13.3 Authentication](<https://redfish.dmtf.org/schemas/DSP0266_1.15.1.html#authentication>)
1. [DSP0266 - 13.4 Authorization](<https://redfish.dmtf.org/schemas/DSP0266_1.15.1.html#authorization>)

Below is a quick summary of what the Redfish Specification mentions w.r.t Authentication:

1. The service shall support both HTTP Basic authentication and session-login authentication via the Redfish session service
1. All communication for authentication (and presumably management) shall use TLS (i.e., HTTPS) when using Basic authentication or session creation.
1. The service shall not use HTTP cookies for authentication of standard operations (GET/POST/PUT/PATCH/DELETE).
1. For session login: the client issues a POST to the Sessions collection URI (e.g., /redfish/v1/SessionService/Sessions) over HTTPS, with credentials in the body. Then the service returns a session token (typically returned in X-Auth-Token header) and that token is used in subsequent requests.
1. When using Basic authentication, support connections that conform to TLS/HTTPS.

Below is a quick summary of what the Redfish Specification mentions w.r.t Authorization:

1. Authorization is composed of a privilege model (users → roles → privileges) and an operation-to-privilege mapping (which operations require which privileges)
1. Privilege Model:
    - Authorization is role-based — users → roles → privileges.
    - Roles (e.g., Administrator, Operator, ReadOnly) define AssignedPrivileges and optional OemPrivileges.
    - Roles may be standard, OEM-defined, or restricted to limit privilege escalation.
1. Operation-to-Privilege Mapping:
    - Each REST operation (GET, POST, PATCH, DELETE, etc.) is authorized based on required privileges defined in a Privilege Registry.
    - Supports property overrides, subordinate overrides, and URI-specific overrides for fine-grained control.
    - Privilege checks use logical AND/OR combinations as specified per operation.
1. OAuth2 Support (Optional):
    - Bearer tokens can convey roles/privileges via scope claims (Redfish.Role.<RoleId>, Redfish.Privilege.<PrivilegeId>).
1. Compliance: Services must enforce least-privilege access and prevent privilege escalation across all authorization paths.

### Authentication and Authorization Support Publication

1. Discovery via Service Root :  The service's Service Root (/redfish/v1/) resource shall advertise authentication and session capabilities through its links. It typically contains:
    - Links/Sessions → points to the SessionService or directly to the Sessions Collection (/redfish/v1/SessionService/Sessions).
    - AccountService → points to where user and role management is defined (/redfish/v1/AccountService).

1. Session Service : The SessionService resource (/redfish/v1/SessionService) describes:
    - Whether session-based authentication is supported (ServiceEnabled property).
    - The maximum number of sessions allowed (SessionTimeout, MaxConcurrentSessions).
    - Link to the Sessions Collection, where clients can create a session by POSTing credentials.

    ```json
    Example:

    {
    "@odata.id": "/redfish/v1/SessionService",
    "Id": "SessionService",
    "ServiceEnabled": true,
    "SessionTimeout": 600,
    "Sessions": { "@odata.id": "/redfish/v1/SessionService/Sessions" }
    }
    ```

1. Supported Authentication Mechanisms: The Redfish service shall support HTTP Basic authentication and Redfish session-based login (per DSP0266 §13.3). If OAuth 2.0 is supported, this is advertised under:
    - /redfish/v1/AccountService/Oem/ or
    - /redfish/v1/AccountService/ExternalAccountProviders/
    which may include OAuth2 configuration endpoints and token service references.

1. Authorization Support Publication is done through the AccountService and Role Resources. The AccountService (/redfish/v1/AccountService) resource publishes:
   - Supported roles (Roles collection link).
   - Supported privileges for each role (AssignedPrivileges, OemPrivileges).
   - Authentication mode and external providers (if any).
   - Each Role resource describes:

    {
    "Id": "Administrator",
    "AssignedPrivileges": ["Login", "ConfigureManager", "ConfigureUsers", "ConfigureComponents", "ConfigureSelf"],
    "IsPredefined": true
    }

1. Privilege Registry:  The Privilege Registry is a published JSON schema (often under /redfish/v1/Registries/PrivilegeRegistry) that defines:
   - Which privileges are required for each resource type and HTTP operation.
   - Property-level and URI-specific overrides.
   - Logical privilege combinations (AND/OR).
   - This makes authorization self-describing, allowing clients and management tools to query and understand access requirements dynamically.

1. OAuth 2.0 Publication (if supported) is exposed through:
   - /redfish/v1/AccountService/OAuth2 (lists supported grant types, token URLs, scopes, etc.)
   - /redfish/v1/AccountService/ExternalAccountProviders (for linking external identity sources).

## Solution Overview

The DMT Console implements a unified, simple authentication architecture using configuration-based credentials and JWT tokens for all client types, maintaining DMTF Redfish specification compliance.

### Unified Authentication Flow

```text
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Web Browsers  │    │   API Clients   │    │ Redfish Clients │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │ JWT Token (Authorization: Bearer)
                                 ▼
               ┌─────────────────────────────────────┐
               │         Authentication Layer        │
               │    ┌───────────────────────────┐    │
               │    │      JWT Validator        │    │
               │    │   (config.yml creds)      │    │
               │    └───────────────────────────┘    │
               └─────────────────────────────────────┘
                                 │
                                 ▼
               ┌─────────────────────────────────────┐
               │         Protected Resources         │
               │  • Web UI          • Redfish APIs   │
               │  • REST APIs       • Device Mgmt    │
               └─────────────────────────────────────┘
```

### Authentication Sequence Diagrams

#### 1. Current Login Flow (Configuration-Based Authentication)

```mermaid
sequenceDiagram
    participant Client as Web/API Client
    participant Gateway as Auth Gateway
    participant Config as Configuration
    participant JWT as JWT Service
    participant Protected as Protected Resource

    Client->>Gateway: 1. POST /api/v1/authorize {username, password}
    Gateway->>Config: 2. Check adminUsername/adminPassword
    Config-->>Gateway: 3. Credentials validated
    Gateway->>JWT: 4. Generate JWT token
    JWT-->>Gateway: 5. Signed JWT token
    Gateway-->>Client: 6. 200 OK {token: "eyJhbGc..."}

    Note over Client,Gateway: Subsequent authenticated requests
    Client->>Gateway: 7. GET /api/v1/devices (Authorization: Bearer eyJhbGc...)
    Gateway->>JWT: 8. Validate JWT token
    JWT-->>Gateway: 9. Token valid
    Gateway->>Protected: 10. Forward request
    Protected-->>Gateway: 11. Response
    Gateway-->>Client: 12. 200 OK {response}
```

**Current Implementation Notes:**

- No user database table exists
- Single admin user from configuration: `auth.adminUserName` and `auth.adminPassword`
- Same JWT token used for both web UI and API access
- No session management - stateless JWT only

#### 2. Future Enhanced Authentication Flow (Design Goal)

```mermaid
sequenceDiagram
    participant Redfish as Redfish Client
    participant Console as DMT Console
    participant Config as Configuration
    participant JWT as JWT Service
    participant Systems as Systems Endpoint

    Note over Redfish,Console: DMTF Redfish compliant authentication

    Redfish->>Console: 1. POST /api/v1/authorize {username, password}
    Console->>Config: 2. Validate against adminUsername/adminPassword
    Config-->>Console: 3. Credentials valid
    Console->>JWT: 4. Generate JWT token
    JWT-->>Console: 5. Signed JWT token
    Console-->>Redfish: 6. 200 OK {token: "eyJhbGc..."}

    Note over Redfish,Console: Redfish API calls use same JWT
    Redfish->>Console: 7. GET /redfish/v1/Systems/1 (Authorization: Bearer eyJhbGc...)
    Console->>JWT: 8. Validate JWT token
    JWT-->>Console: 9. Token valid
    Console->>Systems: 10. Get system information
    Systems-->>Console: 11. DMTF-compliant JSON response
    Console-->>Redfish: 12. 200 OK {Redfish ComputerSystem}
```

**Key Benefits:**

- Same authentication endpoint for all clients
- DMTF Redfish specification compliance
- No separate authentication systems to maintain
- Universal JWT token works everywhere

#### 3. Unified Configuration Example

**config.yml:**

```yaml
auth:
  disabled: false
  adminUsername: admin
  adminPassword: your-secure-password
  jwtKey: your-256-bit-secret-key
  jwtExpiration: 24h0m0s
```

**Environment Variables (Production):**

```bash
AUTH_ADMIN_USERNAME=admin
AUTH_ADMIN_PASSWORD=your-secure-password
AUTH_JWT_KEY=your-256-bit-secret-key
AUTH_JWT_EXPIRATION=24h
```

#### 4. Client Examples

**Web UI Login:**

```javascript
// Same endpoint for all clients
const response = await fetch('/api/v1/authorize', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    username: 'admin',
    password: 'your-secure-password'
  })
});
const { token } = await response.json();

// Use token for all subsequent requests
localStorage.setItem('jwt_token', token);
```

**Redfish Client:**

```bash
# Get JWT token (same endpoint)
TOKEN=$(curl -s -X POST /api/v1/authorize \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"your-secure-password"}' \
  | jq -r '.token')

# Use token for Redfish API calls
curl -H "Authorization: Bearer $TOKEN" \
  /redfish/v1/Systems/1
```

**API Client:**

```python
import requests

# Authenticate once
auth_response = requests.post('/api/v1/authorize', json={
    'username': 'admin',
    'password': 'your-secure-password'
})
token = auth_response.json()['token']

# Use for all API calls
headers = {'Authorization': f'Bearer {token}'}
devices = requests.get('/api/v1/devices', headers=headers)

```

```mermaid
sequenceDiagram
    API2->>Gateway: Login via JWT
    Gateway->>JWT: Generate token B

    Note over WebUI,Gateway: All clients use same JWT authentication

    par Concurrent requests with JWT tokens
        WebUI->>Gateway: JWT-based request (Bearer token)
        and API1->>Gateway: JWT-based request (Bearer token A)
        and API2->>Gateway: JWT-based request (Bearer token B)
    end

    Gateway-->>WebUI: Response with JWT context
    Gateway-->>API1: Response with JWT context A
    Gateway-->>API2: Response with JWT context B
```

#### 5. Simplified Authentication Gateway Components

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Browser]
        API[API Clients]
        REDFISH[Redfish Clients]
    end

    subgraph "Authentication Gateway"
        ROUTER[Router/Middleware]
        JWT_MW[JWT Middleware]

        subgraph "Authentication Services"
            JWT_SVC[JWT Service]
            CONFIG[Configuration Validator]
        end

        subgraph "Configuration"
            CONFIG_FILE[config.yml<br/>adminUsername<br/>adminPassword<br/>jwtKey]
        end
    end

    subgraph "Protected Services"
        REDFISH_API[Redfish APIs]
        DEVICE_API[Device Management APIs]
        WEB_UI[Web UI Endpoints]
    end

    %% All clients use Bearer tokens
    WEB -->|JWT Bearer Token| ROUTER
    API -->|JWT Bearer Token| ROUTER
    REDFISH -->|JWT Bearer Token| ROUTER

    %% Router to JWT middleware only
    ROUTER --> JWT_MW

    %% Middleware to services
    JWT_MW --> JWT_SVC
    JWT_SVC --> CONFIG
    CONFIG --> CONFIG_FILE

    %% Authentication flow to protected services
    JWT_MW --> WEB_UI
    JWT_MW --> REDFISH_API
    JWT_MW --> DEVICE_API
```

#### 6. Authentication with In-Memory Rate Limiting

```mermaid
sequenceDiagram
    participant Client as Client
    participant Gateway as Auth Gateway
    participant RateLimit as Rate Limiter (In-Memory)
    participant Config as Configuration
    participant JWT as JWT Service

    Client->>Gateway: 1. POST /api/v1/authorize {username, password}
    Gateway->>RateLimit: 2. Check rate limit for client IP

    alt Rate limit exceeded
        RateLimit-->>Gateway: 3a. Rate limit exceeded
        Gateway-->>Client: 4a. 429 Too Many Requests
    else Within rate limit
        RateLimit-->>Gateway: 3b. Request allowed
        Gateway->>Config: 4b. Validate credentials

        alt Invalid credentials
            Config-->>Gateway: 5a. Invalid credentials
            Gateway->>RateLimit: 6a. Record failed attempt
            Gateway-->>Client: 7a. 401 Unauthorized (DMTF compliant)
        else Valid credentials
            Config-->>Gateway: 5b. Credentials valid
            Gateway->>JWT: 6b. Generate JWT token
            JWT-->>Gateway: 7b. Signed JWT token
            Gateway->>RateLimit: 8b. Reset failure count
            Gateway-->>Client: 9b. 200 OK {token}
        end
    end
```

## Security Considerations

### Simple Yet Secure

The unified JWT approach maintains strong security with minimal complexity:

#### Token Security

- **Secret Management**: Store JWT signing key in environment variables
- **Secure Transmission**: Always use HTTPS/TLS in production
- **Token Expiration**: Configurable expiration times (default: 24 hours)
- **Secure Storage**: Web UI stores tokens in secure, HTTP-only cookies

#### Configuration Security

- **Password Hashing**: Admin password properly hashed with bcrypt
- **Environment Variables**: Sensitive config never committed to code
- **Key Rotation**: JWT signing key can be rotated
- **Minimal Attack Surface**: No user management endpoints to secure

#### Rate Limiting Security

- **Brute Force Protection**: In-memory tracking prevents password attacks
- **No External Dependencies**: No Redis or database needed for rate limiting
- **Automatic Cleanup**: Expired rate limit entries automatically removed
- **IP-Based Blocking**: Prevents attacks from specific source addresses
- **Configurable Thresholds**: Adjustable limits for different security needs
- **DMTF Compliant Responses**: Returns proper HTTP 429 with Redfish error format

---

## Redfish HTTP Basic Authentication Design

The DMT Console Redfish plugin implements **HTTP Basic Authentication** per [RFC 7617](https://tools.ietf.org/html/rfc7617) and DMTF Redfish Specification DSP0266 §13.3.

### 1. Authentication Support Advertisement

**Design Approach**: Redfish Basic Authentication is advertised through the OpenAPI specification using standard security schemes.

**Security Scheme Definition**:

```yaml
BasicAuth:
  type: http
  scheme: basic
  description: HTTP Basic Authentication for Redfish API
```

**Endpoint-Level Security**:

- **Public Endpoints**: Service root (`/redfish/v1/`) and metadata (`/redfish/v1/$metadata`) - No authentication required (DMTF compliance)
- **Protected Endpoints**: All other `/redfish/v1/*` resources - Basic Auth required

**Design Rationale**: This approach ensures DMTF Redfish specification compliance where the service root must be publicly accessible for service discovery.

### 2. OpenAPI Specification Updates and Workflow

**Workflow Architecture**:

```mermaid
graph LR
    A[Redfish OpenAPI<br/>Schemas] --> B[Schema Merge<br/>Process]
    B --> C[Security<br/>Injection]
    C --> D[Code<br/>Generation]
    D --> E[Auth-Ready<br/>Server]
```

**Workflow Steps**:

1. **Schema Consolidation**: Multiple Redfish OpenAPI YAML files are merged into a unified specification
2. **Security Enhancement**: BasicAuth security scheme is injected into the OpenAPI specification
   - Adds BasicAuth definition to security schemes
   - Applies security requirements to protected endpoints
   - Marks public endpoints with no authentication
3. **Code Generation**: Authentication-aware server code is generated from the enhanced specification

**Build Automation**: The workflow is automated through build system integration

### 3. Middleware Integration Points

**Integration Architecture**:

```mermaid
graph TD
    A[DMT Console<br/>Plugin System] --> B[Redfish Plugin<br/>Initialization]
    B --> C[Middleware<br/>Registration]
    
    C --> D{Endpoint<br/>Classification}
    D -->|Public| E[Direct Access<br/>No Auth]
    D -->|Protected| F[BasicAuth<br/>Middleware]
    
    F --> G{Validation}
    G -->|Valid| H[Process Request]
    G -->|Invalid| I[401 Unauthorized]
```

**Integration Approach**:

- **Plugin-Level Integration**: Authentication middleware is registered at the Redfish plugin level, not globally
- **Route-Specific Application**: Middleware is selectively applied based on endpoint classification
- **Isolation Principle**: Redfish authentication remains independent from other DMT Console services

**Key Design Benefit**: This ensures Redfish endpoints use Basic Authentication while other services can use different authentication mechanisms (e.g., JWT) without cross-contamination.

### 4. Configuration Structure

**Configuration Design**:

```yaml
# Redfish Basic Authentication Credentials
standalone:
  username: "username"
  password: "password"

# Redfish Plugin Settings
redfish:
  enabled: true
  auth_required: true
  base_url: "/redfish/v1"
```

**Configuration Features**:

- **Environment Variable Support**: All settings can be overridden via environment variables
- **Mode Flexibility**:
  - Development: `auth_required: false` (authentication disabled)
  - Production: `auth_required: true` (authentication enforced)
- **Plugin Scope**: Configuration is isolated to the Redfish plugin
- **Runtime Loading**: Credentials are loaded at plugin initialization

### 5. Authentication Sequence Flow

**Complete Authentication Flow**:

```mermaid
sequenceDiagram
    participant Client as Redfish Client
    participant Auth as Auth Middleware
    participant Service as Redfish Service

    Note over Client,Service: Scenario 1: Public Endpoint Access
    Client->>Auth: GET /redfish/v1/<br/>(no credentials)
    Auth->>Auth: Check endpoint classification
    Note over Auth: Public endpoint detected
    Auth->>Service: Forward request
    Service-->>Client: 200 OK<br/>Service Root JSON

    Note over Client,Service: Scenario 2: Protected Endpoint - Valid Credentials
    Client->>Auth: GET /redfish/v1/Systems<br/>(Authorization: Basic <credentials>)
    Auth->>Auth: Check endpoint classification
    Note over Auth: Protected endpoint
    Auth->>Auth: Extract & validate credentials<br/>(constant-time comparison)
    Note over Auth: Credentials valid
    Auth->>Service: Forward request
    Service-->>Client: 200 OK<br/>Systems Collection JSON

    Note over Client,Service: Scenario 3: Protected Endpoint - Invalid Credentials
    Client->>Auth: GET /redfish/v1/Systems<br/>(Authorization: Basic <invalid>)
    Auth->>Auth: Check endpoint classification
    Note over Auth: Protected endpoint
    Auth->>Auth: Extract & validate credentials
    Note over Auth: Credentials invalid
    Auth-->>Client: 401 Unauthorized<br/>DMTF Error Format
```


**Flow Characteristics**:

- **Public Endpoint Handling**: Service root and metadata are immediately accessible without authentication
- **Protected Endpoint Handling**: All other endpoints require valid Basic Auth credentials
- **Security Validation**: Constant-time comparison prevents timing attacks
- **DMTF Compliance**: Error responses follow Redfish specification format
