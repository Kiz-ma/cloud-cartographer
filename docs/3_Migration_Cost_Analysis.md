# Migration Cost Analysis: AWS vs. GCP

## 1. Full Cloud Implementation Monthly Cost Estimate (European Region)

### AWS Total Monthly Cost: `~$803`
- **Compute (EKS, EC2)**: `$471` (Includes $146 for 2x EKS clusters, and $325 for EC2 nodes: `t3.medium` on-demand for main/monitoring, spot for tools)
- **Storage (EBS, S3)**: `$21` (20GB gp3 per node + S3 for Loki logs)
- **Database (RDS)**: `$140` (`db.t3.medium` Multi-AZ for Prod, `db.t3.micro` Single-AZ for Test, plus backup storage)
- **Network (VPC, NAT, ALB, Egress)**: `$171` (2 ALBs, 3 NAT Gateways, ~200GB Egress)
- **Other (ECR, Route53, etc.)**: `$0` (Fits mostly in free tiers/negligible)

### GCP Total Monthly Cost: `~$582`
- **Compute (GKE, Compute Engine)**: `$332` (Includes $73 for 1 Regional GKE cluster + 1 free Zonal cluster, and $259 for `e2-medium` nodes: on-demand for main/monitoring, spot for tools)
- **Storage (Persistent Disk, Cloud Storage)**: `$10` (20GB pd-standard per node + GCS for Loki)
- **Database (Cloud SQL)**: `$145` (Custom 2vCPU/4GB HA for Prod, micro for Test)
- **Network (VPC, Cloud NAT, LB, Egress)**: `$95` (Cloud Load Balancing, Cloud NAT, Standard Tier Egress)
- **Other (Artifact Registry, Cloud DNS, etc.)**: `$0` (Fits in free tiers)

---

## 2. Estimation Methodology & Mathematical Calculations
*The exact formulas used to derive the estimated pricing and traffic limits.*

### A. Compute Cost Calculation (730 Hours/Month)
Cloud providers standardize a billing month as **730 hours**.
- **AWS On-Demand Compute:** 8 total `t3.medium` nodes × ~$0.050/hr (EU pricing) × 730 hours = **~$292/mo**.
- **AWS Spot Compute:** 3 total `t3.medium` nodes × ~$0.015/hr (EU Spot pricing) × 730 hours = **~$33/mo**.

### B. Egress Traffic Calculation (200 GB/Month)
We calculate egress based on Daily Active Sessions rather than peak load test throughput to estimate realistic monthly costs.
- **Payload Size:** Initial React frontend load (~1.5 MB) + typical API JSON responses over a session (~0.5 MB) = **~2 MB per session**.
- **Daily Traffic:** Assuming 3,000 daily active user sessions: `3,000 sessions × 2 MB = 6,000 MB (6 GB) / day`.
- **Monthly Traffic:** `6 GB/day × 30 days = 180 GB / month`.
- We round this up to a flat **200 GB/month** safe buffer to account for unoptimized images and external API webhooks.
*(Note: Ingress traffic, such as users uploading data to the platform, is 100% free on both AWS and GCP and is excluded from these calculations).*

---

## 3. Infrastructure Component Sizing Decisions
*Explain the infrastructure sizing decisions and potential scaling requirements.*
- **Development/Test Environment**: Scaled down to a single availability zone (single datacenter) for the Database and Kubernetes cluster, utilizing spot instances (discounted, temporary servers) for CI/CD runners to minimize costs. Nodes are `t3.medium`/`e2-medium` (2vCPU, 4GB RAM) to adequately run the memory-heavy monitoring stack without crashing from running out of memory (OOM).
- **Production Environment**: High Availability (HA) is critical. Servers are spread across at least 2 Availability Zones (physically separate datacenters). The `main` backend group runs 4x `t3.medium` instances to handle the 70% CPU spikes observed during registration/login password encryption load tests. The Database is deployed in Multi-AZ/Regional HA mode to survive any single datacenter failures.
- **Post-Launch Optimization (Autoscaling)**: The 4-node estimate represents the maximum capacity needed for "launch day hype" (high registration volume). Once traffic normalizes, Kubernetes Autoscalers will dynamically turn off idle servers. During average days, the `main` node group will automatically scale down to 2 nodes (saving ~$60/month on AWS and ~$50/month on GCP).

---

## 4. Data Transfer Costs
*Calculate based on documented traffic patterns.*
- **Internal Data Transfer**: High traffic observed between the Backend and Database. Kept within the same VPC/AZ (same network and datacenter) where possible to avoid charges, except for Production HA synchronization.
- **External Egress (Outbound Traffic)**: Serving 1000 simultaneous users' API and static UI traffic is estimated at 200GB/month. On AWS (~$0.09/GB) = ~$18. On GCP (Standard Tier, 200GB free) = $0.
- **Cross-AZ Data Transfer**: Production database synchronization and inter-server communication across different datacenters (AZs) will incur ~$0.01/GB in both directions (~$5-10/month).

---

## 5. Evaluation and Conclusion
*Explain the benefits and drawbacks of full cloud implementation based on this analysis.*
- **Benefits**: Turn-key High Availability (automatic failover if a datacenter goes down), infinitely scalable storage (S3/GCS) for our logs, and automatic scaling to handle traffic spikes without manual intervention.
- **Drawbacks (Cost/Complexity)**: Significant monthly Operational Expenses (~$500-$750) compared to a single physical server, primarily driven by managed service fees (like NAT Gateways for security, and Kubernetes control planes) and redundant backup resources that sit idle during off-peak hours.

---

## 6. Official Pricing Documentation References
*Link to the saved calculator estimates.*
- AWS Estimate Link: `___`
- GCP Estimate Link: `___`
