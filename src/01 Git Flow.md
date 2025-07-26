# Git Flow: Feature to Production

This repository uses an environment-based branching model to promote code through multiple stages before reaching production.

## 🔀 Branching Strategy

- **`feat/*`**: Feature branches for individual tasks or changes.
- **`dev`**: Integrates features for internal QA and development testing.
- **`staging`**: Pre-production branch for final validation and UAT.
- **`main` / `production`**: Stable production-ready code.

## 🗂️ Branch Promotion Flow

```mermaid
%%{init: {"theme": "default"}}%%
flowchart LR
  subgraph Feature Development
    FEAT1[feat/login-form]
    FEAT2[feat/dashboard-ui]
  end

  FEAT1 --> DEV[dev]
  FEAT2 --> DEV

  DEV --> STAGE[staging]
  STAGE --> PROD[main / production]

  classDef feat fill:#e0f7fa,stroke:#26c6da;
  classDef env fill:#f1f8e9,stroke:#8bc34a,font-weight:bold;

  class FEAT1,FEAT2 feat;
  class DEV,STAGE,PROD env;
```


## 🧭 Branching Model

```mermaid
flowchart LR
  FEAT1[feat/*] --> DEV[dev]
  DEV --> STAGING[staging]
  STAGING --> MAIN[main / production]
  MAIN --> TAG[🔖 GitHub Release]

  classDef feat fill:#e0f7fa,stroke:#26c6da;
  classDef env fill:#f1f8e9,stroke:#8bc34a,font-weight:bold;
  class FEAT1 feat;
  class DEV,STAGING,MAIN env;
```

This repo uses a two-stage deployment flow:

- ✅ **Merge to `main` → Automatic deploy to Staging**
- ✅ **Create Git Tag (via GitHub Release) → Deploy to Production**

This gives us:
- Continuous integration + delivery to **staging**
- Controlled, manual promotion to **production**

---

## 🔀 Git Flow Diagram

```mermaid
flowchart LR
  FEAT[feat/*] --> DEV[dev]
  DEV --> MAIN[main]
  MAIN --> STAGING[🚀 Deploy: Staging]
  TAG[v1.2.0] --> PROD[🚀 Deploy: Production]

  classDef feat fill:#e0f7fa,stroke:#26c6da;
  classDef env fill:#f1f8e9,stroke:#8bc34a,font-weight:bold;
  class FEAT,DEV feat;
  class MAIN,STAGING,PROD env;

