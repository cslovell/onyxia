# Service Management & Suspend/Resume Feature Implementation Guide

## Overview

This document provides comprehensive documentation for Onyxia's service management system, including:
1. **Service Visibility Architecture** - How Helm releases are discovered, filtered, and displayed in the My Services page
2. **Suspend/Resume Feature** - How users can pause and resume running services

Understanding the service visibility architecture is foundational—it explains why a Helm release might exist in Kubernetes but not appear in the UI.

---

# Part 1: Service Visibility Architecture

## 1.1 Complete Data Flow: Kubernetes → UI

When a user visits the My Services page, the following data flow occurs:

```
┌─────────────────────┐
│   Kubernetes        │
│   - Helm Releases   │
│   - Onyxia Secrets  │
│   - Pods/Tasks      │
└──────────┬──────────┘
           │ helm list / kubectl get
           ▼
┌─────────────────────┐
│   Backend API       │
│   HelmAppsService   │──────┐
│   (Java)            │      │ Filter: ownership/sharing
└──────────┬──────────┘      │ in group projects
           │                 │
           ▼                 ▼
┌─────────────────────┐
│   API Response      │
│   GET /my-lab/      │
│       services      │
└──────────┬──────────┘
           │ HTTP Response
           ▼
┌─────────────────────┐
│   Frontend Adapter  │
│   onyxiaApi.ts      │
│   listHelmReleases()│
└──────────┬──────────┘
           │ Parse & Transform
           ▼
┌─────────────────────┐
│   Redux State       │
│   serviceManagement │──────┐
│   thunks.ts         │      │ Logo lookup via catalogId
└──────────┬──────────┘      │
           │                 ▼
┌─────────────────────┐
│   Selectors         │
│   selectors.ts      │──────┐
└──────────┬──────────┘      │ Filter: ownership/sharing
           │                 │ (frontend double-check)
           ▼                 ▼
┌─────────────────────┐
│   UI Components     │
│   MyServicesCards   │
└─────────────────────┘
```

---

## 1.2 The Onyxia Metadata Secret

When Onyxia installs a Helm chart, it creates a companion Kubernetes Secret that stores metadata about the service. This secret is **critical** for proper service display.

### Secret Naming Convention

**Pattern:** `sh.onyxia.release.v1.<helmReleaseName>`

**Example:** For a Helm release named `jupyter-12345`, the secret would be:
```
sh.onyxia.release.v1.jupyter-12345
```

### Secret Data Fields

| Field | Key | Purpose |
|-------|-----|---------|
| Catalog ID | `catalog` | Links service to its source catalog for icon lookup |
| Owner | `owner` | Username of the service owner |
| Friendly Name | `friendlyName` | User-defined display name |
| Share Status | `share` | Whether service is shared with project members |

**File Reference:** `api/onyxia-api/src/main/java/fr/insee/onyxia/api/services/impl/HelmAppsService.java:68-72`

```java
public static final String ONYXIA_SECRET_PREFIX = "sh.onyxia.release.v1.";
private static final String CATALOG = "catalog";
private static final String OWNER = "owner";
private static final String FRIENDLY_NAME = "friendlyName";
private static final String SHARE = "share";
```

### What Happens Without the Secret?

If the metadata secret is missing or corrupted:

| Field | Fallback Value | Impact |
|-------|----------------|--------|
| `catalogId` | `null` | No icon displayed (logo lookup fails) |
| `owner` | empty string `""` | Ownership checks may fail |
| `friendlyName` | Chart name used | Minor cosmetic issue |
| `share` | `false` | Service hidden from other project members |

**File Reference:** `api/onyxia-api/src/main/java/fr/insee/onyxia/api/services/impl/HelmAppsService.java:300-325`

---

## 1.3 Backend Filtering Logic

The backend API applies filtering **before** returning services to the frontend.

### Namespace Filtering

**Critical:** Services are ONLY returned from the current project's namespace.

**File:** `api/onyxia-api/src/main/java/fr/insee/onyxia/api/services/impl/HelmAppsService.java:174-181`

```java
if (StringUtils.isEmpty(project.getNamespace())) {
    throw new NamespaceNotFoundException();
}
List<HelmLs> installedCharts = null;
try {
    installedCharts = Arrays.asList(
        getHelmInstallService().listChartInstall(
            getHelmConfiguration(region, user),
            project.getNamespace()  // ← Only this namespace!
        )
    );
} catch (Exception e) {
    return CompletableFuture.completedFuture(new ServicesListing());  // ← Silent empty on error!
}
```

**Impact:** A Helm release in namespace `user-alice` will NOT appear when user is viewing project with namespace `project-team-x`.

### Ownership/Sharing Filter (Group Projects)

In group/team projects, additional filtering applies:

**File:** `api/onyxia-api/src/main/java/fr/insee/onyxia/api/services/impl/HelmAppsService.java:185-195`

```java
List<Service> services = installedCharts.parallelStream()
    .map(release -> getHelmApp(region, user, release))
    .filter(service ->
        // Check if user can see this service
        project.getGroup() == null              // Personal project: show all
        || service.isShare()                    // Shared: visible to all
        || user.getIdep().equalsIgnoreCase(service.getOwner())  // Owner: always sees own
    )
    .toList();
```

**Visibility Rules:**

| Project Type | isShared | Is Owner | Visible? |
|-------------|----------|----------|----------|
| Personal | - | - | ✅ Yes |
| Group | true | - | ✅ Yes |
| Group | false | true | ✅ Yes |
| Group | false | false | ❌ **No** |

---

## 1.4 Frontend Filtering Logic

The frontend applies a **second layer** of ownership filtering as a safety measure.

### Selector Filter

**File:** `web/src/core/usecases/serviceManagement/selectors.ts:57-75`

```typescript
const services = helmReleases
    .map(helmRelease => {
        const isOwned = helmRelease.ownerUsername === username;
        if (!isOwned && !helmRelease.isShared) {
            return undefined;  // ← Service filtered out!
        }

        const ownership: Service["ownership"] = !isOwned
            ? {
                  isShared: true,
                  isOwned: false,
                  ownerUsername: helmRelease.ownerUsername
              }
            : { isOwned: true, isShared: helmRelease.isShared };

        return { helmRelease, ownership } as const;
    })
    .filter(exclude(undefined));  // ← Removes filtered services
```

**Impact:** Even if the backend returns a service, the frontend will hide it if:
- `ownerUsername !== currentUsername` AND
- `isShared !== true`

---

## 1.5 Logo/Icon Lookup Mechanism

Services display an icon based on their source chart. This lookup can fail silently.

### Logo Lookup Flow

**File:** `web/src/core/usecases/serviceManagement/thunks.ts:410-435`

```typescript
const { chartsByCatalogId } = await onyxiaApi.getCatalogsAndCharts();

function getLogoUrl(params: { catalogId: string; chartName: string }): string | undefined {
    const { catalogId, chartName } = params;

    const catalogCharts = chartsByCatalogId[catalogId];
    if (catalogCharts === undefined) {
        return undefined;  // ← Catalog not found!
    }

    const chart = catalogCharts.find(chart => chart.name === chartName);
    if (chart === undefined) {
        return undefined;  // ← Chart not found in catalog!
    }

    return chart.iconUrl;
}
```

### Failure Conditions

| Condition | Result | Service Still Visible? |
|-----------|--------|----------------------|
| `catalogId` is null/undefined | No icon | ✅ Yes (no icon shown) |
| `catalogId` not in available catalogs | No icon | ✅ Yes (no icon shown) |
| `chartName` doesn't match (case-sensitive) | No icon | ✅ Yes (no icon shown) |
| Library-type chart | No icon | ✅ Yes (no icon shown) |

**Note:** Logo lookup failures do NOT hide services—they only result in missing icons.

---

## 1.6 Chart Name Parsing

The chart name is extracted from the Helm release's chart field using a regex pattern.

**File:** `web/src/core/adapters/onyxiaApi/onyxiaApi.ts:651-660`

```typescript
const { chartName, chartVersion } = (() => {
    const [chartName] = apiApp.chart.split(/-\d+\.\d+\.\d+/);
    const [, chartVersion] = apiApp.chart.split(`${chartName}-`);

    return { chartName, chartVersion };
})();
```

**Examples:**

| `apiApp.chart` | Parsed `chartName` | Parsed `chartVersion` |
|----------------|-------------------|----------------------|
| `jupyter-python-4.1.0` | `jupyter-python` | `4.1.0` |
| `rstudio-2.0.0` | `rstudio` | `2.0.0` |
| `my-chart-1.2.3` | `my-chart` | `1.2.3` |

---

## 1.7 Conditions That Cause Services to NOT Appear

### Summary Table

| Layer | Condition | Effect | How to Debug |
|-------|-----------|--------|--------------|
| **Kubernetes** | Helm release not in current namespace | Not returned by API | `helm list -A` to find actual namespace |
| **Backend** | Exception during `listChartInstall()` | Empty list returned silently | Check API logs |
| **Backend** | Group project + not shared + not owner | Filtered out by backend | Check secret's `share` and `owner` fields |
| **Backend** | Metadata secret missing | `owner=""`, `catalogId=null` | `kubectl get secret sh.onyxia.release.v1.<name>` |
| **Frontend** | `ownerUsername !== username` AND `isShared !== true` | Filtered by selector | Check API response in browser DevTools |
| **Frontend** | `catalogId` not in available catalogs | No icon (still visible) | Compare catalogId with catalog list |

### Complete Debugging Checklist

When a Helm release exists but doesn't appear in My Services:

#### Step 1: Verify Helm Release Location
```bash
# Find all Helm releases across all namespaces
helm list -A | grep <release-name>

# Check which namespace user is viewing
# (Compare with current project's namespace in UI)
```

#### Step 2: Check Metadata Secret
```bash
# Check if secret exists
kubectl get secret sh.onyxia.release.v1.<release-name> -n <namespace>

# Decode secret contents
kubectl get secret sh.onyxia.release.v1.<release-name> -n <namespace> -o jsonpath='{.data}' | \
  jq -r 'to_entries[] | "\(.key): \(.value | @base64d)"'

# Expected output:
# catalog: <catalog-id>
# owner: <username>
# friendlyName: <name>
# share: true/false
```

#### Step 3: Verify API Response
```bash
# Call API directly
curl -H "Authorization: Bearer $TOKEN" \
  "https://datalab.officialstatistics.org/my-lab/services" | jq

# Look for your service in the response
# If missing: backend filtered it out
# If present: frontend is filtering it
```

#### Step 4: Check Frontend State (Browser DevTools)
1. Open DevTools → Network tab
2. Refresh My Services page
3. Find request to `/my-lab/services`
4. Check response for your service
5. If service is in response but not displayed, check ownership matching

#### Step 5: Verify Catalog Configuration
```bash
# Check if catalogId exists in available catalogs
curl -H "Authorization: Bearer $TOKEN" \
  "https://datalab.officialstatistics.org/api/public/catalogs" | \
  jq '.catalogs[].id'
```

---

## 1.8 Service Installation: Creating the Metadata Secret

When Onyxia installs a new service, it creates the metadata secret automatically.

**File:** `api/onyxia-api/src/main/java/fr/insee/onyxia/api/services/impl/kubernetes/KubernetesService.java:256`

The secret is created with:
- `catalog`: Source catalog ID
- `owner`: Installing user's username
- `friendlyName`: User-provided name or chart name
- `share`: false (default)

### Manual Secret Creation (Recovery)

If a secret is missing for an existing Helm release, you can recreate it:

```bash
kubectl create secret generic sh.onyxia.release.v1.<release-name> \
  -n <namespace> \
  --from-literal=catalog=<catalog-id> \
  --from-literal=owner=<username> \
  --from-literal=friendlyName=<display-name> \
  --from-literal=share=false
```

---

# Part 2: Suspend/Resume Feature

## 2.1 Overview

The Onyxia platform includes a suspend/resume feature that allows users to temporarily pause running services (Helm releases) without fully deleting them. This feature helps conserve cluster resources while preserving service configurations for later use.

## 2.2 User Experience Flow

1. **Running Service**: User sees a **Pause button** (⏸) on their service card
2. **User clicks Pause**: Service transitions from `running` → `suspending` → `suspended`
3. **Suspended Service**: User sees a **Play/Resume button** (▶) instead
4. **User clicks Resume**: Service transitions from `suspended` → `starting` → `running`

---

## 2.3 Architecture Overview

The feature follows a layered architecture:

```
UI Layer (React Components)
    ↓
State Management (Redux Thunks)
    ↓
API Adapter
    ↓
Backend API Endpoints
```

---

## 2.4 Data Model

### HelmRelease Type

The core data structure from the backend API defines suspension capabilities:

**File**: `web/src/core/ports/OnyxiaApi/HelmRelease.ts:1-20`

```typescript
export type HelmRelease = {
    helmReleaseName: string;
    friendlyName: string | undefined;
    urls: string[];
    startedAt: number;
    postInstallInstructions: string | undefined;
    isShared: boolean | undefined;
    values: Record<string, string>;
    ownerUsername: string;
    appVersion: string;
    revision: string;
    catalogId: string;
    chartName: string;
    chartVersion: string;
    areAllTasksReady: boolean;
    status: "deployed" | "pending-install" | "failed";
    podNames: string[];
    doesSupportSuspend: boolean;  // ← Capability flag
    isSuspended: boolean;          // ← Current state
};
```

**Key Fields:**
- `doesSupportSuspend`: Indicates whether this Helm chart supports suspension (not all charts do)
- `isSuspended`: Current suspension state (true = suspended/suspending, false = active)
- `podNames`: Array of pod names (used to determine transition states)

### Service Type

The UI layer transforms `HelmRelease` into a more user-friendly `Service` type:

**File**: `web/src/core/usecases/serviceManagement/selectors.ts:22-44`

```typescript
export type Service = {
    helmReleaseName: string;
    chartName: string;
    friendlyName: string;
    iconUrl: string | undefined;
    startedAt: number;
    openUrl: string | undefined;
    postInstallInstructions: string | undefined;
    servicePassword: string | undefined;
    areInteractionLocked: boolean;
    state: "starting" | "suspending" | "suspended" | "running" | "failed";
    ownership: /* ... */;
    doesSupportSuspend: boolean;
};
```

**State Calculation Logic** (`web/src/core/usecases/serviceManagement/selectors.ts:159-176`):

```typescript
state: (() => {
    if (helmRelease.status === "failed") {
        return "failed";
    }

    if (helmRelease.status === "pending-install") {
        return "starting";
    }

    if (helmRelease.isSuspended) {
        // Key transition logic: Check if pods still exist
        return helmRelease.podNames.length === 0
            ? "suspended"      // Fully suspended
            : "suspending";    // Transitioning
    }

    return helmRelease.areAllTasksReady ? "running" : "starting";
})()
```

**State Transitions:**
- When suspension is requested, `isSuspended` is set to `true` but pods still exist → **"suspending"**
- Kubernetes gradually terminates pods → `podNames.length` decreases
- When all pods are gone (`podNames.length === 0`) → **"suspended"**
- Resume reverses this process

---

## 2.5 UI Layer: Service Card Component

### Rendering Pause/Resume Buttons

**File**: `web/src/ui/pages/myServices/MyServicesCards/MyServicesCard/MyServicesCard.tsx:299-325`

```typescript
{/* Pause Button - Shown when service is running and supports suspend */}
{service.doesSupportSuspend && service.state === "running" && (
    <Tooltip title={t("suspend service tooltip")}>
        <span>
            <IconButton
                disabled={service.areInteractionLocked}
                icon={getIconUrlByName("Pause")}  // ⏸ icon
                onClick={event => {
                    onRequestPauseOrResume();
                    event.stopPropagation();
                    event.preventDefault();
                }}
            />
        </span>
    </Tooltip>
)}

{/* Play/Resume Button - Shown when service is suspended */}
{service.state === "suspended" && (
    <Tooltip title={t("resume service tooltip")}>
        <span>
            <IconButton
                disabled={service.areInteractionLocked}
                icon={getIconUrlByName("PlayArrow")}  // ▶ icon
                onClick={onRequestPauseOrResume}
            />
        </span>
    </Tooltip>
)}
```

**Rendering Rules:**
1. **Pause button** appears only when:
   - `service.doesSupportSuspend === true`
   - `service.state === "running"`
   - `service.areInteractionLocked === false` (enabled state)

2. **Resume button** appears only when:
   - `service.state === "suspended"`
   - `service.areInteractionLocked === false` (enabled state)

3. During transitions (`"suspending"` or `"starting"`), no button is shown

### Component Props

**File**: `web/src/ui/pages/myServices/MyServicesCards/MyServicesCard/MyServicesCard.tsx:34-49`

```typescript
export type Props = {
    className?: string;
    evtAction: NonPostableEvt<"open readme dialog">;
    onRequestDelete: () => void;
    onRequestPauseOrResume: () => void;  // ← Callback handler
    onRequestLogHelmGetNotes: () => void;
    myServiceLink: Link;
    lastClusterEvent: /* ... */;
    onOpenClusterEventsDialog: () => void;
    onRequestChangeFriendlyName: (friendlyName: string) => void;
    onRequestChangeSharedStatus: (isShared: boolean) => void;
    groupProjectName: string | undefined;
    service: Service;
};
```

### Status Display

The card also displays the current state with appropriate messaging:

**File**: `web/src/ui/pages/myServices/MyServicesCards/MyServicesCard/MyServicesCard.tsx:253-289`

```typescript
{(() => {
    switch (service.state) {
        case "failed":
            return <Text typo="label 1">{t("failed")}</Text>;
        case "suspended":
            return <Text typo="label 1">{t("suspended")}</Text>;
        case "suspending":
            return <Text typo="label 1">{t("suspending")}...</Text>;
        case "starting":
            return (
                <Text typo="label 1">
                    {t("container starting")}
                    &nbsp;
                    <CircularProgress className={classes.circularProgress} />
                </Text>
            );
        case "running":
            return <MyServicesRunningTime /* ... */ />;
    }
})()}
```

---

## 2.6 Page Component: Wiring Handlers

The `MyServices` page component connects the UI to business logic:

**File**: `web/src/ui/pages/myServices/Page.tsx:278-282`

```typescript
const onRequestPauseOrResume = useConstCallback<
    MyServicesCardsProps["onRequestPauseOrResume"]
>(async ({ helmReleaseName }) =>
    serviceManagement.suspendOrResumeService({
        helmReleaseName: helmReleaseName
    })
);
```

This callback is passed down to the service cards:

**File**: `web/src/ui/pages/myServices/Page.tsx:354-361`

```typescript
<MyServicesCards
    className={classes.cards}
    isUpdating={isUpdating}
    services={services}
    getMyServiceLink={getMyServiceLink}
    catalogExplorerLink={catalogExplorerLink}
    onRequestDelete={onRequestDelete}
    onRequestPauseOrResume={onRequestPauseOrResume}  // ← Passed here
    onRequestLogHelmGetNotes={serviceManagement.logHelmGetNotes}
    /* ... */
/>
```

---

## 2.7 Business Logic: Redux Thunk

The core business logic lives in the `serviceManagement` usecase:

**File**: `web/src/core/usecases/serviceManagement/thunks.ts:170-202`

```typescript
suspendOrResumeService:
    (params: { helmReleaseName: string }) =>
    async (...args) => {
        const { helmReleaseName } = params;

        const [dispatch, getState, { onyxiaApi }] = args;

        // Step 1: Lock the service UI to prevent concurrent operations
        dispatch(
            actions.helmReleaseLocked({
                helmReleaseName,
                reason: "suspend"
            })
        );

        // Step 2: Get current state from Redux store
        const state = getState()[name];

        assert(state.stateDescription === "ready");

        const helmRelease = state.helmReleases.find(
            helmRelease => helmRelease.helmReleaseName === helmReleaseName
        );

        assert(helmRelease !== undefined);

        // Step 3: Toggle suspension state via API
        await onyxiaApi.helmUpgradeGlobalSuspend({
            helmReleaseName,
            value: !helmRelease.isSuspended  // Toggle current state
        });

        // Step 4: Refresh service list to get updated state
        await dispatch(thunks.update());

        // Step 5: Unlock the service UI
        dispatch(actions.helmReleaseUnlocked({ helmReleaseName }));
    }
```

**Flow Breakdown:**

1. **Locking**: Sets `areInteractionLocked = true` for this service
   - Disables all buttons (delete, pause/resume, share, etc.)
   - Prevents race conditions from multiple clicks

2. **State Retrieval**: Finds the current `HelmRelease` in Redux store
   - Reads `isSuspended` boolean value
   - Prepares to toggle it

3. **API Call**: Invokes `helmUpgradeGlobalSuspend` with toggled value
   - If currently suspended (`isSuspended = true`), calls with `value = false` (resume)
   - If currently running (`isSuspended = false`), calls with `value = true` (suspend)

4. **Refresh**: Calls `update()` thunk to fetch latest service list
   - Backend has updated the Helm release
   - Kubernetes is processing the change
   - UI needs to reflect new state (e.g., "suspending")

5. **Unlocking**: Sets `areInteractionLocked = false`
   - Re-enables buttons for user interaction

---

## 2.8 API Adapter Layer

The `onyxiaApi` adapter translates business logic calls into HTTP requests:

**File**: `web/src/core/adapters/onyxiaApi/onyxiaApi.ts:944-954`

```typescript
helmUpgradeGlobalSuspend: async ({ helmReleaseName, value }) => {
    if (value === true) {
        // Suspend the service
        await axiosInstance.post("/my-lab/app/suspend", {
            serviceID: helmReleaseName
        });
    } else {
        // Resume the service
        await axiosInstance.post("/my-lab/app/resume", {
            serviceID: helmReleaseName
        });
    }
}
```

**API Contract:**

**Interface Definition** (`web/src/core/ports/OnyxiaApi/OnyxiaApi.ts:71-74`):
```typescript
helmUpgradeGlobalSuspend: (params: {
    helmReleaseName: string;
    value: boolean;  // true = suspend, false = resume
}) => Promise<void>;
```

**Endpoints:**
- **POST `/my-lab/app/suspend`**
  - Request body: `{ serviceID: string }`
  - Action: Suspends the Helm release (sets replicas to 0)

- **POST `/my-lab/app/resume`**
  - Request body: `{ serviceID: string }`
  - Action: Resumes the Helm release (restores replicas)

---

## 2.9 Backend API (Expected Behavior)

While the backend code is not shown here, based on the frontend implementation, the API endpoints should:

### POST `/my-lab/app/suspend`

1. Receive `serviceID` (Helm release name)
2. Execute Helm upgrade with global suspend parameter:
   ```bash
   helm upgrade <serviceID> <chart> \
     --set global.suspend=true \
     --namespace <user-namespace>
   ```
3. Kubernetes updates deployment/statefulset replicas to 0
4. Pods begin terminating
5. Response: HTTP 200 (success)

### POST `/my-lab/app/resume`

1. Receive `serviceID` (Helm release name)
2. Execute Helm upgrade to remove suspend parameter:
   ```bash
   helm upgrade <serviceID> <chart> \
     --set global.suspend=false \
     --namespace <user-namespace>
   ```
3. Kubernetes restores original replica count
4. Pods begin starting
5. Response: HTTP 200 (success)

### GET `/my-lab/app` (List Services)

Returns array of `HelmRelease` objects with:
- `doesSupportSuspend`: Determined by chart capability (checks if chart supports `global.suspend`)
- `isSuspended`: Current suspension state (reads from Helm values)
- `podNames`: List of active pod names (from Kubernetes API)

---

## 2.10 Auto-Refresh Mechanism

The UI automatically refreshes to show transition states:

**File**: `web/src/core/usecases/serviceManagement/thunks.ts:83-104`

```typescript
await (async function scheduleUpdate() {
    const shouldKeepRefreshing =
        protectedSelectors.shouldKeepRefreshing(getState());

    if (!shouldKeepRefreshing) {
        return;
    }

    await new Promise(resolve => setTimeout(resolve, 3_000));

    if (ctxInner.completionStatus) {
        return;
    }

    dispatch(privateThunks.update({ doLogInCommandBar: false }));

    if (ctxInner.completionStatus) {
        return;
    }

    return scheduleUpdate();
})();
```

**Refresh Logic** (`web/src/core/usecases/serviceManagement/selectors.ts:267-273`):

```typescript
const shouldKeepRefreshing = createSelector(services, services => {
    assert(services !== null);

    return services.some(
        service =>
            service.state === "starting" ||
            service.state === "suspending"
    );
});
```

**Behavior:**
- When any service is in `"suspending"` or `"starting"` state, refresh every 3 seconds
- Stops refreshing when all services reach stable states (`"running"`, `"suspended"`, `"failed"`)
- Prevents unnecessary API calls when nothing is changing

---

## 2.11 State Transition Diagram

```
┌─────────────┐
│   RUNNING   │  (isSuspended=false, pods exist, tasks ready)
└──────┬──────┘
       │ User clicks Pause
       │ API: POST /my-lab/app/suspend
       ↓
┌─────────────┐
│ SUSPENDING  │  (isSuspended=true, pods still exist)
└──────┬──────┘
       │ Kubernetes terminates pods
       │ Auto-refresh detects podNames.length → 0
       ↓
┌─────────────┐
│  SUSPENDED  │  (isSuspended=true, podNames.length === 0)
└──────┬──────┘
       │ User clicks Resume
       │ API: POST /my-lab/app/resume
       ↓
┌─────────────┐
│  STARTING   │  (isSuspended=false, pods starting, tasks not ready)
└──────┬──────┘
       │ Kubernetes creates pods
       │ All tasks become ready
       ↓
┌─────────────┐
│   RUNNING   │  (Loop complete)
└─────────────┘
```

---

## 2.12 Error Handling & Edge Cases

### Chart Compatibility

Not all Helm charts support suspension:

```typescript
{service.doesSupportSuspend && service.state === "running" && (
    <IconButton /* ... Pause button */ />
)}
```

- If `doesSupportSuspend === false`, pause button never appears
- Backend determines this by checking if chart has `global.suspend` parameter support

### Concurrent Operations

The locking mechanism prevents conflicts:

```typescript
dispatch(
    actions.helmReleaseLocked({
        helmReleaseName,
        reason: "suspend"
    })
);
```

- `areInteractionLocked` becomes `true`
- All buttons are disabled: `disabled={service.areInteractionLocked}`
- Prevents user from:
  - Deleting while suspending
  - Suspending while already suspending
  - Changing shared status during transitions

### Non-Owned Services

Suspension only allowed for owned services:

```typescript
onRequestDelete: () => void;  // Only shown if ownership.isOwned
onRequestPauseOrResume: () => void;  // Only shown if ownership.isOwned
```

The page component filters out non-owned services before rendering controls.

### API Failures

If API call fails:
- Error bubbles up to thunk
- Service remains locked (no unlock action dispatched)
- User sees disabled buttons
- Manual page refresh may be required to unlock

**Improvement opportunity**: Add error handling with unlock on failure.

---

## 2.13 Testing the Feature

### Manual Testing Steps

1. **Deploy a service** that supports suspension (e.g., Jupyter, RStudio)
2. **Verify running state**:
   - Service card shows "running" status
   - Pause button (⏸) is visible
   - Resume button (▶) is not visible

3. **Click Pause**:
   - Button becomes disabled
   - Status changes to "suspending..." with loading indicator
   - After ~10-30 seconds, status changes to "suspended"
   - Resume button (▶) appears

4. **Click Resume**:
   - Button becomes disabled
   - Status changes to "starting..." with loading indicator
   - After ~30-60 seconds, status changes to "running"
   - Pause button (⏸) reappears

### API Testing

Using `curl` or Postman:

```bash
# Suspend a service
curl -X POST https://datalab.officialstatistics.org/my-lab/app/suspend \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"serviceID": "my-jupyter-release"}'

# Check status
curl https://datalab.officialstatistics.org/my-lab/app \
  -H "Authorization: Bearer $TOKEN"

# Resume the service
curl -X POST https://datalab.officialstatistics.org/my-lab/app/resume \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"serviceID": "my-jupyter-release"}'
```

### Unit Testing

Key areas to test:

1. **State calculation** (`selectors.ts`):
   ```typescript
   // Test: isSuspended=true, podNames=[] → "suspended"
   // Test: isSuspended=true, podNames=["pod-1"] → "suspending"
   // Test: isSuspended=false, areAllTasksReady=true → "running"
   ```

2. **Button rendering** (`MyServicesCard.tsx`):
   ```typescript
   // Test: doesSupportSuspend=true, state="running" → Pause button shown
   // Test: doesSupportSuspend=false → No pause button
   // Test: state="suspended" → Resume button shown
   ```

3. **Thunk logic** (`thunks.ts`):
   ```typescript
   // Test: suspendOrResumeService locks/unlocks correctly
   // Test: Toggles isSuspended value correctly
   // Test: Calls update() after API call
   ```

---

## 2.14 Administrator Operations & Scale Management

### Single Source of Truth Principle

**Critical Understanding**: The Helm chart values are the **authoritative source of truth** for service state. The UI is merely a view layer that reflects these values. This architectural decision enables administrators to manage suspensions at scale using direct Helm commands, bypassing the web interface entirely.

**State Derivation Flow:**
```
1. User clicks Pause (or admin runs helm command)
2. Helm values updated: global.suspend=true
3. Backend API returns: { isSuspended: true, ... }
4. UI derives state from backend data (never assumes success)
5. Auto-refresh (every 3s) keeps UI synchronized with reality
```

### Direct Helm Operations

Administrators can suspend/resume services directly via Helm CLI. These changes **automatically propagate to the UI** without requiring any special synchronization.

#### Suspend a Single Service

```bash
# Suspend a user's Jupyter service
helm upgrade my-jupyter-release inseefrlab/jupyter-python \
  --reuse-values \
  --set global.suspend=true \
  --namespace user-johndoe
```

**Critical Flag**: `--reuse-values` is **mandatory** to preserve existing configuration:
- Without it, Helm resets all values to chart defaults
- User loses custom passwords, resource limits, volume mounts, etc.
- Always use `--reuse-values` when only changing the suspend flag

#### Resume a Single Service

```bash
# Resume the service
helm upgrade my-jupyter-release inseefrlab/jupyter-python \
  --reuse-values \
  --set global.suspend=false \
  --namespace user-johndoe
```

### Batch Operations

#### Suspend All Services in a Namespace

```bash
#!/bin/bash
# suspend-all-services.sh

NAMESPACE="user-johndoe"

echo "Suspending all services in namespace: $NAMESPACE"

helm list -n "$NAMESPACE" --output json | \
  jq -r '.[].name' | \
  while read -r release; do
    echo "Suspending: $release"
    helm upgrade "$release" \
      --reuse-values \
      --set global.suspend=true \
      --namespace "$NAMESPACE"
  done

echo "All services suspended in $NAMESPACE"
```

#### Resume All Services in a Namespace

```bash
#!/bin/bash
# resume-all-services.sh

NAMESPACE="user-johndoe"

echo "Resuming all services in namespace: $NAMESPACE"

helm list -n "$NAMESPACE" --output json | \
  jq -r '.[].name' | \
  while read -r release; do
    echo "Resuming: $release"
    helm upgrade "$release" \
      --reuse-values \
      --set global.suspend=false \
      --namespace "$NAMESPACE"
  done

echo "All services resumed in $NAMESPACE"
```

#### Suspend Services Matching a Pattern

```bash
#!/bin/bash
# suspend-by-chart-type.sh

NAMESPACE="user-johndoe"
CHART_PATTERN="jupyter"  # Suspend all Jupyter notebooks

echo "Suspending all '$CHART_PATTERN' services in $NAMESPACE"

helm list -n "$NAMESPACE" --output json | \
  jq -r ".[] | select(.chart | contains(\"$CHART_PATTERN\")) | .name" | \
  while read -r release; do
    echo "Suspending: $release"
    helm upgrade "$release" \
      --reuse-values \
      --set global.suspend=true \
      --namespace "$NAMESPACE"
  done
```

### Cross-Namespace Operations

Suspend services across multiple user namespaces (e.g., for maintenance windows):

```bash
#!/bin/bash
# suspend-all-users.sh

# Get all user namespaces
kubectl get namespaces -l type=user --no-headers -o custom-columns=":metadata.name" | \
  while read -r namespace; do
    echo "Processing namespace: $namespace"

    # Suspend all services in this namespace
    helm list -n "$namespace" --output json | \
      jq -r '.[].name' | \
      while read -r release; do
        echo "  Suspending: $release"
        helm upgrade "$release" \
          --reuse-values \
          --set global.suspend=true \
          --namespace "$namespace" \
          2>/dev/null  # Suppress errors for charts that don't support suspend
      done
  done

echo "All user services suspended"
```

### Scheduled Operations (Cost Savings)

Use cron jobs to automatically suspend/resume services during off-hours:

```bash
# /etc/cron.d/onyxia-suspend-schedule

# Suspend all services at 6 PM on weekdays
0 18 * * 1-5 root /usr/local/bin/suspend-all-users.sh >> /var/log/onyxia-suspend.log 2>&1

# Resume all services at 8 AM on weekdays
0 8 * * 1-5 root /usr/local/bin/resume-all-users.sh >> /var/log/onyxia-resume.log 2>&1

# Suspend everything Friday evening
0 18 * * 5 root /usr/local/bin/suspend-all-users.sh >> /var/log/onyxia-suspend.log 2>&1

# Resume Monday morning
0 8 * * 1 root /usr/local/bin/resume-all-users.sh >> /var/log/onyxia-resume.log 2>&1
```

**Advanced Scheduling Example** (suspend after inactivity):

```bash
#!/bin/bash
# suspend-idle-services.sh

IDLE_THRESHOLD_HOURS=24

kubectl get namespaces -l type=user --no-headers -o custom-columns=":metadata.name" | \
  while read -r namespace; do
    helm list -n "$namespace" --output json | jq -c '.[]' | \
      while read -r release_json; do
        name=$(echo "$release_json" | jq -r '.name')
        updated=$(echo "$release_json" | jq -r '.updated')

        # Check if service has been idle for more than threshold
        last_update=$(date -d "$updated" +%s)
        now=$(date +%s)
        hours_idle=$(( ($now - $last_update) / 3600 ))

        if [ $hours_idle -gt $IDLE_THRESHOLD_HOURS ]; then
          echo "Suspending idle service: $namespace/$name (idle for ${hours_idle}h)"
          helm upgrade "$name" \
            --reuse-values \
            --set global.suspend=true \
            --namespace "$namespace"
        fi
      done
  done
```

### Verifying State Changes

#### Check if a Service is Suspended

```bash
# Method 1: Check Helm values
helm get values my-jupyter-release -n user-johndoe | grep suspend
# Output: global.suspend: true

# Method 2: Check Kubernetes deployments (replica count)
kubectl get deployment -n user-johndoe -l app=my-jupyter-release
# NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
# my-jupyter-release    0/0     0            0           2h
# ↑ READY=0/0 means suspended

# Method 3: Check if pods exist
kubectl get pods -n user-johndoe -l app=my-jupyter-release
# No resources found (when fully suspended)
```

#### List All Suspended Services

```bash
#!/bin/bash
# list-suspended-services.sh

NAMESPACE="user-johndoe"

echo "Suspended services in $NAMESPACE:"
echo "=================================="

helm list -n "$NAMESPACE" --output json | jq -c '.[]' | \
  while read -r release; do
    name=$(echo "$release" | jq -r '.name')

    # Check if global.suspend is true
    is_suspended=$(helm get values "$name" -n "$NAMESPACE" -o json | \
                   jq -r '.global.suspend // false')

    if [ "$is_suspended" = "true" ]; then
      echo "  - $name"
    fi
  done
```

### UI Synchronization

**How Users See Admin Changes:**

1. **Active User with Page Open**:
   - Auto-refresh mechanism polls every 3 seconds during transitions
   - User sees state change: `running` → `suspending` → `suspended`
   - No manual refresh required

2. **Idle User Returns to Page**:
   - Page load fetches latest Helm release data
   - UI immediately reflects suspended state
   - Resume button appears automatically

3. **Multiple Admins Operating Simultaneously**:
   - Helm is the single source of truth
   - No state conflicts or race conditions
   - Last write wins (standard Helm behavior)

**Important**: Changes made via `helm` CLI propagate to UI within 3 seconds (or on next page load).

### Production Best Practices

#### 1. Dry-Run Before Bulk Operations

```bash
# Test suspend command without actually executing
helm upgrade my-jupyter-release inseefrlab/jupyter-python \
  --reuse-values \
  --set global.suspend=true \
  --namespace user-johndoe \
  --dry-run
```

#### 2. Logging and Auditing

```bash
#!/bin/bash
# suspend-with-logging.sh

LOG_FILE="/var/log/onyxia-admin-operations.log"

log() {
  echo "[$(date -u +"%Y-%m-%d %H:%M:%S UTC")] $*" | tee -a "$LOG_FILE"
}

suspend_service() {
  local namespace=$1
  local release=$2

  log "SUSPEND: Starting suspension of $namespace/$release"

  if helm upgrade "$release" \
       --reuse-values \
       --set global.suspend=true \
       --namespace "$namespace" 2>&1 | tee -a "$LOG_FILE"; then
    log "SUSPEND: Successfully suspended $namespace/$release"
    return 0
  else
    log "SUSPEND: FAILED to suspend $namespace/$release"
    return 1
  fi
}
```

#### 3. Backup Before Bulk Operations

```bash
# Backup all Helm releases before mass suspension
BACKUP_DIR="/backup/helm-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BACKUP_DIR"

helm list -n user-johndoe --output json | jq -r '.[].name' | \
  while read -r release; do
    helm get values "$release" -n user-johndoe > "$BACKUP_DIR/${release}.yaml"
  done
```

#### 4. Gradual Rollout

```bash
#!/bin/bash
# suspend-gradual.sh - Suspend in batches with delays

NAMESPACE="user-johndoe"
BATCH_SIZE=5
DELAY_SECONDS=10

helm list -n "$NAMESPACE" --output json | jq -r '.[].name' | \
  split -l "$BATCH_SIZE" - | \
  while read -r batch_file; do
    echo "Processing batch: $batch_file"

    cat "$batch_file" | while read -r release; do
      helm upgrade "$release" \
        --reuse-values \
        --set global.suspend=true \
        --namespace "$NAMESPACE" &
    done

    wait  # Wait for batch to complete
    echo "Waiting ${DELAY_SECONDS}s before next batch..."
    sleep "$DELAY_SECONDS"
  done
```

### Kubernetes-Level Operations

For emergency situations, administrators can also operate at the Kubernetes level:

```bash
# Emergency: Scale down all deployments in a namespace
kubectl scale deployment --all --replicas=0 -n user-johndoe

# Resume: Restore to 1 replica (may not be original count)
kubectl scale deployment --all --replicas=1 -n user-johndoe
```

**Warning**: Kubernetes-level scaling bypasses Helm and won't update `global.suspend` value. Use Helm commands whenever possible to maintain consistency.

### Monitoring and Metrics

#### Count Suspended Services

```bash
#!/bin/bash
# count-suspended.sh

echo "Suspended Services Report"
echo "========================="
echo ""

total_services=0
total_suspended=0

kubectl get namespaces -l type=user --no-headers -o custom-columns=":metadata.name" | \
  while read -r namespace; do
    count=$(helm list -n "$namespace" 2>/dev/null | wc -l)
    total_services=$((total_services + count))

    suspended=$(helm list -n "$namespace" --output json 2>/dev/null | \
                jq '[.[] | select(.chart | contains("suspended"))] | length')
    total_suspended=$((total_suspended + suspended))

    echo "Namespace: $namespace"
    echo "  Total: $count | Suspended: $suspended"
  done

echo ""
echo "TOTAL SERVICES: $total_services"
echo "TOTAL SUSPENDED: $total_suspended"
echo "SUSPENSION RATE: $(awk "BEGIN {printf \"%.2f%%\", ($total_suspended/$total_services)*100}")"
```

### Troubleshooting Admin Operations

#### Service Won't Suspend

```bash
# Check if chart supports global.suspend
helm show values inseefrlab/jupyter-python | grep -A5 "global:"
# Look for suspend parameter

# Check current values
helm get values my-jupyter-release -n user-johndoe --all

# Force suspend with explicit values
helm upgrade my-jupyter-release inseefrlab/jupyter-python \
  --reuse-values \
  --set global.suspend=true \
  --set replicas=0 \
  --namespace user-johndoe
```

#### Service Stuck in "Suspending" State

```bash
# Check pod status
kubectl get pods -n user-johndoe -l app=my-jupyter-release

# Force delete stuck pods
kubectl delete pod -n user-johndoe -l app=my-jupyter-release --force --grace-period=0

# Check for PVC issues (may prevent pod termination)
kubectl get pvc -n user-johndoe
```

#### Revert a Failed Operation

```bash
# Use backup to restore previous state
helm upgrade my-jupyter-release inseefrlab/jupyter-python \
  --values "$BACKUP_DIR/my-jupyter-release.yaml" \
  --namespace user-johndoe
```

---

## 2.15 Key Takeaways

### Design Patterns Used

1. **State Machine Pattern**: Services transition through well-defined states
2. **Optimistic Locking**: UI locks during operations to prevent race conditions
3. **Polling Pattern**: Auto-refresh monitors transition states
4. **Adapter Pattern**: `onyxiaApi` abstracts backend implementation

### Performance Considerations

- Auto-refresh only activates during transitions (not always running)
- 3-second polling interval balances responsiveness vs. API load
- Locking prevents redundant API calls from multiple clicks

### Extensibility

The feature is designed for extension:
- Add batch suspend/resume by iterating over multiple `helmReleaseName` values
- Add scheduling (suspend at night, resume in morning) by adding cron logic to backend
- Add cost savings estimates by tracking suspended time and resource usage

---

## 2.16 File Reference Quick Index

### Part 1: Service Visibility

| Layer | File Path | Key Functionality |
|-------|-----------|-------------------|
| **Backend API Endpoint** | `api/onyxia-api/src/main/java/fr/insee/onyxia/api/controller/api/mylab/MyLabController.java:71-109` | `/my-lab/services` endpoint |
| **Backend Service Logic** | `api/onyxia-api/src/main/java/fr/insee/onyxia/api/services/impl/HelmAppsService.java:164-199` | `getUserServices()` - listing & filtering |
| **Backend Metadata Secret** | `api/onyxia-api/src/main/java/fr/insee/onyxia/api/services/impl/HelmAppsService.java:286-358` | `getHelmApp()` - secret reading |
| **Backend Secret Creation** | `api/onyxia-api/src/main/java/fr/insee/onyxia/api/services/impl/kubernetes/KubernetesService.java:256` | Secret creation on install |
| **Frontend API Adapter** | `web/src/core/adapters/onyxiaApi/onyxiaApi.ts:646-749` | `listHelmReleases()` |
| **Frontend State Update** | `web/src/core/usecases/serviceManagement/thunks.ts:389-467` | `update()` thunk, logo lookup |
| **Frontend Service Selector** | `web/src/core/usecases/serviceManagement/selectors.ts:46-183` | Ownership filtering, service transformation |

### Part 2: Suspend/Resume

| Layer | File Path | Key Exports |
|-------|-----------|-------------|
| **Data Model** | `web/src/core/ports/OnyxiaApi/HelmRelease.ts` | `HelmRelease` type |
| **Service Type** | `web/src/core/usecases/serviceManagement/selectors.ts` | `Service` type, state calculation |
| **API Interface** | `web/src/core/ports/OnyxiaApi/OnyxiaApi.ts` | `helmUpgradeGlobalSuspend` signature |
| **API Adapter** | `web/src/core/adapters/onyxiaApi/onyxiaApi.ts:944-954` | `helmUpgradeGlobalSuspend` implementation |
| **Business Logic** | `web/src/core/usecases/serviceManagement/thunks.ts:170-202` | `suspendOrResumeService` thunk |
| **Page Component** | `web/src/ui/pages/myServices/Page.tsx:278-282` | `onRequestPauseOrResume` handler |
| **Card Component** | `web/src/ui/pages/myServices/MyServicesCards/MyServicesCard/MyServicesCard.tsx:299-325` | Pause/Resume button rendering |

---

## Conclusion

### Service Visibility Architecture

The Onyxia service visibility system is a multi-layered architecture where:

1. **Backend controls access**: Namespace filtering and ownership/sharing checks happen server-side
2. **Metadata secrets are critical**: The `sh.onyxia.release.v1.*` secrets store essential metadata including catalogId and owner
3. **Frontend provides safety checks**: The selector layer applies a secondary ownership filter
4. **Icon lookup is separate from visibility**: Services can appear without icons if catalogId doesn't match

When debugging missing services, the key is to trace through each layer:
- Is the Helm release in the right namespace?
- Does the metadata secret exist and contain correct data?
- Is the service returned by the API?
- Does the frontend ownership check pass?

### Suspend/Resume Feature

The suspend/resume feature demonstrates clean separation of concerns:
- UI components focus on rendering and user interaction
- Thunks coordinate async operations with proper state management
- API adapters abstract backend communication
- Selectors compute derived state efficiently

The feature provides significant value by allowing users to conserve resources without losing their service configurations, making it easier to manage costs and resource allocation in the Onyxia platform.

### Key Architectural Insights

Both systems share common architectural patterns:
- **Helm as the source of truth**: All state derives from Helm releases and their values
- **Kubernetes Secrets for metadata**: Onyxia uses companion secrets to track custom metadata
- **Layered filtering**: Both backend and frontend apply visibility/access rules
- **Polling for transitions**: Auto-refresh mechanisms keep the UI synchronized during state changes
