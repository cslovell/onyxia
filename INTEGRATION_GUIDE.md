# Onyxia Helm Chart Launcher Integration Guide

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Launcher URL Structure & Parameters](#1-launcher-url-structure--parameters)
3. [Frontend Workflow](#2-frontend-workflow-user-facing)
4. [Backend API Endpoints](#3-backend-api-endpoints)
5. [Complete Workflow Diagram](#4-complete-workflow-diagram)
6. [Authentication & Authorization](#5-authentication--authorization)
7. [OIDC Token Flow Deep Dive](#6-oidc-token-flow-deep-dive)
8. [Helm Values Construction Guide](#7-helm-values-construction-guide)
9. [Event Streaming API](#8-event-streaming-api)
10. [Sample Code Examples](#9-sample-code-examples)
11. [Integration Approaches](#10-integration-approaches-for-external-systems)
12. [Error Handling & Edge Cases](#11-error-handling--edge-cases)

---

## Executive Summary

The Onyxia launcher provides a web-based interface for deploying Helm charts to Kubernetes. External systems can integrate by either:
1. **Deep-linking to the launcher UI** (pre-fill form, user clicks launch)
2. **Direct API calls** (programmatic service deployment)

**Base Installation**: https://datalab.officialstatistics.org
**API Base**: https://datalab.officialstatistics.org (same origin)
**Authentication**: OpenID Connect (Keycloak)

---

## 1. Launcher URL Structure & Parameters

### Base URL Pattern
```
https://datalab.officialstatistics.org/launcher/{catalogId}/{chartName}
```

### Required Path Parameters
- **`catalogId`**: The catalog identifier (e.g., "ide", "databases", "automation")
- **`chartName`**: The name of the Helm chart (e.g., "jupyter-python", "rstudio", "postgresql")

### Query Parameters

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `version` | string | Specific chart version to use | `version=2.3.23` |
| `name` | string | Friendly name for the service instance | `name=my-jupyter` |
| `shared` | boolean | Whether service is shared with project members | `shared=true` |
| `s3` | string | S3 configuration ID to use | `s3=region-9db23585` |
| `autoLaunch` | boolean | Auto-launch without showing form | `autoLaunch=true` |
| `helmValuesPatch` | array | Helm values to override (see below) | Special encoding |

### Helm Values Patch Encoding

The launcher uses a sophisticated encoding scheme for overriding Helm values via URL:

**Format**: `path.to.value=«encoded-string-value»` or `path.to.value=number|boolean|null|-`

**Encoding Rules** (source: `web/src/ui/pages/launcher/route.ts:40-94`):
- **Strings**: Wrapped in `«»` guillemets and URL-encoded: `«my-value»`
- **Numbers**: Direct value: `4000` or `3.14`
- **Booleans**: `true` or `false`
- **Null**: `null`
- **Undefined/Remove**: `-` (removes the key from final values)
- **Array indices**: `path[0]`, `path[1]`, etc.
- **Escaped dots**: Use `\.` for literal dots in keys

**Examples**:
```
# String value
service.name=«my-service»

# Number value
resources.limits.cpu=4000

# Boolean value
ingress.enabled=true

# Array index
env[0].name=«MY_VAR»
env[0].value=«my-value»

# Escaped dots in key names
my\.dotted\.key=«value»

# Undefined value (removes the key)
someKey=-
```

**Full Example URL**:
```
https://datalab.officialstatistics.org/launcher/ide/jupyter-python?
  name=jupyter-python&
  version=2.3.23&
  s3=region-9db23585&
  service.image.tag=«latest»&
  resources.limits.memory=«16Gi»&
  resources.limits.cpu=4000&
  autoLaunch=false
```

---

## 2. Frontend Workflow (User-Facing)

### Step-by-Step Process

**Implementation**: `web/src/ui/pages/launcher/Launcher.tsx:101-138`

1. **Initialization** (`launcher.initialize`)
   - Parses URL parameters
   - Fetches chart metadata from API
   - Resolves default values
   - Builds form schema from Helm values.yaml + JSON schema

2. **Form Display**
   - Dynamic form generation from JSON schema
   - User can modify Helm values
   - Real-time validation
   - Preview of configuration

3. **Launch Trigger**
   - User clicks "Launch" button (or auto-launch if `autoLaunch=true`)
   - Calls `launcher.launch()` thunk
   - Shows splash screen during deployment

4. **Deployment & Redirect**
   - API call to install Helm release
   - Polls until service is ready (2-minute timeout)
   - Redirects to "My Services" page with auto-open of new service

### Key Frontend Components

- **`web/src/ui/pages/launcher/route.ts`**: URL routing and parameter parsing
- **`web/src/core/usecases/launcher/thunks.ts:514-540`**: Launch logic
- **`web/src/core/adapters/onyxiaApi/onyxiaApi.ts:598-635`**: API client for helm install

---

## 3. Backend API Endpoints

### Authentication
**All API endpoints require:**
- **Authorization**: `Bearer {OIDC_ACCESS_TOKEN}`
- **Headers**:
  - `ONYXIA-REGION`: Region ID (e.g., "jakarta")
  - `ONYXIA-PROJECT`: Project/namespace ID (user or group project)

### Base URL
```
https://datalab.officialstatistics.org
```

### Endpoint: Launch Service

**`PUT /my-lab/app`**

Deploys a Helm chart to the user's namespace.

**Headers**:
```
Authorization: Bearer {access_token}
ONYXIA-REGION: jakarta
ONYXIA-PROJECT: user-john-doe
Content-Type: application/json
```

**Request Body** (source: `api/onyxia-model/src/main/java/fr/insee/onyxia/model/dto/CreateServiceDTO.java`):
```json
{
  "catalogId": "ide",
  "packageName": "jupyter-python",
  "packageVersion": "2.3.23",
  "name": "my-jupyter-abc123",
  "friendlyName": "My Jupyter Notebook",
  "share": false,
  "dryRun": false,
  "options": {
    "service": {
      "image": {
        "tag": "latest"
      }
    },
    "resources": {
      "limits": {
        "memory": "16Gi",
        "cpu": "4000m"
      }
    },
    "ingress": {
      "enabled": true
    }
  }
}
```

**Field Descriptions**:
- `catalogId`: Catalog containing the chart (default: "internal")
- `packageName`: **Required** - Helm chart name
- `packageVersion`: Chart version (uses latest stable if omitted)
- `name`: Helm release name (auto-generated if null)
- `friendlyName`: User-friendly display name
- `share`: If true, service visible to all namespace users
- `dryRun`: If true, validates without deploying (dry run mode)
- `options`: **Required** - Helm values object (equivalent to values.yaml)

**Response**: Array of deployment objects
```json
[
  {
    "releaseName": "my-jupyter-abc123",
    "status": "deployed",
    "namespace": "user-john-doe"
  }
]
```

**Implementation**: `api/onyxia-api/src/main/java/fr/insee/onyxia/api/controller/api/mylab/MyLabController.java:508-572`

**Polling for Readiness**: The frontend polls `GET /my-lab/app?serviceId={releaseName}` every second until it returns successfully (source: `web/src/core/adapters/onyxiaApi/onyxiaApi.ts:620-634`).

---

### Endpoint: List Services

**`GET /my-lab/services`**

Lists all deployed services in the user's namespace.

**Headers**:
```
Authorization: Bearer {access_token}
ONYXIA-REGION: jakarta
ONYXIA-PROJECT: user-john-doe
```

**Response**:
```json
{
  "apps": [
    {
      "id": "my-jupyter-abc123",
      "name": "my-jupyter-abc123",
      "friendlyName": "My Jupyter Notebook",
      "chart": "jupyter-python-2.3.23",
      "catalogId": "ide",
      "status": "deployed",
      "urls": ["https://jupyter-abc123.dev.officialstatistics.org"],
      "startedAt": 1699564800000,
      "namespace": "user-john-doe",
      "owner": "john.doe",
      "share": false,
      "suspendable": true,
      "suspended": false
    }
  ],
  "groups": []
}
```

**Implementation**: `api/onyxia-api/src/main/java/fr/insee/onyxia/api/controller/api/mylab/MyLabController.java:93-109`

---

### Endpoint: Get Service Details

**`GET /my-lab/app?serviceId={helmReleaseName}`**

Retrieves detailed information about a specific service.

**Headers**:
```
Authorization: Bearer {access_token}
ONYXIA-REGION: jakarta
ONYXIA-PROJECT: user-john-doe
```

**Query Parameters**:
- `serviceId`: Helm release name

**Response**:
```json
{
  "id": "my-jupyter-abc123",
  "name": "my-jupyter-abc123",
  "friendlyName": "My Jupyter Notebook",
  "chart": "jupyter-python-2.3.23",
  "catalogId": "ide",
  "status": "deployed",
  "urls": ["https://jupyter-abc123.dev.officialstatistics.org"],
  "env": {
    "s3": {
      "AWS_BUCKET_NAME": "datalab-142496269814-user-bucket",
      "AWS_S3_ENDPOINT": "s3.amazonaws.com"
    }
  },
  "tasks": [
    {
      "id": "my-jupyter-abc123-6c8f9d5b7-hx4tn",
      "status": "running",
      "containers": ["jupyter"]
    }
  ]
}
```

---

### Endpoint: Get Chart Schema

**`GET /my-lab/schemas/{catalogId}/charts/{chartName}/versions/{version}`**

Returns the JSON schema for chart configuration (used for form generation and validation).

**Headers**:
```
Authorization: Bearer {access_token}
ONYXIA-REGION: jakarta
```

**Response**: JSON Schema object
```json
{
  "$schema": "http://json-schema.org/schema#",
  "type": "object",
  "properties": {
    "service": {
      "type": "object",
      "properties": {
        "image": {
          "type": "object",
          "properties": {
            "tag": {
              "type": "string",
              "default": "latest"
            }
          }
        }
      }
    },
    "resources": {
      "type": "object",
      "properties": {
        "limits": {
          "type": "object",
          "properties": {
            "memory": {
              "type": "string",
              "pattern": "^[0-9]+[GM]i$",
              "default": "8Gi"
            },
            "cpu": {
              "type": "string",
              "pattern": "^[0-9]+m?$",
              "default": "2000m"
            }
          }
        }
      }
    }
  }
}
```

**Implementation**: `api/onyxia-api/src/main/java/fr/insee/onyxia/api/controller/api/mylab/MyLabController.java:166-181`

---

### Endpoint: Get Available Catalogs

**`GET /my-lab/catalogs`**

Returns catalogs available to the authenticated user (filtered by group memberships and restrictions).

**Headers**:
```
Authorization: Bearer {access_token}
ONYXIA-REGION: jakarta
```

**Response**:
```json
{
  "catalogs": [
    {
      "id": "ide",
      "name": {
        "en": "Development environments",
        "fr": "Environnements de développement"
      },
      "location": "https://inseefrlab.github.io/helm-charts-interactive-services",
      "description": "Interactive development environments",
      "status": "PROD",
      "catalog": {
        "latestPackages": {
          "jupyter-python": {
            "name": "jupyter-python",
            "version": "2.3.23",
            "description": "Python Jupyter notebook",
            "icon": "https://...",
            "home": "https://jupyter.org"
          }
        }
      },
      "highlightedCharts": ["jupyter-python", "rstudio", "vscode-python"],
      "visible": {
        "user": true,
        "project": true
      }
    }
  ]
}
```

**Implementation**: `api/onyxia-api/src/main/java/fr/insee/onyxia/api/controller/api/mylab/MyLabController.java:115-119`

---

### Endpoint: Delete Service

**`DELETE /my-lab/app?path={helmReleaseName}`**

Deletes an installed service.

**Headers**:
```
Authorization: Bearer {access_token}
ONYXIA-REGION: jakarta
ONYXIA-PROJECT: user-john-doe
```

**Query Parameters**:
- `path`: Helm release name to delete
- `bulk`: (optional) If true, deletes ALL services in namespace

**Response**:
```json
{
  "success": true,
  "releaseName": "my-jupyter-abc123"
}
```

---

### Endpoint: Suspend/Resume Service

**`POST /my-lab/app/suspend`**
**`POST /my-lab/app/resume`**

Suspends or resumes a service (sets `global.suspend` Helm value).

**Headers**:
```
Authorization: Bearer {access_token}
ONYXIA-REGION: jakarta
ONYXIA-PROJECT: user-john-doe
```

**Request Body**:
```json
{
  "serviceID": "my-jupyter-abc123"
}
```

**Implementation**: `api/onyxia-api/src/main/java/fr/insee/onyxia/api/controller/api/mylab/MyLabController.java:243-327`

---

## 4. Complete Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│ External System (Your Application)                              │
└────────────┬────────────────────────────────────────────────────┘
             │
             │ Option 1: Deep Link
             ├──────────────────────────────────────────────────┐
             │                                                  │
             │  URL: /launcher/ide/jupyter-python?              │
             │       version=2.3.23&                            │
             │       name=my-jupyter&                           │
             │       resources.limits.memory=«16Gi»&            │
             │       autoLaunch=false                           │
             │                                                  │
             ▼                                                  │
┌─────────────────────────────────────────────────────────────┐  │
│ Onyxia Web UI (React/TypeScript)                            │  │
│                                                              │  │
│  ┌───────────────────────────────────────────────────────┐  │  │
│  │ 1. Parse URL Parameters (route.ts)                    │  │  │
│  │    - catalogId, chartName, version, helmValuesPatch   │  │  │
│  └───────────────────────────────────────────────────────┘  │  │
│             │                                                │  │
│  ┌───────────────────────────────────────────────────────┐  │  │
│  │ 2. Initialize Launcher (thunks.ts:initialize)         │  │  │
│  │    - Fetch chart metadata via API                     │  │  │
│  │    - Load JSON schema for form                        │  │  │
│  │    - Compute xOnyxiaContext (user, s3, vault, k8s)   │  │  │
│  │    - Merge default values + URL overrides            │  │  │
│  └───────────────────────────────────────────────────────┘  │  │
│             │                                                │  │
│  ┌───────────────────────────────────────────────────────┐  │  │
│  │ 3. Render Form (Launcher.tsx)                         │  │  │
│  │    - Dynamic form fields from schema                  │  │  │
│  │    - Pre-filled with URL parameters                   │  │  │
│  │    - User can modify values                           │  │  │
│  │    - Real-time validation                             │  │  │
│  └───────────────────────────────────────────────────────┘  │  │
│             │                                                │  │
│             │ User clicks "Launch"                           │  │
│             │ (or auto-launch if autoLaunch=true)            │  │
│             ▼                                                │  │
└─────────────────────────────────────────────────────────────┘  │
             │                                                   │
             │ Option 2: Direct API Call ◄────────────────────────┘
             │
             │  PUT /my-lab/app
             │  Headers:
             │    Authorization: Bearer {token}
             │    ONYXIA-REGION: jakarta
             │    ONYXIA-PROJECT: user-john-doe
             │  Body: CreateServiceDTO (JSON)
             │
             ▼
┌──────────────────────────────────────────────────────────────┐
│ Onyxia API (Spring Boot/Java)                                │
│                                                               │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ 4. Authenticate & Authorize                            │  │
│  │    - Verify OIDC token (JWT signature validation)      │  │
│  │    - Extract user info and groups from token           │  │
│  │    - Check user permissions for catalog/namespace      │  │
│  └────────────────────────────────────────────────────────┘  │
│             │                                                 │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ 5. Validate Request (MyLabController.java:517-555)    │  │
│  │    - Fetch catalog and chart metadata                  │  │
│  │    - Validate options against JSON schema              │  │
│  │    - Check chart version exists                        │  │
│  │    - Verify user has access to catalog                 │  │
│  └────────────────────────────────────────────────────────┘  │
│             │                                                 │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ 6. Install Helm Chart (HelmAppsService.java:96-100)   │  │
│  │    - Generate unique release name (if not provided)    │  │
│  │    - Inject xOnyxiaContext into values                 │  │
│  │    - Call Helm install via HelmInstallService          │  │
│  │    - Store metadata in Kubernetes secret               │  │
│  │    - Create Onyxia tracking secret                     │  │
│  │    - Publish InstallServiceEvent                       │  │
│  └────────────────────────────────────────────────────────┘  │
│             │                                                 │
└──────────────────────────────────────────────────────────────┘
             │
             ▼
┌──────────────────────────────────────────────────────────────┐
│ Kubernetes Cluster                                            │
│                                                               │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ 7. Deploy Resources                                    │  │
│  │    - Pods, Services, Ingresses, ConfigMaps, etc.       │  │
│  │    - Apply resource quotas                             │  │
│  │    - Configure networking & ingress                    │  │
│  │    - Execute init containers                           │  │
│  └────────────────────────────────────────────────────────┘  │
│             │                                                 │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ 8. Service Becomes Ready                               │  │
│  │    - Pods running                                       │  │
│  │    - Health checks passing                             │  │
│  │    - URLs accessible via Ingress                       │  │
│  │    - Events generated (see Event Streaming)            │  │
│  └────────────────────────────────────────────────────────┘  │
│             │                                                 │
└──────────────────────────────────────────────────────────────┘
             │
             ▼
┌──────────────────────────────────────────────────────────────┐
│ User Redirect (Option 1) / API Response (Option 2)           │
│                                                               │
│  - Web UI: Redirects to /my-services?autoOpen={releaseName}  │
│  - API: Returns deployment info, polls until ready            │
└──────────────────────────────────────────────────────────────┘
```

---

## 5. Authentication & Authorization

### OIDC Configuration
The system uses OpenID Connect (Keycloak) as configured in the deployment:
- **Issuer**: `https://id.officialstatistics.org/realms/ungp`
- **Client ID**: `datalab`
- **Username Claim**: `url_safe_handle`
- **Groups Claim**: `onyxia_groups`

### Token Requirements
- **Type**: JWT Bearer token
- **Location**: `Authorization: Bearer {token}` header
- **Expiration**: Tokens typically expire after 30 minutes (configurable in Keycloak)
- **Refresh**: Use refresh token to obtain new access token

### Access Control

#### Catalog Restrictions
Based on user groups (`onyxia_groups` claim). Example from CLAUDE.md:
```yaml
restrictions:
  - userAttribute:
      key: "groups"
      matches: "grp_onyxia-beta-testers|grp_onyxia-admins"
```

Users must have at least one matching group to access the catalog.

#### Namespace Isolation
- **User Namespace**: `user-{username}` (automatic)
- **Project Namespace**: `project-{projectId}` (for group projects)
- Users can only deploy to namespaces they have access to
- The `ONYXIA-PROJECT` header determines target namespace

#### Resource Quotas
Example quotas from CLAUDE.md:
```yaml
quotas:
  user:
    limits.cpu: "16000m"
    limits.memory: "64Gi"
    limits.ephemeral-storage: "200Gi"
    limits.nvidia.com/gpu: 0
    persistentvolumeclaims: 40
    pods: 599
```

---

## 6. OIDC Token Flow Deep Dive

### Token Acquisition Methods

#### Method 1: Authorization Code Flow (Recommended for Web Apps)

This is the standard OAuth 2.0 flow for web applications with user login.

**Flow Diagram**:
```
┌─────────────┐                                  ┌──────────────┐
│   Browser   │                                  │  Keycloak    │
│ (Your App)  │                                  │   (OIDC)     │
└──────┬──────┘                                  └───────┬──────┘
       │                                                 │
       │ 1. Redirect to authorize URL                   │
       ├────────────────────────────────────────────────>│
       │   GET /realms/ungp/protocol/openid-connect/    │
       │       authorize?                                │
       │         client_id=datalab&                      │
       │         redirect_uri=https://yourapp.com/cb&    │
       │         response_type=code&                     │
       │         scope=openid profile email              │
       │                                                 │
       │ 2. User logs in (if not already)                │
       │<────────────────────────────────────────────────┤
       │                                                 │
       │ 3. Redirect back with code                      │
       │<────────────────────────────────────────────────┤
       │   https://yourapp.com/cb?code=abc123            │
       │                                                 │
       │ 4. Exchange code for tokens                     │
       ├────────────────────────────────────────────────>│
       │   POST /realms/ungp/protocol/openid-connect/    │
       │        token                                    │
       │   Body:                                         │
       │     grant_type=authorization_code               │
       │     code=abc123                                 │
       │     redirect_uri=https://yourapp.com/cb         │
       │     client_id=datalab                           │
       │     client_secret={if confidential}             │
       │                                                 │
       │ 5. Receive tokens                               │
       │<────────────────────────────────────────────────┤
       │   {                                             │
       │     "access_token": "eyJhbG...",                │
       │     "token_type": "Bearer",                     │
       │     "expires_in": 1800,                         │
       │     "refresh_token": "eyJhbG...",               │
       │     "id_token": "eyJhbG..."                     │
       │   }                                             │
       │                                                 │
```

**Sample Implementation (Vanilla JavaScript)**:

```javascript
// OIDC Configuration
const OIDC_CONFIG = {
  issuer: 'https://id.officialstatistics.org/realms/ungp',
  clientId: 'datalab',
  redirectUri: 'https://yourapp.com/callback',
  scope: 'openid profile email'
};

// Step 1: Initiate login
function initiateLogin() {
  const authUrl = new URL(`${OIDC_CONFIG.issuer}/protocol/openid-connect/auth`);

  // Generate random state for CSRF protection
  const state = generateRandomString(32);
  sessionStorage.setItem('oidc_state', state);

  // Optional: PKCE (Proof Key for Code Exchange) for added security
  const codeVerifier = generateRandomString(64);
  sessionStorage.setItem('oidc_code_verifier', codeVerifier);
  const codeChallenge = await generateCodeChallenge(codeVerifier);

  authUrl.searchParams.set('client_id', OIDC_CONFIG.clientId);
  authUrl.searchParams.set('redirect_uri', OIDC_CONFIG.redirectUri);
  authUrl.searchParams.set('response_type', 'code');
  authUrl.searchParams.set('scope', OIDC_CONFIG.scope);
  authUrl.searchParams.set('state', state);
  authUrl.searchParams.set('code_challenge', codeChallenge);
  authUrl.searchParams.set('code_challenge_method', 'S256');

  // Redirect to Keycloak
  window.location.href = authUrl.toString();
}

// Step 2: Handle callback
async function handleCallback() {
  const urlParams = new URLSearchParams(window.location.search);
  const code = urlParams.get('code');
  const state = urlParams.get('state');

  // Verify state to prevent CSRF
  const savedState = sessionStorage.getItem('oidc_state');
  if (state !== savedState) {
    throw new Error('Invalid state parameter');
  }

  // Exchange code for tokens
  const codeVerifier = sessionStorage.getItem('oidc_code_verifier');
  const tokens = await exchangeCodeForTokens(code, codeVerifier);

  // Store tokens securely
  sessionStorage.setItem('access_token', tokens.access_token);
  sessionStorage.setItem('refresh_token', tokens.refresh_token);
  sessionStorage.setItem('id_token', tokens.id_token);

  // Clean up
  sessionStorage.removeItem('oidc_state');
  sessionStorage.removeItem('oidc_code_verifier');

  return tokens;
}

// Exchange authorization code for tokens
async function exchangeCodeForTokens(code, codeVerifier) {
  const tokenUrl = `${OIDC_CONFIG.issuer}/protocol/openid-connect/token`;

  const body = new URLSearchParams({
    grant_type: 'authorization_code',
    code: code,
    redirect_uri: OIDC_CONFIG.redirectUri,
    client_id: OIDC_CONFIG.clientId,
    code_verifier: codeVerifier
  });

  const response = await fetch(tokenUrl, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded'
    },
    body: body
  });

  if (!response.ok) {
    throw new Error(`Token exchange failed: ${response.statusText}`);
  }

  return await response.json();
}

// Helper: Generate random string
function generateRandomString(length) {
  const array = new Uint8Array(length);
  crypto.getRandomValues(array);
  return Array.from(array, byte => byte.toString(16).padStart(2, '0')).join('');
}

// Helper: Generate PKCE code challenge
async function generateCodeChallenge(codeVerifier) {
  const encoder = new TextEncoder();
  const data = encoder.encode(codeVerifier);
  const digest = await crypto.subtle.digest('SHA-256', data);
  return base64UrlEncode(digest);
}

function base64UrlEncode(buffer) {
  const base64 = btoa(String.fromCharCode(...new Uint8Array(buffer)));
  return base64.replace(/\+/g, '-').replace(/\//g, '_').replace(/=/g, '');
}
```

---

#### Method 2: Resource Owner Password Credentials (For Backend Services)

**⚠️ WARNING**: Only use this for trusted server-side applications. Never use in browser/mobile apps.

```javascript
async function getTokenWithPassword(username, password) {
  const tokenUrl = `${OIDC_CONFIG.issuer}/protocol/openid-connect/token`;

  const body = new URLSearchParams({
    grant_type: 'password',
    client_id: OIDC_CONFIG.clientId,
    username: username,
    password: password,
    scope: 'openid profile email'
  });

  const response = await fetch(tokenUrl, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded'
    },
    body: body
  });

  if (!response.ok) {
    throw new Error(`Token request failed: ${response.statusText}`);
  }

  return await response.json();
}
```

---

#### Method 3: Client Credentials Flow (For Service-to-Service)

For machine-to-machine communication without user context.

```javascript
async function getTokenWithClientCredentials(clientId, clientSecret) {
  const tokenUrl = `${OIDC_CONFIG.issuer}/protocol/openid-connect/token`;

  const body = new URLSearchParams({
    grant_type: 'client_credentials',
    client_id: clientId,
    client_secret: clientSecret,
    scope: 'openid'
  });

  const response = await fetch(tokenUrl, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded'
    },
    body: body
  });

  if (!response.ok) {
    throw new Error(`Token request failed: ${response.statusText}`);
  }

  return await response.json();
}
```

---

### Token Refresh Flow

Access tokens expire (typically 30 minutes). Use refresh tokens to get new access tokens without re-authenticating.

```javascript
async function refreshAccessToken(refreshToken) {
  const tokenUrl = `${OIDC_CONFIG.issuer}/protocol/openid-connect/token`;

  const body = new URLSearchParams({
    grant_type: 'refresh_token',
    refresh_token: refreshToken,
    client_id: OIDC_CONFIG.clientId
  });

  const response = await fetch(tokenUrl, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded'
    },
    body: body
  });

  if (!response.ok) {
    // Refresh token expired or invalid - need to re-authenticate
    throw new Error('Refresh token expired');
  }

  const tokens = await response.json();

  // Update stored tokens
  sessionStorage.setItem('access_token', tokens.access_token);
  if (tokens.refresh_token) {
    sessionStorage.setItem('refresh_token', tokens.refresh_token);
  }

  return tokens;
}

// Auto-refresh wrapper
async function getValidAccessToken() {
  let accessToken = sessionStorage.getItem('access_token');

  // Check if token is expired
  if (isTokenExpired(accessToken)) {
    const refreshToken = sessionStorage.getItem('refresh_token');
    if (!refreshToken) {
      throw new Error('No refresh token available');
    }

    const tokens = await refreshAccessToken(refreshToken);
    accessToken = tokens.access_token;
  }

  return accessToken;
}

function isTokenExpired(token) {
  if (!token) return true;

  try {
    const payload = JSON.parse(atob(token.split('.')[1]));
    const expirationTime = payload.exp * 1000; // Convert to milliseconds
    const currentTime = Date.now();

    // Add 5-minute buffer to refresh before actual expiration
    return currentTime >= (expirationTime - 5 * 60 * 1000);
  } catch (e) {
    return true;
  }
}
```

---

### Token Introspection & User Info

Extract user information from tokens:

```javascript
// Decode JWT (without verification - use only for display purposes)
function decodeToken(token) {
  try {
    const payload = JSON.parse(atob(token.split('.')[1]));
    return payload;
  } catch (e) {
    throw new Error('Invalid token format');
  }
}

// Get user info from ID token
function getUserInfoFromIdToken(idToken) {
  const payload = decodeToken(idToken);
  return {
    username: payload.url_safe_handle || payload.preferred_username,
    email: payload.email,
    name: payload.name,
    groups: payload.onyxia_groups || [],
    sub: payload.sub
  };
}

// Fetch user info from userinfo endpoint
async function getUserInfoFromEndpoint(accessToken) {
  const userInfoUrl = `${OIDC_CONFIG.issuer}/protocol/openid-connect/userinfo`;

  const response = await fetch(userInfoUrl, {
    headers: {
      'Authorization': `Bearer ${accessToken}`
    }
  });

  if (!response.ok) {
    throw new Error(`UserInfo request failed: ${response.statusText}`);
  }

  return await response.json();
}
```

---

## 7. Helm Values Construction Guide

### Understanding Helm Values Structure

Helm values follow a hierarchical YAML structure that gets merged with chart defaults. The Onyxia API accepts these as nested JSON objects.

**Example Chart Structure**:
```yaml
# values.yaml (defaults from chart)
service:
  name: jupyter
  type: ClusterIP
  port: 8888

resources:
  limits:
    memory: "8Gi"
    cpu: "2000m"
  requests:
    memory: "4Gi"
    cpu: "1000m"

ingress:
  enabled: true
  hostname: ""
  tls: true

security:
  allowlist:
    enabled: true
    ip: "0.0.0.0/0"
```

### Building Values Programmatically

#### Basic Example
```javascript
function buildJupyterValues(config) {
  return {
    service: {
      name: config.serviceName || 'jupyter',
      type: 'ClusterIP',
      port: 8888
    },
    resources: {
      limits: {
        memory: config.memory || '8Gi',
        cpu: config.cpu || '2000m'
      },
      requests: {
        memory: config.memory || '8Gi',
        cpu: config.cpu || '2000m'
      }
    },
    ingress: {
      enabled: true,
      hostname: config.hostname || '',
      tls: true
    },
    security: {
      allowlist: {
        enabled: config.ipRestriction !== undefined,
        ip: config.ipRestriction || '0.0.0.0/0'
      }
    }
  };
}

// Usage
const values = buildJupyterValues({
  serviceName: 'my-jupyter',
  memory: '16Gi',
  cpu: '4000m',
  hostname: 'jupyter-abc123.dev.officialstatistics.org',
  ipRestriction: '203.0.113.0/24'
});
```

---

#### Advanced: Dynamic Values with Templates

Many charts support dynamic values using Onyxia's `xOnyxia` context:

```javascript
function buildValuesWithOnyxiaContext(config) {
  return {
    service: {
      name: config.serviceName,
      // Use Onyxia templating (resolved server-side)
      image: {
        repository: 'inseefrlab/jupyter-python',
        tag: config.imageTag || 'latest',
        pullPolicy: 'IfNotPresent'
      }
    },

    // Environment variables with Onyxia context
    environment: {
      user: '{{onyxia.user.idep}}',
      group: '{{onyxia.project.id}}',
      s3Bucket: '{{onyxia.s3.AWS_BUCKET_NAME}}',
      vaultAddr: '{{onyxia.vault.VAULT_ADDR}}'
    },

    // S3 configuration (auto-injected by Onyxia)
    s3: {
      enabled: true,
      endpoint: '{{onyxia.s3.AWS_S3_ENDPOINT}}',
      defaultRegion: '{{onyxia.s3.AWS_DEFAULT_REGION}}',
      accessKeyId: '{{onyxia.s3.AWS_ACCESS_KEY_ID}}',
      secretAccessKey: '{{onyxia.s3.AWS_SECRET_ACCESS_KEY}}',
      sessionToken: '{{onyxia.s3.AWS_SESSION_TOKEN}}'
    },

    // Ingress with automatic subdomain
    ingress: {
      enabled: true,
      hostname: `${config.serviceName}-{{onyxia.k8s.randomSubdomain}}.{{onyxia.k8s.domain}}`,
      ingressClassName: '{{onyxia.k8s.ingressClassName}}',
      tls: true
    },

    // Security context
    security: {
      allowlist: {
        enabled: config.ipRestriction !== undefined,
        ip: config.ipRestriction || '{{onyxia.user.ip}}'
      },
      networkPolicy: {
        enabled: true,
        from: '{{onyxia.region.from}}'
      },
      serviceAccount: {
        create: true,
        name: `${config.serviceName}-sa`
      }
    },

    // Kubernetes resources
    kubernetes: {
      tolerations: '{{onyxia.region.tolerations}}',
      nodeSelector: '{{onyxia.region.nodeSelector}}'
    },

    // Init script for customization
    init: {
      personalInit: config.initScript || '',
      personalInitArgs: config.initScriptArgs || '',
      regionInit: '{{onyxia.k8s.initScriptUrl}}'
    },

    // Storage
    persistence: {
      enabled: config.enablePersistence !== false,
      size: config.storageSize || '10Gi',
      storageClass: config.storageClass || ''
    }
  };
}
```

**Note on xOnyxia Templating**: The `{{onyxia.*}}` placeholders are resolved server-side by the Onyxia API based on user context. See `web/src/core/usecases/launcher/thunks.ts:617-779` for the complete context structure.

---

### Working with Arrays in Helm Values

Arrays require special handling:

```javascript
function buildValuesWithArrays(config) {
  return {
    // Environment variables as array
    env: [
      {
        name: 'USER',
        value: config.username
      },
      {
        name: 'AWS_BUCKET',
        value: config.s3Bucket
      },
      {
        name: 'JUPYTER_ENABLE_LAB',
        value: 'yes'
      }
    ],

    // Volume mounts
    volumeMounts: [
      {
        name: 'data',
        mountPath: '/home/jovyan/work'
      },
      {
        name: 's3-creds',
        mountPath: '/home/jovyan/.aws',
        readOnly: true
      }
    ],

    // Multiple ingress routes
    ingress: {
      enabled: true,
      routes: [
        {
          path: '/',
          serviceName: 'jupyter',
          servicePort: 8888
        },
        {
          path: '/vscode',
          serviceName: 'vscode',
          servicePort: 8080
        }
      ]
    }
  };
}
```

---

### Validation Before Sending

Always validate values against the chart's JSON schema:

```javascript
async function validateAndBuildValues(catalogId, chartName, chartVersion, userValues) {
  // 1. Fetch the JSON schema
  const schema = await fetchChartSchema(catalogId, chartName, chartVersion);

  if (!schema) {
    console.warn('No schema available for validation');
    return userValues;
  }

  // 2. Merge with defaults
  const defaultValues = await fetchDefaultValues(catalogId, chartName, chartVersion);
  const mergedValues = deepMerge(defaultValues, userValues);

  // 3. Validate against schema (basic validation)
  const errors = validateAgainstSchema(mergedValues, schema);

  if (errors.length > 0) {
    throw new Error(`Validation errors: ${JSON.stringify(errors)}`);
  }

  return mergedValues;
}

async function fetchChartSchema(catalogId, chartName, chartVersion) {
  const accessToken = await getValidAccessToken();
  const url = `https://datalab.officialstatistics.org/my-lab/schemas/${catalogId}/charts/${chartName}/versions/${chartVersion}`;

  const response = await fetch(url, {
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'ONYXIA-REGION': 'jakarta'
    }
  });

  if (!response.ok) return null;
  return await response.json();
}

// Simple schema validation (for production, use a library like ajv)
function validateAgainstSchema(values, schema) {
  const errors = [];

  function validate(value, schemaNode, path = '') {
    if (!schemaNode) return;

    if (schemaNode.type === 'object' && schemaNode.properties) {
      for (const [key, propSchema] of Object.entries(schemaNode.properties)) {
        const propPath = path ? `${path}.${key}` : key;

        if (schemaNode.required && schemaNode.required.includes(key) && !(key in value)) {
          errors.push(`Missing required field: ${propPath}`);
        }

        if (key in value) {
          validate(value[key], propSchema, propPath);
        }
      }
    } else if (schemaNode.type === 'string' && schemaNode.pattern) {
      const regex = new RegExp(schemaNode.pattern);
      if (!regex.test(value)) {
        errors.push(`Value at ${path} does not match pattern ${schemaNode.pattern}`);
      }
    }
  }

  validate(values, schema);
  return errors;
}

// Deep merge utility
function deepMerge(target, source) {
  const result = { ...target };

  for (const key in source) {
    if (source[key] instanceof Object && key in target) {
      result[key] = deepMerge(target[key], source[key]);
    } else {
      result[key] = source[key];
    }
  }

  return result;
}
```

---

### Common Values Patterns

#### Pattern 1: Resource Tiers
```javascript
const RESOURCE_TIERS = {
  small: {
    memory: '4Gi',
    cpu: '1000m'
  },
  medium: {
    memory: '8Gi',
    cpu: '2000m'
  },
  large: {
    memory: '16Gi',
    cpu: '4000m'
  },
  xlarge: {
    memory: '32Gi',
    cpu: '8000m'
  }
};

function applyResourceTier(values, tier) {
  const resources = RESOURCE_TIERS[tier] || RESOURCE_TIERS.medium;
  values.resources = {
    limits: resources,
    requests: resources
  };
  return values;
}
```

#### Pattern 2: Feature Flags
```javascript
function applyFeatureFlags(values, features) {
  if (features.gpu) {
    values.resources.limits['nvidia.com/gpu'] = features.gpuCount || 1;
    values.nodeSelector = {
      'nvidia.com/gpu': 'true'
    };
  }

  if (features.sharedStorage) {
    values.persistence.enabled = true;
    values.persistence.existingClaim = features.sharedStorageClaim;
  }

  if (features.privateNetwork) {
    values.security.networkPolicy.enabled = true;
    values.security.networkPolicy.ingress = [];
  }

  return values;
}
```

#### Pattern 3: Preset Configurations
```javascript
const PRESETS = {
  dataSciencePython: {
    service: {
      image: {
        repository: 'inseefrlab/jupyter-python',
        tag: 'latest'
      }
    },
    discovery: {
      mlflow: true,
      hive: true
    },
    init: {
      personalInit: 'pip install scikit-learn pandas numpy matplotlib seaborn'
    }
  },

  dataEngineeringSpark: {
    service: {
      image: {
        repository: 'inseefrlab/jupyter-pyspark',
        tag: 'latest'
      }
    },
    spark: {
      enabled: true,
      sparkui: {
        enabled: true
      }
    },
    discovery: {
      hive: true
    }
  },

  rStudio: {
    service: {
      image: {
        repository: 'inseefrlab/rstudio',
        tag: 'latest'
      }
    },
    init: {
      personalInit: 'install.packages(c("tidyverse", "ggplot2"))'
    }
  }
};

function applyPreset(presetName, customizations = {}) {
  const preset = PRESETS[presetName];
  if (!preset) {
    throw new Error(`Unknown preset: ${presetName}`);
  }

  return deepMerge(preset, customizations);
}
```

---

## 8. Event Streaming API

### Overview

The Event Streaming API provides real-time updates about Kubernetes events in the user's namespace using Server-Sent Events (SSE).

**Endpoint**: `GET /my-lab/events`

**Implementation**: `api/onyxia-api/src/main/java/fr/insee/onyxia/api/controller/api/mylab/MyLabController.java:382-413`

### Use Cases
- Monitor service deployment progress
- Debug pod startup issues
- Track resource scaling events
- Real-time alerts for errors/warnings

---

### Connection Setup

```javascript
class OnyxiaEventStream {
  constructor(accessToken, region, project) {
    this.accessToken = accessToken;
    this.region = region;
    this.project = project;
    this.eventSource = null;
    this.listeners = {
      connected: [],
      event: [],
      error: [],
      disconnected: []
    };
  }

  connect() {
    const url = new URL('https://datalab.officialstatistics.org/my-lab/events');

    // Note: EventSource doesn't support custom headers directly
    // You need to use a workaround or proxy
    this.eventSource = this.createAuthenticatedEventSource(url.toString());

    this.eventSource.onopen = () => {
      console.log('Event stream connected');
      this.emit('connected');
    };

    this.eventSource.onmessage = (e) => {
      try {
        const event = JSON.parse(e.data);
        this.handleEvent(event);
      } catch (err) {
        console.error('Failed to parse event:', err);
      }
    };

    this.eventSource.onerror = (err) => {
      console.error('Event stream error:', err);
      this.emit('error', err);

      // Auto-reconnect after 5 seconds
      setTimeout(() => {
        if (this.eventSource.readyState === EventSource.CLOSED) {
          this.connect();
        }
      }, 5000);
    };
  }

  // Workaround for EventSource authentication
  createAuthenticatedEventSource(url) {
    // Option 1: Use fetch with streaming
    return this.createEventSourceWithFetch(url);

    // Option 2: Pass token in URL (less secure, but works)
    // return new EventSource(`${url}?token=${this.accessToken}`);
  }

  createEventSourceWithFetch(url) {
    const controller = new AbortController();

    fetch(url, {
      headers: {
        'Authorization': `Bearer ${this.accessToken}`,
        'ONYXIA-REGION': this.region,
        'ONYXIA-PROJECT': this.project,
        'Accept': 'text/event-stream'
      },
      signal: controller.signal
    })
    .then(response => {
      const reader = response.body.getReader();
      const decoder = new TextDecoder();
      let buffer = '';

      const readStream = () => {
        reader.read().then(({ done, value }) => {
          if (done) {
            this.emit('disconnected');
            return;
          }

          buffer += decoder.decode(value, { stream: true });
          const lines = buffer.split('\n');
          buffer = lines.pop(); // Keep incomplete line in buffer

          for (const line of lines) {
            if (line.startsWith('data: ')) {
              const data = line.substring(6);
              try {
                const event = JSON.parse(data);
                this.handleEvent(event);
              } catch (e) {
                console.error('Parse error:', e);
              }
            }
          }

          readStream();
        });
      };

      readStream();
    })
    .catch(err => {
      this.emit('error', err);
    });

    // Return a mock EventSource-like object
    return {
      close: () => controller.abort(),
      readyState: EventSource.CONNECTING,
      CONNECTING: EventSource.CONNECTING,
      OPEN: EventSource.OPEN,
      CLOSED: EventSource.CLOSED
    };
  }

  handleEvent(k8sEvent) {
    // Parse Kubernetes event
    const parsedEvent = {
      eventId: k8sEvent.metadata?.uid,
      timestamp: new Date(k8sEvent.lastTimestamp || k8sEvent.firstTimestamp).getTime(),
      type: k8sEvent.type, // Normal, Warning, Error
      reason: k8sEvent.reason,
      message: k8sEvent.message,
      source: k8sEvent.source?.component,
      involvedObject: {
        kind: k8sEvent.involvedObject?.kind,
        name: k8sEvent.involvedObject?.name,
        namespace: k8sEvent.involvedObject?.namespace
      },
      severity: this.mapTypeToSeverity(k8sEvent.type),
      originalEvent: k8sEvent
    };

    this.emit('event', parsedEvent);
  }

  mapTypeToSeverity(type) {
    const severityMap = {
      'Normal': 'info',
      'Warning': 'warning',
      'Error': 'error'
    };
    return severityMap[type] || 'info';
  }

  on(eventType, callback) {
    if (this.listeners[eventType]) {
      this.listeners[eventType].push(callback);
    }
  }

  off(eventType, callback) {
    if (this.listeners[eventType]) {
      this.listeners[eventType] = this.listeners[eventType].filter(cb => cb !== callback);
    }
  }

  emit(eventType, data) {
    if (this.listeners[eventType]) {
      this.listeners[eventType].forEach(callback => callback(data));
    }
  }

  disconnect() {
    if (this.eventSource) {
      this.eventSource.close();
      this.eventSource = null;
    }
  }
}
```

---

### Usage Example

```javascript
// Initialize event stream
const accessToken = await getValidAccessToken();
const eventStream = new OnyxiaEventStream(
  accessToken,
  'jakarta',
  'user-john-doe'
);

// Listen for events
eventStream.on('connected', () => {
  console.log('Connected to event stream');
});

eventStream.on('event', (event) => {
  console.log(`[${event.severity.toUpperCase()}] ${event.message}`);

  // Filter for specific service
  if (event.involvedObject.name.includes('my-jupyter')) {
    handleServiceEvent(event);
  }
});

eventStream.on('error', (error) => {
  console.error('Stream error:', error);
});

// Connect
eventStream.connect();

// Later: disconnect
// eventStream.disconnect();
```

---

### Event Types & Reasons

Common Kubernetes event reasons you might see:

| Reason | Type | Description |
|--------|------|-------------|
| `Scheduled` | Normal | Pod has been assigned to a node |
| `Pulling` | Normal | Pulling container image |
| `Pulled` | Normal | Container image pulled successfully |
| `Created` | Normal | Container created |
| `Started` | Normal | Container started |
| `Failed` | Warning | Container failed to start |
| `BackOff` | Warning | Back-off restarting failed container |
| `Unhealthy` | Warning | Health check failed |
| `FailedScheduling` | Warning | Pod cannot be scheduled (resources) |
| `SuccessfulCreate` | Normal | Created pod successfully |
| `FailedCreate` | Warning | Failed to create pod |

---

### Filtering Events

```javascript
class EventFilter {
  constructor(eventStream) {
    this.eventStream = eventStream;
    this.filters = [];
  }

  // Filter by service name
  forService(serviceName) {
    this.filters.push(event =>
      event.involvedObject.name.includes(serviceName)
    );
    return this;
  }

  // Filter by severity
  withSeverity(...severities) {
    this.filters.push(event =>
      severities.includes(event.severity)
    );
    return this;
  }

  // Filter by resource type
  forResourceType(...types) {
    this.filters.push(event =>
      types.includes(event.involvedObject.kind)
    );
    return this;
  }

  // Filter by time window
  since(timestamp) {
    this.filters.push(event =>
      event.timestamp >= timestamp
    );
    return this;
  }

  // Apply filters and listen
  on(callback) {
    this.eventStream.on('event', (event) => {
      if (this.filters.every(filter => filter(event))) {
        callback(event);
      }
    });
  }
}

// Usage
const filter = new EventFilter(eventStream);
filter
  .forService('my-jupyter')
  .withSeverity('warning', 'error')
  .forResourceType('Pod', 'Deployment')
  .on((event) => {
    console.error(`Problem with ${event.involvedObject.name}: ${event.message}`);
  });
```

---

### Deployment Progress Tracking

Use events to track service deployment:

```javascript
class DeploymentTracker {
  constructor(eventStream, serviceName) {
    this.eventStream = eventStream;
    this.serviceName = serviceName;
    this.stages = {
      scheduled: false,
      pulling: false,
      pulled: false,
      created: false,
      started: false,
      ready: false
    };
    this.errors = [];
  }

  track() {
    return new Promise((resolve, reject) => {
      const timeout = setTimeout(() => {
        reject(new Error('Deployment timeout after 5 minutes'));
      }, 5 * 60 * 1000);

      this.eventStream.on('event', (event) => {
        if (!event.involvedObject.name.includes(this.serviceName)) {
          return;
        }

        // Update stages
        switch (event.reason) {
          case 'Scheduled':
            this.stages.scheduled = true;
            this.onProgress('Scheduled on node');
            break;
          case 'Pulling':
            this.stages.pulling = true;
            this.onProgress('Pulling container image');
            break;
          case 'Pulled':
            this.stages.pulled = true;
            this.onProgress('Image pulled successfully');
            break;
          case 'Created':
            this.stages.created = true;
            this.onProgress('Container created');
            break;
          case 'Started':
            this.stages.started = true;
            this.onProgress('Container started');
            break;
        }

        // Check for errors
        if (event.severity === 'error' || event.severity === 'warning') {
          this.errors.push(event);

          if (event.reason === 'Failed' || event.reason === 'FailedScheduling') {
            clearTimeout(timeout);
            reject(new Error(`Deployment failed: ${event.message}`));
          }
        }

        // Check if fully ready (need to verify via API)
        if (this.stages.started) {
          this.checkIfReady().then(isReady => {
            if (isReady) {
              clearTimeout(timeout);
              resolve(this.stages);
            }
          });
        }
      });
    });
  }

  async checkIfReady() {
    try {
      const accessToken = await getValidAccessToken();
      const response = await fetch(
        `https://datalab.officialstatistics.org/my-lab/app?serviceId=${this.serviceName}`,
        {
          headers: {
            'Authorization': `Bearer ${accessToken}`,
            'ONYXIA-REGION': 'jakarta',
            'ONYXIA-PROJECT': 'user-john-doe'
          }
        }
      );

      if (!response.ok) return false;

      const service = await response.json();
      return service.status === 'deployed';
    } catch (e) {
      return false;
    }
  }

  onProgress(message) {
    console.log(`[Deployment] ${message}`);
  }
}

// Usage
async function deployAndTrack(serviceName, helmValues) {
  // 1. Start event stream
  const eventStream = new OnyxiaEventStream(accessToken, 'jakarta', 'user-john-doe');
  eventStream.connect();

  // 2. Start tracker
  const tracker = new DeploymentTracker(eventStream, serviceName);
  const trackingPromise = tracker.track();

  // 3. Deploy service
  await deployService(serviceName, helmValues);

  // 4. Wait for deployment to complete
  try {
    await trackingPromise;
    console.log('✓ Deployment successful!');
  } catch (error) {
    console.error('✗ Deployment failed:', error);
  } finally {
    eventStream.disconnect();
  }
}
```

---

## 9. Sample Code Examples

### Complete Example: Deep Link Integration

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Onyxia Launcher Integration</title>
  <style>
    body { font-family: Arial, sans-serif; max-width: 800px; margin: 50px auto; }
    .form-group { margin-bottom: 15px; }
    label { display: block; margin-bottom: 5px; font-weight: bold; }
    input, select { width: 100%; padding: 8px; box-sizing: border-box; }
    button { padding: 10px 20px; background: #007bff; color: white; border: none; cursor: pointer; }
    button:hover { background: #0056b3; }
    .url-preview { background: #f5f5f5; padding: 10px; margin-top: 20px; word-break: break-all; }
  </style>
</head>
<body>
  <h1>Launch Jupyter Notebook on Onyxia</h1>

  <form id="launchForm">
    <div class="form-group">
      <label for="serviceName">Service Name:</label>
      <input type="text" id="serviceName" placeholder="my-jupyter" required>
    </div>

    <div class="form-group">
      <label for="chartVersion">Chart Version:</label>
      <input type="text" id="chartVersion" value="2.3.23">
    </div>

    <div class="form-group">
      <label for="memory">Memory:</label>
      <select id="memory">
        <option value="4Gi">4 GB</option>
        <option value="8Gi" selected>8 GB</option>
        <option value="16Gi">16 GB</option>
        <option value="32Gi">32 GB</option>
      </select>
    </div>

    <div class="form-group">
      <label for="cpu">CPU:</label>
      <select id="cpu">
        <option value="1000m">1 CPU</option>
        <option value="2000m" selected>2 CPU</option>
        <option value="4000m">4 CPU</option>
        <option value="8000m">8 CPU</option>
      </select>
    </div>

    <div class="form-group">
      <label for="autoLaunch">Auto Launch:</label>
      <select id="autoLaunch">
        <option value="false" selected>Show form first</option>
        <option value="true">Launch immediately</option>
      </select>
    </div>

    <button type="submit">Launch on Onyxia</button>
  </form>

  <div class="url-preview">
    <strong>Generated URL:</strong>
    <p id="urlPreview"></p>
  </div>

  <script>
    const ONYXIA_BASE_URL = 'https://datalab.officialstatistics.org';

    // Update URL preview as user types
    document.querySelectorAll('input, select').forEach(element => {
      element.addEventListener('input', updateUrlPreview);
      element.addEventListener('change', updateUrlPreview);
    });

    function updateUrlPreview() {
      const url = buildLauncherUrl();
      document.getElementById('urlPreview').textContent = url;
    }

    function buildLauncherUrl() {
      const serviceName = document.getElementById('serviceName').value || 'my-jupyter';
      const chartVersion = document.getElementById('chartVersion').value;
      const memory = document.getElementById('memory').value;
      const cpu = document.getElementById('cpu').value;
      const autoLaunch = document.getElementById('autoLaunch').value;

      // Build URL
      const url = new URL(`${ONYXIA_BASE_URL}/launcher/ide/jupyter-python`);

      if (chartVersion) {
        url.searchParams.set('version', chartVersion);
      }

      url.searchParams.set('name', serviceName);
      url.searchParams.set('autoLaunch', autoLaunch);

      // Add Helm value overrides
      url.searchParams.set('resources.limits.memory', `«${memory}»`);
      url.searchParams.set('resources.limits.cpu', cpu);
      url.searchParams.set('resources.requests.memory', `«${memory}»`);
      url.searchParams.set('resources.requests.cpu', cpu);

      return url.toString();
    }

    // Handle form submission
    document.getElementById('launchForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const url = buildLauncherUrl();
      window.open(url, '_blank');
    });

    // Initial preview
    updateUrlPreview();
  </script>
</body>
</html>
```

---

### Complete Example: Direct API Integration

```javascript
/**
 * Onyxia Service Launcher
 * Full-featured client for deploying services via Onyxia API
 */

class OnyxiaServiceLauncher {
  constructor(baseUrl, oidcConfig) {
    this.baseUrl = baseUrl;
    this.oidcConfig = oidcConfig;
    this.accessToken = null;
    this.region = 'jakarta';
    this.project = null;
  }

  // ===== Authentication =====

  async authenticate(username, password) {
    const tokenUrl = `${this.oidcConfig.issuer}/protocol/openid-connect/token`;

    const response = await fetch(tokenUrl, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/x-www-form-urlencoded'
      },
      body: new URLSearchParams({
        grant_type: 'password',
        client_id: this.oidcConfig.clientId,
        username: username,
        password: password,
        scope: 'openid profile email'
      })
    });

    if (!response.ok) {
      throw new Error(`Authentication failed: ${response.statusText}`);
    }

    const tokens = await response.json();
    this.accessToken = tokens.access_token;

    // Extract username from token for project
    const payload = JSON.parse(atob(tokens.access_token.split('.')[1]));
    this.project = `user-${payload.url_safe_handle || payload.preferred_username}`;

    return tokens;
  }

  // ===== API Helpers =====

  async apiCall(endpoint, options = {}) {
    const url = `${this.baseUrl}${endpoint}`;

    const headers = {
      'Authorization': `Bearer ${this.accessToken}`,
      'ONYXIA-REGION': this.region,
      'Content-Type': 'application/json',
      ...options.headers
    };

    if (this.project) {
      headers['ONYXIA-PROJECT'] = this.project;
    }

    const response = await fetch(url, {
      ...options,
      headers
    });

    if (!response.ok) {
      const error = await response.text();
      throw new Error(`API call failed: ${response.statusText} - ${error}`);
    }

    return await response.json();
  }

  // ===== Service Management =====

  async listCatalogs() {
    return await this.apiCall('/my-lab/catalogs');
  }

  async getChartVersions(catalogId, chartName) {
    return await this.apiCall(`/my-lab/catalogs/${catalogId}/charts/${chartName}`);
  }

  async getChartSchema(catalogId, chartName, version) {
    return await this.apiCall(`/my-lab/schemas/${catalogId}/charts/${chartName}/versions/${version}`);
  }

  async listServices() {
    return await this.apiCall('/my-lab/services');
  }

  async getService(serviceId) {
    return await this.apiCall(`/my-lab/app?serviceId=${encodeURIComponent(serviceId)}`);
  }

  async deployService(config) {
    const payload = {
      catalogId: config.catalogId || 'ide',
      packageName: config.chartName,
      packageVersion: config.chartVersion,
      name: config.name || this.generateServiceName(config.chartName),
      friendlyName: config.friendlyName || config.name,
      share: config.share || false,
      dryRun: config.dryRun || false,
      options: config.helmValues
    };

    return await this.apiCall('/my-lab/app', {
      method: 'PUT',
      body: JSON.stringify(payload)
    });
  }

  async waitForServiceReady(serviceId, timeout = 120000) {
    const startTime = Date.now();

    while (Date.now() - startTime < timeout) {
      try {
        const service = await this.getService(serviceId);

        if (service.status === 'deployed') {
          return service;
        }

        if (service.status === 'failed') {
          throw new Error('Service deployment failed');
        }

        // Wait 2 seconds before checking again
        await new Promise(resolve => setTimeout(resolve, 2000));
      } catch (error) {
        // Service might not be visible yet
        await new Promise(resolve => setTimeout(resolve, 2000));
      }
    }

    throw new Error('Service deployment timeout');
  }

  async deleteService(serviceId) {
    return await this.apiCall(`/my-lab/app?path=${encodeURIComponent(serviceId)}`, {
      method: 'DELETE'
    });
  }

  async suspendService(serviceId) {
    return await this.apiCall('/my-lab/app/suspend', {
      method: 'POST',
      body: JSON.stringify({ serviceID: serviceId })
    });
  }

  async resumeService(serviceId) {
    return await this.apiCall('/my-lab/app/resume', {
      method: 'POST',
      body: JSON.stringify({ serviceID: serviceId })
    });
  }

  // ===== Helpers =====

  generateServiceName(chartName) {
    const timestamp = Date.now().toString(36);
    const random = Math.random().toString(36).substring(2, 7);
    return `${chartName}-${timestamp}${random}`;
  }

  buildHelmValues(template) {
    // Helper to build Helm values with common patterns
    return {
      service: {
        name: template.serviceName || 'app',
        image: {
          repository: template.imageRepository,
          tag: template.imageTag || 'latest'
        }
      },
      resources: {
        limits: {
          memory: template.memory || '8Gi',
          cpu: template.cpu || '2000m'
        },
        requests: {
          memory: template.memory || '8Gi',
          cpu: template.cpu || '2000m'
        }
      },
      ingress: {
        enabled: template.ingressEnabled !== false,
        hostname: template.hostname || ''
      },
      security: {
        allowlist: {
          enabled: template.ipRestriction !== undefined,
          ip: template.ipRestriction || '0.0.0.0/0'
        }
      },
      ...template.additionalValues
    };
  }
}

// ===== Usage Example =====

async function example() {
  // 1. Initialize launcher
  const launcher = new OnyxiaServiceLauncher(
    'https://datalab.officialstatistics.org',
    {
      issuer: 'https://id.officialstatistics.org/realms/ungp',
      clientId: 'datalab'
    }
  );

  // 2. Authenticate
  try {
    await launcher.authenticate('john.doe', 'password123');
    console.log('✓ Authenticated successfully');
  } catch (error) {
    console.error('✗ Authentication failed:', error);
    return;
  }

  // 3. List available catalogs
  const catalogs = await launcher.listCatalogs();
  console.log('Available catalogs:', catalogs.catalogs.map(c => c.id));

  // 4. Build Helm values
  const helmValues = launcher.buildHelmValues({
    serviceName: 'my-jupyter',
    imageRepository: 'inseefrlab/jupyter-python',
    imageTag: 'latest',
    memory: '16Gi',
    cpu: '4000m',
    ingressEnabled: true,
    additionalValues: {
      init: {
        personalInit: 'pip install pandas numpy scikit-learn'
      }
    }
  });

  // 5. Deploy service
  console.log('Deploying service...');
  const serviceName = launcher.generateServiceName('jupyter-python');

  try {
    await launcher.deployService({
      catalogId: 'ide',
      chartName: 'jupyter-python',
      chartVersion: '2.3.23',
      name: serviceName,
      friendlyName: 'My Data Science Notebook',
      helmValues: helmValues
    });

    console.log('✓ Deployment initiated');

    // 6. Wait for service to be ready
    console.log('Waiting for service to be ready...');
    const service = await launcher.waitForServiceReady(serviceName);

    console.log('✓ Service ready!');
    console.log('URLs:', service.urls);

    // 7. Later: cleanup
    // await launcher.deleteService(serviceName);

  } catch (error) {
    console.error('✗ Deployment failed:', error);
  }
}

// Run example
// example();
```

---

### Complete Example: Progressive Web App with Event Streaming

```javascript
/**
 * Progressive Web App for Onyxia Service Management
 * Combines authentication, deployment, and real-time monitoring
 */

class OnyxiaServiceManager {
  constructor() {
    this.launcher = null;
    this.eventStream = null;
    this.activeDeployments = new Map();
  }

  async initialize(username, password) {
    // Setup launcher
    this.launcher = new OnyxiaServiceLauncher(
      'https://datalab.officialstatistics.org',
      {
        issuer: 'https://id.officialstatistics.org/realms/ungp',
        clientId: 'datalab'
      }
    );

    // Authenticate
    const tokens = await this.launcher.authenticate(username, password);

    // Setup event stream
    this.eventStream = new OnyxiaEventStream(
      tokens.access_token,
      'jakarta',
      this.launcher.project
    );

    // Listen to events
    this.eventStream.on('event', (event) => this.handleEvent(event));
    this.eventStream.connect();
  }

  async deployWithMonitoring(config, progressCallback) {
    const serviceName = this.launcher.generateServiceName(config.chartName);

    // Track deployment
    this.activeDeployments.set(serviceName, {
      status: 'deploying',
      progress: [],
      errors: []
    });

    try {
      // Deploy
      await this.launcher.deployService({
        ...config,
        name: serviceName
      });

      progressCallback({
        stage: 'deployed',
        message: 'Deployment initiated',
        serviceName
      });

      // Monitor via events and polling
      const service = await this.monitorDeployment(serviceName, progressCallback);

      return service;

    } catch (error) {
      const deployment = this.activeDeployments.get(serviceName);
      deployment.status = 'failed';
      deployment.errors.push(error.message);

      progressCallback({
        stage: 'failed',
        message: error.message,
        serviceName
      });

      throw error;
    }
  }

  async monitorDeployment(serviceName, progressCallback) {
    const startTime = Date.now();
    const timeout = 5 * 60 * 1000; // 5 minutes

    return new Promise((resolve, reject) => {
      const checkInterval = setInterval(async () => {
        // Check timeout
        if (Date.now() - startTime > timeout) {
          clearInterval(checkInterval);
          reject(new Error('Deployment timeout'));
          return;
        }

        // Check service status
        try {
          const service = await this.launcher.getService(serviceName);

          if (service.status === 'deployed') {
            clearInterval(checkInterval);

            const deployment = this.activeDeployments.get(serviceName);
            deployment.status = 'ready';

            progressCallback({
              stage: 'ready',
              message: 'Service is ready',
              serviceName,
              urls: service.urls
            });

            resolve(service);
          }
        } catch (error) {
          // Service not visible yet, keep waiting
        }
      }, 2000);
    });
  }

  handleEvent(event) {
    // Find relevant deployment
    for (const [serviceName, deployment] of this.activeDeployments) {
      if (event.involvedObject.name.includes(serviceName)) {
        deployment.progress.push(event);

        if (event.severity === 'error' || event.severity === 'warning') {
          deployment.errors.push(event);
        }

        // Emit to UI
        this.emitDeploymentUpdate(serviceName, event);
      }
    }
  }

  emitDeploymentUpdate(serviceName, event) {
    const customEvent = new CustomEvent('deploymentUpdate', {
      detail: {
        serviceName,
        event
      }
    });
    window.dispatchEvent(customEvent);
  }

  async listMyServices() {
    const result = await this.launcher.listServices();
    return result.apps;
  }

  async cleanup(serviceName) {
    await this.launcher.deleteService(serviceName);
    this.activeDeployments.delete(serviceName);
  }

  disconnect() {
    if (this.eventStream) {
      this.eventStream.disconnect();
    }
  }
}

// ===== UI Integration =====

class OnyxiaUI {
  constructor(manager) {
    this.manager = manager;
    this.setupEventListeners();
  }

  setupEventListeners() {
    // Listen for deployment updates
    window.addEventListener('deploymentUpdate', (e) => {
      this.updateDeploymentProgress(e.detail.serviceName, e.detail.event);
    });
  }

  async deploy(config) {
    const progressDiv = document.getElementById('deployment-progress');
    progressDiv.innerHTML = '<h3>Deploying...</h3><ul id="progress-list"></ul>';

    try {
      const service = await this.manager.deployWithMonitoring(config, (update) => {
        this.addProgressItem(update.message);

        if (update.stage === 'ready') {
          this.showSuccess(update.urls);
        }
      });

    } catch (error) {
      this.showError(error.message);
    }
  }

  addProgressItem(message) {
    const list = document.getElementById('progress-list');
    const item = document.createElement('li');
    item.textContent = `[${new Date().toLocaleTimeString()}] ${message}`;
    list.appendChild(item);
  }

  updateDeploymentProgress(serviceName, event) {
    const message = `${event.reason}: ${event.message}`;
    this.addProgressItem(message);
  }

  showSuccess(urls) {
    const progressDiv = document.getElementById('deployment-progress');
    progressDiv.innerHTML += `
      <div class="success">
        <h3>✓ Deployment Successful!</h3>
        <p>Service URLs:</p>
        <ul>
          ${urls.map(url => `<li><a href="${url}" target="_blank">${url}</a></li>`).join('')}
        </ul>
      </div>
    `;
  }

  showError(message) {
    const progressDiv = document.getElementById('deployment-progress');
    progressDiv.innerHTML += `
      <div class="error">
        <h3>✗ Deployment Failed</h3>
        <p>${message}</p>
      </div>
    `;
  }
}

// ===== Initialization =====

async function initializeApp() {
  const manager = new OnyxiaServiceManager();
  const ui = new OnyxiaUI(manager);

  // Login
  const username = prompt('Username:');
  const password = prompt('Password:');

  try {
    await manager.initialize(username, password);
    console.log('✓ Initialized');

    // Example: Deploy a service
    await ui.deploy({
      catalogId: 'ide',
      chartName: 'jupyter-python',
      chartVersion: '2.3.23',
      friendlyName: 'My Jupyter',
      helmValues: {
        resources: {
          limits: {
            memory: '16Gi',
            cpu: '4000m'
          }
        }
      }
    });

  } catch (error) {
    console.error('Failed:', error);
  }
}

// initializeApp();
```

---

## 10. Integration Approaches for External Systems

### Approach 1: Deep Linking (Recommended for User-Driven Workflows)

**Pros**:
- No need to handle Helm values complexity
- User can review/modify before launching
- Leverages Onyxia's validation & UI
- No need to manage OIDC tokens server-side

**Cons**:
- User must click "Launch" button (unless autoLaunch=true)
- Less control over deployment timing

**Best for**:
- User-initiated workflows
- Self-service portals
- Learning/training environments
- When users need to customize

---

### Approach 2: Direct API Integration (For Automated Workflows)

**Pros**:
- Full programmatic control
- No user interaction required
- Can be part of automated pipelines

**Cons**:
- Must handle OIDC token acquisition
- Need to construct valid Helm values
- Responsible for validation

**Best for**:
- Automated provisioning
- Batch deployments
- CI/CD pipelines
- Integration with existing systems

---

### Approach 3: Hybrid (Best of Both Worlds)

Combine both approaches based on context:

```javascript
class HybridIntegration {
  constructor(launcher) {
    this.launcher = launcher;
  }

  // Deep link for exploratory/learning
  createDeepLink(config) {
    const url = new URL('https://datalab.officialstatistics.org/launcher/ide/jupyter-python');
    url.searchParams.set('name', config.name);
    url.searchParams.set('version', config.version);
    url.searchParams.set('resources.limits.memory', `«${config.memory}»`);
    url.searchParams.set('autoLaunch', 'false');
    return url.toString();
  }

  // Direct API for production/automated
  async deployDirect(config) {
    return await this.launcher.deployService(config);
  }

  // Smart routing based on context
  async deploy(config, context) {
    if (context.mode === 'interactive' || context.userPreference === 'review') {
      // Open deep link
      window.open(this.createDeepLink(config), '_blank');
      return { mode: 'interactive', url: this.createDeepLink(config) };
    } else {
      // Direct deployment
      return await this.deployDirect(config);
    }
  }
}
```

---

## 11. Error Handling & Edge Cases

### Common Errors

#### 1. Authentication Errors
```javascript
try {
  await launcher.authenticate(username, password);
} catch (error) {
  if (error.message.includes('401') || error.message.includes('invalid_grant')) {
    console.error('Invalid credentials');
  } else if (error.message.includes('403')) {
    console.error('Account locked or forbidden');
  } else {
    console.error('Authentication failed:', error);
  }
}
```

#### 2. Catalog Access Denied
```javascript
// User doesn't have required group membership
// Error: 403 Forbidden when accessing catalog
```

**Solution**: Check user groups against catalog restrictions:
```javascript
async function checkCatalogAccess(catalogId) {
  try {
    const catalogs = await launcher.listCatalogs();
    const catalog = catalogs.catalogs.find(c => c.id === catalogId);
    return catalog !== undefined;
  } catch (error) {
    return false;
  }
}
```

#### 3. Quota Exceeded
```javascript
// Error when deploying: "Exceeded quota: limits.memory"
```

**Solution**: Check quotas before deploying:
```javascript
async function checkQuotas() {
  try {
    const quotas = await launcher.apiCall('/my-lab/quota');

    for (const [resource, quota] of Object.entries(quotas)) {
      const usage = parseFloat(quota.usage);
      const limit = parseFloat(quota.spec);
      const percentage = (usage / limit) * 100;

      if (percentage > 90) {
        console.warn(`Warning: ${resource} at ${percentage.toFixed(1)}% capacity`);
      }
    }

    return quotas;
  } catch (error) {
    // Quotas disabled (403)
    return null;
  }
}
```

#### 4. Service Name Conflict
```javascript
// Error: Service with that name already exists
```

**Solution**: Generate unique names:
```javascript
function generateUniqueServiceName(baseName) {
  const timestamp = Date.now().toString(36);
  const random = Math.random().toString(36).substring(2, 7);
  return `${baseName}-${timestamp}${random}`.toLowerCase();
}
```

#### 5. Invalid Helm Values
```javascript
// Error: Validation failed against JSON schema
```

**Solution**: Validate before deploying:
```javascript
async function validateBeforeDeploy(catalogId, chartName, version, helmValues) {
  const schema = await launcher.getChartSchema(catalogId, chartName, version);

  if (schema) {
    const errors = validateAgainstSchema(helmValues, schema);
    if (errors.length > 0) {
      throw new Error(`Validation errors:\n${errors.join('\n')}`);
    }
  }

  return true;
}
```

#### 6. Deployment Timeout
```javascript
// Service doesn't become ready within timeout period
```

**Solution**: Implement retry logic and diagnostics:
```javascript
async function deployWithRetry(config, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const service = await launcher.deployService(config);
      return await launcher.waitForServiceReady(service.name, 120000);
    } catch (error) {
      if (attempt === maxRetries) {
        // Get diagnostics
        const events = await getServiceEvents(config.name);
        console.error('Deployment failed after retries:', {
          error: error.message,
          events: events.filter(e => e.severity !== 'info')
        });
        throw error;
      }

      console.log(`Attempt ${attempt} failed, retrying...`);
      await new Promise(resolve => setTimeout(resolve, 5000));
    }
  }
}
```

---

### Best Practices

1. **Always use HTTPS** for API calls and deep links
2. **Implement token refresh** to handle expiration
3. **Validate user input** before constructing Helm values
4. **Use event streaming** for deployment monitoring
5. **Handle network failures** with retries and exponential backoff
6. **Log all API interactions** for debugging
7. **Sanitize service names** (lowercase, alphanumeric + hyphens)
8. **Check quotas** before deployment
9. **Clean up failed deployments** to free resources
10. **Store minimal state** - rely on Onyxia API as source of truth

---

## 12. Key Technical Details

### XOnyxiaContext Structure

The system injects a rich context object into Helm values (source: `web/src/core/usecases/launcher/thunks.ts:617-779`):

```yaml
onyxia:
  user:
    idep: "john.doe"              # Username
    name: "John Doe"               # Full name
    email: "john.doe@example.org"  # Email
    password: "<generated>"        # Service password (random)
    ip: "203.0.113.42"            # User IP address
    darkMode: false                # UI preference
    lang: "en"                     # Language preference
    decodedIdToken: {...}          # Full OIDC ID token payload
    accessToken: "eyJ..."          # OIDC access token
    refreshToken: "eyJ..."         # OIDC refresh token
    profile: {...}                 # Custom profile fields (if configured)

  service:
    oneTimePassword: "<random>"    # One-time password for service

  project:
    id: "user-john-doe"           # Namespace/project ID
    password: "<generated>"        # Project password
    basic: "<base64>"              # Basic auth (base64 of id:password)

  git:
    name: "John Doe"               # Git commit name
    email: "john.doe@example.org"  # Git commit email
    credentials_cache_duration: 0  # Credential cache duration
    token: "<pat>"                 # GitHub/GitLab personal access token

  vault:
    VAULT_ADDR: "https://vault.officialstatistics.org"
    VAULT_TOKEN: "<vault-token>"
    VAULT_MOUNT: "onyxia-kv"
    VAULT_TOP_DIR: "/user-john-doe"

  s3:
    enabled: true
    AWS_ACCESS_KEY_ID: "<key>"
    AWS_SECRET_ACCESS_KEY: "<secret>"
    AWS_SESSION_TOKEN: "<token>"
    AWS_BUCKET_NAME: "datalab-142496269814-user-bucket"
    AWS_DEFAULT_REGION: "us-west-2"
    AWS_S3_ENDPOINT: "s3.amazonaws.com"
    port: 443
    pathStyleAccess: false
    objectNamePrefix: "user-john-doe/"
    workingDirectoryPath: "s3://datalab-142496269814-user-bucket/user-john-doe"
    isAnonymous: false

  region:
    defaultIpProtection: true
    defaultNetworkPolicy: true
    allowedURIPattern: "^https?://.*"
    kafka: null
    from: []
    tolerations: []
    nodeSelector: {}
    startupProbe: {}
    sliders: {...}
    resources: {...}
    customValues: {}
    openshiftSCC: null

  k8s:
    domain: "dev.officialstatistics.org"
    ingressClassName: "apisix"
    ingress: true
    route: false
    istio: {...}
    randomSubdomain: "492736"
    initScriptUrl: ""
    useCertManager: true
    certManagerClusterIssuer: ""

  proxyInjection: null
  packageRepositoryInjection: null
  certificateAuthorityInjection: null
```

This context allows Helm charts to auto-configure based on:
- User identity and preferences
- S3 storage credentials
- Vault secrets management
- Kubernetes cluster configuration
- Network policies and security

---

## Conclusion

This guide provides everything needed to integrate with the Onyxia Helm Chart Launcher:

1. **Deep linking** for user-friendly service launches
2. **Direct API** for programmatic automation
3. **Event streaming** for real-time monitoring
4. **Complete examples** in vanilla JavaScript
5. **Production-ready** error handling and best practices

For questions or issues, refer to:
- Onyxia Documentation: https://docs.onyxia.sh
- GitHub Issues: https://github.com/InseeFrLab/onyxia/issues
- API Swagger: https://datalab.officialstatistics.org/swagger-ui/

---

**Document Version**: 1.0
**Last Updated**: 2025-11-05
**Onyxia Version**: web-v4.55.6 / api-v4.9.0
