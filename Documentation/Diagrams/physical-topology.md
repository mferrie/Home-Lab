## Cluster Architecture
```mermaid
flowchart TB
    Internet["Internet / External Network"]
    Clients["Client Devices"]
    LAN["Local Network"]

    Internet --> LAN
    Clients --> LAN

    subgraph Access["Network Access"]
        WG["WireGuard VPN"]
        MLB["MetalLB - L2 Load Balancer"]
    end

    LAN --> WG
    LAN --> MLB

    subgraph Cluster["Hybrid k3s Cluster - 21 GB RAM"]

        subgraph Pi3["Node 1 - Raspberry Pi 3 | ARM64 | 1 GB"]
            direction TB
            P3Traefik["Traefik Ingress"]
            P3DNS["Pi-hole + Unbound"]
        end

        subgraph Dell["Node 2 - Dell Latitude 7490 | x86_64 | 16 GB"]
            direction TB
            DControl["k3s Control Plane"]
            DArgo["Argo CD"]
            DApps["Primary Application Workloads"]
            DGit["Forgejo"]
            DStorage["Longhorn Storage"]
        end

        subgraph Pi4["Node 3 - Raspberry Pi 4 | ARM64 | 4 GB"]
            direction TB
            P4Apps["Lightweight Application Workloads"]
            P4Storage["Longhorn Storage Replica"]
        end
    end

    MLB --> P3Traefik

    P3DNS -.-> LAN
    P3Traefik --> DApps
    P3Traefik --> P4Apps

    DGit --> DArgo
    DArgo --> DControl

    DStorage <--> P4Storage

    HA["Standalone Docker Deployment<br/>Home Assistant + Mosquitto"]

    LAN -.-> HA

    classDef hardware fill:#dceeff,stroke:#3572a5,color:#172b40
    classDef platform fill:#e5f3e5,stroke:#43834a,color:#193c1d
    classDef external fill:#fff0d9,stroke:#bd8735,color:#493315

    class Pi3,Dell,Pi4 hardware
    class WG,MLB,P3Traefik,P3DNS,DControl,DArgo,DStorage,P4Storage platform
    class Internet,Clients,LAN,HA external
```
