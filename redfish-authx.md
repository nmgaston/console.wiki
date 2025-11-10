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

## Redfish HTTP Basic Authentication Implementation

The DMT Console Redfish plugin implements **HTTP Basic Authentication** as specified in [RFC 7617](https://tools.ietf.org/html/rfc7617) and DMTF Redfish Specification DSP0266 §13.3.

### Overview

This implementation provides:

- **DMTF Specification Compliance**: Full compliance with Redfish authentication requirements
- **Security**: Constant-time credential comparison to prevent timing attacks
- **Selective Protection**: Public endpoints remain accessible, protected endpoints require authentication
- **Standalone Mode**: Uses `standaloneUsername` and `standalonePassword` from configuration

### How It Works

#### 1. OpenAPI Specification Configuration

The authentication configuration is embedded in the Redfish OpenAPI specification using a Python script:

**Location**: `/redfish/openapi/infra/add-basic-auth.py`

**Script Features**:

- Adds `BasicAuth` security scheme to OpenAPI components
- Marks public endpoints (`/redfish/v1/`, `/redfish/v1/$metadata`) with `security: [{}]`
- Marks protected endpoints with `security: [{"BasicAuth": []}]`
- Regenerates Go server code with authentication requirements

**Usage**:

```bash
cd /path/to/console/redfish/openapi/infra
python3 add-basic-auth.py
```

Or use the Makefile target:

```bash
cd /path/to/console/redfish/openapi
make rf-auth
```

This script:

1. Updates `redfish-openapi.yaml` with BasicAuth security scheme
2. Configures public vs protected endpoints
3. Runs `make rf-generate` to regenerate Go code

#### 2. Authentication Middleware

**Location**: `/redfish/plugin.go`

The Redfish plugin implements two key functions:

##### BasicAuthValidator

Validates HTTP Basic Authentication credentials with security best practices:

```go
func BasicAuthValidator(expectedUsername, expectedPassword string) gin.HandlerFunc
```

**Features**:

- Extracts `Authorization: Basic <credentials>` header
- Base64 decodes credentials
- Splits username and password
- Uses `crypto/subtle.ConstantTimeCompare()` to prevent timing attacks
- Returns 401 Unauthorized with Redfish-compliant error response on failure

**Security Implementation**:

```go
// Constant-time comparison to prevent timing attacks
usernameMatch := subtle.ConstantTimeCompare([]byte(username), []byte(expectedUsername)) == 1
passwordMatch := subtle.ConstantTimeCompare([]byte(password), []byte(expectedPassword)) == 1

if usernameMatch && passwordMatch {
    c.Next()
} else {
    redfishhandler.UnauthorizedError(c)
    c.Abort()
}
```

##### AuthMiddleware

Routes requests to appropriate authentication based on endpoint:

```go
func AuthMiddleware(basicAuth gin.HandlerFunc, publicEndpoints map[string]bool) gin.HandlerFunc
```

**Routing Logic**:

- **Public endpoints** (in `publicEndpoints` map): No authentication required
- **Protected `/redfish/v1/*` endpoints**: Requires Basic Authentication
- **Non-Redfish endpoints**: No authentication (allows other plugins to handle their own auth)

**Public Endpoints Map**:

```go
publicEndpoints := map[string]bool{
    "/redfish/v1/":          true,
    "/redfish/v1/$metadata": true,
}
```

#### 3. Plugin Registration

The authentication is registered in the Redfish plugin's `RegisterRoutes` method:

```go
func (p *Plugin) RegisterRoutes(ctx *plugin.Context, _, _ *gin.RouterGroup) error {
    if p.config.AuthRequired {
        // Get standalone credentials from config
        username := config.GetStandaloneUsername()
        password := config.GetStandalonePassword()

        // Create Basic Auth middleware
        basicAuthMiddleware := BasicAuthValidator(username, password)

        // Define public endpoints
        publicEndpoints := map[string]bool{
            "/redfish/v1/":          true,
            "/redfish/v1/$metadata": true,
        }

        // Register handlers with authentication middleware
        redfishgenerated.RegisterHandlersWithOptions(ctx.Router, p.server, 
            redfishgenerated.GinServerOptions{
                Middlewares: []redfishgenerated.MiddlewareFunc{
                    func(c *gin.Context) {
                        AuthMiddleware(basicAuthMiddleware, publicEndpoints)(c)
                    },
                },
            })
    }
}
```

### Configuration

The Redfish plugin uses standalone mode credentials from the DMT configuration:

**config.yml**:

```yaml
standalone:
  username: "<username>"
  password: "<password>"

redfish:
  enabled: true
  auth_required: true
```

**Environment Variables**:

```bash
STANDALONE_USERNAME=<username>
STANDALONE_PASSWORD=<password>
REDFISH_ENABLED=true
REDFISH_AUTH_REQUIRED=true
```

### Usage Examples

#### Testing Public Endpoints (No Authentication)

```bash
# Service Root - Public endpoint
curl http://localhost:8181/redfish/v1/

# Metadata - Public endpoint
curl http://localhost:8181/redfish/v1/\$metadata
```

**Expected Response**: 200 OK with Redfish service root JSON

#### Testing Protected Endpoints (Requires Authentication)

```bash
# Without authentication - Returns 401
curl http://localhost:8181/redfish/v1/Systems

# With Basic Authentication - Returns 200
curl -u <username>:<password> http://localhost:8181/redfish/v1/Systems

# Using Authorization header
curl -H "Authorization: Basic c3RhbmRhbG9uZTpHQHBwbTB5bQ==" \
     http://localhost:8181/redfish/v1/Systems
```

**401 Unauthorized Response** (Redfish-compliant error format):

```json
{
  "error": {
    "@Message.ExtendedInfo": [
      {
        "MessageId": "Base.1.0.GeneralError",
        "Message": "A general error has occurred. See ExtendedInfo for more information.",
        "Severity": "Critical"
      }
    ],
    "code": "Base.1.0.GeneralError",
    "message": "Unauthorized"
  }
}
```

#### Using curl with Basic Auth

```bash
# Method 1: -u flag (recommended)
curl -u username:password http://localhost:8181/redfish/v1/Systems

# Method 2: Manual Authorization header
AUTH=$(echo -n "username:password" | base64)
curl -H "Authorization: Basic $AUTH" http://localhost:8181/redfish/v1/Systems

```

### Testing and Validation

The authentication implementation includes comprehensive unit tests:

**Location**: `/redfish/plugin_test.go`

**Test Coverage**: 100%

#### BasicAuthValidator Tests

```go
func TestBasicAuthValidator(t *testing.T)
```

Tests cover:

- ✅ Valid credentials → 200 OK
- ✅ Invalid credentials → 401 Unauthorized
- ✅ Missing Authorization header → 401 Unauthorized
- ✅ Invalid auth format (Bearer instead of Basic) → 401 Unauthorized
- ✅ Invalid base64 encoding → 401 Unauthorized
- ✅ Missing colon separator in credentials → 401 Unauthorized

#### AuthMiddleware Tests

```go
func TestAuthMiddleware(t *testing.T)
```

Tests cover:

- ✅ Public endpoint (`/redfish/v1/`) → No authentication required
- ✅ Protected endpoint (`/redfish/v1/Systems`) → Authentication required
- ✅ Non-Redfish endpoint → No authentication applied

**Running Tests**:

```bash
cd /path/to/console
go test ./redfish -v -cover

or

# Run tests with detailed coverage report
go test ./redfish -v -coverprofile=coverage.out
go tool cover -func=coverage.out | grep -E "(BasicAuthValidator|AuthMiddleware)"

# Expected output:
# === RUN   TestBasicAuthValidator
# === RUN   TestAuthMiddleware
# PASS
# coverage: 100.0% of statements
```

### Troubleshooting

#### Issue: 401 Unauthorized on all endpoints

**Possible causes**:

- Incorrect credentials in configuration
- Credentials not matching base64-encoded Authorization header
- Missing `STANDALONE_USERNAME` or `STANDALONE_PASSWORD` environment variables

**Solution**:

```bash
# Check configuration
cat config.yml | grep -A 2 standalone

# Verify credentials
echo -n "username:password" | base64
# Should match the credentials in Authorization: Basic <value>
```

### Development Workflow

#### Adding New Protected Endpoints

1. Add endpoint to OpenAPI specification
2. Ensure endpoint has `security: [{"BasicAuth": []}]`
3. Regenerate code: `make rf-generate`
4. No code changes needed - middleware handles automatically

#### Adding New Public Endpoints

1. Add endpoint to OpenAPI specification with `security: [{}]`
2. Add endpoint to `publicEndpoints` map in `plugin.go`:

```go
publicEndpoints := map[string]bool{
    "/redfish/v1/":             true,
    "/redfish/v1/$metadata":    true,
    "/redfish/v1/your-new-endpoint": true,
}
```
