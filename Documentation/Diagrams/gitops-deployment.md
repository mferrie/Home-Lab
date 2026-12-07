## Deployment Architecture
```mermaid
flowchart TB

    subgraph Source["Source Control - Forgejo"]
        Repo["Homelab Repository"]

        subgraph RepoStructure["Repository Organization"]
            Docs["Documentation/"]
            K3sManifests["k3s/"]
            Docker["Docker/"]
            Incidents["Incident Reports/"]
        end

        Repo --> Docs
        Repo --> K3sManifests
        Repo --> Docker
        Repo --> Incidents
    end

    subgraph GitOps["GitOps Controller"]
        ArgoApps["Argo CD Application Definitions"]
        Argo["Argo CD"]
        Sync["Automated / Declarative Reconciliation"]
    end

    subgraph Config["Kubernetes Configuration"]
        YAML["Kubernetes Manifests"]
        Helm["Helm Values"]
        Sealed["SealedSecret Resources"]
    end

    subgraph Cluster["k3s Cluster"]
        Controller["Kubernetes API Server"]
        SecretController["Sealed Secrets Controller"]
        Secrets["Kubernetes Secrets"]

        subgraph Workloads["Deployed Applications"]
            Infra["Infrastructure Services"]
            Observability["LGTM Stack"]
            UserApps["Application Workloads"]
        end
    end

    Repo --> ArgoApps
    ArgoApps --> Argo
    Argo --> Sync

    Sync --> YAML
    Sync --> Helm
    Sync --> Sealed

    YAML --> Controller
    Helm --> Controller
    Sealed --> Controller

    Controller --> SecretController
    SecretController --> Secrets

    Controller --> Infra
    Controller --> Observability
    Controller --> UserApps

    Secrets --> UserApps

    subgraph Standalone["Outside Kubernetes"]
        Compose["Docker Compose"]
        HomeAssistant["Home Assistant + Mosquitto"]
        Compose --> HomeAssistant
    end

    Docker --> Compose

    classDef source fill:#dceeff,stroke:#3572a5,color:#172b40
    classDef gitops fill:#f0e4ff,stroke:#8155a6,color:#332044
    classDef cluster fill:#e5f3e5,stroke:#43834a,color:#193c1d
    classDef standalone fill:#fff0d9,stroke:#bd8735,color:#493315

    class Repo,Docs,K3sManifests,Docker,Incidents source
    class ArgoApps,Argo,Sync gitops
    class YAML,Helm,Sealed,Controller,SecretController,Secrets,Infra,Observability,UserApps cluster
    class Compose,HomeAssistant standalone
```
