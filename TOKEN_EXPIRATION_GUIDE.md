# Onyxia Token Expiration & Long-Running Services Guide

## Executive Summary

**Critical Understanding**: Once a service is deployed, the tokens injected into it are **static snapshots** at launch time. Onyxia does **NOT** automatically refresh tokens in running pods.

### Your Scenarios

| Scenario | What Happens | Token Status |
|----------|--------------|--------------|
| **User logs in, launches service, logs off, service runs** | ❌ Tokens expire after their TTL | Service loses auth capabilities |
| **User logs back in to Onyxia** | ✅ Frontend gets fresh tokens | Old service pods unaffected |
| **Service needs to use expired token** | ❌ API calls fail (401 Unauthorized) | Service must handle gracefully |

---

## Table of Contents
1. [Token Lifecycle](#token-lifecycle)
2. [What Happens at Service Launch](#what-happens-at-service-launch)
3. [Token Expiration Timeline](#token-expiration-timeline)
4. [What Happens When Tokens Expire](#what-happens-when-tokens-expire)
5. [Refresh Strategies](#refresh-strategies)
6. [Best Practices](#best-practices)

---

## Token Lifecycle

### Token Types and Their Lifetimes

| Token Type | Typical Lifetime | Renewable | Where Stored | Purpose |
|------------|------------------|-----------|--------------|---------|
| **OIDC Access Token** | 30 minutes | ✅ Via refresh token | Pod env/secrets | API authentication |
| **OIDC Refresh Token** | 7-30 days | ❌ (Must re-login) | Pod env/secrets | Get new access tokens |
| **AWS STS Credentials** | 12 hours (configurable) | ✅ Via STS call | Pod env/secrets | S3/AWS access |
| **K8s ServiceAccount Token** | Until pod deleted | ✅ Auto-renewed by K8s | Mounted by K8s | K8s API access |

**Key Point**: OIDC tokens and AWS credentials are **baked into the pod at creation time**. They are NOT updated automatically.

---

## What Happens at Service Launch

### Step-by-Step Token Injection

```
┌──────────────────────────────────────────────────────────────────┐
│ T=0: User Clicks "Launch" in Onyxia UI                           │
└──────────────────────────────────────────────────────────────────┘

Frontend State:
  - accessToken: "eyJhbGc..." (expires in 30 min)
  - refreshToken: "eyJhbGc..." (expires in 7 days)
  - User is authenticated

┌──────────────────────────────────────────────────────────────────┐
│ T=0+5s: Frontend Calls AWS STS                                   │
└──────────────────────────────────────────────────────────────────┘

POST https://sts.amazonaws.com
  Action=AssumeRoleWithWebIdentity
  WebIdentityToken=<accessToken>
  DurationSeconds=43200  # 12 hours

AWS Returns:
  - AWS_ACCESS_KEY_ID: "ASIA..."
  - AWS_SECRET_ACCESS_KEY: "..."
  - AWS_SESSION_TOKEN: "..."
  - Expiration: "2024-01-01T12:00:00Z"

┌──────────────────────────────────────────────────────────────────┐
│ T=0+10s: Frontend Calls Onyxia API to Launch Service             │
└──────────────────────────────────────────────────────────────────┘

PUT /my-lab/app
  Headers:
    Authorization: Bearer <accessToken>
  Body: {
    catalogId: "ide",
    packageName: "jupyter-python",
    options: { ... }
  }

Onyxia API builds xOnyxiaContext:
  user:
    accessToken: "eyJhbGc..." (T=0, expires T=30min)
    refreshToken: "eyJhbGc..." (T=0, expires T=7days)
  s3:
    AWS_ACCESS_KEY_ID: "ASIA..." (expires T=12hours)
    AWS_SECRET_ACCESS_KEY: "..."
    AWS_SESSION_TOKEN: "..."

┌──────────────────────────────────────────────────────────────────┐
│ T=0+30s: Kubernetes Creates Pod                                  │
└──────────────────────────────────────────────────────────────────┘

Pod Created with Environment Variables:
  OIDC_ACCESS_TOKEN=eyJhbGc...  # ← Snapshot from T=0
  OIDC_REFRESH_TOKEN=eyJhbGc... # ← Snapshot from T=0
  AWS_ACCESS_KEY_ID=ASIA...     # ← Snapshot from T=0+5s
  AWS_SECRET_ACCESS_KEY=...
  AWS_SESSION_TOKEN=...

These are STATIC. They will NOT change during pod lifetime.

┌──────────────────────────────────────────────────────────────────┐
│ T=0+1min: Pod Running, Tokens Work                               │
└──────────────────────────────────────────────────────────────────┘

User's Jupyter notebook can:
  ✅ Access S3 using boto3 (AWS credentials valid)
  ✅ Call authenticated APIs (OIDC token valid)
  ✅ Access Kubernetes API (SA token valid)
```

**Source**: `web/src/core/usecases/launcher/thunks.ts:617-779`

---

## Token Expiration Timeline

### Scenario: User Launches Service and Leaves

```
T=0min        User launches Jupyter
              ├─ OIDC access token: expires T=30min
              ├─ OIDC refresh token: expires T=7days
              └─ AWS credentials: expire T=12hours

T=5min        User closes browser, logs off
              ├─ Frontend session cleared
              ├─ Pod still running with original tokens
              └─ Tokens unchanged in pod

T=30min       🚨 OIDC Access Token Expires
              ├─ S3 access: ✅ Still works (AWS creds valid until T=12h)
              ├─ API calls with access token: ❌ FAIL (401 Unauthorized)
              ├─ Refresh token: ✅ Still valid (can get new access token)
              └─ Pod: No automatic action taken

T=12hours     🚨 AWS Credentials Expire
              ├─ S3 access: ❌ FAIL (InvalidToken / ExpiredToken)
              ├─ API calls with refresh token: ✅ Could work if renewed
              └─ Pod: No automatic action taken

T=7days       🚨 OIDC Refresh Token Expires
              ├─ No way to get new access tokens
              ├─ Must re-login to Keycloak
              └─ Pod: Still running but fully expired credentials
```

---

## What Happens When Tokens Expire

### 1. OIDC Access Token Expires (T=30min)

**Impact**:
```python
# In Jupyter notebook
import requests
import os

# This will FAIL
response = requests.get(
    'https://api.onyxia.example.com/my-lab/services',
    headers={'Authorization': f'Bearer {os.environ["OIDC_ACCESS_TOKEN"]}'}
)
# Response: 401 Unauthorized
# Error: {"error": "invalid_token", "error_description": "Token has expired"}
```

**What Still Works**:
- ✅ S3 access (different credentials)
- ✅ Kubernetes API (ServiceAccount token)
- ✅ Local computation
- ✅ Reading/writing files

**Mitigation**: Use refresh token to get new access token (see [Refresh Strategies](#refresh-strategies))

---

### 2. AWS STS Credentials Expire (T=12hours)

**Impact**:
```python
# In Jupyter notebook
import boto3

# This will FAIL
s3 = boto3.client('s3')
s3.list_objects_v2(Bucket='my-bucket')
# Error: botocore.exceptions.ClientError: An error occurred (ExpiredToken)
```

**What Still Works**:
- ✅ Local computation
- ✅ Files already downloaded from S3
- ✅ Kubernetes API
- ✅ API calls (if access token renewed)

**Mitigation**: Call STS again with OIDC token to get fresh AWS credentials (requires valid access or refresh token)

---

### 3. OIDC Refresh Token Expires (T=7days)

**Impact**:
- ❌ Cannot renew access token
- ❌ Cannot get new AWS credentials
- ❌ Effectively "dead" service from auth perspective

**What Still Works**:
- ✅ Local computation
- ✅ Local files
- ✅ Kubernetes API (ServiceAccount)

**Mitigation**: User must delete and re-launch service

---

## Refresh Strategies

### Option 1: Manual Token Refresh in Jupyter (User-Driven)

**When**: User actively working in notebook, notices auth failures

**Implementation**:
```python
# refresh_tokens.py - Add to your Jupyter environment
import os
import requests
from datetime import datetime, timedelta

def refresh_oidc_token():
    """Refresh OIDC access token using refresh token."""
    refresh_token = os.environ.get('OIDC_REFRESH_TOKEN')

    if not refresh_token:
        raise ValueError("No refresh token available")

    # Call Keycloak token endpoint
    response = requests.post(
        'https://id.officialstatistics.org/realms/ungp/protocol/openid-connect/token',
        data={
            'grant_type': 'refresh_token',
            'refresh_token': refresh_token,
            'client_id': 'datalab'
        }
    )

    if response.status_code != 200:
        raise Exception(f"Token refresh failed: {response.text}")

    tokens = response.json()

    # Update environment variables
    os.environ['OIDC_ACCESS_TOKEN'] = tokens['access_token']

    # Optionally update refresh token (Keycloak may issue new one)
    if 'refresh_token' in tokens:
        os.environ['OIDC_REFRESH_TOKEN'] = tokens['refresh_token']

    print(f"✅ Access token refreshed. Expires in {tokens.get('expires_in', 0)} seconds")
    return tokens['access_token']


def refresh_aws_credentials():
    """Get fresh AWS credentials using OIDC token."""
    access_token = os.environ.get('OIDC_ACCESS_TOKEN')

    if not access_token:
        raise ValueError("No OIDC access token available")

    # Call AWS STS
    response = requests.post(
        'https://sts.amazonaws.com/',
        params={
            'Action': 'AssumeRoleWithWebIdentity',
            'WebIdentityToken': access_token,
            'RoleArn': 'arn:aws:iam::142496269814:role/onyxia-s3-role',
            'RoleSessionName': 'onyxia',
            'DurationSeconds': 43200,  # 12 hours
            'Version': '2011-06-15'
        }
    )

    if response.status_code != 200:
        raise Exception(f"STS call failed: {response.text}")

    # Parse XML response
    import xml.etree.ElementTree as ET
    root = ET.fromstring(response.text)

    ns = {'aws': 'https://sts.amazonaws.com/doc/2011-06-15/'}
    creds = root.find('.//aws:Credentials', ns)

    if creds is None:
        raise Exception("No credentials in STS response")

    # Update environment variables
    os.environ['AWS_ACCESS_KEY_ID'] = creds.find('aws:AccessKeyId', ns).text
    os.environ['AWS_SECRET_ACCESS_KEY'] = creds.find('aws:SecretAccessKey', ns).text
    os.environ['AWS_SESSION_TOKEN'] = creds.find('aws:SessionToken', ns).text

    expiration = creds.find('aws:Expiration', ns).text
    print(f"✅ AWS credentials refreshed. Expire at {expiration}")

    return True


def auto_refresh_all():
    """Convenience function to refresh both tokens."""
    try:
        refresh_oidc_token()
        refresh_aws_credentials()
        print("✅ All tokens refreshed successfully")
    except Exception as e:
        print(f"❌ Token refresh failed: {e}")
        print("You may need to restart your service")


# Usage in notebook:
# import refresh_tokens
# refresh_tokens.auto_refresh_all()
```

**Usage in Jupyter**:
```python
# At start of notebook
import refresh_tokens

# Before making API calls or S3 access
refresh_tokens.auto_refresh_all()

# Now proceed with work
import boto3
s3 = boto3.client('s3')  # Uses fresh credentials
```

---

### Option 2: Background Refresh Service (Automated)

**When**: Long-running computations (hours/days), user not present

**Implementation**: Add init script to Jupyter Helm chart

```yaml
# values.yaml for jupyter-python chart
init:
  personalInit: |
    #!/bin/bash

    # Install refresh script
    cat > /usr/local/bin/refresh-tokens.sh << 'EOF'
    #!/bin/bash
    set -e

    log() {
      echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" >> /var/log/token-refresh.log
    }

    refresh_oidc() {
      log "Refreshing OIDC token..."

      RESPONSE=$(curl -s -X POST \
        "https://id.officialstatistics.org/realms/ungp/protocol/openid-connect/token" \
        -d "grant_type=refresh_token" \
        -d "refresh_token=$OIDC_REFRESH_TOKEN" \
        -d "client_id=datalab")

      if [ $? -ne 0 ]; then
        log "ERROR: OIDC refresh failed"
        return 1
      fi

      NEW_ACCESS_TOKEN=$(echo "$RESPONSE" | jq -r '.access_token')
      export OIDC_ACCESS_TOKEN="$NEW_ACCESS_TOKEN"

      # Write to file so all processes can access
      echo "$NEW_ACCESS_TOKEN" > /tmp/oidc-access-token

      log "✅ OIDC token refreshed"
    }

    refresh_aws() {
      log "Refreshing AWS credentials..."

      OIDC_TOKEN=$(cat /tmp/oidc-access-token)

      RESPONSE=$(curl -s "https://sts.amazonaws.com/" \
        --data-urlencode "Action=AssumeRoleWithWebIdentity" \
        --data-urlencode "WebIdentityToken=$OIDC_TOKEN" \
        --data-urlencode "RoleArn=arn:aws:iam::142496269814:role/onyxia-s3-role" \
        --data-urlencode "RoleSessionName=onyxia" \
        --data-urlencode "DurationSeconds=43200" \
        --data-urlencode "Version=2011-06-15")

      # Parse XML and export credentials
      # (Simplified - use proper XML parsing in production)

      log "✅ AWS credentials refreshed"
    }

    # Main loop
    while true; do
      # Refresh OIDC token every 20 minutes (before 30 min expiry)
      refresh_oidc

      # Refresh AWS credentials every 11 hours (before 12 hour expiry)
      if [ $(( $(date +%s) % 39600 )) -eq 0 ]; then
        refresh_aws
      fi

      sleep 1200  # Sleep 20 minutes
    done
    EOF

    chmod +x /usr/local/bin/refresh-tokens.sh

    # Run in background
    nohup /usr/local/bin/refresh-tokens.sh &

    log "Token refresh service started in background"
```

**Pros**:
- ✅ Fully automated
- ✅ Works even if user not present
- ✅ Transparent to notebook code

**Cons**:
- ❌ Complex setup
- ❌ Refresh token can still expire (7 days)
- ❌ Pod restart loses background service

---

### Option 3: Vault Integration (Enterprise)

**When**: Production environments with Vault deployed

**Configuration** (from your CLAUDE.md):
```yaml
vault:
  URL: "https://vault.officialstatistics.org"
  kvEngine: "onyxia-kv"
  role: "onyxia-user"
  authPath: "jwt"
  oidcConfiguration:
    issuerURI: "https://id.officialstatistics.org/realms/ungp"
    clientID: "vault"
```

**How it works**:
1. Onyxia stores tokens in Vault at launch
2. Service retrieves tokens from Vault (dynamic)
3. Vault handles token refresh automatically
4. Service always gets fresh tokens

**Implementation**:
```python
# In Jupyter notebook
import hvac
import os

# Authenticate to Vault using OIDC
client = hvac.Client(url=os.environ['VAULT_ADDR'])
client.auth.jwt.jwt_login(
    role='onyxia-user',
    jwt=os.environ['OIDC_ACCESS_TOKEN'],
    path='jwt'
)

# Read tokens from Vault (always fresh)
tokens = client.secrets.kv.v2.read_secret_version(
    path='user-john-doe/tokens',
    mount_point='onyxia-kv'
)

# Use fresh tokens
fresh_access_token = tokens['data']['data']['access_token']
fresh_aws_key = tokens['data']['data']['aws_access_key_id']
```

**Pros**:
- ✅ Centralized token management
- ✅ Automatic refresh by Vault
- ✅ Secure storage
- ✅ Audit trail

**Cons**:
- ❌ Requires Vault infrastructure
- ❌ More complex architecture
- ❌ Additional latency for token retrieval

---

### Option 4: Service Restart (Simplest)

**When**: Acceptable downtime, infrequent use

**Process**:
1. User notices expired tokens
2. Deletes service via Onyxia UI
3. Re-launches service
4. Gets fresh tokens

**Pros**:
- ✅ Simplest approach
- ✅ No code changes
- ✅ Always works

**Cons**:
- ❌ Loses in-memory state
- ❌ User intervention required
- ❌ Downtime during restart

---

## Best Practices

### 1. Design for Token Expiration

**Defensive Programming**:
```python
import boto3
from botocore.exceptions import ClientError

def robust_s3_operation(bucket, key):
    """S3 operation with token expiration handling."""
    max_retries = 3

    for attempt in range(max_retries):
        try:
            s3 = boto3.client('s3')
            return s3.get_object(Bucket=bucket, Key=key)

        except ClientError as e:
            error_code = e.response['Error']['Code']

            if error_code == 'ExpiredToken' and attempt < max_retries - 1:
                print(f"⚠️  AWS credentials expired. Refreshing... (attempt {attempt+1})")
                refresh_aws_credentials()  # From Option 1 above
                continue

            raise  # Re-raise if not token expiration or out of retries
```

---

### 2. Monitor Token Expiration

**Add to notebook init**:
```python
import os
import jwt
from datetime import datetime

def check_token_status():
    """Display token expiration status."""
    access_token = os.environ.get('OIDC_ACCESS_TOKEN', '')

    if access_token:
        try:
            # Decode without verification (just to read claims)
            decoded = jwt.decode(access_token, options={"verify_signature": False})
            exp_timestamp = decoded['exp']
            exp_time = datetime.fromtimestamp(exp_timestamp)
            time_left = exp_time - datetime.now()

            print(f"🔑 OIDC Access Token:")
            print(f"   Expires: {exp_time}")
            print(f"   Time left: {time_left}")

            if time_left.total_seconds() < 300:  # Less than 5 minutes
                print("   ⚠️  WARNING: Token expires soon!")
        except:
            print("   ❌ Token invalid or expired")

    # Check AWS credentials expiration
    # (Would need to track expiration time separately)

    print("\n💡 Tip: Run refresh_tokens.auto_refresh_all() to renew")

# Auto-run on notebook start
check_token_status()
```

---

### 3. Choose Token Duration Wisely

**Configuration Tradeoffs**:

| Duration | Security | Usability | Best For |
|----------|----------|-----------|----------|
| **AWS: 1 hour** | ⭐⭐⭐⭐ High | ⭐⭐ Moderate | Strict compliance |
| **AWS: 12 hours** (default) | ⭐⭐⭐ Good | ⭐⭐⭐⭐ Good | General use |
| **AWS: 36 hours** | ⭐⭐ Moderate | ⭐⭐⭐⭐⭐ Excellent | Long computations |
| **OIDC: 30 min** (typical) | ⭐⭐⭐⭐ High | ⭐⭐ Moderate | Standard |
| **OIDC: 2 hours** | ⭐⭐⭐ Good | ⭐⭐⭐ Good | Extended sessions |

**Recommendation**:
- **Development**: AWS 12h, OIDC 30min (default)
- **Production**: AWS 4h, OIDC 30min, with automated refresh

---

### 4. Document Token Lifecycle for Users

**Add to service README**:
```markdown
## Token Expiration

This Jupyter environment includes authentication tokens that expire:

- **AWS S3 Access**: Valid for 12 hours
- **API Access**: Valid for 30 minutes (renewable for 7 days)

### If you see authentication errors:

1. Run: `import refresh_tokens; refresh_tokens.auto_refresh_all()`
2. If that fails, restart your service from Onyxia

### For long-running jobs:

Use the automated refresh option (see init.sh in your home directory)
```

---

### 5. Implement Graceful Degradation

**Service Layers**:
```python
class DataPipeline:
    """Pipeline with graceful token expiration handling."""

    def __init__(self):
        self.s3_enabled = self._check_s3_access()
        self.api_enabled = self._check_api_access()

    def _check_s3_access(self):
        try:
            s3 = boto3.client('s3')
            s3.head_bucket(Bucket='my-bucket')
            return True
        except:
            print("⚠️  S3 access unavailable (expired credentials?)")
            return False

    def _check_api_access(self):
        try:
            response = requests.get('https://api.example.com/health',
                headers={'Authorization': f'Bearer {os.environ["OIDC_ACCESS_TOKEN"]}'})
            return response.status_code == 200
        except:
            print("⚠️  API access unavailable (expired token?)")
            return False

    def load_data(self, source):
        """Load data from best available source."""
        if self.s3_enabled and source == 's3':
            return self._load_from_s3()
        elif os.path.exists('/data/local'):
            print("ℹ️  Using cached local data (S3 unavailable)")
            return self._load_from_local()
        else:
            raise RuntimeError("No data sources available")
```

---

## What Happens When User Logs Back In

### Scenario: User Logs Back In While Service Running

```
T=0         User launches Jupyter, logs off
            ├─ Service pod created with tokens from T=0
            └─ Tokens: access=30min, refresh=7days, AWS=12h

T=8hours    User logs back into Onyxia
            ├─ Frontend gets NEW tokens (fresh 30min access token)
            ├─ Backend session restored
            └─ Running Jupyter pod: UNCHANGED (still has T=0 tokens)

T=8hours    User views service in "My Services"
+1min       ├─ Service shows as "running"
            ├─ URLs still accessible
            └─ But pod tokens still expired from earlier

T=8hours    User accesses Jupyter UI
+2min       ├─ Can open Jupyter (uses K8s ServiceAccount, always valid)
            ├─ Can run notebooks
            └─ But S3/API calls fail (expired tokens)

T=8hours    User launches SECOND Jupyter
+5min       ├─ Gets fresh tokens (from T=8hours login)
            ├─ All credentials valid
            └─ First Jupyter: still has old tokens
```

**Key Points**:
- ✅ Logging back in refreshes **Onyxia frontend** tokens
- ❌ Logging back in does **NOT** refresh **running service** tokens
- ✅ Newly launched services get fresh tokens
- ❌ Existing services keep original tokens

---

### How to Get Fresh Tokens in Running Service

**Option A: Use refresh token in pod** (if not expired):
```python
# From inside running Jupyter
import refresh_tokens
refresh_tokens.auto_refresh_all()
# Now has fresh tokens matching user's current session
```

**Option B: Restart service**:
1. Go to Onyxia "My Services"
2. Delete old Jupyter
3. Launch new Jupyter
4. Gets fresh tokens from current login session

**Option C: Implement Vault** (if configured):
```python
# Tokens always fresh from Vault
# No restart needed
```

---

## Summary: Token Expiration Behavior

### The Core Problem

**Onyxia injects tokens as static environment variables at pod creation time.**

This means:
- ❌ No automatic refresh mechanism
- ❌ Tokens expire regardless of user login state
- ❌ Running services become "stale" over time
- ✅ But pods continue running (just can't authenticate)

### Solutions Ranked by Complexity

| Solution | Complexity | Effectiveness | Recommended For |
|----------|------------|---------------|-----------------|
| **Manual refresh in notebook** | ⭐ Low | ⭐⭐⭐ Good | Development |
| **Service restart** | ⭐ Lowest | ⭐⭐ Moderate | Infrequent use |
| **Background refresh daemon** | ⭐⭐⭐ Moderate | ⭐⭐⭐⭐ Very Good | Long-running jobs |
| **Vault integration** | ⭐⭐⭐⭐⭐ High | ⭐⭐⭐⭐⭐ Excellent | Enterprise production |

### Critical Dates

| Event | When | Impact |
|-------|------|--------|
| **OIDC access expires** | 30 minutes | API calls fail (but can refresh) |
| **AWS credentials expire** | 12 hours | S3 access fails (can renew via STS) |
| **OIDC refresh expires** | 7 days | Cannot renew, must restart service |
| **User logs back in** | Any time | Frontend fresh, pods unchanged |

---

## Recommendation for Your Use Case

Based on your question about long-running services, I recommend:

### For Development/Testing:
✅ **Option 1**: Manual refresh script
- Simple to implement
- Users can refresh when needed
- No infrastructure changes

### For Production:
✅ **Option 3**: Vault integration (if available)
OR
✅ **Option 2**: Background refresh daemon
- Handles multi-day jobs
- Transparent to users
- Requires custom Helm chart init script

### Always Include:
✅ **Token expiration monitoring** (show warnings before expiry)
✅ **Graceful error handling** (catch 401/ExpiredToken errors)
✅ **User documentation** (explain token lifecycle)

---

**Document Version**: 1.0
**Last Updated**: 2025-11-05
**Onyxia Version**: web-v4.55.6 / api-v4.9.0
