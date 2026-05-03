# Onyxia Authentication Modes & AWS IAM Integration Deep Dive

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [The Three Authentication Modes](#the-three-authentication-modes)
3. [Token Flow Architecture](#token-flow-architecture)
4. [AWS IAM Integration with AssumeRoleWithWebIdentity](#aws-iam-integration-with-assumerolewithwebidentity)
5. [Complete Token Journey](#complete-token-journey)
6. [Security Implications](#security-implications)
7. [Configuration Examples](#configuration-examples)

---

## Executive Summary

Your question cuts to the heart of Onyxia's security architecture: **Yes, your Keycloak OIDC tokens CAN be used for AWS IAM AssumeRoleWithWebIdentity**, but the behavior depends on the `authenticationMode` configuration.

**Key Points**:
- 🔐 **Authentication modes control WHO authenticates to Kubernetes**, not AWS
- 🎫 **OIDC tokens are ALWAYS injected into services** via `xOnyxiaContext` regardless of auth mode
- ☁️ **AWS STS integration happens in the frontend**, using your Keycloak token to get temporary AWS credentials
- 🔑 **Services receive BOTH Kubernetes ServiceAccount tokens AND OIDC tokens** (access + refresh)

---

## The Three Authentication Modes

**Configuration Location**: `api.serviceAccount.authenticationMode` in region config

**Source**:
- `api/onyxia-api/src/main/java/fr/insee/onyxia/api/configuration/kubernetes/KubernetesClientProvider.java`
- `api/onyxia-api/src/main/java/fr/insee/onyxia/api/configuration/kubernetes/HelmClientProvider.java`

### Mode 1: `serviceAccount` (Default)

**What it means**: The Onyxia API uses its own service account (typically with `cluster-admin` or elevated privileges) to perform Kubernetes operations on behalf of users.

**Implementation** (`KubernetesClientProvider.java:42-52`):
```java
if (region.getServices().getAuthenticationMode()
        == Region.Services.AuthenticationMode.SERVICEACCOUNT) {
    if (userKubernetesClientCache != null) {
        return userKubernetesClientCache;
    }
    Config config = getDefaultConfiguration(region).build();
    KubernetesClient client = new KubernetesClientBuilder().withConfig(config).build();
    userKubernetesClientCache = client;
    return client;
}
```

**Behavior**:
- ✅ **Onyxia API authenticates to Kubernetes**: Uses its own ServiceAccount token
- ✅ **Helm operations**: Run with Onyxia's permissions (not user's)
- ✅ **User isolation**: Enforced by namespace boundaries and RBAC (RoleBindings)
- ✅ **Kubernetes API calls**: Made with Onyxia's service account

**Token Flow**:
```
User (OIDC token) → Onyxia API (validates OIDC) → Kubernetes API (Onyxia's ServiceAccount token)
```

**Pros**:
- Simple configuration
- No need for Kubernetes to trust your OIDC provider
- Centralized audit trail (all K8s operations from Onyxia SA)
- Efficient (single K8s client reused for all users)

**Cons**:
- Less granular Kubernetes audit (can't distinguish users in K8s audit logs)
- Requires Onyxia SA to have elevated permissions

---

### Mode 2: `impersonate`

**What it means**: The Onyxia API impersonates the user when making Kubernetes API calls, so K8s sees the actual user making the request.

**Implementation** (`KubernetesClientProvider.java:60-63`):
```java
if (region.getServices().getAuthenticationMode()
        == Region.Services.AuthenticationMode.IMPERSONATE) {
    config.setImpersonateUsername(username);  // ← Key line
    config.setImpersonateGroups(null);
}
```

**Helm equivalent** (`HelmClientProvider.java:45-48`):
```java
if (region.getServices().getAuthenticationMode()
        == Region.Services.AuthenticationMode.IMPERSONATE) {
    helmConfiguration.setAsKubeUser(username);  // ← helm --as-user=username
}
```

**Behavior**:
- ✅ **Onyxia API authenticates to Kubernetes**: Still uses its own ServiceAccount
- ✅ **BUT requests are made AS the user**: Uses Kubernetes impersonation API
- ✅ **Kubernetes audit logs**: Show the actual user (not Onyxia SA)
- ✅ **User-specific RBAC**: Kubernetes enforces user's permissions

**Token Flow**:
```
User (OIDC token) → Onyxia API (validates OIDC)
                 → Kubernetes API (Onyxia SA token + Impersonate: user-john-doe header)
```

**Kubernetes API Request Headers**:
```http
Authorization: Bearer <onyxia-serviceaccount-token>
Impersonate-User: user-john-doe
```

**RBAC Requirement**:
Onyxia's ServiceAccount needs impersonation permissions:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: onyxia-impersonator
rules:
- apiGroups: [""]
  resources: ["users", "groups"]
  verbs: ["impersonate"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: onyxia-impersonate-binding
subjects:
- kind: ServiceAccount
  name: onyxia-api
  namespace: onyxia
roleRef:
  kind: ClusterRole
  name: onyxia-impersonator
  apiGroup: rbac.authorization.k8s.io
```

**Pros**:
- Better audit trail (K8s logs show actual user)
- Can enforce user-specific RBAC in Kubernetes
- Still centralized (no need for K8s to validate OIDC)

**Cons**:
- Requires impersonation RBAC setup
- Slightly more complex configuration

---

### Mode 3: `tokenPassthrough` (Most Direct)

**What it means**: The user's OIDC access token is passed directly to the Kubernetes API server for authentication.

**Implementation** (`KubernetesClientProvider.java:66-69`):
```java
if (region.getServices().getAuthenticationMode()
        == Region.Services.AuthenticationMode.TOKEN_PASSTHROUGH) {
    config.setOauthToken((String) user.getAttributes().get("access_token"));  // ← User's OIDC token
}
```

**Helm equivalent** (`HelmClientProvider.java:50-53`):
```java
if (region.getServices().getAuthenticationMode()
        == Region.Services.AuthenticationMode.TOKEN_PASSTHROUGH) {
    helmConfiguration.setKubeToken((String) user.getAttributes().get("access_token"));
}
```

**Behavior**:
- ✅ **User authenticates directly to Kubernetes**: Using their OIDC token
- ✅ **No intermediary**: Onyxia API just passes the token through
- ✅ **Native Kubernetes OIDC**: K8s validates token against OIDC provider
- ✅ **Full user context**: Groups, claims, etc. from OIDC token

**Token Flow**:
```
User (OIDC token) → Onyxia API (passes through) → Kubernetes API (validates OIDC token)
```

**Kubernetes API Request**:
```http
Authorization: Bearer <user-oidc-access-token>
```

**RBAC Requirement**:
Kubernetes API server must be configured with OIDC authentication:
```yaml
# kube-apiserver flags
--oidc-issuer-url=https://id.officialstatistics.org/realms/ungp
--oidc-client-id=datalab
--oidc-username-claim=url_safe_handle
--oidc-groups-claim=onyxia_groups
```

**Pros**:
- **Most secure**: Direct user authentication, no elevated Onyxia SA needed
- **Perfect audit trail**: K8s sees actual user with full OIDC context
- **Kubernetes-native RBAC**: Can use OIDC claims for K8s RBAC rules

**Cons**:
- **Requires K8s OIDC configuration**: API server must trust your Keycloak
- **Token expiration**: OIDC tokens expire (typically 30 min), need refresh logic
- **Cluster-wide impact**: Changes kube-apiserver configuration

---

## Token Flow Architecture

### Critical Understanding: TWO Separate Token Flows

```
┌─────────────────────────────────────────────────────────────────┐
│ Token Flow 1: Kubernetes API Authentication                     │
│ (Controlled by authenticationMode)                              │
└─────────────────────────────────────────────────────────────────┘
         │
         ├─► serviceAccount    → Onyxia SA token
         ├─► impersonate      → Onyxia SA token + Impersonate header
         └─► tokenPassthrough → User's OIDC token

┌─────────────────────────────────────────────────────────────────┐
│ Token Flow 2: Service Injection (xOnyxiaContext)                │
│ (ALWAYS happens, regardless of authenticationMode)              │
└─────────────────────────────────────────────────────────────────┘
         │
         └─► User's OIDC tokens ALWAYS injected into services
             via Helm values (xOnyxiaContext)
```

**Key Insight**: The `authenticationMode` only affects HOW ONYXIA TALKS TO KUBERNETES, not what tokens your services receive!

---

## AWS IAM Integration with AssumeRoleWithWebIdentity

### How It Works

**Configuration** (from your `CLAUDE.md`):
```yaml
data:
  S3:
    URL: "https://s3.amazonaws.com"
    region: "us-west-2"
    sts:
      URL: "https://sts.amazonaws.com"
      durationSeconds: 43200  # 12 hours
      role:
        roleARN: "arn:aws:iam::142496269814:role/onyxia-s3-role"
        roleSessionName: "onyxia"
      oidcConfiguration:
        issuerURI: "https://id.officialstatistics.org/realms/ungp"
        clientID: "datalab"
```

### STS Call Flow

**Source**: `web/src/core/adapters/s3Client/s3Client.ts:133-169`

```javascript
// Frontend calls AWS STS directly
axios.post(
    "https://sts.amazonaws.com/?" +
    new URLSearchParams({
        Action: "AssumeRoleWithWebIdentity",
        WebIdentityToken: accessToken,  // ← Your Keycloak OIDC token
        DurationSeconds: 43200,
        Version: "2011-06-15",
        RoleSessionName: "onyxia",
        RoleArn: "arn:aws:iam::142496269814:role/onyxia-s3-role"
    })
)
```

**AWS STS validates**:
1. ✅ OIDC token signature (against Keycloak's public keys)
2. ✅ Issuer matches trust policy (`https://id.officialstatistics.org/realms/ungp`)
3. ✅ Audience/clientID matches (`datalab`)
4. ✅ Token not expired

**AWS returns**:
```xml
<AssumeRoleWithWebIdentityResponse>
  <Credentials>
    <AccessKeyId>ASIA...</AccessKeyId>
    <SecretAccessKey>...</SecretAccessKey>
    <SessionToken>...</SessionToken>
    <Expiration>2024-01-01T12:00:00Z</Expiration>
  </Credentials>
</AssumeRoleWithWebIdentityResponse>
```

### AWS IAM Trust Policy Required

**On your AWS IAM role** (`arn:aws:iam::142496269814:role/onyxia-s3-role`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::142496269814:oidc-provider/id.officialstatistics.org/realms/ungp"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "id.officialstatistics.org/realms/ungp:aud": "datalab"
        }
      }
    }
  ]
}
```

**Step 1**: Register Keycloak as OIDC provider in AWS:
```bash
aws iam create-open-id-connect-provider \
  --url https://id.officialstatistics.org/realms/ungp \
  --client-id-list datalab \
  --thumbprint-list <keycloak-cert-thumbprint>
```

**Step 2**: Role permissions for S3:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::datalab-142496269814-user-bucket",
        "arn:aws:s3:::datalab-142496269814-user-bucket/*"
      ]
    }
  ]
}
```

---

## Complete Token Journey

### Scenario: User Launches Jupyter Notebook

```
┌──────────────────────────────────────────────────────────────────┐
│ 1. User Authentication (Frontend)                                │
└──────────────────────────────────────────────────────────────────┘

User → Keycloak → OIDC tokens (access, refresh, ID)
                   ↓
            Stored in browser sessionStorage

┌──────────────────────────────────────────────────────────────────┐
│ 2. AWS STS Token Exchange (Frontend)                             │
└──────────────────────────────────────────────────────────────────┘

Frontend → AWS STS AssumeRoleWithWebIdentity
  POST https://sts.amazonaws.com
  Body:
    Action=AssumeRoleWithWebIdentity
    WebIdentityToken=<keycloak-access-token>
    RoleArn=arn:aws:iam::142496269814:role/onyxia-s3-role

AWS STS validates token → Returns temporary credentials:
  - AWS_ACCESS_KEY_ID
  - AWS_SECRET_ACCESS_KEY
  - AWS_SESSION_TOKEN
  - Expiration (12 hours)

┌──────────────────────────────────────────────────────────────────┐
│ 3. Service Launch Request (Frontend → Onyxia API)                │
└──────────────────────────────────────────────────────────────────┘

Frontend → PUT /my-lab/app
  Headers:
    Authorization: Bearer <keycloak-access-token>
    ONYXIA-REGION: jakarta
    ONYXIA-PROJECT: user-john-doe
  Body: {
    catalogId: "ide",
    packageName: "jupyter-python",
    options: { /* user helm values */ }
  }

┌──────────────────────────────────────────────────────────────────┐
│ 4. Onyxia API Processes Request                                  │
└──────────────────────────────────────────────────────────────────┘

Onyxia API:
  1. Validates OIDC token (JWT signature)
  2. Extracts user info (username, groups, claims)
  3. Checks user authorization (catalog access, namespace)
  4. Builds xOnyxiaContext with:
     - user.accessToken = <keycloak-access-token>
     - user.refreshToken = <keycloak-refresh-token>
     - s3.AWS_ACCESS_KEY_ID = <from STS>
     - s3.AWS_SECRET_ACCESS_KEY = <from STS>
     - s3.AWS_SESSION_TOKEN = <from STS>

┌──────────────────────────────────────────────────────────────────┐
│ 5. Helm Install to Kubernetes                                    │
└──────────────────────────────────────────────────────────────────┘

Based on authenticationMode:

┌─────────────────────┐
│ serviceAccount mode │
└─────────────────────┘
Onyxia API → Kubernetes API
  Authorization: Bearer <onyxia-serviceaccount-token>

┌─────────────────────┐
│ impersonate mode    │
└─────────────────────┘
Onyxia API → Kubernetes API
  Authorization: Bearer <onyxia-serviceaccount-token>
  Impersonate-User: user-john-doe
  Impersonate-Group: project-ungp

┌─────────────────────┐
│ tokenPassthrough    │
└─────────────────────┘
Onyxia API → Kubernetes API
  Authorization: Bearer <keycloak-access-token>

┌──────────────────────────────────────────────────────────────────┐
│ 6. Helm Chart Renders with xOnyxiaContext                        │
└──────────────────────────────────────────────────────────────────┘

values.yaml (after template rendering):
```yaml
onyxia:
  user:
    idep: "john.doe"
    email: "john.doe@un.org"
    accessToken: "eyJhbGciOi..."  # ← Your Keycloak token
    refreshToken: "eyJhbGciOi..." # ← For token refresh
  s3:
    AWS_ACCESS_KEY_ID: "ASIA..."
    AWS_SECRET_ACCESS_KEY: "..."
    AWS_SESSION_TOKEN: "..."
    AWS_BUCKET_NAME: "datalab-142496269814-user-bucket"
```

┌──────────────────────────────────────────────────────────────────┐
│ 7. Kubernetes Creates Resources                                  │
└──────────────────────────────────────────────────────────────────┘

Pod created with:
  1. Kubernetes ServiceAccount (for K8s API access)
  2. Environment variables injected:
     - AWS_ACCESS_KEY_ID
     - AWS_SECRET_ACCESS_KEY
     - AWS_SESSION_TOKEN
  3. Secrets containing:
     - OIDC access token
     - OIDC refresh token

┌──────────────────────────────────────────────────────────────────┐
│ 8. Inside the Jupyter Pod                                        │
└──────────────────────────────────────────────────────────────────┘

Pod has access to:

  A. AWS Credentials (from xOnyxiaContext)
     - Can access S3 using boto3 or AWS CLI
     - Credentials valid for 12 hours

  B. OIDC Tokens (from xOnyxiaContext)
     - Can make authenticated API calls to other services
     - Can refresh access token using refresh token

  C. Kubernetes ServiceAccount Token (from K8s)
     - Can access K8s API (with namespace-scoped permissions)
     - Located at /var/run/secrets/kubernetes.io/serviceaccount/token
```

---

## Security Implications

### Token Scope and Permissions

| Token Type | Used For | Scope | Lifetime | Where |
|------------|----------|-------|----------|-------|
| **Keycloak OIDC Access Token** | AWS STS, API auth | User identity, groups | 30 min (typical) | Frontend, injected into pods |
| **Keycloak OIDC Refresh Token** | Get new access tokens | User identity | Days/weeks | Frontend, injected into pods |
| **AWS Temporary Credentials** | S3 access | S3 bucket permissions | 12 hours (configurable) | Injected into pods |
| **Kubernetes ServiceAccount Token** | K8s API access | Namespace admin | Until pod deleted | Mounted by K8s |
| **Onyxia ServiceAccount Token** | K8s API operations (modes 1 & 2) | Cluster-admin or scoped | Indefinite | Onyxia API server |

### Security Best Practices

#### 1. **Token Storage in Pods**

The xOnyxiaContext tokens are typically stored as:
- **Environment variables**: Convenient but visible in `kubectl describe pod`
- **Kubernetes Secrets**: Mounted as files, better security
- **Vault**: Retrieved dynamically, best security

**Recommendation**: Use Vault integration for production:
```yaml
# Helm chart should read from Vault, not env vars
vault:
  enabled: true
  VAULT_ADDR: "{{onyxia.vault.VAULT_ADDR}}"
  VAULT_TOKEN: "{{onyxia.vault.VAULT_TOKEN}}"
  # Tokens stored at vault:onyxia-kv/user-john-doe/tokens
```

#### 2. **AWS Token Rotation**

Your STS tokens expire after 12 hours. Options:
- **Restart pod**: New pod gets fresh tokens via xOnyxiaContext
- **Refresh in-pod**: Use refresh token to get new OIDC token, call STS again
- **Shorter duration**: Set `durationSeconds: 3600` (1 hour) for better security

#### 3. **Kubernetes Authentication Mode Comparison**

| Mode | Audit Trail | Setup Complexity | Security | Use Case |
|------|-------------|------------------|----------|----------|
| `serviceAccount` | Onyxia SA in logs | ⭐ Easiest | ⭐⭐ Good | Dev/test environments |
| `impersonate` | User in logs | ⭐⭐ Moderate | ⭐⭐⭐ Better | Production with audit requirements |
| `tokenPassthrough` | User + full OIDC context | ⭐⭐⭐ Complex | ⭐⭐⭐⭐ Best | Strict compliance, multi-tenant |

#### 4. **AWS IAM Role Trust Policy Constraints**

Tighten your trust policy with conditions:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::142496269814:oidc-provider/id.officialstatistics.org/realms/ungp"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "id.officialstatistics.org/realms/ungp:aud": "datalab"
        },
        "StringLike": {
          "id.officialstatistics.org/realms/ungp:sub": "user:*"
        },
        "IpAddress": {
          "aws:SourceIp": ["203.0.113.0/24"]  // Your cluster CIDR
        }
      }
    }
  ]
}
```

---

## Configuration Examples

### Example 1: Development (serviceAccount mode, minimal setup)

**Helm values.yaml**:
```yaml
api:
  serviceAccount:
    create: true
    clusterAdmin: true  # Easiest, but broad permissions
  env:
    authentication.mode: "openidconnect"
    oidc.issuer-uri: "https://id.officialstatistics.org/realms/ungp"
    oidc.clientID: "datalab"

regions:
  - id: "dev"
    services:
      authenticationMode: "serviceAccount"  # ← Default
      namespacePrefix: "user-"
    data:
      S3:
        URL: "https://s3.amazonaws.com"
        sts:
          URL: "https://sts.amazonaws.com"
          role:
            roleARN: "arn:aws:iam::142496269814:role/onyxia-s3-role"
          oidcConfiguration:
            issuerURI: "https://id.officialstatistics.org/realms/ungp"
            clientID: "datalab"
```

**AWS Setup**:
```bash
# 1. Register OIDC provider
aws iam create-open-id-connect-provider \
  --url https://id.officialstatistics.org/realms/ungp \
  --client-id-list datalab \
  --thumbprint-list $(get_keycloak_thumbprint)

# 2. Create role with trust policy
aws iam create-role \
  --role-name onyxia-s3-role \
  --assume-role-policy-document file://trust-policy.json

# 3. Attach S3 policy
aws iam attach-role-policy \
  --role-name onyxia-s3-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess
```

---

### Example 2: Production (impersonate mode, scoped permissions)

**Helm values.yaml**:
```yaml
api:
  serviceAccount:
    create: true
    clusterAdmin: false  # Use scoped RBAC
  rbac:
    create: true
    rules:
    - apiGroups: [""]
      resources: ["namespaces", "serviceaccounts", "secrets", "configmaps"]
      verbs: ["get", "list", "create", "update", "patch"]
    - apiGroups: ["rbac.authorization.k8s.io"]
      resources: ["rolebindings"]
      verbs: ["create", "update"]
    - apiGroups: [""]
      resources: ["users", "groups"]
      verbs: ["impersonate"]  # ← Required for impersonate mode
  env:
    authentication.mode: "openidconnect"

regions:
  - id: "production"
    services:
      authenticationMode: "impersonate"  # ← Better audit trail
      namespacePrefix: "user-"
      usernamePrefix: "oidc:"  # Prefix to distinguish OIDC users
```

**Kubernetes RBAC** (created automatically by Onyxia):
```yaml
# Per-namespace RoleBinding (created for each user)
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: full_control_namespace
  namespace: user-john-doe
subjects:
- kind: User
  name: oidc:john.doe  # ← Matches usernamePrefix + username
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: admin  # Namespace-scoped admin
  apiGroup: rbac.authorization.k8s.io
```

---

### Example 3: High Security (tokenPassthrough mode)

**Kubernetes API Server Configuration**:
```yaml
# kube-apiserver flags (in cluster setup)
--oidc-issuer-url=https://id.officialstatistics.org/realms/ungp
--oidc-client-id=datalab
--oidc-username-claim=url_safe_handle
--oidc-groups-claim=onyxia_groups
--oidc-username-prefix=oidc:
--oidc-groups-prefix=oidc:
```

**Helm values.yaml**:
```yaml
api:
  serviceAccount:
    create: true
    clusterAdmin: false  # Minimal permissions
  rbac:
    create: true
    rules:
    - apiGroups: [""]
      resources: ["namespaces"]
      verbs: ["get", "list"]  # Only namespace management
  env:
    authentication.mode: "openidconnect"

regions:
  - id: "secure"
    services:
      authenticationMode: "tokenPassthrough"  # ← Direct OIDC auth
      namespacePrefix: "user-"
```

**User RBAC** (managed outside Onyxia):
```yaml
# ClusterRole for all authenticated users
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: oidc-user-base
rules:
- apiGroups: [""]
  resources: ["namespaces"]
  verbs: ["get", "list"]
  resourceNames: ["user-{{username}}"]  # Only their namespace

---
# ClusterRoleBinding for OIDC group
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: oidc-users-binding
subjects:
- kind: Group
  name: oidc:grp_onyxia-users  # From onyxia_groups claim
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: oidc-user-base
  apiGroup: rbac.authorization.k8s.io
```

---

## Answering Your Specific Question

> **"Does this mean that my onyxia services created by helm charts get my token from, say, keycloak, and that if this token is used in IAM assumerolewithwebidentity, then it can access AWS services?"**

**Answer**: **YES, exactly!** Here's the complete flow:

### Step-by-Step Breakdown

1. **You log in to Onyxia** → Get Keycloak OIDC tokens (access + refresh)

2. **Frontend calls AWS STS** (before launching service):
   ```javascript
   POST https://sts.amazonaws.com
   Action=AssumeRoleWithWebIdentity
   WebIdentityToken=<your-keycloak-access-token>
   RoleArn=arn:aws:iam::142496269814:role/onyxia-s3-role
   ```
   → AWS validates your Keycloak token
   → Returns temporary AWS credentials (AccessKeyId, SecretAccessKey, SessionToken)

3. **Frontend sends service launch request** to Onyxia API:
   ```json
   PUT /my-lab/app
   Authorization: Bearer <your-keycloak-access-token>
   ```

4. **Onyxia API builds xOnyxiaContext** with:
   - Your Keycloak access token
   - Your Keycloak refresh token
   - AWS temporary credentials (from step 2)

5. **Helm chart deploys** with these values injected as environment variables or secrets

6. **Your Jupyter/RStudio pod starts** with:
   ```bash
   export AWS_ACCESS_KEY_ID="ASIA..."
   export AWS_SECRET_ACCESS_KEY="..."
   export AWS_SESSION_TOKEN="..."
   export OIDC_ACCESS_TOKEN="eyJhbGci..."
   ```

7. **Inside the pod**, you can:
   ```python
   import boto3

   # AWS SDK automatically uses env vars
   s3 = boto3.client('s3')
   s3.list_objects_v2(Bucket='datalab-142496269814-user-bucket')
   # ✅ Works! Uses temporary credentials from STS

   # Or make authenticated API calls
   import requests
   headers = {'Authorization': f'Bearer {os.environ["OIDC_ACCESS_TOKEN"]}'}
   response = requests.get('https://api.example.com/data', headers=headers)
   # ✅ Works! Uses your Keycloak token
   ```

### Critical Points

✅ **The `authenticationMode` DOES NOT affect AWS access**
   - It only controls how Onyxia talks to Kubernetes
   - Your OIDC tokens are injected into services regardless of mode

✅ **AWS validation happens independently**
   - AWS STS validates your Keycloak token directly
   - No involvement from Kubernetes
   - Trust established via AWS IAM OIDC provider

✅ **Services get BOTH token types**
   - AWS temporary credentials (for S3, etc.)
   - Your OIDC tokens (for API calls, token refresh)

✅ **Token expiration considerations**
   - AWS credentials: 12 hours (configurable)
   - OIDC access token: ~30 minutes (use refresh token to renew)
   - Pod lifetime: Until you delete it or it crashes

---

## Summary Table: What Gets What Token

| Component | Keycloak OIDC Token | AWS Temp Credentials | K8s ServiceAccount Token |
|-----------|---------------------|----------------------|--------------------------|
| **Frontend (Browser)** | ✅ Has (sessionStorage) | ✅ Has (from STS call) | ❌ No |
| **Onyxia API Server** | ✅ Receives (validates) | ❌ No (frontend does STS) | ✅ Has (its own SA) |
| **Kubernetes API** | Depends on mode* | ❌ No | ✅ Validates |
| **Your Service Pod** | ✅ Injected via xOnyxia | ✅ Injected via xOnyxia | ✅ Auto-mounted by K8s |

*Kubernetes sees OIDC token only in `tokenPassthrough` mode

---

## Conclusion

Your intuition is **100% correct**: Your Keycloak OIDC tokens ARE used for AWS IAM AssumeRoleWithWebIdentity, and your services DO get those credentials. The `authenticationMode` configuration affects Kubernetes operations but doesn't prevent your services from accessing AWS using the federated identity model.

This architecture provides the best of both worlds:
- **Kubernetes isolation**: Managed by namespace RBAC
- **AWS access control**: Managed by IAM roles and policies
- **Single sign-on**: One Keycloak login for everything

---

**Document Version**: 1.0
**Last Updated**: 2025-11-05
**Onyxia Version**: web-v4.55.6 / api-v4.9.0
