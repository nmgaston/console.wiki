# DMTF Standards Compliance Tools

## 📋 Table of Contents

- [Overview](#overview)
- [Validation Tools](#validation-tools)
  - [Redfish Service Validator](#redfish-service-validator)
  - [Redfish Interop Validator](#redfish-interop-validator)
  - [Redfish Protocol Validator](#redfish-protocol-validator)
- [Validation Analysis Results](#validation-analysis-results)
  - [Summary](#summary)
  - [Detailed Results](#detailed-results)

---

## Overview

The DMTF (Distributed Management Task Force) provides three official validation tools to ensure Redfish service implementations comply with the Redfish specification. These tools help verify different aspects of the Redfish implementation:

- **Service Validator**: Validates resources against schema definitions
- **Interop Validator**: Validates against interoperability profiles
- **Protocol Validator**: Validates HTTP protocol compliance

---

## Validation Tools

### Redfish Service Validator

The Redfish Service Validator tests the validity of a Redfish service by validating responses against the DMTF-published schemas.

**Purpose:**

- Validates JSON payloads against Redfish schemas
- Checks property types, required fields, and allowable values
- Verifies OData annotations and metadata

**Installation:**

```bash
git clone https://github.com/DMTF/Redfish-Service-Validator.git
cd Redfish-Service-Validator
pip install -r requirements.txt
```

**Usage:**

```bash
python3 RedfishServiceValidator.py \
  -i <host_ip> \
  -u <username> \
  -p <password> \
  --forceauth \
  --logdir ./logs
```

**Key Options:**

- `-i, --ip`: Target IP address or hostname
- `-u, --username`: Username for authentication
- `-p, --password`: Password for authentication
- `--forceauth`: Force authentication even for unauthenticated resources
- `--logdir`: Directory for output logs
- `--schema_directory`: Path to local schema files
- `--oemcheck`: Enable OEM property validation
- `--collectionlimit`: Limit collection member validation

**Example:**

```bash
cd /home/hspe/dp/Redfish-Service-Validator
python3 RedfishServiceValidator.py \
  -i http://localhost:8181 \
  -u <username> \
  -p '<password>' \
  --forceauth \
  --logdir ./logs
```

---

### Redfish Interop Validator

The Redfish Interop Validator tests a Redfish service against a specific interoperability profile to ensure compliance with industry-defined use cases.

**Purpose:**

- Validates against predefined interoperability profiles
- Ensures required resources and properties are present
- Verifies read/write requirements for specific use cases
- Tests service-level capabilities

**Installation:**

```bash
git clone https://github.com/DMTF/Redfish-Interop-Validator.git
cd Redfish-Interop-Validator
pip install -r requirements.txt
```

**Usage:**

```bash
python3 RedfishInteropValidator.py \
  -i <host_ip> \
  -u <username> \
  -p <password> \
  --forceauth \
  --logdir ./logs \
  <profile.json>
```

**Key Options:**

- `-i, --ip`: Target IP address or hostname
- `-u, --username`: Username for authentication
- `-p, --password`: Password for authentication
- `--forceauth`: Force authentication
- `--logdir`: Directory for output logs
- `--profile`: Path to interoperability profile JSON file
- `--online_profiles`: Use online DMTF profiles
- `--warnrecommended`: Warn on missing recommended properties
- `--writecheck`: Perform write/patch tests

**Example:**

```bash
cd /home/hspe/dp/Redfish-Interop-Validator
python3 RedfishInteropValidator.py \
  -i http://localhost:8181 \
  -u <username> \
  -p '<password>' \
  --forceauth \
  --logdir ./logs \
  ConsoleBasicProfile.json
```

**Creating Custom Profiles:**

A basic profile JSON structure:

```json
{
  "ProfileName": "ConsoleBasic",
  "ProfileVersion": "1.0.0",
  "Purpose": "Basic validation profile for Console",
  "ContactInfo": "your-email@example.com",
  "RequiredProfiles": {},
  "Resources": {
    "ServiceRoot": {
      "PropertyRequirements": {
        "RedfishVersion": {},
        "UUID": {},
        "Systems": {
          "ReadRequirement": "Mandatory"
        }
      }
    },
    "ComputerSystemCollection": {
      "PropertyRequirements": {
        "Members": {},
        "Members@odata.count": {}
      }
    },
    "ComputerSystem": {
      "PropertyRequirements": {
        "Id": {},
        "Name": {},
        "SystemType": {},
        "Manufacturer": {},
        "Model": {},
        "SerialNumber": {},
        "UUID": {
          "ReadRequirement": "Recommended"
        },
        "PowerState": {}
      }
    }
  }
}
```

---

### Redfish Protocol Validator

The Redfish Protocol Validator verifies that a Redfish service conforms to the protocol requirements defined in the Redfish specification.

**Purpose:**

- Validates HTTP protocol compliance (headers, status codes, methods)
- Tests authentication mechanisms (Basic, Session-based)
- Verifies standard URI endpoints
- Checks OData protocol requirements
- Tests error handling and edge cases

**Installation:**s

```bash
git clone https://github.com/DMTF/Redfish-Protocol-Validator.git
cd Redfish-Protocol-Validator
pip install -r requirements.txt
```

**Usage:**

```bash
python3 rf_protocol_validator.py \
  -u <username> \
  -p <password> \
  -r <host_url> \
  --report-dir ./reports \
  --no-cert-check
```

**Key Options:**

- `-r, --rhost`: Target host URL (e.g., http://localhost:8181)
- `-u, --user`: Username for authentication
- `-p, --password`: Password for authentication
- `--report-dir`: Directory for HTML/TSV reports
- `--no-cert-check`: Disable SSL certificate verification
- `--log-level`: Set logging level (DEBUG, INFO, WARNING, ERROR)

**Example:**

```bash
cd /home/hspe/dp/Redfish-Protocol-Validator
python3 rf_protocol_validator.py \
  -u <username> \
  -p '<password>' \
  -r http://localhost:8181 \
  --report-dir ./reports \
  --no-cert-check
```

---

## Validation Analysis Results

### Summary

Validation testing was performed on the console Redfish implementation using all three DMTF validators. Below are the consolidated results:

| Validator | Pass | Fail | Warning | Not Tested |
|-----------|------|------|---------|------------|
| **Redfish Service Validator** | 17 | 6 | 5 | - |
| **Redfish Interop Validator** | 17 | 2 | 2 | 0 |
| **Redfish Protocol Validator** | 100 | 22 | 0 | 62 |

### Detailed Results

#### 1. Redfish Service Validator Results

**Test Date:** December 4, 2025  
**Version:** 2.5.1  
**Target:** http://localhost:8181  
**Result:** FAILED (6 issues found)

##### ✅ Passed Validations

- ServiceRoot resource structure and schema compliance
- ComputerSystemCollection schema validation
- ComputerSystem resource validation (17 total passes)

##### ⚠️ Warnings

1. **Missing Schema Definitions:**
   - `NVMeDomainCollection.NVMeDomainCollection`
   - `StorageSystemCollection.StorageSystemCollection`
   - `StorageServiceCollection.StorageServiceCollection`
   - `HostedStorageServices.HostedStorageServices` (multiple occurrences)

##### ❌ Errors

1. **Missing `/redfish/v1/Registries` Endpoint**
   - Status: 404 Not Found
   - Impact: Message registry references unavailable
  
2. **Missing `/redfish/v1/SessionService/Sessions` Endpoint**
   - Status: 404 Not Found
   - Impact: Session management not available

**Command Used:**

```bash
cd /home/hspe/dp/Redfish-Service-Validator
python3 RedfishServiceValidator.py \
  -i http://localhost:8181 \
  -u standalone \
  -p 'G@ppm0ym' \
  --forceauth \
  --logdir ./logs
```

<details>

<summary><b>📄 View Full Validation Log</b></summary>

```
Redfish Service Validator, version 2.5.1

Writing config file to log directory
Target URI: http://localhost:8181
authtype: Basic
collectionlimit: ['LogEntry', '20']
debugging: False
forceauth: True
ip: http://localhost:8181
logdir: ./logs
oemcheck: True
password: ******
requestattempts: 10
requesttimeout: 10
schema_directory: ./SchemaFiles/metadata
uricheck: False
username: standalone
verbose: 0
Start time: 12/04/25 - 13:12:32

Setting up service...
Redfish Version of Service: 1.19.0
Description of service: System Under Test - Root Service version 1.19.0, 706f6be8-c716-4fc8-ae21-bc2fa1df60e2

*** Validating /redfish/v1/
Warning: Schema not found for NVMeDomainCollection.NVMeDomainCollection
Warning: Schema not found for StorageSystemCollection.StorageSystemCollection
Warning: Schema not found for StorageServiceCollection.StorageServiceCollection
         Type (ServiceRoot.v1_19_0.ServiceRoot), GET SUCCESS (time: 0:00:00.000636)
Entity Get Error: GET of resource Registries at URI /redfish/v1/Registries returned HTTP error. Check URI.
Property Validation Error: Registries
Entity Get Error: GET of resource Sessions at URI /redfish/v1/SessionService/Sessions returned HTTP error. Check URI.
Property Validation Error: Sessions
          FAIL...

*** Validating /redfish/v1/Systems
         Type (ComputerSystemCollection.ComputerSystemCollection), GET SUCCESS (time: 0:00:00.000009)
Warning: Schema not found for HostedStorageServices.HostedStorageServices
         PASS
Warning: Schema not found for HostedStorageServices.HostedStorageServices

*** Validating /redfish/v1/Systems/3ffbbffa-e8f8-467c-a877-1393878fb4ef
Warning: Schema not found for HostedStorageServices.HostedStorageServices
         Type (ComputerSystem.v1_22_0.ComputerSystem), GET SUCCESS (time: 0:00:00.000019)
         PASS

*** Validating /redfish/v1/Registries
Get URI Error: URI did not return resource /redfish/v1/Registries

*** Validating /redfish/v1/SessionService/Sessions
Get URI Error: URI did not return resource /redfish/v1/SessionService/Sessions
Metadata: Namespaces missing from $metadata: set()

Elapsed time: 0:00:07

Listing any warnings and errors: 
 
/redfish/v1/
Warnings
Warning: Schema not found for NVMeDomainCollection.NVMeDomainCollection
Warning: Schema not found for StorageSystemCollection.StorageSystemCollection
Warning: Schema not found for StorageServiceCollection.StorageServiceCollection
Errors
Entity Get Error: GET of resource Registries at URI /redfish/v1/Registries returned HTTP error. Check URI.
Property Validation Error: Registries
Entity Get Error: GET of resource Sessions at URI /redfish/v1/SessionService/Sessions returned HTTP error. Check URI.
Property Validation Error: Sessions
 
/redfish/v1/Systems
Warnings
Warning: Schema not found for HostedStorageServices.HostedStorageServices
 
/redfish/v1/Systems/3ffbbffa-e8f8-467c-a877-1393878fb4ef
Warnings
Warning: Schema not found for HostedStorageServices.HostedStorageServices
 
/redfish/v1/Registries
Errors
Get URI Error: URI did not return resource /redfish/v1/Registries
 
/redfish/v1/SessionService/Sessions
Errors
Get URI Error: URI did not return resource /redfish/v1/SessionService/Sessions

Results Summary:
Pass: 17, Fail: 6, Warning: 5
Validation has failed: 6 problems found
```

</details>

---

#### 2. Redfish Interop Validator Results

**Test Date:** December 4, 2025  
**Version:** 2.3.3  
**Profile:** ConsoleBasicProfile.json  
**Result:** FAILED (2 issues found)

##### ✅ Passed Validations

- ServiceRoot PropertyRequirements (RedfishVersion, UUID, Systems)
- ComputerSystemCollection Members validation
- ComputerSystem PropertyRequirements validation (17 total passes)

##### ⚠️ Warnings

1. **Inaccessible Resources:**
   - `/redfish/v1/SessionService/Sessions` (404)
   - `/redfish/v1/Registries` (404)

##### ❌ Errors

1. **Missing Session Service:**
   - URI: `/redfish/v1/SessionService/Sessions`
   - Status: 404 Not Found
   - Impact: Session-based authentication unavailable

2. **Missing Registries:**
   - URI: `/redfish/v1/Registries`
   - Status: 404 Not Found
   - Impact: Message registries not accessible

**Command Used:**

```bash
cd /home/hspe/dp/Redfish-Interop-Validator
python3 RedfishInteropValidator.py \
  -i http://localhost:8181 \
  -u standalone \
  -p 'G@ppm0ym' \
  --forceauth \
  --logdir ./logs \
  ConsoleBasicProfile.json
```

<details>
<summary><b>📄 View Full Validation Log</b></summary>

```
Redfish Interop Validator, version 2.3.3

Writing config file to log directory
Target URI: http://localhost:8181
authtype: Basic
collectionlimit: ['LogEntry', '20']
debugging: False
forceauth: True
ip: http://localhost:8181
logdir: ./logs
oemcheck: True
online_profiles: True
password: ******
profile: ['ConsoleBasicProfile.json']
username: standalone
verbose: 0
warnrecommended: False
writecheck: False
Start time: 12/04/25 - 13:16:08

Setting up service...
Redfish Version of Service: 1.19.0
Description of service: My Target System Root Service, version 1.19.0, 706f6be8-c716-4fc8-ae21-bc2fa1df60e2

Profile Hashes (run-time): 
profile: ConsoleBasicProfile.json ConsoleBasic 1.0.0, dict md5 hash: 3d24e8ca01840bc4b22392be41280816
Profile Hashes (included by ConsoleBasicProfile.json): 
Profile Hashes (required by Resource): 


*** /redfish/v1/, ServiceRoot
         Type (#ServiceRoot.v1_19_0.ServiceRoot), GET SUCCESS (time: 0.000366)
### Validating an InteropResource
### Validating PropertyRequirements for RedfishVersion
### Validating PropertyRequirements for UUID
### Validating PropertyRequirements for Systems
ServiceRoot 

         PASS
Request Error: URI /redfish/v1/SessionService/Sessions could not be acquired (404)
Bad Resource Error: This /redfish/v1/SessionService/Sessions is inaccessible and cannot be validated or traversed for links.
Request Error: URI /redfish/v1/Registries could not be acquired (404)
Bad Resource Error: This /redfish/v1/Registries is inaccessible and cannot be validated or traversed for links.


*** /redfish/v1/Systems, ComputerSystemCollection
         Type (#ComputerSystemCollection.ComputerSystemCollection), GET SUCCESS (time: 0.000767)
### Validating an InteropResource
### Validating PropertyRequirements for Members
### Validating PropertyRequirements for Members@odata.count
ServiceRoot:Systems 

         PASS


*** /redfish/v1/Systems/3ffbbffa-e8f8-467c-a877-1393878fb4ef, ComputerSystem
         Type (#ComputerSystem.v1_22_0.ComputerSystem), GET SUCCESS (time: 4.664026)
### Validating an InteropResource
### Validating PropertyRequirements for Id
### Validating PropertyRequirements for Name
### Validating PropertyRequirements for SystemType
### Validating PropertyRequirements for Manufacturer
### Validating PropertyRequirements for Model
### Validating PropertyRequirements for SerialNumber
### Validating PropertyRequirements for UUID
        Item is recommended but does not exist
### Validating PropertyRequirements for PowerState
ServiceRoot:Systems:Members#0 

         PASS
Service Level Checks
Validating ServiceRoot ReadRequirement
Validating ComputerSystemCollection ReadRequirement
Validating ComputerSystem ReadRequirement
Elapsed time: 0:00:04

Listing any warnings and errors: 
 
/redfish/v1/SessionService/Sessions
Warnings
Bad Resource Error: This /redfish/v1/SessionService/Sessions is inaccessible and cannot be validated or traversed for links.
Errors
Request Error: URI /redfish/v1/SessionService/Sessions could not be acquired (404)
 
/redfish/v1/Registries
Warnings
Bad Resource Error: This /redfish/v1/Registries is inaccessible and cannot be validated or traversed for links.
Errors
Request Error: URI /redfish/v1/Registries could not be acquired (404)

Results Summary:
Pass: 17, Fail: 2, Warning: 2, Not Tested: 0
Validation has failed: 2 problems found
```

</details>

---

#### 3. Redfish Protocol Validator Results

**Test Date:** December 4, 2025  
**Target:** http://localhost:8181  
**Result:** FAILED (22 issues found)

##### 📊 Test Coverage

- Total Tests: 184
- Passed: 100 (54.3%)
- Failed: 22 (12.0%)
- Not Tested: 62 (33.7%)

##### ❌ Critical Failures

**Authentication & Session Management (8 failures):**

1. `SEC_BASIC_AUTH_STANDALONE` - Session endpoint returns 404
2. `SEC_BOTH_AUTH_TYPES` - Session service not available
3. `SEC_SUPPORT_BASIC_AUTH` - Sessions endpoint missing
4. `SEC_REQUIRE_LOGIN_SESSIONS` - Cannot create login sessions
5. `SEC_WRITE_REQUIRES_AUTH` - POST to Sessions fails
6. `REQ_HEADERS_AUTHORIZATION` - Sessions endpoint missing
7. `REQ_POST_CREATE_VIA_COLLECTION` - POST to Sessions returns 404
8. `REQ_POST_CREATE_TO_MEMBERS_PROP` - POST to Sessions/Members returns 404

**Predefined Roles (3 failures):**

1. `SEC_PRIV_SUPPORT_PREDEFINED_ROLES` - Administrator role not found
2. `SEC_PRIV_SUPPORT_PREDEFINED_ROLES` - Operator role not found
3. `SEC_PRIV_SUPPORT_PREDEFINED_ROLES` - ReadOnly role not found

**Standard URIs (3 failures):**

1. `PROTO_STD_URIS_SUPPORTED` - `/redfish` returns 404 (Note: `/redfish/v1/` is implemented)
2. `PROTO_STD_URI_VERSION` - `/redfish` endpoint missing (version discovery)
3. `REQ_GET_SERVICE_ROOT_NO_AUTH` - `/redfish` not accessible without authentication

**HTTP Protocol (4 failures):**

1. `PROTO_HTTP_SUPPORTED_METHODS` - No successful POST requests
2. `RESP_HEADERS_ALLOW_GET_OR_HEAD` - Missing Allow header
3. `RESP_HEADERS_LINK_REL_DESCRIBED_BY` - Missing Link header (2 occurrences)

**Other Issues (4 failures):**

1. `SEC_READ_REQUIRES_AUTH` - `/redfish` requires no auth but returns 404
2. `RESP_HEADERS_WWW_AUTHENTICATE` - Missing WWW-Authenticate header
3. `REQ_HEADERS_ODATA_VERSION` - Accepts unsupported OData-Version 4.1
4. `RESP_ODATA_SERVICE_CONTEXT` - Incorrect @odata.context for /odata

**Command Used:**

```bash
cd /home/hspe/dp/Redfish-Protocol-Validator
python3 rf_protocol_validator.py \
  -u <username> \
  -p '<password>' \
  -r http://localhost:8181 \
  --report-dir ./reports \
  --no-cert-check
```

<details>

<summary><b>📄 View Complete Protocol Validation Log</b></summary>

```
WARNING:root:Creating Redfish session failed with status 404; using Basic authentication
WARNING:root:session POST status: 404, response: <!doctype html>
<meta name="viewport" content="width=device-width">
<pre>
<a href=".gitkeep">.gitkeep</a>
</pre>

ERROR:root:No accounts collection found
WARNING:root:session POST status: 404, response: <!doctype html>
<meta name="viewport" content="width=device-width">
<pre>
<a href=".gitkeep">.gitkeep</a>
</pre>

ERROR:root:No accounts collection found
ERROR:root:No accounts collection found
ERROR:root:POST on /redfish/v1/SessionService/Sessions/Members did not return valid JSON; assuming an empty object

Summary - PASS: 100, WARN: 0, FAIL: 22, NOT_TESTED: 62

===================================================================================
COMPLETE PROTOCOL VALIDATION FAILURES (ALL 22 FAILURES)
===================================================================================

TEST NAME                       METHOD  STATUS  URI                                             RESULT  DETAILS
------------------------------------------------------------------------------------------------------------------------------------------------------------
PROTO_HTTP_SUPPORTED_METHODS    POST                                                            FAIL    No POST requests had a successful response 
                                                                                                        HTTP methods: Services shall support the POST, GET, PATCH, and DELETE HTTP methods.

PROTO_STD_URIS_SUPPORTED        GET     404     /redfish                                        FAIL    GET request to URI /redfish received status 404
                                                                                                        Redfish-defined URIs and relative reference rules: Services shall support the /redfish, /redfish/v1/, /redfish/v1/odata, and /redfish/v1/$metadata URIs.

PROTO_STD_URI_VERSION           GET     404     /redfish                                        FAIL    GET request to URI /redfish received status 404
                                                                                                        Protocol version: A GET operation on the /redfish resource shall return {"v1": "/redfish/v1/"}

REQ_GET_SERVICE_ROOT_NO_AUTH    GET     404     /redfish                                        FAIL    GET request with no authentication to URL /redfish failed with status code 404
                                                                                                        Service root request: Services shall not require authentication to retrieve the service root and /redfish resources.

REQ_HEADERS_AUTHORIZATION       GET     404     /redfish/v1/SessionService/Sessions             FAIL    Basic authentication request with Authorization header to protected URI failed
                                                                                                        Request headers: Services shall process the Authorization header with the behaviors defined in the Redfish Specification and HTTP 1.1 Specification.

REQ_HEADERS_ODATA_VERSION       GET     200     /redfish/v1/                                    FAIL    Request with unsupported header OData-Version: 4.1 returned status 200; expected status 412
                                                                                                        Request headers: Services shall process the OData-Version header with the behaviors defined in the Redfish Specification and HTTP 1.1 Specification.

REQ_POST_CREATE_TO_MEMBERS_PROP POST    404     /redfish/v1/SessionService/Sessions/Members     FAIL    POST to Members property URI /redfish/v1/SessionService/Sessions/Members failed with status 404; extended error:
                                                                                                        POST (create): Submitting a POST request to a resource collection is equivalent to submitting the same request to the Members property of that resource collection. 
                                                                                                        Services that support the addition of Members to a resource collection shall support both forms.

REQ_POST_CREATE_VIA_COLLECTION  POST    404     /redfish/v1/SessionService/Sessions             FAIL    POST request to collections uri /redfish/v1/SessionService/Sessions failed with status 404
                                                                                                        POST (create): To create a resource, services shall support the POST method on resource collections.

RESP_HEADERS_ALLOW_GET_OR_HEAD  GET     200     /redfish/v1/                                    FAIL    The Allow header was missing from the response to the GET request to URI /redfish/v1/
                                                                                                        Response headers: Services shall return the Allow header for any GET or HEAD operation to indicate the valid methods for the URI.

RESP_HEADERS_LINK_REL_DESCRIBED_BY  GET 200     /redfish/v1/                                    FAIL    The response did not include a Link header
                                                                                                        Link header: Services shall return the Link header containing rel=describedby on GET and HEAD requests.

RESP_HEADERS_LINK_REL_DESCRIBED_BY  GET 200     /redfish/v1/Systems                             FAIL    The response did not include a Link header
                                                                                                        Link header: Services shall return the Link header containing rel=describedby on GET and HEAD requests.

RESP_HEADERS_WWW_AUTHENTICATE   GET     401     /redfish/v1/Systems                             FAIL    The WWW-Authenticate header was missing from the response to the GET request to URI /redfish/v1/Systems
                                                                                                        Response headers: Services shall return the WWW-Authenticate header when authentication headers in the request are missing or invalid.

RESP_ODATA_SERVICE_CONTEXT      GET     200     /redfish/v1/odata                               FAIL    The @odata.context property for the OData service document is /redfish/v1/$metadata#ServiceRoot.ServiceRoot; expected /redfish/v1/$metadata
                                                                                                        OData service document: The JSON object shall contain the @odata.context context property set to /redfish/v1/$metadata .

SEC_BASIC_AUTH_STANDALONE       GET             /redfish/v1/SessionService/Sessions             FAIL    GET request to /redfish/v1/SessionService/Sessions returned status code 404
                                                                                                        Authentication overview: Services shall not require a client that uses HTTP Basic authentication to create a session.

SEC_BOTH_AUTH_TYPES             GET     404     /redfish/v1/SessionService/Sessions             FAIL    GET request to /redfish/v1/SessionService/Sessions returned status code 404
                                                                                                        Authentication overview: Services shall support both "Basic authentication" and "Redfish session login authentication".

SEC_PRIV_SUPPORT_PREDEFINED_ROLES   GET                                                         FAIL    Predefined role Administrator not found
                                                                                                        Roles: Services shall support the Administrator, Operator, and ReadOnly standard roles.

SEC_PRIV_SUPPORT_PREDEFINED_ROLES   GET                                                         FAIL    Predefined role Operator not found
                                                                                                        Roles: Services shall support the Administrator, Operator, and ReadOnly standard roles.

SEC_PRIV_SUPPORT_PREDEFINED_ROLES   GET                                                         FAIL    Predefined role ReadOnly not found
                                                                                                        Roles: Services shall support the Administrator, Operator, and ReadOnly standard roles.

SEC_READ_REQUIRES_AUTH          GET     404     /redfish                                        FAIL    GET request to /redfish with no authentication failed with status 404
                                                                                                        Resource and operation authentication requirements: Resources shall not be available as unauthenticated, with some exceptions.

SEC_REQUIRE_LOGIN_SESSIONS      POST    404     /redfish/v1/SessionService/Sessions             FAIL    POST request to /redfish/v1/SessionService/Sessions to create a login session failed with status 404
                                                                                                        Redfish session login authentication: Service shall provide login sessions that conform with this specification.

SEC_SUPPORT_BASIC_AUTH          GET     404     /redfish/v1/SessionService/Sessions             FAIL    GET request to /redfish/v1/SessionService/Sessions using basic auth failed with status 404
                                                                                                        HTTP Basic authentication: Services shall support HTTP Basic authentication and shall use only connections that conform to TLS to transport the data 
                                                                                                        between any third-party authentication service and clients.

SEC_WRITE_REQUIRES_AUTH         POST    404     /redfish/v1/SessionService/Sessions             FAIL    POST request to /redfish/v1/SessionService/Sessions with no authentication failed with status 404
                                                                                                        Resource and operation authentication requirements: Services shall authenticate all write requests to Redfish resources, with some exceptions.

===================================================================================
FAILURE CATEGORIZATION
===================================================================================

Category: Session Service Missing (8 failures)
- SEC_BASIC_AUTH_STANDALONE
- SEC_BOTH_AUTH_TYPES
- SEC_SUPPORT_BASIC_AUTH
- SEC_REQUIRE_LOGIN_SESSIONS
- SEC_WRITE_REQUIRES_AUTH
- REQ_HEADERS_AUTHORIZATION
- REQ_POST_CREATE_VIA_COLLECTION
- REQ_POST_CREATE_TO_MEMBERS_PROP

Category: /redfish Endpoint Missing (3 failures)
- PROTO_STD_URIS_SUPPORTED
- PROTO_STD_URI_VERSION
- REQ_GET_SERVICE_ROOT_NO_AUTH
- SEC_READ_REQUIRES_AUTH

Category: Predefined Roles Missing (3 failures)
- SEC_PRIV_SUPPORT_PREDEFINED_ROLES (Administrator)
- SEC_PRIV_SUPPORT_PREDEFINED_ROLES (Operator)
- SEC_PRIV_SUPPORT_PREDEFINED_ROLES (ReadOnly)

Category: HTTP Headers Missing (4 failures)
- RESP_HEADERS_ALLOW_GET_OR_HEAD
- RESP_HEADERS_LINK_REL_DESCRIBED_BY (2 instances)
- RESP_HEADERS_WWW_AUTHENTICATE

Category: Protocol Issues (3 failures)
- PROTO_HTTP_SUPPORTED_METHODS (POST not supported)
- REQ_HEADERS_ODATA_VERSION (accepts invalid version)
- RESP_ODATA_SERVICE_CONTEXT (incorrect context)

===================================================================================

Report output files:
- reports/RedfishProtocolValidationReport_12_04_2025_131929.html
- reports/RedfishProtocolValidationReport_12_04_2025_131929.tsv
- reports/results.json
```

</details>

---
