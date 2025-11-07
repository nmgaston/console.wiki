# Redfish SessionService Resource

## Table of Contents

- [Overview](#overview)
  - [References](#references)
- [Implementation Guidelines](#implementation-guidelines)
- [URIs - Supported](#uris---supported)
  - [Status Indicators](#status-indicators)
- [URIs - Not Supported](#uris---not-supported)
- [URIs - To be Analysed](#uris---to-be-analysed)
  - [GET /redfish/v1/SessionService - Session Service Root](#get-redfishv1sessionservice---session-service-root)
  - [GET /redfish/v1/SessionService/Sessions - Sessions Collection](#get-redfishv1sessionservicesessions---sessions-collection)
  - [POST /redfish/v1/SessionService/Sessions - Create Session](#post-redfishv1sessionservicesessions---create-session)
  - [GET /redfish/v1/SessionService/Sessions/{SessionId} - Individual Session](#get-redfishv1sessionservicesessionssessionid---individual-session)
  - [DELETE /redfish/v1/SessionService/Sessions/{SessionId} - Delete Session](#delete-redfishv1sessionservicesessionssessionid---delete-session)
  - [PATCH /redfish/v1/SessionService - Update Session Service Configuration](#patch-redfishv1sessionservice---update-session-service-configuration)
  - [GET /redfish/v1/SessionService/Sessions/{SessionId}/Oem - Session OEM Extensions](#get-redfishv1sessionservicesessionssessionidoem---session-oem-extensions)
  - [POST /redfish/v1/SessionService/Actions/SessionService.ClearSessions - Clear All Sessions](#post-redfishv1sessionserviceactionssessionserviceclearsessions---clear-all-sessions)
- [Property Support Summary](#property-support-summary)
  - [Properties with DMT Limitations](#properties-with-dmt-limitations)
  - [Properties Not Applicable for DMT](#properties-not-applicable-for-dmt)

## Overview

The SessionService resource provides session management capabilities for the DMT Console's Redfish implementation. This service-level resource handles authentication sessions, token management, and session lifecycle operations while maintaining compatibility with DMTF Redfish standards.

> **📋 PLANNING STATUS**: This document represents future planning for SessionService implementation in DMT Console. All endpoints and features described are currently in the analysis and design phase and are planned for future development.

**Endpoint Overview:**

- **SessionService** - Provides centralized session management and configuration
- **Session Creation and Management** - Handles Redfish session establishment and lifecycle
- **Authentication Token Handling** - Integrates JWT tokens with Redfish sessions
- **Session Timeout and Cleanup** - Manages automatic session expiration and resource cleanup
- **Concurrent Session Management** - Enforces session limits and resource allocation

### References

- **DMTF Redfish Specification**: [SessionService Schema](https://redfish.dmtf.org/schemas/v1/SessionService.json)
- **DMTF Session Schema**: [Session Schema](https://redfish.dmtf.org/schemas/v1/Session.json)
- **DMT Authentication**: Internal JWT-based authentication system
- **Session Management Standards**: DMTF Redfish session management guidelines

## Implementation Guidelines

The SessionService implementation must:

1. **DMT Integration**: Seamlessly integrate with DMT Console's existing JWT authentication system
2. **Standards Compliance**: Maintain full compatibility with DMTF Redfish SessionService standards
3. **Security**: Implement robust session security and token management
4. **Performance**: Provide efficient session management for high-concurrency scenarios
5. **Resource Management**: Manage session resources and enforce appropriate limits
6. **Monitoring**: Provide session activity monitoring and analytics capabilities

## URIs - Supported

### Status Indicators

- ✅ **Supported** - Fully implemented and tested
- 🚧 **In Progress** - Currently under development
- 📋 **Planned** - Scheduled for future implementation

*Note: All endpoints are currently in planning phase and will be implemented as part of the Redfish service expansion.*

## URIs - Not Supported

*This section will be populated with endpoints that are not supported in the current implementation.*

## URIs - To be Analysed

The following SessionService endpoints require analysis for AMT integration, based on DMTF Redfish Publications OpenAPI specification:

### GET /redfish/v1/SessionService - Session Service Root

**Status**: 📋 Planned

**Purpose**: Retrieve session service configuration

**AMT Integration**: Map to AMT session management capabilities

### GET /redfish/v1/SessionService/Sessions - Sessions Collection

**Status**: 📋 Planned

**Purpose**: Retrieve active session collection

**AMT Integration**: Map to AMT active sessions

### POST /redfish/v1/SessionService/Sessions - Create Session

**Status**: 📋 Planned

**Purpose**: Create new authentication session

**AMT Integration**: Establish AMT session with credentials

### GET /redfish/v1/SessionService/Sessions/{SessionId} - Individual Session

**Status**: 📋 Planned

**Purpose**: Retrieve individual session details

**AMT Integration**: Map to specific AMT session

### DELETE /redfish/v1/SessionService/Sessions/{SessionId} - Delete Session

**Status**: 📋 Planned

**Purpose**: Terminate authentication session

**AMT Integration**: Close AMT session

### PATCH /redfish/v1/SessionService - Update Session Service Configuration

**Status**: 📋 Planned

**Purpose**: Update session service settings

**AMT Integration**: Configure AMT session parameters

### GET /redfish/v1/SessionService/Sessions/{SessionId}/Oem - Session OEM Extensions

**Status**: 📋 Planned

**Purpose**: Retrieve OEM-specific session properties

**AMT Integration**: Access Intel AMT-specific session data

### POST /redfish/v1/SessionService/Actions/SessionService.ClearSessions - Clear All Sessions

**Status**: 📋 Planned

**Purpose**: Terminate all active sessions

**AMT Integration**: Clear all AMT sessions

## Property Support Summary

### Properties with DMT Limitations

*This section will be populated with properties that have limitations in the DMT Console context.*

### Properties Not Applicable for DMT

*This section will be populated with properties that are not applicable in the DMT Console environment.*
