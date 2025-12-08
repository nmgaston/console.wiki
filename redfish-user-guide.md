# DMT Console Redfish User Guide

<details>
<summary>Table of Contents</summary>

1. [Introduction](#introduction)

   - [Purpose](#purpose)
   - [Document Structure](#document-structure)
   - [Setup Overview](#setup-overview)

2. [Prerequisites](#prerequisites)

   - [System Requirements](#system-requirements)
   - [Required Tools](#required-tools)
   - [Tool Installation](#tool-installation)
     - [Installing Go](#installing-go)
     - [Installing curl](#installing-curl)
     - [Installing jq](#installing-jq)
     - [Installing Redfish Tool](#installing-redfish-tool)

3. [Building the DMT Console Application](#building-the-dmt-console-application)

   - [Clone the Repository](#clone-the-repository)
   - [Build the Application](#build-the-application)
   - [Verify the Build](#verify-the-build)

4. [Configuring and Executing the DMT Console Application](#configuring-and-executing-the-dmt-console-application)

   - [Starting the Console Application](#starting-the-console-application)
   - [Verifying the Server](#verifying-the-server)

5. [Adding a Device to the DMT Console](#adding-a-device-to-the-dmt-console)

   - [Device Requirements](#device-requirements)
   - [Create and Export Activation Profiles](#create-and-export-activation-profiles)
     - [Overview](#overview)
     - [Step 1: Configure Environment Variables](#step-1-configure-environment-variables)
     - [Step 2: Log in to the Console](#step-2-log-in-to-the-console)
     - [Step 3: Verify Authentication](#step-3-verify-authentication)
     - [Step 4A: CCM Profile Creation (Recommended)](#step-4a-ccm-profile-creation-recommended)
       - [Step 4A.1: Create a CCM Profile](#step-4a1-create-a-ccm-profile)
     - [Step 4B: ACM Profile Creation (Enterprise)](#step-4b-acm-profile-creation-enterprise)
       - [Step 4B.1: Create a Domain](#step-4b1-create-a-domain)
       - [Step 4B.2: Create an ACM Profile](#step-4b2-create-an-acm-profile)
     - [Step 5: Export the Profile](#step-5-export-the-profile)
     - [Troubleshooting Profile Creation](#troubleshooting-profile-creation)
     - [Next Steps](#next-steps)
   - [Adding a Device via API](#adding-a-device-via-api)
     - [Add a Device](#add-a-device)
     - [List All Devices](#list-all-devices)
     - [Get Specific Device Details](#get-specific-device-details)

6. [Using the Redfish API through DMTF Redfish Tool](#using-the-redfish-api-through-dmtf-redfish-tool)

   - [About DMTF Redfish Tool](#about-dmtf-redfish-tool)
   - [Basic Usage](#basic-usage)
   - [Using Redfish Tool with DMT Console](#using-redfish-tool-with-dmt-console)
     - [Get Service Root](#get-service-root)
     - [Get OData Service Document](#get-odata-service-document)
     - [Get Metadata Document](#get-metadata-document)
     - [Get Systems Collection](#get-systems-collection)
     - [Get Specific System Details](#get-specific-system-details)
     - [Perform Power Actions](#perform-power-actions)
     - [Get System Power State](#get-system-power-state)
   - [Advantages Over curl](#advantages-over-curl)
   - [Additional Resources](#additional-resources-1)

7. [Using the Redfish API through curl commands](#using-the-redfish-api-through-curl-commands)

   - [Authentication](#authentication)
   - [Testing Redfish Endpoints](#testing-redfish-endpoints)
   - [Common Use Cases](#common-use-cases)
   - [Error Handling](#error-handling)

8. [Troubleshooting](#troubleshooting)

   - [Common Issues](#common-issues)
   - [Port Conflicts](#port-conflicts)

9. [Additional Resources](#additional-resources)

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
5. **[Using the Redfish API through DMTF Redfish Tool](#using-the-redfish-api-through-dmtf-redfish-tool)** - API testing with the official DMTF Redfish tool
6. **[Using the Redfish API through curl commands](#using-the-redfish-api-through-curl-commands)** - API testing with curl commands
7. **[Troubleshooting](#troubleshooting)** - Common issues and solutions
8. **[Additional Resources](#additional-resources)** - Documentation and reference links

### Setup Overview

The following diagram illustrates the connections between components:

```mermaid
graph TB
    subgraph "Admin Machine"
        A[DMT Console<br/>with Redfish Service<br/>Port 8181]
        B[curl]
        C[Redfish Tool]

        B -.->|API Requests <br/>/redfish/v1/.. <br/>/api/v1/..| A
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

### System Requirements

- **Operating System:**
  - Linux: Ubuntu 22.04 or later (recommended)
  - Windows: Windows 10/11 or Windows Server 2019/2022
- **Memory:** Minimum 4GB RAM
- **Disk Space:** At least 2GB free space
- **Network:** Active network connection for device communication
- **Provisioning Certificate**: A valid provisioning certificate for ACM activation (if using ACM) as desribed in [Create Profiles - ACM Activation Provisioning Certificate](<https://device-management-toolkit.github.io/docs/2.29/GetStarted/Enterprise/createProfileACM/#provisioning-certificate>)

### Required Tools

The following tools are required to build and test the DMT Console Redfish implementation:

| Tool | Version | Purpose |
|------|---------|---------|
| Go | 1.24+ | Build the Console application |
| Git | Latest | Clone repository |
| curl | 7.81.1 | Test HTTP API endpoints |
| Redfish Tool | 1.1.8 | DMTF CLI tool for testing Redfish API endpoints |
| jq | jq | Pretty-print JSON responses |

### Tool Installation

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

# Verify installation (open new Command Prompt window)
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

**Windows (Command Prompt):**

```bash
# Install specific version via pip
pip install redfishtool==1.1.8

# Verify installation
redfishtool -V
```

**Note:** Python 3.6 or later and pip are required. If you don't have Python installed, download it from <https://www.python.org/downloads/>

---

## Building the DMT Console Application

### Clone the Repository

**Linux:**

```bash
# Clone the DMT Console repository
git clone https://github.com/nmgaston/console.git
cd console

# Verify you're in the correct directory
ls -la
# You should see directories like: cmd/, pkg/, internal/, config/, etc.
```

**Windows (Command Prompt):**

```bash
# Clone the DMT Console repository
git clone https://github.com/nmgaston/console.git
cd console

# Verify you're in the correct directory
dir
# You should see directories like: cmd/, pkg/, internal/, config/, etc.
```

### Build the Application

**Linux:**

```bash
# Navigate to the project root
cd /path/to/console

# Build the application
go build -o console ./cmd/app
```

**Windows (Command Prompt):**

```bash
# Navigate to the project root
cd C:\path\to\console

# Build the application
go build -o console.exe .\cmd\app
```

### Verify the Build

**Linux:**

```bash
# Check the binary exists
ls -lh ./console
```

**Windows (Command Prompt):**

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

### Starting the Console Application

**Linux:**

```bash
HTTP_PORT=8181 HTTP_HOST=localhost AUTH_ADMIN_USERNAME=<admin-user-name> AUTH_ADMIN_PASSWORD=<admin-password> APP_ENCRYPTION_KEY="my-encryption-key" ./console -config config/config.yml
```

**Windows (Command Prompt):**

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

### Verifying the Server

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

### Device Requirements

To add a device to the DMT Console, ensure:

- Device has Intel AMT enabled
- Device is network-accessible from the Console server
- You have device credentials (username/password)
- AMT firmware version is supported (typically 11.x or higher)

### Create and Export Activation Profiles

#### Overview

Before you can add and activate Intel AMT devices, you must create an activation profile. The DMT Console supports two activation modes:

**CCM (Client Control Mode) - Recommended for Getting Started:**

- Password-based authentication
- Simpler setup process
- No provisioning certificate required
- Ideal for testing, smaller deployments, and quick setup
- Requires user consent for remote operations

**ACM (Admin Control Mode) - For Enterprise Production:**

- Certificate-based authentication
- Enterprise-grade security
- Requires valid provisioning certificate from trusted Certificate Authority
- Enables unattended remote management
- Suitable for production enterprise environments

> **Recommendation:** Start with CCM profile creation for easier setup. Switch to ACM when you need enterprise-grade security and unattended remote management.

**Prerequisites:**

- DMT Console must be running
- Admin credentials for the console
- **For ACM only:** Valid provisioning certificate (.pfx file) - see [ACM Activation What You'll Need](https://device-management-toolkit.github.io/docs/2.29/GetStarted/Enterprise/createProfileACM/#what-youll-need)

**Workflow Overview:**

This section describes the complete workflow for creating activation profiles, following the procedures documented in [Create Profiles - ACM Activation](<https://device-management-toolkit.github.io/docs/2.29/GetStarted/Enterprise/createProfileACM/>), [Create Profiles - CCM Activation](<https://device-management-toolkit.github.io/docs/2.29/GetStarted/Enterprise/createProfileCCM/>), and [Export Profile](<https://device-management-toolkit.github.io/docs/2.29/GetStarted/Enterprise/exportProfile/>). The workflow uses APIs described in [Remote Provisioning Server](<https://device-management-toolkit.github.io/docs/2.29/APIs/indexRPS/>) and [Management Provisioning Server](<https://device-management-toolkit.github.io/docs/2.29/APIs/indexMPS/>).

**Common Steps (All Profiles):**

1. **Configure environment variables** - Set up connection and authentication parameters
2. **Log in to console** - Authenticate and obtain JWT token
3. **Verify authentication** - Confirm successful login

**Choose Your Activation Mode:**

- **Step 4A: [CCM Profile Creation](#step-4a-ccm-profile-creation-recommended)** (Recommended) - 1 step to create profile
- **Step 4B: [ACM Profile Creation](#step-4b-acm-profile-creation-enterprise)** (Enterprise) - 2 steps to create domain and profile

**Final Common Step:**

5. **Export the profile** - Generate encrypted YAML file for device activation (same for both CCM and ACM)

> **NOTE:** The reference commands are provided for Linux-based systems. For Windows platforms, adapt the environment variable syntax using PowerShell conventions (e.g., `$env:VARIABLE_NAME="value"`).

#### Step 1: Configure Environment Variables

Set up the required environment variables for the profile creation workflow. Replace the placeholder values with your actual configuration.

**Console Connection Settings:**

```bash
export HTTP_HOST=<http_host>              # Console server IP or hostname
export HTTP_PORT=<http_port>              # Console server port (default: 8181)
```

**Authentication Credentials:**

```bash
export ADMIN_USERNAME=<admin-user-name>   # Console admin username
export ADMIN_PASSWORD=<admin-password>    # Console admin password
```

**Profile Configuration:**

```bash
export PROFILE_NAME=<profile-name>        # Profile name (e.g., ccmProfile or acmProfile)
export AMT_PASSWORD=<amt-device-password> # AMT admin password for activated devices
```

**For ACM Only - Provisioning Certificate:**

```bash
export PROVISIONING_CERT_PATH=<path/to/provisioning/certificate.pfx>  # Path to .pfx certificate file
export PROVISIONING_CERT_PASSWORD=<provisioning-cert-password>        # Certificate password
export DOMAIN_NAME=<domain-name>          # Domain identifier (e.g., vprodemo)
export DOMAIN_SUFFIX=<domain-suffix>      # Domain suffix (e.g., vprodemo.com) - must be unique per tenant
export MEBX_PASSWORD=<mebx-password>      # MEBx password for BIOS extension
```

**Example Configuration for CCM:**

```bash
export HTTP_HOST=localhost
export HTTP_PORT=8181
export ADMIN_USERNAME=admin
export ADMIN_PASSWORD=Password@123
export PROFILE_NAME=ccmProfile
export AMT_PASSWORD=Password@123
```

**Example Configuration for ACM:**

```bash
export HTTP_HOST=localhost
export HTTP_PORT=8181
export ADMIN_USERNAME=admin
export ADMIN_PASSWORD=Password@123
export PROFILE_NAME=acmProfile
export AMT_PASSWORD=Password@123
export PROVISIONING_CERT_PATH=~/certificate.pfx
export PROVISIONING_CERT_PASSWORD=Password@123
export DOMAIN_NAME=test-vprodemo
export DOMAIN_SUFFIX=test-vprodemo.com
export MEBX_PASSWORD=Password@123
```

**Windows (PowerShell) Example for CCM:**

```powershell
$env:HTTP_HOST="localhost"
$env:HTTP_PORT="8181"
$env:ADMIN_USERNAME="admin"
$env:ADMIN_PASSWORD="Password@123"
$env:PROFILE_NAME="ccmProfile"
$env:AMT_PASSWORD="Password@123"
```

#### Step 2: Log in to the Console

**Purpose:** Authenticate with the DMT Console and obtain a JWT (JSON Web Token) for subsequent API requests.

**What this does:** Sends your admin credentials to the console's authorization endpoint. Upon successful authentication, the console returns a JWT token that must be included in all subsequent API requests.

**Important:** The JWT token expires after approximately 1 hour. If you encounter authentication errors during the workflow, re-run this login command to obtain a fresh token.

```bash
# Log in to the console application and retrieve the JWT for authentication
RESPONSE=$(curl -sk -w "\nHTTP Response Code: %{http_code}\n" \
  https://$HTTP_HOST:$HTTP_PORT/api/v1/authorize \
  -H 'Content-Type: application/json' \
  --data-raw '{"username":"'$ADMIN_USERNAME'","password":"'$ADMIN_PASSWORD'"}')
JWT_TOKEN=$(echo "$RESPONSE" | grep -v "HTTP Response Code" | jq -r '.token')
echo "$RESPONSE"
echo "Token received is : $JWT_TOKEN"
```

**Expected Response:**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3NjUyMDIyMzd9.TV8f1dK8G_u1QoPIp9XIcT0wfmXSkSLaPd4MS-hcNVY"
}
HTTP Response Code: 200
```

**Verify Success:**

- HTTP Response Code should be **200** (OK)
- Response contains a `token` field with a long JWT string
- Token is successfully extracted and stored in `$JWT_TOKEN` variable
- No error messages appear in the console output

#### Step 3: Verify Authentication

**Purpose:** Confirm that authentication was successful and the JWT token is valid.

**What this does:** Makes an authenticated API call to retrieve device statistics. This simple GET request verifies that your JWT token is working correctly before proceeding with profile creation.

```bash
curl -sk -w "\nHTTP Response Code: %{http_code}\n" \
  https://$HTTP_HOST:$HTTP_PORT/api/v1/devices/stats \
  -H "Authorization: Bearer $JWT_TOKEN"
```

**Expected Response:**

```json
{
  "totalCount": 0,
  "connectedCount": 0,
  "disconnectedCount": 0
}
HTTP Response Code: 200
```

**Verify Success:**

- HTTP Response Code should be **200** (OK)
- Response contains device statistics (counts may be 0 if no devices are added yet)
- If you receive HTTP **401** (Unauthorized), the token is invalid - re-run the login command

---

### Step 4A: CCM Profile Creation (Recommended)

This simpler workflow is ideal for getting started, testing, and smaller deployments.

#### Step 4A.1: Create a CCM Profile

**Purpose:** Create a CCM activation profile with device configuration settings for password-based authentication.

**What this does:** Defines the activation mode (CCM), security settings, remote management features, and device credentials that will be applied when activating devices with this profile. Unlike ACM, CCM uses password-based authentication without requiring certificates.

**Key Profile Settings:**

- **Activation Mode**: `ccmactivate` - Enables Client Control Mode with password-based security
- **Credentials**: AMT password for device administration (no MEBx password needed for CCM)
- **Network**: DHCP and IP synchronization enabled
- **Remote Features**: KVM (Remote Desktop), SOL (Serial Over LAN), IDER (Remote Media) enabled
- **TLS Mode**: null - CCM doesn't require TLS configuration
- **User Consent**: All - requires user presence/consent for remote operations (more restrictive than ACM)

**Profile Parameters Explained:**

- `profileName`: Identifier for this profile
- `activation`: Set to "ccmactivate" for CCM mode
- `amtPassword`: Admin password for Intel AMT (will be set on activated devices)
- `mebxPassword`: Set to null for CCM (not used in this mode)
- `dhcpEnabled`: Use DHCP for network configuration (recommended)
- `tlsMode`: null - TLS not configured for CCM
- `tlsSigningAuthority`: null - No certificate authority needed for CCM
- `kvmEnabled`, `solEnabled`, `iderEnabled`: Enable remote management features
- `userConsent`: "All" requires user consent for remote operations (enhances security)

```bash
curl -sk -w "\nHTTP Response Code: %{http_code}\n" -X POST \
  "https://$HTTP_HOST:$HTTP_PORT/api/v1/admin/profiles" \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  --data-raw '{"profileName":"'$PROFILE_NAME'",\
"activation":"ccmactivate",\
"generateRandomPassword":false,\
"amtPassword":"'$AMT_PASSWORD'",\
"generateRandomMEBxPassword":false,\
"mebxPassword":null,\
"dhcpEnabled":true,\
"ipSyncEnabled":true,\
"localWifiSyncEnabled":false,\
"ciraConfigName":null,\
"ieee8021xProfileName":null,\
"wifiConfigs":[],\
"tlsMode":null,\
"tlsSigningAuthority":null,\
"version":"",\
"userConsent":"All",\
"iderEnabled":true,\
"kvmEnabled":true,\
"solEnabled":true,\
"uefiWifiSyncEnabled":false,\
"tags":[]}'
```

**Expected Response:**

```json
{
  "profileName": "ccmProfile",
  "activation": "ccmactivate",
  "amtPassword": "P@ssw0rd",
  "mebxPassword": null,
  "generateRandomPassword": false,
  "generateRandomMEBxPassword": false,
  "dhcpEnabled": true,
  "ipSyncEnabled": true,
  "tlsMode": null,
  "tlsSigningAuthority": null,
  "userConsent": "All",
  "iderEnabled": true,
  "kvmEnabled": true,
  "solEnabled": true,
  "tenantId": "00000000-0000-0000-0000-000000000000"
}
HTTP Response Code: 201
```

**Verify Success:**

- HTTP Response Code should be **201** (Created)
- Profile is created with all specified settings
- Profile name matches `$PROFILE_NAME`
- Activation mode is set to "ccmactivate"
- `tlsMode` and `tlsSigningAuthority` are null (CCM doesn't use certificates)

**Key Advantages of CCM:**

- ✅ No domain or provisioning certificate required
- ✅ Simpler setup process (1 step vs. 2 steps for ACM, plus common export)
- ✅ Quick to get started
- ✅ Ideal for development and testing

**Note:** CCM requires user consent for remote operations. For unattended remote management, use [Step 4B: ACM Profile Creation](#step-4b-acm-profile-creation-enterprise) instead.

---

### Step 4B: ACM Profile Creation (Enterprise)

This workflow provides enterprise-grade security with certificate-based authentication and supports unattended remote management.

#### Step 4B.1: Create a Domain

**Purpose:** Upload your provisioning certificate to the console and associate it with a domain.

**What this does:** Creates a domain profile that links your provisioning certificate with a domain suffix. The certificate will be used to establish trust when activating devices in ACM mode. The domain suffix must be unique per tenant.

**Key Parameters:**

- `profileName`: Identifier for this domain (e.g., test-vprodemo)
- `domainSuffix`: Must be unique per tenant and should match your certificate's intended use (e.g., test-vprodemo.com)
- `provisioningCert`: Base64-encoded .pfx certificate file
- `provisioningCertPassword`: Password to decrypt the certificate

**Certificate Requirements:** You must have a valid provisioning certificate from a trusted Certificate Authority. Refer to [ACM Activation What You'll Need](https://device-management-toolkit.github.io/docs/2.29/GetStarted/Enterprise/createProfileACM/#what-youll-need) for detailed certificate requirements.

```bash
# Encode the certificate file to base64
CERT=$(base64 -w 0 $PROVISIONING_CERT_PATH)

# Create the domain profile
curl -sk -w "\nHTTP Response Code: %{http_code}\n" -X POST \
  "https://$HTTP_HOST:$HTTP_PORT/api/v1/admin/domains" \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  --data-raw '{"profileName":"'$DOMAIN_NAME'",\
"domainSuffix":"'$DOMAIN_SUFFIX'",\
"provisioningCert":"'$CERT'",\
"provisioningCertPassword":"'$PROVISIONING_CERT_PASSWORD'",\
"version":"",\
"provisioningCertStorageFormat":"string"}'
```

**Expected Response:**

```json
{
  "profileName": "test-vprodemo",
  "domainSuffix": "test-vprodemo.com",
  "provisioningCert": "MII...",
  "provisioningCertStorageFormat": "string",
  "provisioningCertPassword": "password",
  "expirationDate": "2026-05-27T14:15:43Z",
  "tenantId": "00000000-0000-0000-0000-000000000000"
}
HTTP Response Code: 201
```

**Verify Success:**

- HTTP Response Code should be **201** (Created)
- Response includes `expirationDate` from your certificate
- Domain is created with the specified `domainSuffix`
- No error messages in console logs

**Common Issues:**

- **HTTP 400** with "unique constraint violation": Domain suffix already exists - choose a different suffix
- **Certificate not found**: Verify `PROVISIONING_CERT_PATH` points to a valid .pfx file
- **Invalid certificate password**: Verify `PROVISIONING_CERT_PASSWORD` is correct

#### Step 4B.2: Create an ACM Profile

**Purpose:** Create an ACM activation profile with device configuration settings.

**What this does:** Defines the activation mode (ACM), security settings, remote management features, and device credentials that will be applied when activating devices with this profile.

**Key Profile Settings:**

- **Activation Mode**: `acmactivate` - Enables Admin Control Mode with certificate-based security
- **Credentials**: AMT password and MEBx password for device administration
- **Network**: DHCP and IP synchronization enabled
- **Remote Features**: KVM (Remote Desktop), SOL (Serial Over LAN), IDER (Remote Media) enabled
- **TLS Mode**: Mode 2 with self-signed certificate authority
- **User Consent**: None - allows remote operations without user interaction

**Profile Parameters Explained:**

- `profileName`: Identifier for this profile
- `activation`: Set to "acmactivate" for ACM mode
- `amtPassword`: Admin password for Intel AMT (will be set on activated devices)
- `mebxPassword`: Password for MEBx BIOS extension access
- `dhcpEnabled`: Use DHCP for network configuration (recommended)
- `tlsMode`: TLS security mode (2 = server authentication required)
- `kvmEnabled`, `solEnabled`, `iderEnabled`: Enable remote management features
- `userConsent`: "None" allows unattended remote operations

```bash
curl -sk -w "\nHTTP Response Code: %{http_code}\n" -X POST \
  "https://$HTTP_HOST:$HTTP_PORT/api/v1/admin/profiles" \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  --data-raw '{"profileName":"'$PROFILE_NAME'",\
"activation":"acmactivate",\
"generateRandomPassword":false,\
"amtPassword":"'$AMT_PASSWORD'",\
"generateRandomMEBxPassword":false,\
"mebxPassword":"'$MEBX_PASSWORD'",\
"dhcpEnabled":true,\
"ipSyncEnabled":true,\
"localWifiSyncEnabled":false,\
"ciraConfigName":null,\
"ieee8021xProfileName":null,\
"wifiConfigs":[],\
"tlsMode":2,\
"tlsSigningAuthority":"SelfSigned",\
"version":"",\
"userConsent":"None",\
"iderEnabled":true,\
"kvmEnabled":true,\
"solEnabled":true,\
"uefiWifiSyncEnabled":false,\
"tags":[]}'
```

**Expected Response:**

```json
{
  "profileName": "testAcmProfile",
  "activation": "acmactivate",
  "amtPassword": "password",
  "mebxPassword": "passwordx",
  "generateRandomPassword": false,
  "generateRandomMEBxPassword": false,
  "dhcpEnabled": true,
  "ipSyncEnabled": true,
  "tlsMode": 2,
  "tlsSigningAuthority": "SelfSigned",
  "userConsent": "None",
  "iderEnabled": true,
  "kvmEnabled": true,
  "solEnabled": true,
  "tenantId": "00000000-0000-0000-0000-000000000000"
}
HTTP Response Code: 201
```

**Verify Success:**

- HTTP Response Code should be **201** (Created)
- Profile is created with all specified settings
- Profile name matches `$PROFILE_NAME`
- Activation mode is set to "acmactivate"

---

### Step 5: Export the Profile

**Purpose:** Generate an encrypted profile file that can be used to activate Intel AMT devices.

**What this does:** Exports the profile (CCM or ACM) into an encrypted YAML file. For ACM profiles, this includes the domain certificate. This file contains all the configuration and security credentials needed for device activation. The profile is encrypted for security, and you'll receive an encryption key that must be used to decrypt the profile during device activation.

**Important:** Store the encryption key securely - you'll need it to activate devices using this profile.

**Command:**

```bash
# For ACM profiles (includes domain parameter)
RESPONSE=$(curl -sk -w "\n%{http_code}" \
  "https://$HTTP_HOST:$HTTP_PORT/api/v1/admin/profiles/export/$PROFILE_NAME?domainName=$DOMAIN_NAME" \
  -H "Authorization: Bearer $JWT_TOKEN")

# For CCM profiles (no domain parameter needed)
RESPONSE=$(curl -sk -w "\n%{http_code}" \
  "https://$HTTP_HOST:$HTTP_PORT/api/v1/admin/profiles/export/$PROFILE_NAME" \
  -H "Authorization: Bearer $JWT_TOKEN")

# Extract HTTP response code
HTTP_CODE=$(echo "$RESPONSE" | tail -n1)
RESPONSE_BODY=$(echo "$RESPONSE" | sed '$d')

echo "HTTP Response Code: $HTTP_CODE"

# Extract and save the content to the filename from the response
echo "$RESPONSE_BODY" | jq -r '.content' > \
  "$(echo "$RESPONSE_BODY" | jq -r '.filename')"

# Print the encryption key
echo "Encryption Key: $(echo "$RESPONSE_BODY" | jq -r '.key')"
```

**Expected Response:**

```bash
HTTP Response Code: 200
Encryption Key: OpytsKVO+sQ2EkNAl9ju6aUAnq3ZmBqn
```

**Verify Success:**

- HTTP Response Code should be **200** (OK)
- Profile file is created (e.g., `ccmProfile.yaml` or `acmProfile.yaml`) - typically 10-15KB in size
- Encryption key is displayed (32-character alphanumeric string)
- File contains base64-encoded encrypted content

**What's in the exported file:**

- Profile configuration (activation mode, passwords, features)
- For ACM: Domain information and provisioning certificate
- For CCM: Password-based authentication settings
- All settings encrypted for security
- Can be used with RPC (Remote Provisioning Client) for device activation

#### Troubleshooting Profile Creation

**Issue: Authentication Token Expired**

- **Symptom:** HTTP 401 (Unauthorized) error during any step
- **Solution:** JWT tokens expire after ~1 hour. Re-run Step 2 (Login) to obtain a fresh token

**Issue: Domain Suffix Already Exists**

- **Symptom:** HTTP 400 with "unique constraint violation" error
- **Solution:** Domain suffix must be unique per tenant. Use a different domain suffix value

**Issue: Certificate File Not Found**

- **Symptom:** `base64: cannot open file` error or empty certificate
- **Solution:** Verify `PROVISIONING_CERT_PATH` points to a valid .pfx file
- **Check:** Run `ls -lh $PROVISIONING_CERT_PATH` to confirm file exists

**Issue: Invalid Certificate Password**

- **Symptom:** Certificate validation errors during domain creation
- **Solution:** Verify `PROVISIONING_CERT_PASSWORD` is correct for your certificate

**Issue: Profile Creation Fails**

- **Symptom:** HTTP 400 error with validation messages
- **Solution:** Check that all required fields are provided and passwords meet complexity requirements
- **Password Requirements:** Typically 8+ characters with mixed case, numbers, and special characters

#### Next Steps

After successfully creating your activation profile (CCM or ACM), you can:

1. **Activate Devices:** Use RPC (Remote Provisioning Client) to activate Intel AMT devices
   - [Device Activation Guide](https://device-management-toolkit.github.io/docs/2.29/GetStarted/Enterprise/activateDevice/)

2. **Add Devices to Console:** Once devices are activated, add them to the console for management. See [Adding a Device via API](#adding-a-device-via-api) below

3. **Manage Devices:** Use the Redfish API to perform remote operations on activated devices (power control, KVM, SOL, etc.)

---

### Adding a Device via API

**Purpose:** Add an activated Intel AMT device to the DMT Console for management.

**What this does:** Registers an activated device with the console by providing its connection details and credentials. Once added, the device can be managed through the Redfish API and console interface. The device must be already activated using either CCM or ACM profile before adding it to the console.

**Prerequisites:**

- Device must be activated with Intel AMT (using CCM or ACM profile)
- Device must be network accessible from the console
- Valid JWT token from [Step 2: Log in to the Console](#step-2-log-in-to-the-console)
- Device AMT credentials (same as `$AMT_PASSWORD` used during profile creation)

**Configure Device Variables:**

```bash
export DEVICE_HOSTNAME=<device-hostname-or-ip>    # Device hostname or IP address
export DEVICE_FRIENDLY_NAME=<friendly-name>       # Descriptive name for the device
export DEVICE_USERNAME=admin                      # AMT username (typically 'admin')
export DEVICE_PASSWORD=<amt-password>             # AMT password (same as profile AMT password)
export USE_TLS=true                               # Use TLS for secure connection
export ALLOW_SELF_SIGNED=true                     # Allow self-signed certificates
```

**Example Configuration:**

```bash
export DEVICE_HOSTNAME=1.2.3.4
export DEVICE_FRIENDLY_NAME="Conference Room Device"
export DEVICE_USERNAME=admin
export DEVICE_PASSWORD=Password@123
export USE_TLS=true
export ALLOW_SELF_SIGNED=true
```

#### Add a Device

```bash
curl -sk -w "\nHTTP Response Code: %{http_code}\n" -X POST \
  "https://$HTTP_HOST:$HTTP_PORT/api/v1/devices" \
  -H "Accept: application/json, text/plain, */*" \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  --data-raw '{"hostname":"'$DEVICE_HOSTNAME'",\
"friendlyName":"'$DEVICE_FRIENDLY_NAME'",\
"username":"'$DEVICE_USERNAME'",\
"password":"'$DEVICE_PASSWORD'",\
"tenantId":"",\
"useTLS":'$USE_TLS',\
"allowSelfSigned":'$ALLOW_SELF_SIGNED',\
"tags":[]}'
```

**Expected Response:**

```json
{
  "guid": "4c4c4544-004a-3510-8047-b8c04f563432",
  "hostname": "1.2.3.4",
  "tags": [],
  "connectionStatus": true,
  "mpsInstance": "mps-instance-1",
  "deviceInfo": {
    "fwVersion": "16.1.25",
    "fwBuild": "3347",
    "fwSku": "16392",
    "currentMode": "acm",
    "features": "KVM, SOL, IDER",
    "ipAddress": "1.2.3.4"
  },
  "username": "admin",
  "useTLS": true,
  "allowSelfSigned": true,
  "tenantId": ""
}
HTTP Response Code: 200
```

**Verify Success:**

- HTTP Response Code should be **200** (OK)
- Response contains a `guid` field (unique device identifier)
- `connectionStatus` is `true` (device is connected)
- `deviceInfo` shows firmware version and current mode (ccm or acm)
- Device appears in the console's device list

**Common Issues:**

- **HTTP 400** "Device already exists": Device with this hostname is already registered
- **Connection failed**: Verify device is network accessible and AMT credentials are correct
- **TLS errors**: Set `allowSelfSigned` to `true` for devices with self-signed certificates

#### List All Devices

**Purpose:** Retrieve a list of all devices registered in the console.

```bash
curl -sk -w "\nHTTP Response Code: %{http_code}\n" \
  "https://$HTTP_HOST:$HTTP_PORT/api/v1/devices" \
  -H "Authorization: Bearer $JWT_TOKEN"
```

**Expected Response:**

```json
[
  {
    "guid": "4c4c4544-004a-3510-8047-b8c04f563432",
    "hostname": "1.2.3.4",
    "friendlyName": "Conference Room Device",
    "connectionStatus": true,
    "mpsInstance": "mps-instance-1"
  }
]
HTTP Response Code: 200
```

#### Get Specific Device Details

**Purpose:** Retrieve detailed information about a specific device.

**Configure Device GUID:**

```bash
export DEVICE_GUID=<device-guid>  # GUID from device list or add response
```

**Get Device:**

```bash
curl -sk -w "\nHTTP Response Code: %{http_code}\n" \
  "https://$HTTP_HOST:$HTTP_PORT/api/v1/devices/$DEVICE_GUID" \
  -H "Authorization: Bearer $JWT_TOKEN"
```

**Expected Response:**

```json
{
  "guid": "4c4c4544-004a-3510-8047-b8c04f563432",
  "hostname": "1.2.3.4",
  "friendlyName": "Conference Room Device",
  "tags": [],
  "connectionStatus": true,
  "mpsInstance": "mps-instance-1",
  "deviceInfo": {
    "fwVersion": "16.1.25",
    "fwBuild": "3347",
    "fwSku": "16392",
    "currentMode": "acm",
    "features": "KVM, SOL, IDER",
    "ipAddress": "1.2.3.4",
    "lastConnected": "2025-12-07T10:30:00Z",
    "lastSeen": "2025-12-07T10:30:00Z"
  },
  "username": "admin",
  "useTLS": true,
  "allowSelfSigned": true,
  "tenantId": ""
}
HTTP Response Code: 200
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

#### Get Service Root

**Description:** Retrieve the Redfish service root document.

**Requires Authentication:** No

This command displays the service root with available API endpoints and service information.

```bash
redfishtool -r <http_host>:<http_port> -S Always root
```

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

- ✓ Response has `@odata.context`, `@odata.id`, `@odata.type`
- ✓ Contains links to Systems collections
- ✓ Header `OData-Version: 4.0` is present
- ✓ `RedfishVersion` is `1.19.0`
- ✓ `Vendor` is `Device Management Toolkit`
- ✓ `UUID` is a valid GUID and would the same on subsequent requests

#### Get OData Service Document

**Description:** Retrieve the OData service document that describes available entity sets.

**Requires Authentication:** No

```bash
redfishtool -r <http_host>:<http_port> -S Always odata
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

- ✓ Response contains `value` array
- ✓ Entity sets are listed with `name`, `kind`, and `url`

#### Get Metadata Document

**Description:** Retrieve the Redfish metadata document in XML format (OData CSDL schema).

**Requires Authentication:** No

```bash
redfishtool -r <http_host>:<http_port> -S Always metadata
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

- ✓ Content-Type is `application/xml` or `text/xml`
- ✓ Valid XML structure with `<edmx:Edmx>` root element
- ✓ Contains schema definitions for Redfish resources

#### Get Systems Collection

**Description:** Retrieve the collection of computer systems managed by the console.

**Requires Authentication:** Yes

This displays all systems managed by the DMT Console.

```bash
redfishtool -r <http_host>:<http_port> -u <admin-user-name> -p <admin-user-password> -S Always Systems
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

- ✓ Response contains `Members` array
- ✓ `Members@odata.count` matches number of devices
- ✓ Each member has `@odata.id` link

#### Get Specific System Details

**Description:** Retrieve detailed information about a specific computer system.

**Requires Authentication:** Yes

Replace `<system-id>` with the actual system identifier (e.g., device GUID).

```bash
redfishtool -r <http_host>:<http_port> -u <admin-user-name> -p <admin-user-password> -S Always Systems -I <device-guid>
```

**Reference Successful Response:**

```json
{
  "@odata.context": "/redfish/v1/$metadata#ComputerSystem.ComputerSystem",
  "@odata.id": "/redfish/v1/Systems/device-guid-12345",
  "@odata.type": "#ComputerSystem.v1_0_0.ComputerSystem",
  "Actions": {
    "#ComputerSystem.Reset": {
      "target": "/redfish/v1/Systems/device-guid-12345/Actions/ComputerSystem.Reset"
      "title": "Reset"
    }
  },
  "BiosVersion": "1.2.3",
  "HostName": "test-host",
  "Id": "device-guid-12345",
  "Manufacturer": "Intel Corporation",
  "Model": "NUC14RVH-B",
  "Name": "device-guid-12345",
  "PowerState": "On",
  "SerialNumber": "SN1234567890",
  "SystemType": "Physical",
}
```

**What to verify:**

- ✓ Response contains system properties ( BiosVersion, Id, Name, PowerState, etc.)
- ✓ `Actions` object contains available operations

#### Perform Power Actions

**Description:** Perform power control operations on a computer system.

**Requires Authentication:** Yes

**Supported Reset Types:**

- `On` - Power on the system
- `ForceOff` - Immediate power off (non-graceful)
- `ForceRestart` - Immediate restart (non-graceful)
- `PowerCycle` - Power cycle (off then on)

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

**PowerCycle:**

```bash
redfishtool -r <http_host>:<http_port> -u <admin-user-name> -p <admin-user-password> -S Always Systems -I <device-guid> reset PowerCycle
```

#### Get System Power State

**Description:** Check the current power state of a specific system.

**Requires Authentication:** Yes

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

## Using the Redfish API through curl commands

## Authentication

Most Redfish endpoints require Basic Authentication. Use the credentials as provided during the console execution:

**Linux/macOS:**

```bash
# Using curl with Basic Auth
curl -sk -u <admin-user-name>:<admin-password> https://<http_host>:<http_port>/redfish/v1/Systems
```

**Windows (Command Prompt):**

```bash
# Using curl with Basic Auth
curl.exe -sk -u <admin-user-name>:<admin-password> https://<http_host>:<http_port>/redfish/v1/Systems

# Note: Use 'curl.exe' to ensure Windows native curl is used instead of PowerShell alias
```

**Public endpoints (no authentication required):**

- `/redfish/v1/` - Service root
- `/redfish/v1/odata` - OData service document
- `/redfish/v1/$metadata` - Metadata document

## Testing Redfish Endpoints

The following table provides curl commands for common Redfish API operations. For detailed response examples and verification steps, refer to the corresponding sections in [Redfish Tool Examples](#redfish-tool-examples).

**Note for Windows users:** Use `curl.exe` instead of `curl` to ensure the native curl executable is used, as PowerShell has a `curl` alias for `Invoke-WebRequest`.

| Scenario | Curl Command | Reference |
|----------|--------------|-----------|
| **Get Service Root**<br/>Retrieve the Redfish service root document | `curl -sk https://<http_host>:<http_port>/redfish/v1/ \| jq` | See [Get Service Root](#get-service-root) for response format and verification steps |
| **Get OData Service Document**<br/>Retrieve the OData service document | `curl -sk https://<http_host>:<http_port>/redfish/v1/odata \| jq` | See [Get OData Service Document](#get-odata-service-document) for response format and verification steps |
| **Get Metadata Document**<br/>Retrieve the Redfish metadata document in XML format | `curl -sk https://<http_host>:<http_port>/redfish/v1/\$metadata` | See [Get Metadata Document](#get-metadata-document) for response format and verification steps |
| **Get Systems Collection**<br/>Retrieve all computer systems<br/>*Requires Authentication* | `curl -sk -u <admin-user-name>:<admin-password> https://<http_host>:<http_port>/redfish/v1/Systems \| jq` | See [Get Systems Collection](#get-systems-collection) for response format and verification steps |
| **Get Specific System Details**<br/>Retrieve detailed information about a specific system<br/>*Requires Authentication* | `curl -sk -u <admin-user-name>:<admin-password> https://<http_host>:<http_port>/redfish/v1/Systems/<system-id> \| jq` | See [Get Specific System Details](#get-specific-system-details) for response format and verification steps |
| **Power On**<br/>Power on a system<br/>*Requires Authentication* | `curl -sk -X POST -u <admin-user-name>:<admin-password> -H "Content-Type: application/json" -d '{"ResetType": "On"}' https://<http_host>:<http_port>/redfish/v1/Systems/<system-id>/Actions/ComputerSystem.Reset` | See [Perform Power Actions](#perform-power-actions) for details on all power operations |
| **Force Off**<br/>Immediate power off (non-graceful)<br/>*Requires Authentication* | `curl -sk -X POST -u <admin-user-name>:<admin-password> -H "Content-Type: application/json" -d '{"ResetType": "ForceOff"}' https://<http_host>:<http_port>/redfish/v1/Systems/<system-id>/Actions/ComputerSystem.Reset` | See [Perform Power Actions](#perform-power-actions) for details on all power operations |
| **Force Restart**<br/>Immediate restart (non-graceful)<br/>*Requires Authentication* | `curl -sk -X POST -u <admin-user-name>:<admin-password> -H "Content-Type: application/json" -d '{"ResetType": "ForceRestart"}' https://<http_host>:<http_port>/redfish/v1/Systems/<system-id>/Actions/ComputerSystem.Reset` | See [Perform Power Actions](#perform-power-actions) for details on all power operations |
| **Power Cycle**<br/>Power cycle (off then on)<br/>*Requires Authentication* | `curl -sk -X POST -u <admin-user-name>:<admin-password> -H "Content-Type: application/json" -d '{"ResetType": "PowerCycle"}' https://<http_host>:<http_port>/redfish/v1/Systems/<system-id>/Actions/ComputerSystem.Reset` | See [Perform Power Actions](#perform-power-actions) for details on all power operations |
| **Get System Power State**<br/>Check current power state<br/>*Requires Authentication* | `curl -sk -u <admin-user-name>:<admin-password> https://<http_host>:<http_port>/redfish/v1/Systems/<system-id> \| jq .PowerState` | See [Get System Power State](#get-system-power-state) for details |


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

## Port Conflicts

If port is already in use:

**Linux:**

```bash
# Find process using port ex:8181
lsof -ti:8181

# Kill the process
lsof -ti:8181 | xargs -r kill -9

# Or use a different port
HTTP_PORT=9090 ./console

```

**Windows (Command Prompt):**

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

BASE_URL="https://localhost:8181"
CREDENTIALS="admin:password123"

echo "=== Redfish API Health Check ==="
echo ""

# Test service root
echo "1. Testing Service Root..."
curl -sk $BASE_URL/redfish/v1/ | jq '.Name'

# Test systems collection
echo "2. Testing Systems Collection..."
SYSTEM_COUNT=$(curl -sk -u $CREDENTIALS $BASE_URL/redfish/v1/Systems | jq '.["Members@odata.count"]')
echo "   Found $SYSTEM_COUNT systems"

# Test each system
echo "3. Testing Individual Systems..."
SYSTEMS=$(curl -sk -u $CREDENTIALS $BASE_URL/redfish/v1/Systems | jq -r '.Members[]."@odata.id"')

for system in $SYSTEMS; do
  echo "   - $system"
  POWER_STATE=$(curl -sk -u $CREDENTIALS "$BASE_URL$system" | jq -r '.PowerState')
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
