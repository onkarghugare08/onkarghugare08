<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B132B,50:1C2541,100:3A506B&height=200&section=header&text=Onkar%20Ghugare&fontSize=40&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=DevOps%20Engineer%20%7C%20AWS%20%C2%B7%20Kubernetes%20%C2%B7%20Terraform%20%C2%B7%20CI%2FCD&descAlignY=56&descAlign=50" width="100%"/>

<a href="https://onkarghugare08.github.io/"><img src="https://img.shields.io/badge/Portfolio-142033?style=for-the-badge&logo=githubpages&logoColor=white"/></a>
<a href="https://www.linkedin.com/in/onkarghugare1817/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:onkarghugare27@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>

</div>

### 👋 About

DevOps engineer in **Pune**. I build the road from `git push` to a running Kubernetes cluster, and scan everything on the way.

- 🟢 **Open to:** DevOps, Cloud and SRE fresher roles (Pune or remote)
- 💼 **Experience:** DevOps Trainee at Fortune Cloud (Aug 2024 to Apr 2025), independent projects since May 2025
- 🌱 **Learning now:** Ansible (used in TrendWear to set up the EKS cluster), and going deeper on observability (Prometheus, Grafana and Loki, already running in DevBoard)

---

### 🚀 Flagship: [DevBoard: DevSecOps + GitOps on AWS EKS, with a self-hosted AI](https://github.com/onkarghugare08/devboard-starter)

A React + Go + Postgres task tracker with a **self-hosted AI assistant** (Ollama, no paid API), taken from `docker compose up` to **AWS EKS** built with **Terraform** and deployed by **Argo CD** to **dev / staging / prod**.

<p align="center">
  <img src="https://raw.githubusercontent.com/onkarghugare08/devboard-starter/main/docs/images/app-ai-assistant.png" width="49%" alt="DevBoard on prod with the AI assistant"/>
  <img src="https://raw.githubusercontent.com/onkarghugare08/devboard-starter/main/docs/images/argocd-apps.png" width="49%" alt="Argo CD: all apps Synced and Healthy"/>
</p>

```
git push ─► 8-stage DevSecOps pipeline (GitHub Actions) ─► commit new tag to deploy/envs/dev
            gitleaks · govulncheck · npm audit                     │
            go test · gosec · eslint · vitest · hadolint           ▼
            build · Trivy image scan · push to ECR          Argo CD ─► dev      :8082
                                                                  │
            promote.yml: re-scan the same image, no rebuild ──────┼─► staging  :8081
                         manual approval for prod ────────────────┴─► prod :80 (RDS, HPA)
```

- **Infrastructure as code:** Terraform for VPC, EKS 1.36, RDS Postgres, ECR and IAM. State in a versioned S3 bucket with native locking. The whole platform comes up with one `apply` and goes away with one `destroy`.
- **No stored cloud keys:** GitHub Actions reaches AWS through **OIDC**, pods use **EKS Pod Identity**, and secrets come from **AWS Secrets Manager** via External Secrets.
- **GitOps:** an Argo CD app-of-apps installs the platform (LB controller, Cluster Autoscaler, Envoy Gateway, monitoring) and all three environments. Git history is the deploy log, and a rollback is a `git revert`.
- **Observability and AIOps:** Prometheus, Grafana, Loki and Alloy. Alertmanager sends alerts to the backend, and the in-cluster LLM explains each one in plain English.
- **Security:** images went from 5 CRITICAL and 85 HIGH CVEs to 0 CRITICAL / 0 HIGH (distroless and unprivileged nginx). The Trivy gate blocks any regression.

📖 [Every command, start to teardown](https://github.com/onkarghugare08/devboard-starter#run-it-on-aws-eks-step-by-step) · [Screenshots](https://github.com/onkarghugare08/devboard-starter#screenshots)

---

### ☁️ Second project: [Save Poor: serverless donation platform on AWS](https://github.com/onkarghugare08/save-poor-aws-serverless)

A food and clothes donation app for a small NGO. I built it in college as a Java and MySQL app, then modernised it in December 2026 and ran it on **AWS Lambda, RDS, S3 and CloudFront**, all built with **Terraform**. The AWS site is switched off to save cost; the app runs locally with Docker.

<p align="center">
  <img src="https://raw.githubusercontent.com/onkarghugare08/save-poor-aws-serverless/main/docs/screenshots/home.png" width="49%" alt="Save Poor home page"/>
  <img src="https://raw.githubusercontent.com/onkarghugare08/save-poor-aws-serverless/main/docs/screenshots/pipeline.png" width="49%" alt="Save Poor pipeline run on GitHub Actions"/>
</p>

- **CI/CD without stored keys:** GitHub Actions builds, tests and scans with Trivy, then deploys through **OIDC** and smoke-tests the live site.
- **Database:** moved from MySQL to a private **RDS PostgreSQL** database, with Flyway migrations.
- **Monitoring:** CloudWatch alarms, a budget alert, an uptime check and a [runbook](https://github.com/onkarghugare08/save-poor-aws-serverless/blob/main/docs/runbook.md).

---

### 🚨 Third project: [TrendWear: DevOps and AIOps for an online shop on AWS EKS](https://github.com/onkarghugare08/trendwear-aiops)

A MERN clothing shop taken from one laptop to **AWS EKS**. When it breaks, an alert turns into an incident report automatically, and a person decides on the fix. The shop code started from [Trend_Wear](https://github.com/GhugareSanika/Trend_Wear); I added the tests, security fixes, containers, pipeline, infrastructure, monitoring and AIOps. It ran on AWS in December 2026 and is switched off to save cost; it runs locally with Docker Compose.

<p align="center">
  <img src="https://raw.githubusercontent.com/onkarghugare08/trendwear-aiops/main/docs/screenshots/argocd-healthy.png" width="49%" alt="Argo CD showing TrendWear Synced and Healthy"/>
  <img src="https://raw.githubusercontent.com/onkarghugare08/trendwear-aiops/main/docs/screenshots/grafana-outage.png" width="49%" alt="Grafana dashboard during the TrendWear failure drills"/>
</p>

- **AIOps:** my [Incident Helper](https://github.com/onkarghugare08/incident-helper) (LangGraph, Chroma and a local Ollama model) reads pods, events and logs, finds the matching runbook and drafts the report. Its Kubernetes access is read-only.
- **Tested with real outages:** I stopped MongoDB, Redis and the backend on EKS. Each drill produced one report about 4 minutes after the stop. The drills also showed that an error-rate alert alone misses a full outage, so I added a readiness alert.
- **Infrastructure:** **Terraform** builds the network, EKS, ECR and CloudFront. **Ansible** installs Argo CD, Argo Rollouts, Prometheus and Grafana.
- **Delivery:** GitHub Actions tests, scans with Trivy and pushes to ECR through **OIDC**, then Argo CD deploys the Helm chart. Backend canary releases with automatic rollback were tested on a local cluster.

📖 [Project guide](https://github.com/onkarghugare08/trendwear-aiops/blob/main/docs/PROJECT_GUIDE.md) · [Incident reports](https://github.com/onkarghugare08/trendwear-aiops/tree/main/aiops/reports)

---

### 🛠️ More projects

| Project | What it shows |
|---|---|
| **[Terraform AWS Multi-Env](https://github.com/onkarghugare08/terraform-aws-multi-env-infrastructure)** | Modular **Terraform**: VPC (public/private subnets, IGW), EC2, Security Groups, S3, DynamoDB for dev/staging/prod with workspaces, tfvars and an **S3 remote backend**. |
| **[DevBoard DevSecOps](https://github.com/onkarghugare08/My_devboard)** | **GitHub Actions** security pipeline: SonarQube, OWASP ZAP (DAST), dependency, secret and image scans. |
| **[Flask + MySQL on Docker](https://github.com/onkarghugare08/flask-mysql-docker)** | Multi-stage Dockerfile, Docker Compose, environment-based config. |

<sub>Also: [Bash ops scripts](https://github.com/onkarghugare08/Shell_scripting) · [Kubernetes notes](https://github.com/onkarghugare08/kubernetes-learning) · [Jenkins shared library](https://github.com/onkarghugare08/jenkins-shared-libraries) · [Three-tier on Docker](https://github.com/onkarghugare08/threetier)</sub>

---

### 🧰 Tech I've used in these projects

<div align="center">

<img src="https://skillicons.dev/icons?i=aws,terraform,ansible,docker,kubernetes,linux,bash,git,githubactions,jenkins,go,python,nodejs,postgres,mysql,mongodb,redis"/>

<br/>

<img src="https://img.shields.io/badge/Amazon_EKS-FF9900?style=flat-square&logo=amazoneks&logoColor=white"/>
<img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white"/>
<img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white"/>
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white"/>
<img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white"/>
<img src="https://img.shields.io/badge/Loki-F2CC0C?style=flat-square&logo=grafana&logoColor=black"/>
<img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white"/>
<img src="https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aqua&logoColor=white"/>
<img src="https://img.shields.io/badge/Gitleaks-CC0000?style=flat-square"/>
<img src="https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqube&logoColor=white"/>

</div>
