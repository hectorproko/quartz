---

title: "GitOps on AKS: one Terraform apply, and Git does the rest"
description: "How I built an AKS cluster that installs its own ingress, certificates, database and app from a Git repository, and how I fixed what broke along the way."
date: 2026-12-02
draft: true
tags:
  - kubernetes
  - azure
  - terraform
  - gitops
  - flux
hardlinked: "True"
---

> [!abstract] Mercury Workflows, part 5 of 10
> [[Mercury Workflows|Mercury Workflows]] is a fictional company that hosts n8n, a workflow automation tool, for paying customers. I'm building its platform on Azure in ten phases.
>
> **In this phase:** I replace a cluster I had set up by hand with one that builds itself from Git.
>
> **Stack:** Terraform, AKS, Flux, Kustomize, Helm, Traefik, cert-manager, CloudNativePG, Azure Key Vault, Cloudflare DNS
>
> **Code:** [the initial GitOps repository](https://github.com/hectorproko/mercury-gitops/commit/1185a095db8121fbce75a19df3b59594de29f4ad), plus [mercury-gitops](https://github.com/hectorproko/mercury-gitops) and [mercury-workflows](https://github.com/hectorproko/mercury-workflows) as they are today

%%`mercury-workflows` has no `phase-5-gitops` folder. %%

## The problem

At the end of [[Section 04 Kubernetes Infrastructure|the previous phase]] I had a working cluster that I could not have rebuilt with confidence. I had installed Traefik and cert-manager with Helm, the database operator with a raw manifest, and n8n with `kubectl apply`. Nothing recorded which versions were running or in what order they went in.

That is manageable for one demo. It isn't for a company that has to recover from a failure or add a second environment. So I deleted the cluster and set a new goal: **one `terraform apply` creates the cloud resources, and everything inside the cluster comes from Git.**

## The design

I split the work between two repositories, because the two halves change at different speeds.

| Repository | Owns | Applied by |
| --- | --- | --- |
| `mercury-workflows` | The cluster, Key Vault, permissions and the Flux installation | Me, with Terraform |
| `mercury-gitops` | Everything that runs inside the cluster | Flux, every 5 minutes |

```mermaid
flowchart LR
  TF[Terraform] --> AKS[AKS cluster]
  TF --> KV[Key Vault]
  TF --> FX[Flux]
  GIT[mercury-gitops] --> FX
  FX --> C[1. Controllers]
  C --> F[2. Configs]
  F --> A[3. Apps]
  KV -->|database password| A
```

The order matters. A Let's Encrypt issuer is a resource type that doesn't exist until cert-manager is installed, so applying everything at once fails. I declare the order in Terraform, and Flux waits for each layer before it starts the next:

```hcl
kustomizations {
  name                       = "infra-configs"
  path                       = "./infrastructure/configs/staging"
  sync_interval_in_seconds   = 300
  depends_on                 = ["infra-controllers"]
  garbage_collection_enabled = true
}
```

With garbage collection on, deleting a file from Git also deletes the resource from the cluster. Without it, Git would only describe what was added, not what is really running.

> [!question] Review: your own diagram of the setup
> From your notes. It could replace the diagram above.
>
> ![[Pasted image 20261202102234.png]]

## Building it

### Structuring the repository

I use a Kustomize `base` for what is the same in every environment, and a `staging` layer for what differs. Adding production later means adding a layer, not copying files.

```
mercury-gitops/
  infrastructure/
    controllers/   base/ + staging/     Traefik, cert-manager, CloudNativePG
    configs/       base/ + staging/     Let's Encrypt issuers
  apps/
    base/customer1/                     n8n, Postgres, ingress, secrets
    staging/customer1/                  values that belong to this cluster only
```

Every chart version is pinned, so an upgrade is always a commit that someone can review.

Before creating the cluster, I built all three paths locally with `kubectl kustomize`. A typo takes seconds to find that way. Through Flux, it takes a push, a wait and a search through error messages.

### Keeping secrets out of Git

Terraform generates the database password and writes it to Key Vault, so I never see or type it:

```hcl
resource "random_password" "customer1_db_password" {
  length  = 24
  special = false

  lifecycle {
    ignore_changes = all   # generated once, never regenerated
  }
}
```

The cluster reads it through the Secrets Store CSI driver, using a managed identity that can only read secrets. One definition produces two Kubernetes Secrets: one in the format the Postgres operator expects, and one with the variable names n8n expects. The repository holds the name of the secret, never its value.

Flux also needs access to the repository. I gave it a dedicated deploy key instead of reusing my own SSH key, so a leak would expose one repository and not my whole account.

### Giving each customer a database

Each customer gets their own Postgres cluster instead of a share of one large server. I can then back up, restore or upgrade one customer without touching the others. With the operator, three instances with streaming replication take only a few lines:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: customer1-db
spec:
  instances: 3
  bootstrap:
    initdb:
      database: app
      owner: app
      secret:
        name: customer1-db-credentials
  storage:
    size: 1Gi
```

> [!question] Review: local build output, keep it?
> Proof that all three paths built before the cluster existed.
>
> ```bash
> $ k kustomize infrastructure/controllers/staging | grep -E "^kind|^  name"
> kind: Namespace
>   name: cert-manager
> kind: Namespace
>   name: cnpg-system
> kind: Namespace
>   name: traefik
> kind: HelmRelease
>   name: cert-manager
>   namespace: flux-system
> kind: HelmRelease
>   name: cnpg
>   namespace: flux-system
> kind: HelmRelease
>   name: traefik
>   namespace: flux-system
> kind: HelmRepository
>   name: cnpg
>   namespace: flux-system
> kind: HelmRepository
>   name: jetstack
>   namespace: flux-system
> kind: HelmRepository
>   name: traefik
>   namespace: flux-system
>
> $ k kustomize infrastructure/configs/staging     | grep -E "^kind|^  name"
> kind: ClusterIssuer
>   name: letsencrypt-prod
> kind: ClusterIssuer
>   name: letsencrypt-staging
>
> $ k kustomize apps/staging                       | grep -E "^kind|^  name"
> kind: Namespace
>   name: customer1
> kind: ConfigMap
>   name: customer1-n8n-config
>   namespace: customer1
> kind: Service
>   name: customer1-n8n
>   namespace: customer1
> kind: PersistentVolumeClaim
>   name: customer1-n8n-data
>   namespace: customer1
> kind: Deployment
>   name: customer1-n8n
>   namespace: customer1
> kind: Ingress
>   name: customer1-ingress
>   namespace: customer1
> kind: Cluster
>   name: customer1-db
>   namespace: customer1
> kind: SecretProviderClass
>   name: customer1-secrets
>   namespace: customer1
> $ 
> ```

> [!question] Review: setup output, keep any?
> The Flux CLI version, the Azure provider registration and the deploy key.
>
> ```
> flux version 2.10.1
> ```
>
> ```
> $ az provider register --namespace Microsoft.KubernetesConfiguration
> Registering is still on-going. You can monitor using 'az provider show -n Microsoft.KubernetesConfiguration'
> $ az provider show -n Microsoft.KubernetesConfiguration --query registrationState -o tsv
> Registering
> $ az provider show -n Microsoft.KubernetesConfiguration --query registrationState -o tsv
> Registering
> $ az provider show -n Microsoft.KubernetesConfiguration --query registrationState -o tsv
> Registered
> $ 
> ```
>
> ```
> $ gh repo deploy-key add ~/.ssh/mercury-gitops.pub \
>   --repo hectorproko/mercury-gitops \
>   --title "flux-deploy-key" \
>   --allow-write
> ✓ Deploy key added to hectorproko/mercury-gitops
> ```

## The result

After the apply, Flux pulled the repository and installed all three charts within ten seconds of each other. I didn't run a single `helm install`:

```
$ flux get helmreleases -A
NAMESPACE     NAME           REVISION   READY   MESSAGE
flux-system   cert-manager   v1.19.1    True    Helm install succeeded
flux-system   cnpg           0.26.1     True    Helm install succeeded
flux-system   traefik        37.4.0     True    Helm install succeeded
```

![[Pasted image 20261202151551.png]]

> [!example]- Full Flux status
> ```
> $ flux get sources git -A
> NAMESPACE       NAME            REVISION                SUSPENDED       READY   MESSAGE
> flux-system     mercury-system  main@sha1:eea0935e      False           True    stored artifact for revision 'main@sha1:eea0935e'
>
> $ flux get kustomizations -A
> NAMESPACE       NAME                                    REVISION                SUSPENDED       READY   MESSAGE
> flux-system     mercury-system-apps                                             False           Unknown Reconciliation in progress
> flux-system     mercury-system-infra-configs            main@sha1:eea0935e      False           True    Applied revision: main@sha1:eea0935e
> flux-system     mercury-system-infra-controllers        main@sha1:eea0935e      False           True    Applied revision: main@sha1:eea0935e
>
> $ flux get helmreleases -A
> NAMESPACE       NAME            REVISION        SUSPENDED       READY   MESSAGE
> flux-system     cert-manager    v1.19.1         False           True    Helm install succeeded for release cert-manager/cert-manager-cert-manager.v1 with chart cert-manager@v1.19.1
> flux-system     cnpg            0.26.1          False           True    Helm install succeeded for release cnpg-system/cnpg-system-cnpg.v1 with chart cloudnative-pg@0.26.1
> flux-system     traefik         37.4.0          False           True    Helm install succeeded for release traefik/traefik-traefik.v1 with chart traefik@37.4.0
> ```

The application layer took more work.

First I had to give the cluster two values that only exist after it's created: the ID of its identity and the ID of my Azure tenant. A small patch in the staging layer holds both, and it went in as [a normal commit](https://github.com/hectorproko/mercury-gitops/commit/eea0935e2b20263627c6315bbbb580ca599393a0).

> [!question] Review: that commit shows your tenant ID
> A tenant ID isn't a secret, but the link leads straight to it. Remove the link if you'd rather not show it.

## What broke, and how I fixed it

### The database stopped at one instance

n8n was running, but the second Postgres instance stayed `Pending` for over half an hour. A pending pod has no logs, so I read its events:

```
$ kubectl describe pod -n customer1 customer1-db-2-join-mt9k4 | tail -5
Warning  FailedScheduling  default-scheduler  0/1 nodes are available: 1 Too many pods.
```

This wasn't a CPU or memory problem. Every node has a limit on its number of pods, and Flux, Traefik, cert-manager, the operator and Azure's own agents had used it up.

I could have raised that limit, but a second node also lets the database replicas run on a different machine from the primary. I changed `node_count` from 1 to 2 **in Terraform**. If I had scaled in the portal, the next apply would have quietly removed the node again.

![[Pasted image 20261202154718.png]]

> [!question] Review: second node pool screenshot, and the nodes
> ![[Pasted image 20261202154626.png]]
>
> ```
> terraform apply
> Outputs:
>
> aks_keyvault_secrets_provider_client_id = "<client-id>"
> key_vault_name = "kv-mercury-staging-har"
> key_vault_uri = "https://kv-mercury-staging-har.vault.azure.net/"
>
> $ k get ndoes
> error: the server doesn't have a resource type "ndoes"
>
> $ k get nodes
> NAME                              STATUS   ROLES    AGE     VERSION
> aks-default-14011605-vmss000000   Ready    <none>   78m     v1.35.9
> aks-default-14011605-vmss000001   Ready    <none>   3m59s   v1.35.9
> ```

The waiting pods moved to the new node on their own, and the cluster became healthy:

```
$ kubectl cnpg status customer1-db -n customer1
Status:            Cluster in healthy state
Instances:         3
Ready instances:   3

Name             Replication role   Status   Node
customer1-db-1   Primary            OK       aks-default-14011605-vmss000000
customer1-db-2   Standby (async)    OK       aks-default-14011605-vmss000001
customer1-db-3   Standby (async)    OK       aks-default-14011605-vmss000001
```

> [!example]- Full database status
> ```bash
> $ k get pods -n customer1 -w
> NAME                             READY   STATUS    RESTARTS   AGE
> customer1-db-1                   1/1     Running   0          60m
> customer1-db-2                   1/1     Running   0          13m
> customer1-db-3                   1/1     Running   0          13m
> customer1-n8n-5c94f4b856-zj8mt   1/1     Running   0          57m
>
> $ k cnpg status customer1-db -n customer1
> Cluster Summary
> Name                     customer1/customer1-db
> System ID:               7714799876989521940
> PostgreSQL Image:        ghcr.io/cloudnative-pg/postgresql:18.0-system-trixie
> Primary instance:        customer1-db-1
> Primary promotion time:  2026-12-02 20:07:26 +0000 UTC (56m52s)
> Status:                  Cluster in healthy state
> Instances:               3
> Ready instances:         3
> Size:                    195M
> Current Write LSN:       0/A000060 (Timeline: 1 - WAL File: 00000001000000000000000A)
>
> Continuous Backup not configured
>
> Streaming Replication status
> Replication Slots Enabled
> Name            Sent LSN   Write LSN  Flush LSN  Replay LSN  Write Lag  Flush Lag  Replay Lag  State      Sync State  Sync Priority  Replication Slot
> ----            --------   ---------  ---------  ----------  ---------  ---------  ----------  -----      ----------  -------------  ----------------
> customer1-db-2  0/A000060  0/A000060  0/A000060  0/A000060   00:00:00   00:00:00   00:00:00    streaming  async       0              active
> customer1-db-3  0/A000060  0/A000060  0/A000060  0/A000060   00:00:00   00:00:00   00:00:00    streaming  async       0              active
>
> Instances status
> Name            Current LSN  Replication role  Status  QoS         Manager Version  Node
> ----            -----------  ----------------  ------  ---         ---------------  ----
> customer1-db-1  0/A000060    Primary           OK      BestEffort  1.27.1           aks-default-14011605-vmss000000
> customer1-db-2  0/A000060    Standby (async)   OK      BestEffort  1.27.1           aks-default-14011605-vmss000001
> customer1-db-3  0/A000060    Standby (async)   OK      BestEffort  1.27.1           aks-default-14011605-vmss000001
> ```

### The site didn't load, but the platform was fine

The certificate was ready and the pods were healthy, yet the page wouldn't open in my browser. Instead of changing things at random, I tested one layer at a time.

![[Pasted image 20261202161054.png]]

**Is the DNS record right?** I asked Cloudflare's own nameserver, which skips every cache:

```
$ dig +short customer1.mercury.hectorprokos.com @treasure.ns.cloudflare.com
4.249.190.50
```

That was the new load balancer's address, so the record was correct.

**Does the platform answer?** I sent a request straight to that address, bypassing DNS:

```
$ curl -sI --resolve customer1.mercury.hectorprokos.com:443:4.249.190.50 \
    https://customer1.mercury.hectorprokos.com | head -1
HTTP/2 200
```

Traefik, the certificate and n8n were all working. The only thing left was my own computer: Windows was still holding the previous cluster's IP address. `ipconfig /flushdns` fixed it, and nothing on the platform had to change.

![[Pasted image 20261202161548.png]]

> [!question] Review: more DNS evidence, keep any?
> The Cloudflare record and the Windows DNS result after the flush, then the certificate, ingress and load balancer.
>
> ![[Pasted image 20261202153338.png]]
> ![[Pasted image 20261202161349.png]]
>
> ```
> $ k get svc -n traefik
> NAME              TYPE           CLUSTER-IP     EXTERNAL-IP    PORT(S)                      AGE
> traefik-traefik   LoadBalancer   10.0.109.196   4.249.190.50   80:30930/TCP,443:31056/TCP   48m
> ```
>
> ```python
> $ k get certificate -n customer1
> NAME            READY   SECRET          AGE
> customer1-tls   True    customer1-tls   84m
>
> $ k get ingressclass
> NAME      CONTROLLER                      PARAMETERS   AGE
> traefik   traefik.io/ingress-controller   <none>       85m
>
> $ k get ingress -n customer1
> NAME                CLASS     HOSTS                                ADDRESS        PORTS     AGE
> customer1-ingress   traefik   customer1.mercury.hectorprokos.com   4.249.190.50   80, 443   84m
> ```

> [!question] Review: everything Flux installed, and the database list
> ```
> $ helm list -A
> NAME                                    NAMESPACE       REVISION        UPDATED                                 STATUS          CHART                                                           APP VERSION
> aks-managed-overlay-upgrade-data        kube-system     53              2026-12-02 21:17:36.649836415 +0000 UTC deployed        overlay-upgrade-data-addon-0.1.0-v20261028-addon-261125-1
> cert-manager-cert-manager               cert-manager    1               2026-12-02 19:41:40.658115478 +0000 UTC deployed        cert-manager-v1.19.1                                            v1.19.1
> cnpg-system-cnpg                        cnpg-system     1               2026-12-02 19:41:39.83629103 +0000 UTC  deployed        cloudnative-pg-0.26.1                                           1.27.1
> mercury-flux                            flux-system     1               2026-12-02 19:39:14.817932667 +0000 UTC deployed        azure-k8s-flux-1.26.6                                           1.26.6
> traefik-traefik                         traefik         1               2026-12-02 19:41:49.103959651 +0000 UTC deployed        traefik-37.4.0                                                  v3.6.2
>
> $ k get pods -n customer1
> NAME                             READY   STATUS    RESTARTS   AGE
> customer1-db-1                   1/1     Running   0          75m
> customer1-db-2                   1/1     Running   0          29m
> customer1-db-3                   1/1     Running   0          28m
> customer1-n8n-5c94f4b856-zj8mt   1/1     Running   0          72m
>
> $ k exec -it -n customer1 customer1-db-1 -- psql -c '\l'
> Defaulted container "postgres" out of: postgres, bootstrap-controller (init)
>                                                 List of databases
>    Name    |  Owner   | Encoding | Locale Provider | Collate | Ctype | Locale | ICU Rules |   Access privileges
> -----------+----------+----------+-----------------+---------+-------+--------+-----------+-----------------------
>  app       | app      | UTF8     | libc            | C       | C     |        |           |
>  postgres  | postgres | UTF8     | libc            | C       | C     |        |           |
>  template0 | postgres | UTF8     | libc            | C       | C     |        |           | =c/postgres          +
>            |          |          |                 |         |       |        |           | postgres=CTc/postgres
>  template1 | postgres | UTF8     | libc            | C       | C     |        |           | =c/postgres          +
>            |          |          |                 |         |       |        |           | postgres=CTc/postgres
> (4 rows)
>
> $ 
> ```

## What I would change for production

This is a learning environment, and I made some choices here that I wouldn't keep:

- **Backups.** Three replicas protect against losing a node, not against someone deleting the data. Backups and a tested restore are the next phase.
- **Terraform state.** It sits on my laptop and contains the generated password and the deploy key. A team needs a remote, encrypted backend with locking.
- **Deploy key permissions.** I created the key with write access, but Flux only reads in this setup. Read-only is enough.
- **Identity.** The cluster reads Key Vault through a managed identity on the nodes. Workload identity would limit that access to individual pods.
- **A manual step.** The identity's client ID changes with every rebuild, and I still copy it into Git by hand.

## What I took away

The biggest change was in how I troubleshoot. In the previous phase I would ask, "what did I run on this cluster?" Now I ask, "what does Git say, and has Flux applied it?" The second question always has an answer I can look up.

Rebuilding the platform now takes one `terraform apply`, one commit and one DNS change.

**Previous:** [[Section 04 Kubernetes Infrastructure|Section 04: Kubernetes Infrastructure]] | **Next:** [[Section 06 Backups and Restores with CNPG|Section 06: Backups and Restores with CNPG]]

---

*I built this project while following the "Kubernetes in the Cloud" course from KubeCraft, which provided the scenario and the starting manifests. I adapted them to my own subscription, region, domain and quota limits. The deployment, output and troubleshooting shown here are from my own environment.*
