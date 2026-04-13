# Route53 → ALB → Ingress: End-to-End Traffic Routing on AWS EKS

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner%20to%20Advanced-blue)
![Modules](https://img.shields.io/badge/Modules-9%20%2B%20Capstone-green)
![Time](https://img.shields.io/badge/Estimated%20Time-45%20Hours-orange)
![Hands--On](https://img.shields.io/badge/100%25-Hands--On-red)

**Build the complete traffic routing stack that powers production SaaS platforms: from a user typing a URL in their browser, through Route 53 DNS, across an AWS Application Load Balancer, into a Kubernetes Ingress Controller, and finally to your running application.**

---

## Architecture Overview

```
+----------+      +----------------------+      +------------+
|   User   |----->|  Browser             |----->|  Route 53  |
|          |      |  tech-learn-center   |      |  (DNS)     |
+----------+      |  .com                |      +-----+------+
                  +----------------------+            |
                                                      | DNS Lookup
                                                      v
                                               +-------------+
                                               |  A Record   |
                                               |  (ALB IP)   |
                                               +------+------+
                                                      |
                                                      v
                                          +-------------------+
                                          |  AWS ALB          |
                                          |  (Load Balancer)  |
                                          +----------+--------+
                                                     |
                                                     v
                                          +-------------------+
                                          | Ingress Controller|
                                          | (Nginx / AWS LBC) |
                                          +----------+--------+
                                                     |
                          +----------------------+---+--------------------+
                          v                      v                        v
                   +------------+        +------------+        +------------+
                   |  Service A |        |  Service B |        |  Service C |
                   |  /api      |        |  /app      |        |  /admin    |
                   +------------+        +------------+        +------------+
```

---

## Learning Path

| # | Module | What You'll Build | Time |
|---|---|---|---|
| 01 | [Architecture & DNS Fundamentals](modules/01-architecture-and-dns/) | Traffic flow diagrams + DNS deep dive | 3-4 hrs |
| 02 | [VPC & EKS Cluster Setup](modules/02-vpc-and-eks-setup/) | Terraform VPC + EKS cluster | 4-5 hrs |
| 03 | [Route 53 Hosted Zone & Records](modules/03-route53-hosted-zone/) | Domain + A records + health checks | 4-5 hrs |
| 04 | [AWS Load Balancer Controller](modules/04-aws-load-balancer-controller/) | ALB provisioned by Kubernetes | 4-5 hrs |
| 05 | [Kubernetes Ingress Rules](modules/05-kubernetes-ingress-rules/) | Path-based routing with Ingress | 4-5 hrs |
| 06 | [TLS/HTTPS with ACM](modules/06-tls-https-acm/) | Free SSL cert + HTTPS redirect | 4-5 hrs |
| 07 | [Multi-Service Host Routing](modules/07-multi-service-host-routing/) | api.domain.com vs app.domain.com | 4-5 hrs |
| 08 | [Health Checks & Zero-Downtime](modules/08-health-checks-zero-downtime/) | Rolling deploys + readiness probes | 4-5 hrs |
| 09 | [Observability: Logs & Metrics](modules/09-observability/) | ALB access logs + CloudWatch dashboard | 4-5 hrs |
| Capstone | [Capstone Project](capstone/) | Full production-grade deployment | 5-6 hrs |

---

## Quick Start

### Prerequisites

| Tool | Version | Install |
|---|---|---|
| AWS CLI | v2+ | `brew install awscli` |
| Terraform | v1.5+ | `brew install terraform` |
| kubectl | v1.28+ | `brew install kubectl` |
| Helm | v3.12+ | `brew install helm` |
| eksctl | latest | `brew install eksctl` |

### Setup

```bash
# 1. Clone the repo
git clone https://github.com/techlearn-center/route53-alb-ingress-lab.git
cd route53-alb-ingress-lab

# 2. Configure AWS credentials
aws configure
aws sts get-caller-identity   # verify access

# 3. Start with Module 01
cd modules/01-architecture-and-dns/
cat README.md
```

---

## Validation

Every module has a validation script. Run it after completing each module:

```bash
# Validate a specific module
bash modules/<module-name>/validation/validate.sh

# Validate all modules at once
bash scripts/validate-all.sh
```

---

## Resources

- [Architecture Deep Dive](docs/architecture.md) - Full system design with decision rationale
- [Interview Questions](docs/interview-questions.md) - 60+ questions with detailed answers
- [Troubleshooting Guide](docs/troubleshooting.md) - Common issues and fixes
- [Portfolio Guide](docs/portfolio-guide.md) - How to present this project to hiring managers

---

## What You'll Put on Your Resume

After completing this lab you can honestly say:

> "Designed and deployed a production-grade traffic routing stack on AWS EKS using Route 53, ALB, and Kubernetes Ingress - including TLS termination, multi-service host-based routing, rolling deployments, and CloudWatch observability."

---

## Track Your Progress

See [PROGRESS.md](PROGRESS.md) to track which modules you've completed.
