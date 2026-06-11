```mermaid
graph TB
    subgraph Internet
        A[Users]
        B[Admin - My IP]
    end

    subgraph AWS us-east-1a
        subgraph VPC - Default
            subgraph Public Subnet
                SG[Security Group\nweek2-web-server-sg]
                EC2[EC2 t3.micro\nweek2-web-server\n44.192.42.248]
                APACHE[Apache 2.4.67\nPort 80]
            end
        end
    end

    A -->|HTTP port 80| SG
    B -->|SSH port 22| SG
    SG --> EC2
    EC2 --> APACHE
```

