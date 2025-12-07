# DMT Console Redfish User Guide

<details>
<summary>Table of Contents</summary>

1. [Prerequisites](#prerequisites)

   - [System Requirements](#system-requirements)
   - [Required Tools](#required-tools)
   - [Tool Installation](#tool-installation)
     - [Installing Go](#installing-go)
     - [Installing curl](#installing-curl)
     - [Installing jq (Optional)](#installing-jq-optional)
     - [Installing Redfish Tool](#installing-redfish-tool)

2. [Building the DMT Console Application](#building-the-dmt-console-application)

   - [Clone the Repository](#clone-the-repository)
   - [Build the Application](#build-the-application)
   - [Verify the Build](#verify-the-build)

3. [Configuring and Executing the DMT Console Application](#configuring-and-executing-the-dmt-console-application)

   - [Configuration File Overview](#configuration-file-overview)
   - [Configuration Details](#configuration-details)
   - [Starting the Console Application](#starting-the-console-application)
   - [Verifying the Server](#verifying-the-server)

4. [Adding a Device to the DMT Console](#adding-a-device-to-the-dmt-console)

   - [Device Requirements](#device-requirements)
   - [Adding a Device via API](#adding-a-device-via-api)
   - [Verifying Device Addition](#verifying-device-addition)

5. [Using the Redfish API through curl commands](#using-the-redfish-api-through-curl-commands)

   - [Authentication](#authentication)
   - [Testing Redfish Endpoints](#testing-redfish-endpoints)
     - [Get Service Root](#get-service-root)
     - [Get OData Service Document](#get-odata-service-document)
     - [Get Metadata Document](#get-metadata-document)
     - [Get Systems Collection](#get-systems-collection)
     - [Get Specific System Details](#get-specific-system-details)
     - [Perform Power Actions](#perform-power-actions)
   - [Common Use Cases](#common-use-cases)
   - [Error Handling](#error-handling)

6. [Using the Redfish API through DMTF Redfish Tool](#using-the-redfish-api-through-dmtf-redfish-tool)

   - [About DMTF Redfish Tool](#about-dmtf-redfish-tool)
   - [Basic Usage](#basic-usage)
   - [Using Redfish Tool with DMT Console](#using-redfish-tool-with-dmt-console)
   - [Redfish Tool Examples](#redfish-tool-examples)
     - [Get Service Root](#get-service-root-1)
     - [Get OData Service Document](#get-odata-service-document-1)
     - [Get Metadata Document](#get-metadata-document-1)
     - [Get Systems Collection](#get-systems-collection-1)
     - [Get Specific System Details](#get-specific-system-details-1)
     - [Perform Power Actions](#perform-power-actions-1)
     - [Get System Power State](#get-system-power-state)
   - [Advantages Over curl](#advantages-over-curl)
   - [Additional Resources](#additional-resources-1)

7. [Troubleshooting](#troubleshooting)

   - [Common Issues](#common-issues)
   - [Server Logs](#server-logs)
   - [Port Conflicts](#port-conflicts)

8. [Additional Resources](#additional-resources)

</details>

---

## Introduction

This guide provides comprehensive instructions for setting up, configuring, and testing the DMT Console Redfish API implementation. The Redfish API is a modern, RESTful interface that provides programmatic access to manage Intel AMT-enabled devices through standardized HTTP endpoints.

### Purpose

This document will help you:

- Set up the environment and install required tools
- Build and configure the DMT Console application
- Add and manage devices through the API
- Test Redfish endpoints using curl commands or using DMTF Redfish tool.
- Troubleshoot common issues

### Document Structure

This guide is organized into the following sections:

1. **[Prerequisites](#prerequisites)** - System requirements and tool installation
2. **[Building the DMT Console Application](#building-the-dmt-console-application)** - Clone the repository and build the application
3. **[Configuring and Executing the DMT Console Application](#configuring-and-executing-the-dmt-console-application)** - Configuration settings and server startup
4. **[Adding a Device to the DMT Console](#adding-a-device-to-the-dmt-console)** - Device management procedures
5. **[Using the Redfish API through curl commands](#using-the-redfish-api-through-curl-commands)** - API testing with curl commands
6. **[Using the Redfish API through DMTF Redfish Tool](#using-the-redfish-api-through-dmtf-redfish-tool)** - API testing with the official DMTF Redfish tool
7. **[Troubleshooting](#troubleshooting)** - Common issues and solutions
8. **[Additional Resources](#additional-resources)** - Documentation and reference links

### Setup Overview

The following diagram illustrates the connections between components:

```mermaid
graph TB
    subgraph "Admin Machine"
        A[DMT Console<br/>Redfish Service<br/>Port 8181]
        B[curl]
        C[Redfish Tool]

        B -.->|API Requests <br/>/redfish/v1/..| A
        C -.->|API Requests <br/>/redfish/v1/..| A
    end

    subgraph "Managed Devices"
        D[Intel AMT Device 1]
        E[Intel AMT Device 2]
        F[Intel AMT Device N]
    end

    A -->|API Requests <br/> WS-MAN API| D
    A -->|API Requests <br/> WS-MAN API| E
    A -->|API Requests <br/> WS-MAN API| F

    style A fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
    style B fill:#2196F3,stroke:#333,stroke-width:2px,color:#fff
    style C fill:#2196F3,stroke:#333,stroke-width:2px,color:#fff
    style D fill:#FF9800,stroke:#333,stroke-width:2px,color:#fff
    style E fill:#FF9800,stroke:#333,stroke-width:2px,color:#fff
    style F fill:#FF9800,stroke:#333,stroke-width:2px,color:#fff
```

**Components:**

- **DMT Console**: Redfish service running on the admin machine
- **curl / Redfish Tool**: Command-line clients for testing and interacting with the Redfish API
- **Intel AMT Devices**: Managed devices with Intel AMT firmware

---

## Prerequisites

## System Requirements

- **Operating System:**
  - Linux: Ubuntu 22.04 or later (recommended)
  - Windows: Windows 10/11 or Windows Server 2019/2022
- **Memory:** Minimum 4GB RAM
- **Disk Space:** At least 2GB free space
- **Network:** Active network connection for device communication

## Required Tools

The following tools are required to build and test the DMT Console Redfish implementation:

| Tool | Version | Purpose |
|------|---------|---------|
| Go | 1.24+ | Build the Console application |
| Git | Latest | Clone repository |
| curl | 7.81.1 | Test HTTP API endpoints |
| Redfish Tool | 1.1.8 | Alternative tool for testing Redfish API endpoints |
| jq | jq | Pretty-print JSON responses |

## Tool Installation

### Installing Go

**Ubuntu/Debian:**

```bash
# Download Go (adjust version as needed)
wget https://go.dev/dl/go1.24.0.linux-amd64.tar.gz

# Extract to /usr/local
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.24.0.linux-amd64.tar.gz

# Add to PATH
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc

# Verify installation
go version
```

**Windows:**

```bash
# Download Go installer from https://go.dev/dl/
# Download: go1.24.0.windows-amd64.msi

# Run the MSI installer (double-click or use command line)
msiexec /i go1.24.0.windows-amd64.msi /quiet

# Verify installation (open new Windows Terminal window)
go version

# Go will be installed to C:\Program Files\Go by default
# PATH is automatically updated by the installer
```

### Installing curl

**Ubuntu/Debian:**

```bash
sudo apt update
sudo apt install curl=7.81.1-1ubuntu1 -y
curl --version
```

**Windows:**

```bash
# curl is pre-installed on Windows 10 (1803+) and Windows 11
# Verify installation
curl --version

# If not available, download from: https://curl.se/windows/
# Or install via Chocolatey:
choco install curl

# Or install via winget:
winget install curl.curl
```

### Installing jq

**Ubuntu/Debian:**

```bash
sudo apt update
# Installs jq-1.6
sudo apt install jq -y
jq --version
```

**Windows:**

```bash
# Download jq from: https://stedolan.github.io/jq/download/
# Download: jq-win64.exe

# Rename and move to a directory in PATH
Rename-Item jq-win64.exe jq.exe
Move-Item jq.exe C:\Windows\System32\

# Or install via Chocolatey:
choco install jq

# Or install via winget:
winget install jqlang.jq

# Verify installation
jq --version
```

### Installing Redfish Tool

The DMTF Redfish Tool is a Python-based command-line utility for interacting with Redfish services. It provides a more user-friendly interface compared to raw curl commands.

**Linux/macOS:**

```bash
# Install specific version via pip
pip install redfishtool==1.1.8

# Verify installation
redfishtool -V
```

**Windows (Windows Terminal):**

```bash
# Install specific version via pip
pip install redfishtool==1.1.8

# Verify installation
redfishtool --version
```

**Note:** Python 3.6 or later and pip are required. If you don't have Python installed, download it from <https://www.python.org/downloads/>

---

## Building the DMT Console Application

## Clone the Repository

**Linux:**
```bash
# Clone the DMT Console repository
git clone https://github.com/nmgaston/console.git
cd console

# Verify you're in the correct directory
ls -la
# You should see directories like: cmd/, pkg/, internal/, config/, etc.
```

**Windows (Windows Terminal):**

```bash
# Clone the DMT Console repository
git clone https://github.com/nmgaston/console.git
cd console

# Verify you're in the correct directory
dir
# You should see directories like: cmd/, pkg/, internal/, config/, etc.
```

## Build the Application

**Linux:**

```bash
# Navigate to the project root
cd /path/to/console

# Build the application
go build -o console ./cmd/app
```

**Windows (Windows Terminal):**

```bash
# Navigate to the project root
cd C:\path\to\console

# Build the application
go build -o console.exe .\cmd\app
```

## Verify the Build

**Linux:**

```bash
# Check the binary exists
ls -lh ./console
```

**Windows (Windows Terminal):**

```bash
# Check the binary exists
dir console.exe
```

---

## Configuring and Executing the DMT Console Application

We shall be using the default configuration file located at `config/config.yml` for this guide and
override only the following information through the environement variables.

**Key Configuration Parameters in the context of Redfish:**

| Parameter | Description | Default Value |
|-----------|-------------|---------------|
| `app.encryption_key` | Encryption key for sensitive data | `""` (empty) |
| `http.host` | HTTP server host | `localhost` |
| `http.port` | HTTP/Redfish API server port | `"8181"` |
| `logger.log_level` | Logging level (debug, info, warn, error) | `info` |
| `auth.adminUsername` | Admin username for standalone mode | `standalone` |
| `auth.adminPassword` | Admin password for standalone mode | `G@ppm0ym` |

## Starting the Console Application

**Linux:**

```bash
HTTP_PORT=9090 HTTP_HOST=localhost AUTH_ADMIN_USERNAME=<admin-user-name> AUTH_ADMIN_PASSOWRD=<admin-password> APP_ENCRYPTION_KEY="my-encyrption-key" ./console -config config/config.yml
```

**Windows (Windows Terminal):**

```bash
$env:HTTP_PORT=9090
$env:HTTP_HOST=localhost
$env:AUTH_ADMIN_USERNAME=<admin-user-name>
$env:AUTH_ADMIN_PASSWORD=<admin-password>
$env:APP_ENCRYPTION_KEY="my-encryption-key"
.\console.exe --config config\config.yml
```

**Expected output:**

```bash
2025/12/06 12:52:48 migrate: environment variable not declared: DB_URL -- using embedded database
2025/12/06 12:52:48 DB path : /home/ledgepark/.config/device-management-toolkit/console.db
{"level":"info","time":"2025-12-06T12:52:48+05:30","caller":"/home/ledgepark/rf-ver/console/internal/app/app.go:32","message":"app - Run - version: DEVELOPMENT"}
{"time":"2025-12-06T12:52:48.39601868+05:30","level":"INFO","prefix":"-","file":"service_root.go","line":"251","message":"Loaded 1 services from OpenAPI spec: [Systems]"}
{"level":"info","time":"2025-12-06T12:52:48+05:30","caller":"/home/ledgepark/rf-ver/console/redfish/component.go:101","message":"Redfish component initialized successfully with 1 OData services"}
{"level":"warn","time":"2025-12-06T12:52:48+05:30","caller":"/home/ledgepark/rf-ver/console/internal/controller/http/router.go:142","message":"Could not read embedded main.js: open ui/main.js: file does not exist"}
{"level":"info","time":"2025-12-06T12:52:48+05:30","caller":"/home/ledgepark/rf-ver/console/redfish/component.go:158","message":"Redfish API routes registered with OpenAPI-spec-driven Basic Auth"}
{"level":"info","time":"2025-12-06T12:52:48+05:30","caller":"/home/ledgepark/rf-ver/console/redfish/component.go:181","message":"Redfish API routes registered successfully"}
{"level":"info","time":"2025-12-06T12:52:48+05:30","caller":"/home/ledgepark/rf-ver/console/pkg/httpserver/server.go:131","message":"TLS: using existing self-signed certificate cert=/tmp/console_selfsigned.crt key=/tmp/console_selfsigned.key"}
```

## Verifying the Server

Test that the server is running:

```bash
# Check if the server is listening (use -k to ignore self-signed certificate, -s for silent mode)
curl -sk https://<http_host>:<http_port>/redfish/v1/ | jq

# Reference  response:
{
  "@odata.context": "/redfish/v1/$metadata#ServiceRoot.ServiceRoot",
  "@odata.id": "/redfish/v1",
  "@odata.type": "#ServiceRoot.v1_19_0.ServiceRoot",
  "Id": "RootService",
  "Links": {
    "Sessions": {
      "@odata.id": "/redfish/v1/SessionService/Sessions"
    }
  },
  "Name": "Root Service",
  "Product": "Device Management Toolkit - Redfish Service",
  "RedfishVersion": "1.19.0",
  "Registries": {
    "@odata.id": "/redfish/v1/Registries"
  },
  "Systems": {
    "@odata.id": "/redfish/v1/Systems"
  },
  "UUID": "ebc6c6c9-1ed3-4f12-ae0b-7b877c55de07",
  "Vendor": "Device Management Toolkit"
}

# Reference log on the Console
{"level":"info","time":"2025-12-06T15:22:40+05:30","caller":"/home/ledgepark/dmt/console-redfish-nm/pkg/logger/adapters.go:29","message":"[GIN] 2025/12/06 - 15:22:40 | 200 |     795.431µs |   10.190.213.16 | GET      \"/redfish/v1/\""}
```

---

## Adding a Device to the DMT Console

## Device Requirements

To add a device to the DMT Console, ensure:

* Device has Intel AMT enabled
* Device is network-accessible from the Console server
* You have device credentials (username/password)
* AMT firmware version is supported (typically 11.x or higher)

## Adding a Device via API

### Using curl

```bash
# Add a new device
curl -X POST http://localhost:8080/api/devices \

  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <your-jwt-token>" \
  -d '{

    "guid": "device-guid-12345",
    "hostname": "amt-device.local",
    "ip_address": "192.168.1.100",
    "port": 16992,
    "username": "admin",
    "password": "P@ssw0rd",
    "use_tls": true
  }'
```

**Expected response:**
```json
{
  "guid": "device-guid-12345",
  "hostname": "amt-device.local",
  "ip_address": "192.168.1.100",
  "connection_status": "connected",
  "power_state": "On",
  "created_at": "2025-12-04T10:30:00Z"
}
```

## Verifying Device Addition

### List all devices

```bash
curl http://localhost:8080/api/devices \

  -H "Authorization: Bearer <your-jwt-token>"


```

### Get specific device

```bash
curl http://localhost:8080/api/devices/{device-guid} \

  -H "Authorization: Bearer <your-jwt-token>"


```
---

## Using the Redfish API through curl commands

## Authentication

Most Redfish endpoints require Basic Authentication. Use the credentials as provided during the console execution:

**Linux/macOS:**

```bash
# Using curl with Basic Auth
curl -sk -u <admin-user-name>:<admin-password> https://<http_host>:<http_port>/redfish/v1/Systems
```

**Windows (Windows Terminal):**

```bash
# Using curl with Basic Auth
curl.exe -sk -u <admin-user-name>:<admin-password> https://<http_host>:<http_port>/redfish/v1/Systems

# Note: Use 'curl.exe' to ensure Windows native curl is used instead of PowerShell alias
```

**Public endpoints (no authentication required):**

- `/redfish` - Redfish version discovery
- `/redfish/v1/` - Service root
- `/redfish/v1/odata` - OData service document
- `/redfish/v1/$metadata` - Metadata document

## Testing Redfish Endpoints

### Get Service Root

**Endpoint:** `GET /redfish/v1/`

**Description:** Retrieve the Redfish service root, which provides links to all major resource collections.

**Example:**

**Linux/macOS:**

```bash
curl -sk https://<http_host>:<http_port>/redfish/v1/ | jq
```

**Windows (Windows Terminal):**

```bash
curl.exe -sk https://<http_host>:<http_port>/redfish/v1/ | jq
```

**Note for Windows users:** Use `curl.exe` instead of `curl` to ensure the native curl executable is used, as PowerShell has a `curl` alias for `Invoke-WebRequest`.

**Reference Successful Response:**

```json
{
  "@odata.context": "/redfish/v1/$metadata#ServiceRoot.ServiceRoot",
  "@odata.id": "/redfish/v1",
  "@odata.type": "#ServiceRoot.v1_19_0.ServiceRoot",
  "Id": "RootService",
  "Links": {
    "Sessions": {
      "@odata.id": "/redfish/v1/SessionService/Sessions"
    }
  },
  "Name": "Root Service",
  "Product": "Device Management Toolkit - Redfish Service",
  "RedfishVersion": "1.19.0",
  "Registries": {
    "@odata.id": "/redfish/v1/Registries"
  },
  "Systems": {
    "@odata.id": "/redfish/v1/Systems"
  },
  "UUID": "998ecc0a-b980-4ec4-9738-2a3303daad7d",
  "Vendor": "Device Management Toolkit"
}
```

**What to verify:**

- ✓ Status code is 200
- ✓ Response has `@odata.context`, `@odata.id`, `@odata.type`
- ✓ Contains links to Systems collections
- ✓ Header `OData-Version: 4.0` is present
- ✓ `RedfishVersion` is `1.19.0`
- ✓ `Vendor` is `Device Management Toolkit`
- ✓ `UUID` is a valid GUID and would the same on subsequent requests

---

### Get OData Service Document

**Endpoint:** `GET /redfish/v1/odata`

**Description:** Retrieve the OData service document that describes available entity sets.

**Example:**

```bash
curl -sk https://<http_host>:<http_port>/redfish/v1/odata | jq

```

**Reference Successful Response:**

```json
{
  "@odata.context": "/redfish/v1/$metadata#ServiceRoot.ServiceRoot",
  "value": [
    {
      "name": "Systems",
      "kind": "Singleton",
      "url": "/redfish/v1/Systems"
    }
  ]
}

```

**What to verify:**

- ✓ Status code is 200
- ✓ Response contains `value` array
- ✓ Entity sets are listed with `name`, `kind`, and `url`

---

### Get Metadata Document

**Endpoint:** `GET /redfish/v1/$metadata`

**Description:** Retrieve the Redfish metadata document in XML format (OData CSDL schema).

**Example:**

```bash
curl -sk https://<http_host>:<http_port>/redfish/v1/\$metadata
```

**Reference Successful Response:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<edmx:Edmx xmlns:edmx="http://docs.oasis-open.org/odata/ns/edmx" Version="4.0">
    <edmx:Reference Uri="http://redfish.dmtf.org/schemas/v1/ActionInfo_v1.xml">
        <edmx:Include Namespace="ActionInfo"/>
        <edmx:Include Namespace="ActionInfo.1_5_0"/>
    </edmx:Reference>
    <edmx:Reference Uri="http://redfish.dmtf.org/schemas/v1/ComputerSystemCollection_v1.xml">
        <edmx:Include Namespace="ComputerSystemCollection"/>
    </edmx:Reference>
    <edmx:Reference Uri="http://redfish.dmtf.org/schemas/v1/ComputerSystem_v1.xml">
        <edmx:Include Namespace="ComputerSystem"/>
        <edmx:Include Namespace="ComputerSystem.1_26_0"/>
    </edmx:Reference>
    <edmx:Reference Uri="http://redfish.dmtf.org/schemas/v1/Message_v1.xml">
        <edmx:Include Namespace="Message"/>
        <edmx:Include Namespace="Message.1_2_1"/>
    </edmx:Reference>
    <edmx:Reference Uri="http://redfish.dmtf.org/schemas/v1/ResolutionStep_v1.xml">
        <edmx:Include Namespace="ResolutionStep"/>
        <edmx:Include Namespace="ResolutionStep.1_0_1"/>
    </edmx:Reference>
    <edmx:Reference Uri="http://redfish.dmtf.org/schemas/v1/Resource_v1.xml">
        <edmx:Include Namespace="Resource"/>
        <edmx:Include Namespace="Resource.1_23_0"/>
    </edmx:Reference>
    <edmx:Reference Uri="http://redfish.dmtf.org/schemas/v1/ServiceRoot_v1.xml">
        <edmx:Include Namespace="ServiceRoot"/>
        <edmx:Include Namespace="ServiceRoot.1_19_0"/>
    </edmx:Reference>
    <edmx:DataServices>
        <Schema xmlns="http://docs.oasis-open.org/odata/ns/edm" Namespace="Service">
            <EntityContainer Name="Service" Extends="ServiceRoot.v1_19_0.ServiceContainer"/>
        </Schema>
    </edmx:DataServices>
</edmx:Edmx>
```

**What to verify:**

- ✓ Status code is 200
- ✓ Content-Type is `application/xml` or `text/xml`
- ✓ Valid XML structure with `<edmx:Edmx>` root element
- ✓ Contains schema definitions for Redfish resources

---

### Get Systems Collection

**Endpoint:** `GET /redfish/v1/Systems`

**Description:** Retrieve the collection of computer systems managed by the console.

**Requires Authentication:** Yes

**Example:**

```bash
curl -sk -u <admin-user-name>:<admin-user-password> https://<http_host>:<http_port>/redfish/v1/Systems | jq

```

**Reference Successful Response:**

```json
{
  "@odata.context": "/redfish/v1/$metadata#ComputerSystemCollection.ComputerSystemCollection",
  "@odata.id": "/redfish/v1/Systems",
  "@odata.type": "#ComputerSystemCollection.ComputerSystemCollection",
  "Description": "Collection of Computer Systems",
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/f141c6d4-7b1b-4435-ae10-53d4f45355ab"
    }
  ],
  "Members@odata.count": 1,
  "Name": "Computer System Collection"
}

```

**What to verify:**

- ✓ Status code is 200
- ✓ Response contains `Members` array
- ✓ `Members@odata.count` matches number of devices
- ✓ Each member has `@odata.id` link

---

### Get Specific System Details

**Endpoint:** `GET /redfish/v1/Systems/{SystemId}`

**Description:** Retrieve detailed information about a specific computer system.

**Requires Authentication:** Yes

**Example:**

```bash
# System id is the one that is listed from the previous Systems collection response
curl -sk -u <admin-user-name>:<admin-user-password> https://<http_host>:<http_port>/redfish/v1/Systems/<system-id> | jq

```

**Reference Successful Response:**
```json
{
  "@odata.context": "/redfish/v1/$metadata#ComputerSystem.ComputerSystem",
  "@odata.id": "/redfish/v1/Systems/device-guid-12345",
  "@odata.type": "#ComputerSystem.v1_0_0.ComputerSystem",
  "Id": "device-guid-12345",
  "Name": "Computer System",
  "SystemType": "Physical",
  "PowerState": "On",
  "BiosVersion": "1.2.3",
  "Manufacturer": "Intel Corporation",
  "Model": "System Model",
  "SKU": "SKU12345",
  "SerialNumber": "SN1234567890",
  "UUID": "12345678-abcd-1234-abcd-123456789012",
  "ProcessorSummary": {
    "Count": 1,
    "Model": "Intel(R) Core(TM) i7-8700 CPU @ 3.20GHz"
  },
  "MemorySummary": {
    "TotalSystemMemoryGiB": 16
  },
  "Boot": {
    "BootSourceOverrideEnabled": "Once",
    "BootSourceOverrideTarget": "Pxe"
  },
  "Actions": {
    "#ComputerSystem.Reset": {
      "target": "/redfish/v1/Systems/device-guid-12345/Actions/ComputerSystem.Reset",
      "ResetType@Redfish.AllowableValues": [
        "On",
        "ForceOff",
        "ForceRestart",
        "GracefulShutdown",
        "PowerCycle"
      ]
    }
  },
  "Links": {
    "Chassis": [
      {
        "@odata.id": "/redfish/v1/Chassis/device-guid-12345"
      }
    ],
    "ManagedBy": [
      {
        "@odata.id": "/redfish/v1/Managers/device-guid-12345"
      }
    ]
  }
}

```

**What to verify:**

- ✓ Status code is 200
- ✓ Response contains system properties (Id, Name, PowerState, etc.)
- ✓ `Actions` object contains available operations
- ✓ `Links` object contains related resources


---

### Perform Power Actions

**Endpoint:** `POST /redfish/v1/Systems/{SystemId}/Actions/ComputerSystem.Reset`

**Description:** Perform power control operations on a computer system.

**Requires Authentication:** Yes

**Supported Reset Types:**

- `On` - Power on the system
- `ForceOff` - Immediate power off (non-graceful)
- `ForceRestart` - Immediate restart (non-graceful)
- `GracefulShutdown` - Graceful OS shutdown
- `PowerCycle` - Power cycle (off then on)
- `GracefulRestart` - Graceful OS restart


#### Power On

```bash
curl -X POST \

  -u admin:password123 \
  -H "Content-Type: application/json" \
  -d '{"ResetType": "On"}' \

  http://localhost:8181/redfish/v1/Systems/device-guid-12345/Actions/ComputerSystem.Reset

```

**Expected Response:**
```
HTTP/1.1 202 Accepted
OData-Version: 4.0
Content-Type: application/json

{
  "status": "accepted",
  "message": "Power action 'On' initiated successfully"
}

```

#### Force Off

```bash
curl -X POST \

  -u admin:password123 \
  -H "Content-Type: application/json" \
  -d '{"ResetType": "ForceOff"}' \

  http://localhost:8181/redfish/v1/Systems/device-guid-12345/Actions/ComputerSystem.Reset

```

#### Graceful Shutdown

```bash
curl -X POST \

  -u admin:password123 \
  -H "Content-Type: application/json" \
  -d '{"ResetType": "GracefulShutdown"}' \

  http://localhost:8181/redfish/v1/Systems/device-guid-12345/Actions/ComputerSystem.Reset

```

#### Force Restart

```bash
curl -X POST \

  -u admin:password123 \
  -H "Content-Type: application/json" \
  -d '{"ResetType": "ForceRestart"}' \

  http://localhost:8181/redfish/v1/Systems/device-guid-12345/Actions/ComputerSystem.Reset

```

#### Power Cycle

```bash
curl -X POST \

  -u admin:password123 \
  -H "Content-Type: application/json" \
  -d '{"ResetType": "PowerCycle"}' \

  http://localhost:8181/redfish/v1/Systems/device-guid-12345/Actions/ComputerSystem.Reset

```

**What to verify:**

- ✓ Status code is 202 (Accepted)
- ✓ Header `OData-Version: 4.0` is present
- ✓ Response contains success message
- ✓ System power state changes (verify with GET request)


---

## Common Use Cases

### Use Case 1: Check Power State of All Systems

```bash
# Get all systems
SYSTEMS=$(curl -s -u admin:password123 http://localhost:8181/redfish/v1/Systems | jq -r '.Members[].["@odata.id"]')

# Loop through each system
for system in $SYSTEMS; do
  echo "System: $system"
  curl -s -u admin:password123 "http://localhost:8181$system" | jq '.PowerState'
  echo "---"
done

```

### Use Case 2: Power On All Systems

```bash
# Get all systems
SYSTEMS=$(curl -s -u admin:password123 http://localhost:8181/redfish/v1/Systems | jq -r '.Members[].["@odata.id"]')

# Power on each system
for system in $SYSTEMS; do
  echo "Powering on: $system"
  curl -X POST \

    -u admin:password123 \
    -H "Content-Type: application/json" \
    -d '{"ResetType": "On"}' \

    "http://localhost:8181${system}/Actions/ComputerSystem.Reset"
  echo ""
done

```

### Use Case 3: Get System Inventory

```bash
# Get detailed system information
SYSTEM_ID="device-guid-12345"

curl -s -u admin:password123 \
  http://localhost:8181/redfish/v1/Systems/$SYSTEM_ID | jq '{
    Id: .Id,
    Name: .Name,
    PowerState: .PowerState,
    Manufacturer: .Manufacturer,
    Model: .Model,
    SerialNumber: .SerialNumber,
    BiosVersion: .BiosVersion,
    ProcessorCount: .ProcessorSummary.Count,
    MemoryGB: .MemorySummary.TotalSystemMemoryGiB
  }'

```

### Use Case 4: Graceful Shutdown All Systems

```bash
# Get all systems
SYSTEMS=$(curl -s -u admin:password123 http://localhost:8181/redfish/v1/Systems | jq -r '.Members[].["@odata.id"]')

# Gracefully shutdown each system
for system in $SYSTEMS; do
  echo "Shutting down: $system"
  curl -X POST \

    -u admin:password123 \
    -H "Content-Type: application/json" \
    -d '{"ResetType": "GracefulShutdown"}' \

    "http://localhost:8181${system}/Actions/ComputerSystem.Reset"
  echo ""
done

```

---

## Error Handling

### Common HTTP Status Codes

| Status Code | Meaning | Example Scenario |
|-------------|---------|------------------|
| 200 OK | Successful GET request | Getting service root, systems collection |
| 202 Accepted | Action accepted for processing | Power action initiated |
| 400 Bad Request | Invalid request body or parameters | Invalid ResetType value |
| 401 Unauthorized | Missing or invalid credentials | No authentication provided |
| 404 Not Found | Resource does not exist | Invalid system ID |
| 405 Method Not Allowed | HTTP method not supported | GET on action endpoint |
| 500 Internal Server Error | Server-side error | Backend service failure |

### Error Response Format

All errors follow the Redfish standard error format:

```json
{
  "error": {
    "code": "Base.1.8.GeneralError",
    "message": "A general error has occurred",
    "@Message.ExtendedInfo": [
      {
        "MessageId": "Base.1.8.PropertyValueNotInList",
        "Message": "The value 'InvalidType' for the property ResetType is not in the list of acceptable values",
        "Severity": "Warning",
        "Resolution": "Choose a value from the enumeration list and resubmit the request"
      }
    ]
  }
}

```

### Example: Invalid Reset Type

```bash
curl -X POST \

  -u admin:password123 \
  -H "Content-Type: application/json" \
  -d '{"ResetType": "InvalidType"}' \

  http://localhost:8181/redfish/v1/Systems/device-guid-12345/Actions/ComputerSystem.Reset

```

**Response:**
```json
{
  "error": {
    "code": "Base.1.8.PropertyValueNotInList",
    "message": "Invalid ResetType value",
    "@Message.ExtendedInfo": [
      {
        "MessageId": "Base.1.8.PropertyValueNotInList",
        "Message": "The value 'InvalidType' for the property ResetType is not in the list of acceptable values",
        "Severity": "Warning",
        "Resolution": "Use one of: On, ForceOff, ForceRestart, GracefulShutdown, PowerCycle, GracefulRestart"
      }
    ]
  }
}

```

---

## Using the Redfish API through DMTF Redfish Tool

The DMTF Redfish Tool is a Python-based command-line utility that provides a more user-friendly interface for interacting with Redfish services compared to raw curl commands. It automatically handles authentication, response formatting, and provides convenient shortcuts for common operations.

### About DMTF Redfish Tool

The DMTF Redfish Tool is the official reference implementation tool from the Distributed Management Task Force (DMTF) for interacting with Redfish APIs. It provides:

- Simplified command syntax for Redfish operations
- Automatic JSON formatting and pretty-printing
- Built-in authentication handling
- Support for HTTP and HTTPS connections
- Comprehensive coverage of Redfish API operations

**Official Repository:** <https://github.com/DMTF/Redfishtool>

**Note:** If you haven't already installed the Redfish tool, please refer to the [Installing Redfish Tool](#installing-redfish-tool) section in the Prerequisites.

### Basic Usage

The general syntax for the Redfish tool is:

```bash
redfishtool [options] <command> [command-options]
```

**Common options:**

- `-r <host>` or `--rhost <host>`: Specify the Redfish service host
- `-u <user>` or `--user <user>`: Username for authentication
- `-p <password>` or `--password <password>`: Password for authentication
- `-v` or `--verbose`: Enable verbose output

### Using Redfish Tool with DMT Console

The following examples demonstrate how to use the DMTF Redfish tool with DMT Console for all common Redfish operations. These correspond to the same scenarios covered in the curl commands section.

### Redfish Tool Examples

#### Get Service Root

Retrieve the Redfish service root document:

**Requires Authentication:** No

```bash
redfishtool -r <http_host>:<http_port> -S Always root
```

This command displays the service root with available API endpoints and service information.

#### Get OData Service Document

Retrieve the OData service document:

**Requires Authentication:** No

```bash
redfishtool -r <http_host>:<http_port> -S Always odata
```

#### Get Metadata Document

Access the Redfish metadata document:

**Requires Authentication:** No

```bash
redfishtool -r <http_host>:<http_port> -S Always metadata
```

#### Get Systems Collection

List all available computer systems:

**Requires Authentication:** Yes

```bash
redfishtool -r <http_host>:<http_port> -u <admin-user-name> -p <admin-user-password> -S Always Systems
```

This displays all systems managed by the DMT Console.

#### Get Specific System Details

Retrieve detailed information about a specific system:

```bash
redfishtool -r <http_host>:<http_port> -u <admin-user-name> -p <admin-user-password> -S Always Systems -I <device-guid>
```

Replace `<system-id>` with the actual system identifier (e.g., device GUID).

#### Perform Power Actions

Execute power management operations on systems:

**Power On:**

```bash
redfishtool -r <http_host>:<http_port> -u <admin-user-name> -p <admin-user-password> -S Always Systems -I <device-guid> reset On
```

**Power Off (Force):**

```bash
redfishtool -r <http_host>:<http_port> -u <admin-user-name> -p <admin-user-password> -S Always Systems -I <device-guid> reset ForceOff
```

**Force Restart:**

```bash
redfishtool -r <http_host>:<http_port> -u <admin-user-name> -p <admin-user-password> -S Always Systems -I <device-guid> reset ForceRestart
```

#### Get System Power State

Check the current power state of a system:

```bash
redfishtool -r <http_host>:<http_port> -u <admin-user-name> -p <admin-user-password> -S Always Systems -I <device-guid> | jq .PowerState
```

### Advantages Over curl

The Redfish tool offers several advantages:

- **Simpler Syntax:** No need to construct full URLs or JSON payloads
- **Automatic Formatting:** JSON responses are automatically formatted
- **Error Handling:** Better error messages and handling
- **Discovery:** Built-in commands for service discovery
- **Consistency:** Uniform interface across all Redfish operations

### Additional Resources

For comprehensive documentation and all available commands, refer to the DMTF Redfish Tool Repository: <https://github.com/DMTF/Redfishtool>

---

## Troubleshooting

## Common Issues

### Issue 1: Connection Refused

**Symptom:**

```bash
curl: (7) Failed to connect to localhost port 8181: Connection refused
```

**Solution:**

- Verify server is running: `ps aux | grep console`
- Check if port is correct: `netstat -tlnp | grep 8181`
- Review server logs: `cat logs/console.log`
- Restart the application


### Issue 2: Authentication Failed

**Symptom:**
```json
{
  "error": {
    "code": "Base.1.8.Unauthorized",
    "message": "Authentication failed"
  }
}

```

**Solution:**

- Verify credentials in `config.yml`
- Ensure Basic Auth header is correct: `echo -n "admin:password123" | base64`
- Check if authentication is enabled in config
- Try with correct credentials: `curl -u admin:password123 ...`


### Issue 3: Device Not Found

**Symptom:**
```json
{
  "error": {
    "code": "Base.1.8.ResourceNotFound",
    "message": "System not found"
  }
}

```

**Solution:**

- List all systems: `curl -u admin:password123 http://localhost:8181/redfish/v1/Systems`
- Verify device GUID is correct
- Check if device is added to Console
- Verify device is online and reachable


### Issue 4: Power Action Fails

**Symptom:**
```json
{
  "error": {
    "code": "Base.1.8.GeneralError",
    "message": "Failed to execute power action"
  }
}

```

**Solution:**

- Check device connectivity
- Verify AMT credentials are correct
- Review backend service logs
- Ensure device supports the requested power action
- Check if device is in a valid state for the action


## Server Logs

View server logs for detailed error information:

**Linux:**
```bash
# Real-time log monitoring
tail -f logs/console.log

# Search for errors
grep ERROR logs/console.log

# View last 100 lines
tail -n 100 logs/console.log

```

**Windows (Windows Terminal):**
```bash
# Real-time log monitoring
Get-Content logs\console.log -Wait -Tail 50

# Search for errors
Select-String -Path logs\console.log -Pattern "ERROR"

# View last 100 lines
Get-Content logs\console.log -Tail 100

```

## Port Conflicts

If port 8181 is already in use:

**Linux:**
```bash
# Find process using port 8181
lsof -ti:8181

# Kill the process
lsof -ti:8181 | xargs -r kill -9

# Or use a different port
HTTP_PORT=9090 ./console

```

**Windows (Windows Terminal):**
```bash
# Find process using port 8181
Get-NetTCPConnection -LocalPort 8181 | Select-Object -Property OwningProcess

# Kill the process (replace PID with actual process ID)
Stop-Process -Id <PID> -Force

# Or use netstat to find the process
netstat -ano | findstr :8181
taskkill /PID <PID> /F

# Or use a different port
$env:HTTP_PORT=9090
.\console.exe

```

---

## Additional Resources

## Documentation

- [DMTF Redfish Specification](https://www.dmtf.org/standards/redfish)
- [Redfish Developer Guide](./Redfish-Developer's-Guide.md)
- [Redfish Systems Resource](./redfish-systems.md)
- [OData Version 4.0 Specification](http://docs.oasis-open.org/odata/odata/v4.0/odata-v4.0-part1-protocol.html)


## Tools

- [curl](https://curl.se/) - Command-line HTTP client
- [jq](https://stedolan.github.io/jq/) - JSON processor


## Example Scripts

### Complete System Check Script

```bash
#!/bin/bash

BASE_URL="http://localhost:8181"
CREDENTIALS="admin:password123"

echo "=== Redfish API Health Check ==="
echo ""

# Test service root
echo "1. Testing Service Root..."
curl -s $BASE_URL/redfish/v1 | jq '.Name'

# Test systems collection
echo "2. Testing Systems Collection..."
SYSTEM_COUNT=$(curl -s -u $CREDENTIALS $BASE_URL/redfish/v1/Systems | jq '.["Members@odata.count"]')
echo "   Found $SYSTEM_COUNT systems"

# Test each system
echo "3. Testing Individual Systems..."
SYSTEMS=$(curl -s -u $CREDENTIALS $BASE_URL/redfish/v1/Systems | jq -r '.Members[].["@odata.id"]')

for system in $SYSTEMS; do
  echo "   - $system"
  POWER_STATE=$(curl -s -u $CREDENTIALS "$BASE_URL$system" | jq -r '.PowerState')
  echo "     PowerState: $POWER_STATE"
done

echo ""
echo "=== Health Check Complete ==="

```

Save as `redfish-health-check.sh`, make executable, and run:
```bash
chmod +x redfish-health-check.sh
./redfish-health-check.sh

```

---

**For questions or support, please refer to the project documentation or contact the development team.**
