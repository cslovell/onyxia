# Workload Identity Integration Analysis for Onyxia

**Date**: 2025-11-05
**Onyxia Version**: web-v4.55.6, api-v4.9.0
**Analysis**: Feasibility of IRSA/Workload Identity pattern as primary credential injection mechanism

---

## Executive Summary

✅ **YES, this approach is absolutely feasible and Onyxia already provides the infrastructure to support it.**

Your architectural concern is valid: hardcoding xOnyxiaContext for AWS credentials creates vendor lock-in. The Workload Identity pattern (IRSA on EKS, Workload Identity on GKE, etc.) is the cloud-native, portable approach.

**Key Finding**: Onyxia has a **`region.customValues`** escape hatch that allows you to inject arbitrary values into Helm charts, including ServiceAccount annotations for IRSA.

---

## Current State Analysis

### How Onyxia Currently Handles AWS Credentials

**Current Flow** (xOnyxiaContext-based):
```
1. User logs into Onyxia with Keycloak OIDC token
2. Frontend calls AWS STS AssumeRoleWithWebIdentity (s3Client.ts:133-169)
3. Frontend receives temporary credentials (AccessKeyId, SecretKey, SessionToken)
4. Credentials injected into xOnyxiaContext.s3.* (thunks.ts:735-737)
5. Helm chart templates reference {{onyxia.s3.AWS_ACCESS_KEY_ID}} etc.
6. Pod receives credentials as environment variables
```

**Code Evidence**:
```typescript
// web/src/core/usecases/launcher/thunks.ts:707-747
s3: {
    isEnabled: true,
    AWS_ACCESS_KEY_ID: tokens.accessKeyId,        // ← From STS call
    AWS_SECRET_ACCESS_KEY: tokens.secretAccessKey,
    AWS_SESSION_TOKEN: tokens.sessionToken,
    AWS_BUCKET_NAME: bucketName,
    AWS_DEFAULT_REGION: s3Config.region ?? "us-east-1",
    AWS_S3_ENDPOINT: host,
    // ...
}
```

**Problems with this approach**:
1. ❌ **Vendor lock-in**: Helm charts only work on Onyxia
2. ❌ **Token expiration**: Static credentials with 12-hour TTL
3. ❌ **Non-portable**: Won't work on vanilla Kubernetes
4. ❌ **Frontend complexity**: STS call happens in browser

---

## Proposed Workload Identity Solution

### Architecture Overview

**New Flow** (IRSA/Workload Identity):
```
1. Helm chart creates ServiceAccount with IRSA annotation
2. Onyxia injects roleARN via region.customValues
3. Kubernetes IRSA mutating webhook injects AWS_WEB_IDENTITY_TOKEN_FILE
4. AWS SDK auto-detects IRSA and refreshes credentials automatically
5. No xOnyxiaContext credentials needed
```

**Benefits**:
- ✅ **Portable**: Works on any Kubernetes cluster
- ✅ **Auto-refresh**: AWS SDK handles token rotation
- ✅ **Cloud-native**: Industry standard pattern
- ✅ **Simpler**: No frontend STS calls
- ✅ **Future-proof**: Not tied to Onyxia

---

## Onyxia Support for This Pattern

### 1. ✅ region.customValues Injection

**Discovery**: Onyxia already supports injecting arbitrary custom values!

**Code Evidence**:
```typescript
// web/src/core/ports/OnyxiaApi/XOnyxia.ts:143
region: {
    customValues: Record<string, unknown> | undefined;
    // ... other fields
}

// web/src/core/usecases/launcher/thunks.ts:762
region: {
    customValues: region.customValues ?? {},
    // ... other fields
}
```

**This means you can configure**:
```yaml
# In Onyxia region configuration (CLAUDE.md values.yaml)
regions:
  - id: "jakarta"
    services:
      customValues:
        serviceAccount:
          create: true
          annotations:
            eks.amazonaws.com/role-arn: "arn:aws:iam::142496269814:role/onyxia-workload-role"
```

**Helm charts can reference**:
```yaml
# templates/serviceaccount.yaml
{{- if .Values.serviceAccount.create -}}
apiVersion: v1
kind: ServiceAccount
metadata:
  name: {{ include "chart.serviceAccountName" . }}
  annotations:
    {{- toYaml .Values.serviceAccount.annotations | nindent 4 }}
{{- end }}
```

### 2. ✅ Template Resolution

Onyxia's xOnyxiaContext supports custom region values:

```typescript
// XOnyxiaContext includes region.customValues
region: {
    customValues: Record<string, unknown> | undefined;
}
```

**This means Helm templates can use**:
```yaml
serviceAccount:
  create: true
  annotations:
    # Option 1: Direct from region.customValues (pre-configured)
    {{- toYaml .Values.serviceAccount.annotations | nindent 4 }}

    # Option 2: Via xOnyxiaContext template (dynamic)
    eks.amazonaws.com/role-arn: "{{onyxia.region.customValues.irsaRoleArn}}"
```

### 3. ✅ Fallback Pattern Support

You can implement a **hybrid approach** where Helm charts support both:

```yaml
# templates/deployment.yaml
env:
  # Option 1: Workload Identity (preferred, auto-injected by IRSA webhook)
  # No env vars needed - AWS SDK auto-detects

  # Option 2: xOnyxiaContext fallback (for backward compatibility)
  {{- if .Values.onyxia.s3.AWS_ACCESS_KEY_ID }}
  - name: AWS_ACCESS_KEY_ID
    value: "{{onyxia.s3.AWS_ACCESS_KEY_ID}}"
  - name: AWS_SECRET_ACCESS_KEY
    value: "{{onyxia.s3.AWS_SECRET_ACCESS_KEY}}"
  - name: AWS_SESSION_TOKEN
    value: "{{onyxia.s3.AWS_SESSION_TOKEN}}"
  {{- end }}
```

**Behavior**:
- If ServiceAccount has IRSA annotation → AWS SDK uses workload identity (preferred)
- If not → Fall back to xOnyxiaContext credentials (backward compatible)

---

## Implementation Strategy

### Phase 1: Enable IRSA in Onyxia Configuration

**Update your Onyxia region config** (in CLAUDE.md values.yaml):

```yaml
regions:
  - id: "jakarta"
    name: "Jakarta"
    services:
      customValues:
        # IRSA configuration
        aws:
          # Role ARN that trusts the OIDC provider
          irsaRoleArn: "arn:aws:iam::142496269814:role/onyxia-workload-role"
          region: "us-west-2"

        # ServiceAccount template defaults
        serviceAccount:
          create: true
          annotations:
            eks.amazonaws.com/role-arn: "arn:aws:iam::142496269814:role/onyxia-workload-role"
```

**AWS IAM Role Configuration**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::142496269814:oidc-provider/oidc.eks.us-west-2.amazonaws.com/id/YOUR_CLUSTER_ID"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringLike": {
          "oidc.eks.us-west-2.amazonaws.com/id/YOUR_CLUSTER_ID:sub": "system:serviceaccount:user-*:*"
        }
      }
    }
  ]
}
```

### Phase 2: Update Helm Chart Templates

**Create portable ServiceAccount template**:

```yaml
# templates/serviceaccount.yaml
{{- if .Values.serviceAccount.create -}}
apiVersion: v1
kind: ServiceAccount
metadata:
  name: {{ include "jupyter-python.serviceAccountName" . }}
  labels:
    {{- include "jupyter-python.labels" . | nindent 4 }}
  {{- with .Values.serviceAccount.annotations }}
  annotations:
    {{- toYaml . | nindent 4 }}
  {{- end }}
{{- end }}
```

**Update Deployment to use ServiceAccount**:

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      serviceAccountName: {{ include "jupyter-python.serviceAccountName" . }}
      containers:
      - name: jupyter
        env:
        # AWS region (always needed)
        - name: AWS_DEFAULT_REGION
          value: {{ .Values.aws.region | default "us-west-2" | quote }}

        # S3 bucket info (from xOnyxiaContext)
        - name: AWS_BUCKET_NAME
          value: "{{onyxia.s3.AWS_BUCKET_NAME}}"
        - name: AWS_S3_ENDPOINT
          value: "{{onyxia.s3.AWS_S3_ENDPOINT}}"

        # FALLBACK: xOnyxiaContext credentials (only if IRSA not available)
        {{- if .Values.onyxia.s3.AWS_ACCESS_KEY_ID }}
        - name: AWS_ACCESS_KEY_ID
          value: "{{onyxia.s3.AWS_ACCESS_KEY_ID}}"
        - name: AWS_SECRET_ACCESS_KEY
          value: "{{onyxia.s3.AWS_SECRET_ACCESS_KEY}}"
        - name: AWS_SESSION_TOKEN
          value: "{{onyxia.s3.AWS_SESSION_TOKEN}}"
        {{- end }}
```

**Update values.yaml**:

```yaml
# Default values
serviceAccount:
  create: true
  annotations: {}
  # When deployed via Onyxia, region.customValues will populate:
  # annotations:
  #   eks.amazonaws.com/role-arn: arn:aws:iam::142496269814:role/onyxia-workload-role

aws:
  region: us-west-2
  # No credentials needed - IRSA provides them

# Onyxia context (injected by Onyxia at deploy time)
onyxia:
  s3:
    AWS_BUCKET_NAME: ""
    AWS_S3_ENDPOINT: ""
    AWS_ACCESS_KEY_ID: ""  # Empty if IRSA is used
    AWS_SECRET_ACCESS_KEY: ""
    AWS_SESSION_TOKEN: ""
```

### Phase 3: Application Code Changes

**Python example** (AWS SDK auto-detects IRSA):

```python
import boto3

# No credential configuration needed!
# AWS SDK will automatically:
# 1. Check for IRSA (AWS_WEB_IDENTITY_TOKEN_FILE + AWS_ROLE_ARN env vars)
# 2. Fall back to AWS_ACCESS_KEY_ID/AWS_SECRET_ACCESS_KEY/AWS_SESSION_TOKEN
# 3. Auto-refresh tokens before expiration

s3_client = boto3.client('s3')
s3_client.list_buckets()  # Works automatically
```

**Node.js example**:

```javascript
const AWS = require('aws-sdk');

// AWS SDK auto-detects credentials
const s3 = new AWS.S3();

s3.listBuckets((err, data) => {
  // Works with both IRSA and xOnyxiaContext credentials
});
```

**R example**:

```r
library(aws.s3)

# AWS SDK auto-detects credentials from environment
buckets <- bucketlist()
```

### Phase 4: Testing Strategy

**Test both modes**:

1. **IRSA Mode** (preferred):
   ```bash
   # Deploy with IRSA enabled
   # ServiceAccount has eks.amazonaws.com/role-arn annotation
   # No AWS_ACCESS_KEY_ID env vars in pod

   kubectl exec -it jupyter-pod -- env | grep AWS
   # Should show:
   # AWS_WEB_IDENTITY_TOKEN_FILE=/var/run/secrets/eks.amazonaws.com/serviceaccount/token
   # AWS_ROLE_ARN=arn:aws:iam::142496269814:role/onyxia-workload-role
   # AWS_DEFAULT_REGION=us-west-2
   ```

2. **Fallback Mode** (xOnyxiaContext):
   ```bash
   # Deploy without IRSA annotation
   # Should fall back to xOnyxiaContext credentials

   kubectl exec -it jupyter-pod -- env | grep AWS
   # Should show:
   # AWS_ACCESS_KEY_ID=ASIA...
   # AWS_SECRET_ACCESS_KEY=...
   # AWS_SESSION_TOKEN=...
   ```

---

## Advanced: Dynamic Role ARN per User

You can make the IRSA role dynamic per user/project:

### Option 1: User-specific Role ARNs

**Onyxia region config**:
```yaml
regions:
  - id: "jakarta"
    services:
      customValues:
        aws:
          # Template with user context
          irsaRoleArnTemplate: "arn:aws:iam::142496269814:role/onyxia-user-{{user.idep}}"
```

**Helm chart template**:
```yaml
serviceAccount:
  annotations:
    eks.amazonaws.com/role-arn: "{{onyxia.region.customValues.aws.irsaRoleArnTemplate}}"
```

**This would expand to**:
```yaml
serviceAccount:
  annotations:
    eks.amazonaws.com/role-arn: "arn:aws:iam::142496269814:role/onyxia-user-jsmith"
```

### Option 2: Project-specific Role ARNs

**For shared project namespaces**:
```yaml
regions:
  - id: "jakarta"
    services:
      customValues:
        aws:
          projectRoleArnTemplate: "arn:aws:iam::142496269814:role/onyxia-project-{{project.id}}"
```

---

## Migration Path

### Immediate (Backward Compatible)

1. ✅ Add ServiceAccount creation to Helm charts
2. ✅ Keep xOnyxiaContext credentials as fallback
3. ✅ Configure `region.customValues` with IRSA annotation
4. ✅ AWS SDK automatically prefers IRSA over env vars

**No breaking changes** - charts work on both Onyxia and vanilla K8s.

### Future (Remove xOnyxiaContext dependency)

Once IRSA is proven stable:

1. Deprecate xOnyxiaContext credential injection in documentation
2. Make ServiceAccount + IRSA the default in chart templates
3. Remove xOnyxiaContext credential env vars from deployment templates
4. Optionally: Onyxia could detect IRSA-capable clusters and skip STS call

---

## Comparison Matrix

| Aspect | xOnyxiaContext (Current) | Workload Identity (Proposed) |
|--------|---------------------------|------------------------------|
| **Portability** | ❌ Onyxia-only | ✅ Works on any K8s |
| **Credential Refresh** | ❌ Static 12-hour TTL | ✅ Auto-refresh by AWS SDK |
| **Frontend Complexity** | ❌ STS call in browser | ✅ No frontend involvement |
| **Security** | ⚠️ Long-lived tokens | ✅ Short-lived, auto-rotated |
| **Cloud-Native** | ❌ Custom pattern | ✅ Industry standard |
| **Vendor Lock-in** | ❌ High | ✅ None |
| **Backward Compat** | ✅ Works now | ✅ Can coexist |
| **Multi-Cloud** | ❌ AWS-specific anyway | ✅ GKE/AKS equivalents |
| **Setup Complexity** | ✅ Simple | ⚠️ Requires IAM config |

---

## Recommendations

### ✅ DO THIS

1. **Implement Workload Identity as primary mechanism**
   - Configure `region.customValues` with IRSA role ARN
   - Update Helm charts to create ServiceAccount with annotations
   - Use xOnyxiaContext as fallback for backward compatibility

2. **Make charts portable**
   - ServiceAccount creation should work without Onyxia
   - AWS SDK auto-detection should handle both modes
   - Document both deployment patterns

3. **Gradual migration**
   - Phase 1: Add IRSA support (coexists with xOnyxiaContext)
   - Phase 2: Default to IRSA for new deployments
   - Phase 3: Deprecate xOnyxiaContext credentials

### ⚠️ CONSIDER

1. **Multi-cloud abstraction**
   - EKS: `eks.amazonaws.com/role-arn`
   - GKE: `iam.gke.io/gcp-service-account`
   - Azure: `azure.workload.identity/client-id`

   Use `region.customValues.cloudProvider` to switch patterns

2. **User/Project isolation**
   - Different IAM roles per user/project
   - Use templating: `arn:aws:iam::ACCOUNT:role/onyxia-{{project.id}}`

3. **Vault integration**
   - Vault can also inject AWS credentials
   - Consider Vault as alternative to xOnyxiaContext

### ❌ DON'T DO THIS

1. **Don't remove xOnyxiaContext immediately**
   - Keep as fallback for non-IRSA clusters
   - Maintain backward compatibility

2. **Don't hardcode role ARNs in charts**
   - Use `region.customValues` for configuration
   - Support templating for dynamic values

3. **Don't force IRSA-only**
   - Support vanilla K8s deployments
   - AWS SDK credential chain handles fallback

---

## Proof of Concept

### Minimal Working Example

**1. Update Onyxia region config**:
```yaml
# In CLAUDE.md or your Onyxia values.yaml
regions:
  - id: "jakarta"
    services:
      customValues:
        irsaRoleArn: "arn:aws:iam::142496269814:role/onyxia-workload-role"
```

**2. Create test Helm chart**:
```yaml
# values.yaml
serviceAccount:
  create: true
  annotations:
    eks.amazonaws.com/role-arn: "{{onyxia.region.customValues.irsaRoleArn}}"

# templates/serviceaccount.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: test-sa
  annotations:
    {{- toYaml .Values.serviceAccount.annotations | nindent 4 }}

# templates/pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
spec:
  serviceAccountName: test-sa
  containers:
  - name: aws-cli
    image: amazon/aws-cli
    command: ['sh', '-c', 'aws sts get-caller-identity && sleep 3600']
```

**3. Deploy via Onyxia**:
```bash
# Onyxia will inject region.customValues.irsaRoleArn
# ServiceAccount will have annotation
# Pod will automatically get AWS credentials
```

**4. Verify**:
```bash
kubectl exec test-pod -- aws sts get-caller-identity
# Should show:
# {
#   "UserId": "AROA...:botocore-session-1234567890",
#   "Account": "142496269814",
#   "Arn": "arn:aws:sts::142496269814:assumed-role/onyxia-workload-role/..."
# }
```

---

## Conclusion

✅ **This approach is not only feasible but HIGHLY RECOMMENDED.**

Onyxia's `region.customValues` provides exactly the escape hatch you need to implement cloud-native Workload Identity patterns. The hybrid approach (IRSA primary, xOnyxiaContext fallback) gives you:

1. **Portability** - Charts work on any Kubernetes cluster
2. **Future-proofing** - Not locked into Onyxia
3. **Backward compatibility** - Existing deployments still work
4. **Cloud-native** - Industry standard credential injection
5. **Auto-refresh** - No token expiration issues

**Next Steps**:
1. Configure EKS OIDC provider (if not already done)
2. Create IAM role with trust policy for EKS OIDC
3. Add `region.customValues.irsaRoleArn` to Onyxia config
4. Update Helm charts to create ServiceAccount with annotations
5. Test both IRSA and xOnyxiaContext fallback modes
6. Migrate existing services gradually

The UN Handbook design document should be updated to recommend this pattern as the primary approach, with xOnyxiaContext as a legacy fallback.

---

## References

### Onyxia Source Code
- `web/src/core/ports/OnyxiaApi/XOnyxia.ts:143` - region.customValues definition
- `web/src/core/usecases/launcher/thunks.ts:762` - customValues injection
- `web/src/core/adapters/s3Client/s3Client.ts:133-169` - Current STS flow

### AWS Documentation
- [IRSA for EKS](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)
- [AssumeRoleWithWebIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html)
- [AWS SDK Credential Chain](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/setting-credentials-node.html)

### Related Patterns
- GKE Workload Identity: https://cloud.google.com/kubernetes-engine/docs/how-to/workload-identity
- Azure Workload Identity: https://azure.github.io/azure-workload-identity/
- Vault AWS Secrets Engine: https://developer.hashicorp.com/vault/docs/secrets/aws

---

**Analysis by**: Claude Code AI Assistant
**Date**: 2025-11-05
**Onyxia Version**: web-v4.55.6, api-v4.9.0
