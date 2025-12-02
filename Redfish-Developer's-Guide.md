# System Requirements

## Base Requirements
* **Operating System:** Ubuntu 22.04 or later
* **Go:** Version 1.24 or higher

## Code Generation Requirements
* **Python:** 3.x with PyYAML package

## Integration Testing Requirements
* **Node.js:** Version 16 or higher
* **npm:** Latest version (included with Node.js)
* **Newman:** Postman CLI test runner (`npm install -g newman`)
* **curl:** Command-line HTTP client (pre-installed on most systems)

**Optional:**
* **newman-reporter-htmlextra:** For enhanced HTML test reports (`npm install -g newman-reporter-htmlextra`)

---

# Quick Start

All commands must be run from the `redfish/openapi/infra/` directory:

```bash
cd redfish/openapi/infra/
```

**Check your environment:**

```bash
make rf-check-tools    # Verify all required tools are installed
make rf-deps           # Install any missing dependencies
```

**Run the complete workflow:**
```bash
make rf-all            # Merge schemas → Validate → Generate code → Add auth
```

**Run integration tests:**

```bash
make rf-integration-test
```

---

# Makefile Reference

## Help & Diagnostics

* `make help` - Display all available targets with descriptions
* `make rf-check-tools` - Verify required tools are installed

## Dependency Management

* `make rf-deps` - Install all required dependencies automatically
* `make rf-install-missing-tools` - Install only missing tools

## OpenAPI Processing

* `make rf-merge` - Merge DMTF YAML files into single OpenAPI spec
* `make rf-validate` - Validate the merged OpenAPI specification
* `make rf-generate` - Generate Go server code from OpenAPI spec
* `make rf-auth` - Add Basic Auth security to OpenAPI spec
* `make rf-metadata-generate` - Generate metadata.xml from DMTF schemas

## Workflow Commands

* `make rf-all` - Complete pipeline: merge → validate → generate → auth → metadata
* `make rf-clean` - Remove all generated files

## Testing

* `make rf-integration-test` - Run Newman integration tests against mock server

---

# Development Workflow

## Standard Development Process

1. **Verify your environment:**
```bash
make rf-check-tools
```

2. **Install dependencies (if needed):**
```bash
make rf-deps
```

3. **Make changes to OpenAPI specs** (if adding/modifying endpoints):
   - Edit YAML files in `dmtf/` directory
   - Update `dmtf/openapi-reduced.yaml` to reference new schemas
   - Follow DMTF Redfish schema format

4. **Regenerate code:**

```bash
make rf-all
```

5. **Run tests:**

```bash
make rf-integration-test
```

## Individual Steps (Advanced)

For granular control, run individual steps:

```bash
make rf-merge      # Step 1: Merge YAML files only
make rf-validate   # Step 2: Validate merged spec only
make rf-generate   # Step 3: Generate Go code only
make rf-auth       # Step 4: Add authentication only
```

---

# Integration Testing

## Overview

The Redfish integration tests perform **automated API-level testing** using Newman (Postman CLI) to validate DMTF Redfish specification compliance and prevent regressions.

## Test Methodology

* **Type:** Black-box HTTP API testing
* **Framework:** Newman (Postman CLI)
* **Test Data:** Mock WSMAN repository
* **Port:** 8181 (configurable via `HTTP_PORT` environment variable)

## Running Tests
```bash
cd redfish/openapi/infra
make rf-integration-test
```

**Custom port:**

HTTP_PORT=9090 make rf-integration-test

## What Gets Tested

### Endpoint Coverage
* ✅ Service Root (`/redfish/v1/`)
* ✅ OData Service Document (`/redfish/v1/odata`)
* ✅ Metadata Document (`/redfish/v1/$metadata`)
* ✅ Systems Collection (`/redfish/v1/Systems`)
* ✅ Individual Systems (`/redfish/v1/Systems/{id}`)
* ✅ Power Control Actions

### Functional Coverage
* ✅ **Authentication:** Public vs. protected endpoints with Basic Auth
* ✅ **Power Actions:** On, ForceOff, ForceRestart, GracefulShutdown, PowerCycle
* ✅ **Error Handling:** 400 (Bad Request), 401 (Unauthorized), 404 (Not Found), 405 (Method Not Allowed)
* ✅ **DMTF Compliance:** OData headers, JSON structure, response formats
* ✅ **Edge Cases:** Invalid IDs, malformed JSON, concurrent requests, caching

## Test Execution Flow

The test runner automatically:

1. **Builds** the application from source
2. **Starts** a test server with mock data (port 8181)
3. **Waits** for server readiness (polls `/redfish/v1/`)
4. **Executes** Newman test collection
5. **Generates** test reports (CLI + JSON)
6. **Cleans up** server process

## Test Reports

Results are saved to:
* **Console output:** Real-time test results
* **JSON report:** `redfish/tests/postman/results/newman-report.json`
* **Server logs:** `/tmp/redfish_test_server.log`

## Troubleshooting

**Server fails to start:**

# Check logs
```bash
cat /tmp/redfish_test_server.log
```

# Verify port is available
```bash
lsof -i :8181
```

**Tests fail:**
* Check server logs at `/tmp/redfish_test_server.log`
* Verify Newman is installed: `newman --version`
* Ensure port 8181 is not in use

---

# Additional Resources

**Verify Installation:**
```bash
go version          # Should be 1.24+
python3 --version   # Should be 3.x
node --version      # Should be 16+
newman --version    # Should show version number
```

**Install Newman:**
```bash
npm install -g newman
npm install -g newman-reporter-htmlextra  # Optional: HTML reports
```