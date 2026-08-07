# Risk Assessment & Management Plan

## 1. Cost Management Controls
*Explain your approach to cost control mechanisms for cloud resources.*
- **Billing Alerts and Budgets**: Implementation details (`Set hard budgets at 100% of estimated monthly cost ($803 for AWS, $582 for GCP). Configure email alerts at 80% and 100% utilization.`).
- **Monitoring Strategy**: Resource monitoring and cost tracking using cloud provider tools (`Enable AWS Cost Explorer / GCP Billing Reports for anomaly detection and tag-based cost breakdown. Use our custom Prometheus stack to track actual pod-level resource usage.`).

## 2. Resource Optimization Strategy
*Demonstrate free tier maximization and explain the impact of optimization on costs.*
- **Automated Cleanup Policies**: Shutting down non-critical resources outside working hours (`The entire Test environment's server groups will be scaled down to 0 servers during nights and weekends, cutting their compute cost by ~70%`).
- **Right-sizing**: Ensuring instances match workload requirements. We've sized servers to `t3.medium`/`e2-medium` based on our baseline RAM requirements to prevent memory crashes.
- **Spot/Preemptible Usage**: Utilizing heavily discounted compute for fault-tolerant workloads (e.g., CI/CD runners that process code deployments will strictly use Spot instances, which are cheap but can be terminated by the cloud provider at any time).

## 3. Risk Mitigation Approach
*Identify risks and mitigation strategies.*
- **Security Challenges**: Moving from local to cloud introduces public internet exposure. We will mitigate this by placing the Backend and Database in **Private Subnets** (hidden networks with no public IP addresses), routing outbound traffic through a NAT Gateway (a secure exit point), and exposing only the Frontend via a public Load Balancer. We will also use Cloud IAM Roles (secure, temporary permission systems) instead of hardcoding access keys.
- **Testing Methodology**: We will run our Locust load test suite directly against the `test` environment deployed in the cloud to validate that Horizontal Pod Autoscaling (automatic server scaling) functions correctly before migrating production traffic.
- **High Availability (HA)**: 
  - *Benefits*: Incredible fault tolerance; if an entire datacenter goes offline, the app stays up automatically.
  - *Drawbacks*: Doubles the cost of the database, requires a minimum of 2 servers per group, and introduces data transfer fees between different datacenters (Cross-AZ fees).
- **Scaling Criteria**: Based on our baseline metrics, the Backend will be set to automatically add servers when average CPU > `60%` (to absorb password hashing spikes), and Frontend will scale out when average CPU > `70%`.

## 4. Resource Tagging Strategy
*Define a tagging strategy to track ownership and purpose.*
- **Environment Tags**: `env: prod`, `env: test`
- **Component Tags**: `component: frontend`, `component: monitoring`
- **Cost Center Tags**: `cost-center: engineering`
- **Managed By Tags**: `managed-by: argocd`, `managed-by: terraform`
