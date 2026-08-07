# Infrastructure Analysis Report

## 1. Resource Utilization Metrics (Baseline)
*Record the baseline resource usage from the local setup (with Locust load test).*

### Backend
- **CPU**: Peak: `69.19%` / Average: `36.22%` (Significant spike due to password hashing)
- **RAM**: Peak: `39.48 MiB` / Average: `34.75 MiB`
- **Disk**: Storage growth rate: `Negligible` / I/O patterns: `Low (Logging)`
- **Network**: Internal traffic: `High (DB Queries/Inserts)` / External traffic: `High (API requests from load test)`

### Frontend
- **CPU**: Peak: `17.26%` / Average: `15.44%` (Nginx proxying and serving static files)
- **RAM**: Peak: `6.85 MiB` / Average: `6.31 MiB`
- **Disk**: Storage growth rate: `None` / I/O patterns: `Read-only`
- **Network**: Internal traffic: `High (Proxying to backend)` / External traffic: `High`

### Database
- **CPU**: Peak: `10.82%` / Average: `5.87%`
- **RAM**: Peak: `212.00 MiB` / Average: `181.31 MiB` (Increased heavily during active transactions)
- **Database Metrics**: Latency: `< 5ms` / Storage: `Projected steady growth (~1-5 GB/month) due to user registrations and data creation` / Throughput: `~500 req/s`

### Performance Bottlenecks
- **Resource Constraints**: Backend CPU becomes a massive bottleneck during password hashing (registrations/logins), scaling up to almost 70% locally. Database RAM also spikes during heavy transactional loads.
- **Scaling Limitations**: The PostgreSQL database will become a bottleneck at higher throughputs if connections aren't pooled, and its storage will need continuous monitoring and scaling as the active user base grows.
- **Most Resource-intensive Components**: Backend (CPU for hashing), Database (RAM for transactions), Frontend (CPU).

## 2. Dependency Analysis

### Service Dependencies
- **Direct dependencies**: 
  - `User` -> `Load Balancer` -> `Frontend` (React)
  - `User` / `Frontend` -> `Load Balancer` -> `Backend` (Go Fiber)
  - `Backend` -> `Database` (PostgreSQL)
  - `Prometheus Postgres Exporter` -> `Database`
  - `Prometheus` -> `Backend` (metrics), `Postgres Exporter` (metrics)
  - `Promtail` (reads logs) -> `Loki`
  - `Grafana` -> `Prometheus`, `Loki`
- **Shared resources**: 
  - **Container Registry**: Used by both `test` and `prod` to pull images.
  - **GitLab CI/CD Runners**: Used for deploying to both environments.
  - **DNS/Domain**: Central DNS routing traffic to environment-specific subdomains.

### Data Flow & Network Analysis
- **Network usage during peak hours**: Expected to be dominated by external egress (serving UI/API data to the internet) and internal DB traffic (queries/responses).
- **Latency-sensitive relationships**: `Backend` -> `Database` requires sub-millisecond latency (should reside in the same VPC/AZ, meaning the same private network and physical datacenter).
- **Bandwidth-intensive operations**: Log shipping (`Promtail` -> `Loki`), CI/CD deployments (automated code updates) pushing/pulling from the Container Registry.

---

## 3. Infrastructure Specifications (Kubernetes)

### Cluster Requirements (EKS/GKE Standard)
- **Environments**: Test, Prod
- **Production High Availability (HA)**: Multiple availability zones (physically separate datacenters) to ensure the app stays online if one datacenter fails.
- **Node Groups/Pools** (Groups of servers assigned to specific tasks):
  - `monitoring`: Grafana, Prometheus, Loki, Promtail/Alloy
  - `tools`: ArgoCD, External DNS, GitLab K8s Runners
  - `main`: Sample application pods
- **Autoscaling**: Horizontal autoscaling enabled.

### Security & Access
- **Authentication**: Cloud Provider SSO (Single Sign-On like AWS IAM Identity Center / Google Cloud Identity) for infrastructure access. Standard secure tokens (JWT) for the application end-users.
- **User Access (RBAC)**: Kubernetes Role-Based Access Control (RBAC) groups mapped directly to cloud IAM (Identity and Access Management) roles. (e.g., `developers` get read-only access to the `test` cluster namespace, `platform-engineers` get full `cluster-admin`).
- **IAM Strategy**: Least privilege (users only get the permissions they absolutely need), instance profiles/service accounts.
- **Network Security**: TLS certificates (for HTTPS encryption), Security Groups / Firewalls (to block unauthorized traffic).
- **Load Balancing**: External (public facing), Internal (private routing).
- **DNS (Domain Name System)**: Public zones (for internet users), Private zones (for internal server-to-server names).

### Storage & Backups
- **Database**: Managed PostgreSQL with HA (High Availability redundancy) for prod.
- **Backups**: Daily backups, PITR (Point-In-Time Recovery - allowing you to restore the database to any exact minute in the past) enabled. Retain 7 days of logs, 30 daily backups (prod).
- **Container Registry**: Private registry to store our Docker images.
- **Encryption**: All storage encrypted at rest (data is scrambled on the hard drives).
