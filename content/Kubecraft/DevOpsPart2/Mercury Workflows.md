---

title: "Mercury Workflows: a Kubernetes hosting platform on Azure"
description: Ten phases, from a VM created by hand to a production platform where a new customer is one line of code.
draft: false
tags:
  - kubernetes
  - azure
  - terraform
  - gitops
  - draft
linkedin: "False"
quartz: "False"
refactored: "False"
pluralsight: "False"
hands-on: "True"
completed: "True"
hardlinked: "True"
---

Mercury Workflows is a fictional company that hosts [n8n](https://n8n.io), a workflow automation tool, for paying customers. I built its platform on Azure in ten phases, starting with one VM created by hand and ending with separate staging and production clusters where adding a customer takes one line of code.

Each article covers one phase: the problem, what I built, the proof that it worked, and what broke along the way.

## The platform

```mermaid
flowchart LR
  ME[Me] -->|terraform apply| AZ[Azure: AKS, Key Vault, backup storage]
  ME -->|git push| GH[GitOps repository]
  GH -->|Flux syncs| K[Kubernetes cluster]
  AZ --- K
  K --> C1[Customer: n8n + Postgres]
  K --> C2[Customer: n8n + Postgres]
  K --> M[Grafana alerts to Telegram]
```

## The ten phases

| Section | What I built                                                                                                                                                                        | What it shows                                   |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| 01      | A GitHub repo, an Azure account and a Terraform VM<br>[[Section 01 From the portal to Terraform\|Section 01: From the portal to Terraform]]                                         | Infrastructure as Code, state and drift         |
| 02      | A reusable module that creates a full customer environment<br>[[Section 02 Terraform Modules\|Section 02: Terraform Modules]]                                                       | Module design, reading plans critically         |
| 03      | An AKS cluster running n8n, exposed to the internet and connected to Postgres<br>[[Section 03 Azure Kubernetes Service\|Section 03: Azure Kubernetes Service]] 🚧                   | Kubernetes workloads, storage, cloud networking |
| 04      | Key Vault secrets, HTTPS with Traefik and cert-manager, and a first CloudNativePG database<br>[[Section 04 Kubernetes Infrastructure\|Section 04: Kubernetes Infrastructure]] 🚧    | Secret management, TLS, debugging               |
| 05      | A cluster that installs itself from Git with Flux<br>[[Section 05 GitOps\|Section 05: GitOps]] 🚧                                                                                   | GitOps, Kustomize, Helm                         |
| 06      | Database backups to Azure storage, and a tested restore<br>[[Section 06 Backups and Restores with CNPG\|Section 06: Backups and Restores with CNPG]] 🚧                             | Disaster recovery                               |
| 07      | Entra ID login, separate node pools and automatic upgrades<br>[[Section 07 is AKS hardening\|Section 07: AKS Hardening]] 🚧                                                         | Cluster security and maintenance                |
| 08      | n8n locked down with restricted pods, probes and network policies<br>[[Section 08 Production Grade Application Deployment\|Section 08: Production Grade Application Deployment]] 🚧 | Application security                            |
| 09      | Prometheus and Grafana, with alerts sent to Telegram<br>[[Section 09 Production Grade Monitoring\|Section 09: Production Grade Monitoring]] 🚧                                      | Observability, alerting as code                 |
| 10      | A production cluster, and customer onboarding with one line<br>[[Section 10 Production cluster and customer onboarding\|Section 10: Production cluster and customer onboarding]] 🚧 | Multiple environments, automation               |

## Short on time?

These three show the most:

- [[Section 10 Production cluster and customer onboarding|Section 10]]: the finished platform, with two environments and one-line onboarding.
- [[Section 06 Backups and Restores with CNPG|Section 06]]: I delete a customer's database and get it back.
- [[Section 04 Kubernetes Infrastructure|Section 04]]: how I trace a stuck certificate to its cause.

## Code

- [mercury-workflows](https://github.com/hectorproko/mercury-workflows): the Terraform code, one folder per phase
- [mercury-gitops](https://github.com/hectorproko/mercury-gitops): everything that runs inside the clusters

---

%%*I built this project while following the "Kubernetes in the Cloud" course from KubeCraft, which provided the scenario and the starting code. I adapted it to my own subscription, region, domain and quota limits. The deployments, output and troubleshooting are from my own environment.*%%
