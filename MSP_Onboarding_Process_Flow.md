# MSP Tenant Onboarding Process Flow

> **Purpose:** Documents the automated onboarding flow introduced by the MSP Automation Suite.  
> **Audience:** MSP Engineers, Platform Engineering, Partner Integrations.  
> **Status:** Proposed — MVP (Phase 1)

---

## Onboarding Flow

```mermaid
flowchart TD
    A([MSP Engineer\nStarts Onboarding]) --> B[Enter Client Details\nName · Industry · SLA Tier]

    B --> C{Industry\nRecognized?}

    C -- Yes --> D[Chatbot Generates\nPre-filled Config\nbased on industry best practices]
    C -- No --> E[Chatbot Prompts\nfor Manual Inputs\nwith guided defaults]
    E --> D

    D --> F[MSP Reviews Config\nIsolation · Encryption · Policies · Quotas]

    F --> G{MSP Approves?}

    G -- No → Adjust --> F
    G -- Yes --> H[System Provisions Tenant]

    H --> H1[Assign RBAC Role\nvia API]
    H --> H2[Generate Per-Tenant\nEncryption Key Pair]
    H --> H3[Apply Industry\nPolicy Template]
    H --> H4[Set Resource\nQuota Limits]

    H1 & H2 & H3 & H4 --> I{Provisioning\nValidation}

    I -- Pass --> J[Tenant Goes Live\nin MSP Dashboard]
    I -- Fail --> K[Auto-Rollback\n+ Alert to MSP Engineer]
    K --> F

    J --> L[Isolation Verification\nCross-tenant access test]
    L --> M{Isolation\nConfirmed?}
    M -- Yes --> N([Tenant Active\nHealthy on Dashboard])
    M -- No --> O[Quarantine Tenant\n+ Page On-Call]
    O --> K
```

---

## Key Rotation Flow

> Runs automatically every 6–24 hours per tenant. No MSP action required.

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant KM as Key Manager
    participant T as Tenant Vault
    participant AC as Agent Cloud

    S->>KM: Trigger rotation (per tenant schedule)
    KM->>KM: Generate new public key
    KM->>T: Push new public key
    T-->>KM: Acknowledge
    KM->>AC: Log rotation event
    AC-->>KM: Confirmed

    Note over KM,T: Old public key deprecated after grace window
    Note over T: Private key unchanged — data always accessible
    Note over AC: Agent Cloud monitors KM health continuously
```

---

## Anomaly Detection Flow (MCP-Gated)

```mermaid
flowchart LR
    A[Splunk Data Layer\nAll tenant telemetry] --> B[MCP Inference\nAnomaly detection model]
    B --> C{Anomaly\nDetected?}
    C -- No --> A
    C -- Yes --> D[Classify Severity\nLow · Medium · Critical]
    D --> E{Severity}
    E -- Low --> F[Log to Dashboard\nno alert]
    E -- Medium --> G[Push Alert\nto MSP Engineer]
    E -- Critical --> H[Page On-Call\n+ Auto-isolate tenant]
    H --> I[Agent Cloud\nMonitors MCP health]
    I --> B
```

---

## States & Definitions

| Status | Meaning | MSP Action Required |
|--------|---------|-------------------|
| 🟢 Healthy | All backups current, SLA met, no anomalies | None |
| 🟡 Warning | Backup delayed >4 hrs OR SLA at risk | Review within 4 hrs |
| 🔴 Critical | Backup failed OR isolation breach detected | Immediate response |
| ⚫ Provisioning | Tenant onboarding in progress | None (automated) |
| 🔵 Quarantined | Isolation check failed; tenant suspended | Investigation required |

---

## Onboarding Time Targets

| Step | Current (Manual) | Target (Automated) |
|------|-----------------|-------------------|
| Config generation | 4–8 hrs | < 5 min |
| RBAC provisioning | 2–4 hrs | < 1 min (API) |
| Encryption setup | 1–2 hrs | < 1 min (automated) |
| Validation & testing | 4–8 hrs | < 15 min |
| **Total** | **2–4 days** | **< 30 min** |

---

*Maintained by Rubrik Platform Engineering. For questions, open an issue or contact the MSP Platform team.*
