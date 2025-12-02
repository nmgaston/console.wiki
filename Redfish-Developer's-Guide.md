# Redfish Developer's Guide

## System Requirements
* Ubuntu 22.04 or later
* Go 1.24+

### Additional requirements for Code Generation
* Python 3.x with PyYAML - Required for Code Generation

### Additional requirements for running Integration Tests locally
* Node.js (version 16+ recommended) and npm
* Newman (Postman CLI)
* curl

## Makefile Usage

**Navigation:**
All commands must be run from the `redfish/openapi/infra/` directory of the `console` repository:

```bash
cd redfish/openapi/infra/
```

### Help Commands

```bash
make help                    # Display all available targets with descriptions
make rf-check-tools          # Check if all required tools are available
```

### Dependency Management

```bash
make rf-deps                  # Install dependencies and required tools for Redfish API
make rf-install-missing-tools # Install missing tools automatically
```

### OpenAPI Processing

```bash
make rf-merge                # Merge YAML files into single OpenAPI specification
make rf-validate             # Validate OpenAPI specification
```

### Code Generation

```bash
make rf-generate             # Generate Go server code from merged OpenAPI spec
make rf-auth                 # Add Basic Auth to OpenAPI spec and regenerate Go code
```

### Complete Workflow

```bash
make rf-all                  # Run all Redfish API generation steps
```

### Cleanup

```bash
make rf-clean                # Clean generated files
```

### Testing

```bash
make rf-integration-test      # Run automated integration tests at the HTTP API layer for DMTF compliance and regression testing
```

## Redfish OpenAPI Code Generation

The Redfish implementation uses OpenAPI-first development with automated code generation managed through a Makefile located in redfish/openapi/infra/.

### Development Workflow

1. **Check Prerequisites:**

   ```bash
   make rf-check-tools
   ```

2. **Install Missing Tools:**

   ```bash
   make rf-deps
   ```

3. **Modify OpenAPI Specifications (optional - needed when adding or modifying the DMTF openapi specs):**

   - Add or modify YAML files in the `dmtf/` directory for new Redfish resources according to what would be implemented
   - Update `dmtf/openapi-reduced.yaml` to reference any new schema files
   - Ensure proper DMTF Redfish schema format compliance

4. **Complete Generation Process:**

   ```bash
   make rf-all
   ```

   This runs the full pipeline: merge YAML files → validate → generate Go code

5. **Individual Steps (if needed):**

   ```bash
   make rf-merge      # Just merge YAML files
   make rf-generate   # Just generate Go code
   make rf-validate   # Just validate OpenAPI spec
   ```

## Integration Testing

This is automated integration testing at the HTTP API layer, using a declarative test suite (Postman collection) that serves as both executable documentation and regression tests for the Redfish API implementation.

```bash
make rf-integration-test
```

### Test Location

The test cases are located in the [redfish-collection.json](https://github.com/nmgaston/console/blob/main/redfish/tests/postman/redfish-collection.json) file

This runs automated tests against a mock Redfish server that validate:
- All OpenAPI endpoints (100% coverage)
- Power control actions (On, ForceOff, ForceRestart, GracefulShutdown, PowerCycle)
- Authentication and authorization
- Error handling (invalid requests, malformed JSON, etc.)
- DMTF Redfish standard compliance

**Test Requirements:**
- `newman` - Newman CLI for running Postman collections
- `jq` - JSON processor (optional, for enhanced reporting)

The test runner automatically:
1. Builds the application from source to catch compilation errors

2. Starts a test server on port 8181 (or $HTTP_PORT) with:
   - Mock WSMAN repository (REDFISH_USE_MOCK=true)
   - Test configuration with test credentials
   - No TLS (simplified test environment)

3. Waits for server readiness by polling the /redfish/v1/ endpoint

4. Runs Newman (Postman CLI) against the test collection which validates:
   - Public endpoints (service root, metadata, OData service document)`
   - Protected endpoints with Basic Authentication`
   - HTTP status codes, headers (OData-Version, Content-Type)`
   - Response structure and required properties`
   - Error handling (401, 404, 405, 400 responses)`
   - Power control actions`

5. Captures test results in both CLI and JSON formats

6. Cleans up by stopping the server

**Test Coverage**:
   - Redfish specification compliance (OData headers, JSON structure)
   - Authentication/authorization (public vs. protected endpoints)
   - CRUD operations on ComputerSystem resources
   - Error scenarios (invalid IDs, malformed requests, wrong HTTP methods)
   - Cross-cutting concerns (caching, concurrent requests, content negotiation)

Server logs are saved to `/tmp/redfish_test_server.log`


