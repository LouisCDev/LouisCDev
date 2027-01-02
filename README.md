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

Cloud Infrastructure & DevOps Engineer with hands-on experience supporting production infrastructure and building cloud applications. Experienced with AWS, Terraform, Docker, CI/CD, Linux, and full-stack development.

**Looking for** cloud infrastructure and DevOps roles, DC/Maryland/Virginia or remote · [Live status page](https://louisl.dev/status) · [Case studies](https://louisl.dev/all-projects) · [Resume](https://louisl.dev/louisl-cv.pdf)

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
- **📜 Infrastructure as Code:** networking, compute, data, IAM and alarms in Terraform.
- **🔐 Security:** least-privilege IAM, managed secrets and OIDC deployments instead of stored keys.

### 🔄 The Full CI/CD Lifecycle

| Stage | What happens |
| --- | --- |
| **Plan and code** | Git workflows, branches and pull requests |
| **Build** | Compile, package and containerise |
| **Test** | Unit and integration tests, linting and configuration validation |
| **Secure** | Container image scanning, least-privilege IAM, secrets kept out of code |
| **Release** | Versioned, immutable artifacts in a registry |
| **Deploy** | Automated rollouts with health checks and rollback |
| **Operate and monitor** | Logs, metrics, alarms and troubleshooting, fed back into the next change |

---

## 🌟 Featured Projects

### [Pulse: serverless uptime and SLO monitor](https://github.com/LouisCDev/pulse-monitor)

> **Status:** Deployed and running.

A Lambda function checks my sites every 5 minutes, tracks 30-day availability against a 99.9% SLO and publishes a public status page.

<a href="https://louisl.dev/pulse">
  <img src="https://louisl.dev/assets/img/projects/cover-pulse-v2.png?v=5" alt="Pulse: Scheduler, Lambda, DynamoDB and alerts" width="100%" />
</a>

[Live status](https://louisl.dev/status) · [Code](https://github.com/LouisCDev/pulse-monitor) · [Case study](https://louisl.dev/pulse)

---

### [Relay: event delivery that survives failures](https://github.com/LouisCDev/relay)

> **Status:** Deployed and running.

Events are queued, retried with exponential backoff, dead-lettered when they cannot be delivered, and processed idempotently, so a redelivery does not repeat finished work. Lambda, SQS, DynamoDB and Terraform.

<a href="https://louisl.dev/relay-demo">
  <img src="https://louisl.dev/assets/img/projects/cover-relay-v2.png" alt="Relay demo showing retries and a dead-lettered event" width="100%" />
</a>

[Live demo](https://louisl.dev/relay-demo) · [Code](https://github.com/LouisCDev/relay) · [Case study](https://louisl.dev/relay)

---

### [Join Watch: real-time Discord member screening](https://github.com/LouisCDev/DiscordCICD)

> **Status:** Previously deployed to AWS; infrastructure currently shut down. The simulation runs in the browser.

A bot scores every new member, and a React panel shows them live so moderators can act in one click.

<a href="https://github.com/LouisCDev/DiscordCICD">
  <img src="https://raw.githubusercontent.com/LouisCDev/DiscordCICD/main/docs/images/architecture.png" alt="Join Watch AWS architecture" width="100%" />
</a>

[Code](https://github.com/LouisCDev/DiscordCICD) · [Simulation](https://louiscdev.github.io/DiscordCICD/demo/) · [Architecture](https://github.com/LouisCDev/DiscordCICD/blob/main/docs/ARCHITECTURE.md)

---

### More projects

| Project | In plain English | Built with | Status |
| --- | --- | --- | --- |
| [Cadence](https://github.com/LouisCDev/cadence) | Turns any public GitHub repo's history into a song you can play, remix and export as MIDI. | React, Web Audio, Lambda, DynamoDB | Deployed |
| [Quorum](https://github.com/LouisCDev/quorum) | Live ranked-choice voting: phones rank options and the room watches the instant-runoff rounds update. | React, API Gateway WebSockets, Lambda, DynamoDB | Deployed |
| [AWS Sweep](https://github.com/LouisCDev/aws-sweep) | Checks an AWS account for risky settings and forgotten resources that cost money. | Node.js, Lambda, IAM | Deployed |
| [Citadel](https://github.com/LouisCDev/citadel) | A help desk web app with the security, scaling and monitoring a large company expects. | EC2, Ansible, Jenkins, Prometheus | Validated in CI, not deployed |
| [Armada](https://github.com/LouisCDev/armada) | An ordering system split into small services that scale and stay isolated from each other. | EKS, Helm, Jenkins, Grafana | Validated in CI, not deployed |
| [Keyturn](https://github.com/LouisCDev/keyturn) | Changes a secret API key on a schedule without breaking anyone who uses it. | Step Functions, Parameter Store | Deployed |
| [Doorstop](https://github.com/LouisCDev/doorstop) | Finds remote login ports left open to the whole internet and closes them. | Lambda, EventBridge, EC2 | Deployed |
| [Signoff](https://github.com/LouisCDev/signoff) | Holds an infrastructure change until a person approves it. | Step Functions, Lambda | Deployed |
| [Switchback](https://github.com/LouisCDev/switchback) | Tries a new release on 10% of traffic and undoes it automatically if it fails. | Step Functions, Lambda, GitHub Actions | Deployed |
| [Driftwatch](https://github.com/LouisCDev/driftwatch) | Reports each morning when someone has changed cloud settings by hand. | CloudFormation, Lambda, SNS | Deployed |
| [Nightshift](https://github.com/LouisCDev/nightshift) | Switches idle test environments off at night to save money. | ECS, EventBridge, Lambda | Deployed |
| [Envctl](https://github.com/LouisCDev/envctl) | Gives every pull request its own temporary copy of the app, then deletes it. | Step Functions, CloudFormation | Deployed |
| [Launchpad](https://github.com/LouisCDev/launchpad) | Designed to move one tested build through dev, staging and production, rolling back on failure. | ECS Fargate, ALB, Terraform | Validated in CI, not deployed |

Every project has a case study with its architecture diagram at [louisl.dev](https://louisl.dev/all-projects).

---

## 🛠️ Tech Stack

### ☁️ Cloud and Infrastructure
<p>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/Lambda-FF9900?style=for-the-badge" alt="Lambda" />
  <img src="https://img.shields.io/badge/ECS%20Fargate-FF9900?style=for-the-badge&logo=amazonecs&logoColor=white" alt="ECS Fargate" />
  <img src="https://img.shields.io/badge/S3-FF9900?style=for-the-badge" alt="S3" />
  <img src="https://img.shields.io/badge/CloudFront-FF9900?style=for-the-badge" alt="CloudFront" />
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare" />
  <img src="https://img.shields.io/badge/DNS-4B5563?style=for-the-badge" alt="DNS" />
</p>

### ⚙️ DevOps and Automation
<p>
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins" />
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white" alt="Ansible" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana" />
</p>

### 🐧 Systems and Networking
<p>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Windows%20Server-0078D4?style=for-the-badge" alt="Windows Server" />
  <img src="https://img.shields.io/badge/Active%20Directory-0078D4?style=for-the-badge" alt="Active Directory" />
  <img src="https://img.shields.io/badge/TCP%2FIP-4B5563?style=for-the-badge" alt="TCP/IP" />
  <img src="https://img.shields.io/badge/VMware%20vCenter%20and%20ESXi-607078?style=for-the-badge&logo=vmware&logoColor=white" alt="VMware vCenter and ESXi" />
</p>

### 🔐 Security
<p>
  <img src="https://img.shields.io/badge/IAM%20and%20Least%20Privilege-B91C1C?style=for-the-badge" alt="IAM and Least Privilege" />
  <img src="https://img.shields.io/badge/Application%20Security-B91C1C?style=for-the-badge" alt="Application Security" />
  <img src="https://img.shields.io/badge/Network%20Security-B91C1C?style=for-the-badge" alt="Network Security" />
  <img src="https://img.shields.io/badge/Incident%20Response-B91C1C?style=for-the-badge" alt="Incident Response" />
</p>

### 💻 Full Stack
<p>
  <img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/REST%20APIs-4B5563?style=for-the-badge" alt="REST APIs" />
</p>

### 🗄️ Data
<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white" alt="DynamoDB" />
  <img src="https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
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
