## Services Architecture
```mermaid
flowchart TB

    subgraph Network["Networking and Ingress"]
        Clients["LAN / VPN Clients"]
        DNS["Pi-hole + Unbound"]
        MetalLB["MetalLB"]
        Traefik["Traefik"]
        Cert["cert-manager"]
    end

    subgraph GitOps["GitOps and Configuration"]
        Forgejo["Forgejo Git Repository"]
        Argo["Argo CD"]
        Sealed["Sealed Secrets"]
        K8sSecrets["Kubernetes Secrets"]
    end

    subgraph Platform["Kubernetes Platform"]
        K3s["k3s Cluster"]
        Apps["Application Workloads"]
    end

    subgraph Storage["Persistent Storage"]
        PVC["Persistent Volume Claims"]
        LH["Longhorn"]
        DellSSD["Dell SSD"]
        Pi4SSD["Pi 4 SSD"]
    end

    subgraph Observability["Observability - LGTM"]
        Prom["Prometheus"]
        Alloy["Grafana Alloy"]
        Loki["Loki"]
        Tempo["Tempo"]
        Grafana["Grafana"]
    end

    Clients -.-> DNS
    Clients --> MetalLB
    MetalLB --> Traefik
    Cert --> Traefik
    Traefik --> Apps

    Forgejo --> Argo
    Argo --> K3s
    Sealed --> K8sSecrets
    K8sSecrets --> Apps

    K3s --> Apps
    Apps --> PVC
    PVC --> LH
    LH <--> DellSSD
    LH <--> Pi4SSD

    K3s -.-> Prom
    K3s -.-> Alloy
    K3s -.-> Tempo

    Prom --> Grafana
    Alloy --> Loki
    Loki --> Grafana
    Tempo --> Grafana

    classDef network fill:#dceeff,stroke:#3572a5,color:#172b40
    classDef gitops fill:#f0e4ff,stroke:#8155a6,color:#332044
    classDef storage fill:#e5f3e5,stroke:#43834a,color:#193c1d
    classDef observability fill:#fff0d9,stroke:#bd8735,color:#493315

    class DNS,MetalLB,Traefik,Cert network
    class Forgejo,Argo,Sealed,K8sSecrets gitops
    class PVC,LH,DellSSD,Pi4SSD storage
    class Prom,Alloy,Loki,Tempo,Grafana observability
```
