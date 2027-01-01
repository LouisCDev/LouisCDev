<div align="center">


# ⚡ Louis L.

### ⚙️ Cloud Infrastructure & DevOps Engineer

**Active Secret clearance · Open to new roles**

<p>
  <a href="https://www.linkedin.com/in/louislee18/"><img src="https://img.shields.io/badge/LinkedIn-000000?style=for-the-badge&labelColor=0453d6&color=0453d6" alt="LinkedIn" /></a>
  <a href="https://louisl.dev"><img src="https://img.shields.io/badge/Portfolio-0453d6?style=for-the-badge" alt="Portfolio website" /></a>
  <a href="mailto:louisclee18@gmail.com"><img src="https://img.shields.io/badge/Email-0453d6?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

</div>

---

## 📖 From Code to Cloud

I build web applications and APIs, then automate how they ship and run: CI/CD pipelines, Terraform on **AWS**, monitoring and troubleshooting down to the hardware. When something breaks, I follow the evidence (logs, service events, telemetry) until I find the actual cause.

---

## 💼 Experience

- **Data Center Technician III**, Amazon Web Services: production cloud infrastructure and operational automation
- **Software Development Engineer (Contract)**, 18 Acres: primary developer for a client website and portal (React, TypeScript, PHP, MySQL, REST APIs, GitLab pipelines)
- **Systems Engineer**, Cloudflare: DNS and DNSSEC, HTTP delivery, caching and TLS certificate troubleshooting
- **Full Stack Engineer**, HSOC Cyber: on-premises full-stack environment, web applications and certificate verification (HTML5, JavaScript, PHP, MySQL)
- **Founder and Full Stack Engineer**, Norvessa (2020 to 2026): software company building web applications and web solutions, from requirements to deployment
- **Customer Engineer I**, DALY Computers: deployments for commercial and government customers
- **Instructor and Lead System Administrator**, Future Kings STEM Academy: virtualization, containers, SCCM deployment automation, Active Directory
- **Security Assessor Intern**, MITRE: incident response and documentation

---

## 🚀 What I Build

- **🖥️ Frontends:** responsive web apps and dashboards with React, JavaScript, HTML5 and CSS.
- **🧩 Backends and APIs:** REST APIs, webhooks, authentication and real-time services in Python, Go, PHP, C# and JavaScript.
- **⚡ Systems and performance:** tools, services and game development in C, C++, C# and Rust.
- **🗄️ Data:** relational, NoSQL and caching layers with MySQL, MongoDB, DynamoDB and Redis.
- **☁️ Cloud and containers:** containerised applications on AWS with load balancing, CDN, DNS and private networking.
- **📜 Infrastructure as Code:** networking, compute, data, IAM and alarms in Terraform, with remote state.
- **🔐 Security by default:** private subnets, least-privilege access, managed secrets and keyless deployments.

### 🔄 The Full CI/CD Lifecycle

| Stage | What happens |
| --- | --- |
| **Plan and code** | Git workflows, branches and pull requests |
| **Build** | Compile, package and containerise |
| **Test** | Unit and integration tests, linting and configuration validation |
| **Secure** | Dependency and image scanning, secrets kept out of code |
| **Release** | Versioned, immutable artifacts in a registry |
| **Deploy** | Automated rollouts with health checks and rollback |
| **Operate and monitor** | Logs, metrics, alarms and troubleshooting, fed back into the next change |

---

## 🌟 Featured Projects

### [Join Watch: real-time Discord member screening](https://github.com/LouisCDev/DiscordCICD)

A bot scores every new member, and a React panel shows them live so moderators can act in one click.

<a href="https://github.com/LouisCDev/DiscordCICD">
  <img src="https://raw.githubusercontent.com/LouisCDev/DiscordCICD/main/docs/images/architecture.png" alt="Join Watch AWS architecture" width="100%" />
</a>

[Code](https://github.com/LouisCDev/DiscordCICD) · [Simulation](https://louiscdev.github.io/DiscordCICD/demo/) · [Architecture](https://github.com/LouisCDev/DiscordCICD/blob/main/docs/ARCHITECTURE.md)

---

### [Pulse: serverless uptime and SLO monitor](https://github.com/LouisCDev/pulse-monitor)

A Lambda function checks my sites every 5 minutes, tracks 30-day availability against a 99.9% SLO and publishes a public status page.

<a href="https://louisl.dev/pulse">
  <img src="https://louisl.dev/assets/img/projects/cover-pulse-v2.png?v=5" alt="Pulse: Scheduler, Lambda, DynamoDB and alerts" width="100%" />
</a>

[Live status](https://louisl.dev/status) · [Code](https://github.com/LouisCDev/pulse-monitor) · [Case study](https://louisl.dev/pulse)

---

### [Relay: event delivery that survives failures](https://github.com/LouisCDev/relay)

Events are queued, retried with exponential backoff, dead-lettered when they cannot be delivered, and never processed twice. Lambda, SQS, DynamoDB and Terraform.

<a href="https://louisl.dev/relay-demo">
  <img src="https://louisl.dev/assets/img/projects/cover-relay-v2.png" alt="Relay demo showing retries and a dead-lettered event" width="100%" />
</a>

[Live demo](https://louisl.dev/relay-demo) · [Code](https://github.com/LouisCDev/relay) · [Case study](https://louisl.dev/relay)

---

### [AWS Sweep: account security and cost checks](https://github.com/LouisCDev/aws-sweep)

A read-only CLI and weekly Lambda that reports missing MFA, open admin ports, public access settings, old keys and unused resources.

[Code](https://github.com/LouisCDev/aws-sweep) · [Case study](https://louisl.dev/aws-sweep)

---

### [Citadel: an enterprise web application platform](https://github.com/LouisCDev/citadel)

WAF, load balancer, auto scaling, Ansible, Docker, Jenkins, Prometheus, Grafana, RDS and Lambda, in Terraform. Built and tested in CI; not deployed to AWS.

<a href="https://louisl.dev/citadel">
  <img src="https://louisl.dev/assets/img/projects/citadel-architecture.webp" alt="citadel architecture on AWS" width="100%" />
</a>

[Code](https://github.com/LouisCDev/citadel) · [Case study](https://louisl.dev/citadel)

---

### [Armada: microservices on Amazon EKS](https://github.com/LouisCDev/armada)

Helm, ALB and WAF, autoscaling, network policies, Pod Identity, Jenkins, Prometheus and Grafana. Verified on Kubernetes in CI; not deployed to EKS.

<a href="https://louisl.dev/armada">
  <img src="https://louisl.dev/assets/img/projects/armada-architecture.webp" alt="armada architecture on AWS" width="100%" />
</a>

[Code](https://github.com/LouisCDev/armada) · [Case study](https://louisl.dev/armada)

---

### [Keyturn: rotate a key without breaking anyone](https://github.com/LouisCDev/keyturn)

Step Functions stages a new API key, proves the service accepts it, then promotes it while the old one keeps working for one more cycle.

[Code](https://github.com/LouisCDev/keyturn) · [Case study](https://louisl.dev/keyturn)

---

### [Doorstop: close ports that should never be open](https://github.com/LouisCDev/doorstop)

Removes security group rules that expose SSH or RDP to the internet, every 15 minutes.

[Code](https://github.com/LouisCDev/doorstop) · [Case study](https://louisl.dev/doorstop)

---

### [Signoff: no change without a yes](https://github.com/LouisCDev/signoff)

An infrastructure change waits on a Step Functions task token until someone approves it from an emailed link.

[Code](https://github.com/LouisCDev/signoff) · [Case study](https://louisl.dev/signoff)

---

### [Switchback: releases that undo themselves](https://github.com/LouisCDev/switchback)

Canary releases for Lambda: smoke test, 10% of traffic, then promote or roll back. Step Functions, Terraform and GitHub OIDC.

[Code](https://github.com/LouisCDev/switchback) · [Case study](https://louisl.dev/switchback)

---

### [Driftwatch: catch changes made by hand](https://github.com/LouisCDev/driftwatch)

Daily CloudFormation drift detection that emails exactly which properties differ.

[Code](https://github.com/LouisCDev/driftwatch) · [Case study](https://louisl.dev/driftwatch)

---

### [Nightshift: switch idle environments off](https://github.com/LouisCDev/nightshift)

Scales tagged ECS services to zero on weekday evenings and restores them in the morning.

[Code](https://github.com/LouisCDev/nightshift) · [Case study](https://louisl.dev/nightshift)

---

### [Envctl: a temporary environment for every pull request](https://github.com/LouisCDev/envctl)

Step Functions creates a CloudFormation stack per pull request or CLI request, then deletes it when the time limit passes or the pull request closes. Terraform, GitHub OIDC and permissions boundaries.

[Code](https://github.com/LouisCDev/envctl) · [Case study](https://louisl.dev/envctl)

---

### [Launchpad: dev, staging and prod on ECS Fargate](https://github.com/LouisCDev/launchpad)

One image promoted by digest through three environments, with approvals and automatic rollback. Designed and validated, not deployed, because load balancers bill by the hour.

[Code](https://github.com/LouisCDev/launchpad) · [Case study](https://louisl.dev/launchpad)

---

## 🛠️ Tech Stack

### ☁️ Cloud and Infrastructure
<p>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/Lambda-FF9900?style=for-the-badge" alt="Lambda" />
  <img src="https://img.shields.io/badge/ECS%20Fargate-FF9900?style=for-the-badge&logo=amazonecs&logoColor=white" alt="ECS Fargate" />
  <img src="https://img.shields.io/badge/EKS-FF9900?style=for-the-badge" alt="EKS" />
  <img src="https://img.shields.io/badge/EC2-FF9900?style=for-the-badge" alt="EC2" />
  <img src="https://img.shields.io/badge/S3-FF9900?style=for-the-badge" alt="S3" />
  <img src="https://img.shields.io/badge/CloudFront-FF9900?style=for-the-badge" alt="CloudFront" />
  <img src="https://img.shields.io/badge/IAM-FF9900?style=for-the-badge" alt="IAM" />
  <img src="https://img.shields.io/badge/CloudWatch-FF9900?style=for-the-badge" alt="CloudWatch" />
  <img src="https://img.shields.io/badge/API%20Gateway-FF9900?style=for-the-badge" alt="API Gateway" />
  <img src="https://img.shields.io/badge/SQS-FF9900?style=for-the-badge" alt="SQS" />
  <img src="https://img.shields.io/badge/SNS-FF9900?style=for-the-badge" alt="SNS" />
  <img src="https://img.shields.io/badge/EventBridge-FF9900?style=for-the-badge" alt="EventBridge" />
  <img src="https://img.shields.io/badge/Step%20Functions-FF9900?style=for-the-badge" alt="Step Functions" />
  <img src="https://img.shields.io/badge/CloudFormation-FF9900?style=for-the-badge" alt="CloudFormation" />
  <img src="https://img.shields.io/badge/Systems%20Manager-FF9900?style=for-the-badge" alt="Systems Manager" />
  <img src="https://img.shields.io/badge/Secrets%20Manager-FF9900?style=for-the-badge" alt="Secrets Manager" />
  <img src="https://img.shields.io/badge/ALB-FF9900?style=for-the-badge" alt="ALB" />
  <img src="https://img.shields.io/badge/WAF-FF9900?style=for-the-badge" alt="WAF" />
  <img src="https://img.shields.io/badge/RDS-FF9900?style=for-the-badge" alt="RDS" />
  <img src="https://img.shields.io/badge/Auto%20Scaling-FF9900?style=for-the-badge" alt="Auto Scaling" />
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare" />
  <img src="https://img.shields.io/badge/CDN-4B5563?style=for-the-badge" alt="CDN" />
  <img src="https://img.shields.io/badge/DNS-4B5563?style=for-the-badge" alt="DNS" />
  <img src="https://img.shields.io/badge/Data%20Center%20Operations-4B5563?style=for-the-badge" alt="Data Center Operations" />
</p>

### ⚙️ DevOps and CI/CD
<p>
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform" />
  <img src="https://img.shields.io/badge/AWS%20CDK-FF9900?style=for-the-badge" alt="AWS CDK" />
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white" alt="Ansible" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Docker%20Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white" alt="Helm" />
  <img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white" alt="Argo CD" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins" />
  <img src="https://img.shields.io/badge/AWS%20CodePipeline-FF9900?style=for-the-badge" alt="AWS CodePipeline" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white" alt="GitLab" />
  <img src="https://img.shields.io/badge/Infrastructure%20Automation-4B5563?style=for-the-badge" alt="Infrastructure Automation" />
  <img src="https://img.shields.io/badge/Scripting-4B5563?style=for-the-badge" alt="Scripting" />
  <img src="https://img.shields.io/badge/Automated%20Testing-4B5563?style=for-the-badge" alt="Automated Testing" />
  <img src="https://img.shields.io/badge/Code%20Review-4B5563?style=for-the-badge" alt="Code Review" />
</p>

### 📊 Observability and Reliability
<p>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana" />
  <img src="https://img.shields.io/badge/CloudWatch-FF9900?style=for-the-badge" alt="CloudWatch" />
  <img src="https://img.shields.io/badge/eBPF-4B5563?style=for-the-badge" alt="eBPF" />
  <img src="https://img.shields.io/badge/Telemetry-4B5563?style=for-the-badge" alt="Telemetry" />
  <img src="https://img.shields.io/badge/SLOs-4B5563?style=for-the-badge" alt="SLOs" />
  <img src="https://img.shields.io/badge/Log%20Analysis-4B5563?style=for-the-badge" alt="Log Analysis" />
  <img src="https://img.shields.io/badge/Performance%20Analysis-4B5563?style=for-the-badge" alt="Performance Analysis" />
  <img src="https://img.shields.io/badge/Root%20Cause%20Analysis-4B5563?style=for-the-badge" alt="Root Cause Analysis" />
</p>

### 🐧 Systems and Networking
<p>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Windows%20Server-0078D4?style=for-the-badge" alt="Windows Server" />
  <img src="https://img.shields.io/badge/Active%20Directory-0078D4?style=for-the-badge" alt="Active Directory" />
  <img src="https://img.shields.io/badge/SCCM-0078D4?style=for-the-badge" alt="SCCM" />
  <img src="https://img.shields.io/badge/MECM%20and%20WDS-0078D4?style=for-the-badge" alt="MECM and WDS" />
  <img src="https://img.shields.io/badge/VMware%20vCenter%20and%20ESXi-607078?style=for-the-badge&logo=vmware&logoColor=white" alt="VMware vCenter and ESXi" />
  <img src="https://img.shields.io/badge/KVM-4B5563?style=for-the-badge" alt="KVM" />
  <img src="https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white" alt="Proxmox" />
  <img src="https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white" alt="VirtualBox" />
  <img src="https://img.shields.io/badge/Containers-4B5563?style=for-the-badge" alt="Containers" />
  <img src="https://img.shields.io/badge/TCP%2FIP-4B5563?style=for-the-badge" alt="TCP/IP" />
  <img src="https://img.shields.io/badge/IPv4%20and%20IPv6-4B5563?style=for-the-badge" alt="IPv4 and IPv6" />
  <img src="https://img.shields.io/badge/DNSSEC-4B5563?style=for-the-badge" alt="DNSSEC" />
  <img src="https://img.shields.io/badge/DHCP-4B5563?style=for-the-badge" alt="DHCP" />
  <img src="https://img.shields.io/badge/VLANs-4B5563?style=for-the-badge" alt="VLANs" />
  <img src="https://img.shields.io/badge/BGP-4B5563?style=for-the-badge" alt="BGP" />
  <img src="https://img.shields.io/badge/IS--IS-4B5563?style=for-the-badge" alt="IS-IS" />
  <img src="https://img.shields.io/badge/MPLS-4B5563?style=for-the-badge" alt="MPLS" />
  <img src="https://img.shields.io/badge/Routing%20and%20Switching-4B5563?style=for-the-badge" alt="Routing and Switching" />
  <img src="https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco" />
  <img src="https://img.shields.io/badge/Juniper-84B135?style=for-the-badge&logo=junipernetworks&logoColor=white" alt="Juniper" />
  <img src="https://img.shields.io/badge/Aruba-FF8300?style=for-the-badge" alt="Aruba" />
  <img src="https://img.shields.io/badge/Network%20Architecture-4B5563?style=for-the-badge" alt="Network Architecture" />
</p>

### 🔐 Security
<p>
  <img src="https://img.shields.io/badge/Application%20Security-B91C1C?style=for-the-badge" alt="Application Security" />
  <img src="https://img.shields.io/badge/Network%20Security-B91C1C?style=for-the-badge" alt="Network Security" />
  <img src="https://img.shields.io/badge/IAM%20and%20Least%20Privilege-B91C1C?style=for-the-badge" alt="IAM and Least Privilege" />
  <img src="https://img.shields.io/badge/Authentication%20Protocols-B91C1C?style=for-the-badge" alt="Authentication Protocols" />
  <img src="https://img.shields.io/badge/TLS%20and%20SSL-B91C1C?style=for-the-badge" alt="TLS and SSL" />
  <img src="https://img.shields.io/badge/CSRF%20and%20Injection%20Defenses-B91C1C?style=for-the-badge" alt="CSRF and Injection Defenses" />
  <img src="https://img.shields.io/badge/Secrets%20Management-B91C1C?style=for-the-badge" alt="Secrets Management" />
  <img src="https://img.shields.io/badge/HashiCorp%20Vault-B91C1C?style=for-the-badge" alt="HashiCorp Vault" />
  <img src="https://img.shields.io/badge/Secure%20Coding-B91C1C?style=for-the-badge" alt="Secure Coding" />
  <img src="https://img.shields.io/badge/SIEM-B91C1C?style=for-the-badge" alt="SIEM" />
  <img src="https://img.shields.io/badge/Incident%20Response-B91C1C?style=for-the-badge" alt="Incident Response" />
</p>

### 💻 Languages
<p>
  <img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge" alt="C#" />
  <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" alt="C" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/SQL-4B5563?style=for-the-badge" alt="SQL" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge" alt="PowerShell" />
  <img src="https://img.shields.io/badge/Lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white" alt="Lua" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white" alt="CSS" />
</p>

### 🧩 Frontend, Backend and APIs
<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Vue-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white" alt="Vue" />
  <img src="https://img.shields.io/badge/React%20Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white" alt="React Query" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white" alt="jQuery" />
  <img src="https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="ASP.NET Core" />
  <img src="https://img.shields.io/badge/REST%20APIs-4B5563?style=for-the-badge" alt="REST APIs" />
  <img src="https://img.shields.io/badge/Webhooks-4B5563?style=for-the-badge" alt="Webhooks" />
  <img src="https://img.shields.io/badge/Accessibility-4B5563?style=for-the-badge" alt="Accessibility" />
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white" alt="Figma" />
</p>

### 🗄️ Data
<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white" alt="DynamoDB" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/ClickHouse-151515?style=for-the-badge&logo=clickhouse&logoColor=white" alt="ClickHouse" />
  <img src="https://img.shields.io/badge/Relational%20Data%20Modeling-4B5563?style=for-the-badge" alt="Relational Data Modeling" />
</p>

### 📋 Delivery
<p>
  <img src="https://img.shields.io/badge/Agile-4B5563?style=for-the-badge" alt="Agile" />
  <img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white" alt="Jira" />
  <img src="https://img.shields.io/badge/Technical%20Documentation-4B5563?style=for-the-badge" alt="Technical Documentation" />
  <img src="https://img.shields.io/badge/Runbooks-4B5563?style=for-the-badge" alt="Runbooks" />
</p>

---

## 🏅 Certifications and Badges

- **AWS Well-Architected Proficient**, Amazon Web Services (Aug 2026)
- **AWS Knowledge: Networking Core**, Amazon Web Services (Aug 2026)
- **AWS Knowledge: Amazon Q Developer Fundamentals**, Amazon Web Services (Oct 2026)
- **AWS Databricks Platform Architect**, Databricks (Aug 2026)
- **Unity Certified Associate: Game Developer**, Unity

---

## 📈 Activity

<div align="center">
  <img src="https://streak-stats.demolab.com/?user=LouisCDev&theme=default&ring=0453d6&fire=7f0055&currStreakLabel=0453d6&hide_border=true" alt="GitHub streak" />
</div>

---

## 📡 Get in Touch

<div align="center">
  <a href="mailto:louisclee18@gmail.com"><img src="https://img.shields.io/badge/Email-0453d6?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/louislee18/"><img src="https://img.shields.io/badge/LinkedIn-000000?style=for-the-badge&labelColor=0453d6&color=0453d6" alt="LinkedIn" /></a>
  <a href="https://louisl.dev"><img src="https://img.shields.io/badge/Portfolio-0453d6?style=for-the-badge" alt="Portfolio website" /></a>
</div>

<br />

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=LouisCDev&color=0453d6&style=for-the-badge&label=PROFILE+VIEWS" alt="Profile views" />
</div>
