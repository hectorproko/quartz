---
title: Secrets, HTTPS and a first database operator on AKS
description: I move passwords into Azure Key Vault, trace a stuck TLS certificate to its cause, and run replicated Postgres on Kubernetes.
date: 2026-12-01
tags:
  - kubernetes
  - azure
  - key-vault
  - traefik
  - cert-manager
  - postgres
  - draft
hardlinked: "true"
linkedin: "False"
quartz: "true"
refactored: "True"
pluralsight: "False"
hands-on: "True"
completed: "True"
---

> [!abstract] Mercury Workflows, part 4 of 10
> [[Mercury Workflows|Mercury Workflows]] is a fictional company that hosts n8n, a workflow automation tool, for paying customers. I'm building its platform on Azure in ten phases.
>
> **In this phase:** I add the shared services that every customer application depends on: secrets, web traffic, certificates and databases.
>
> **Stack:** Azure Key Vault, Secrets Store CSI driver, Traefik, cert-manager, Let's Encrypt, Cloudflare DNS, CloudNativePG, Helm
>
> **Code:** [Key Vault secrets](https://github.com/hectorproko/mercury-workflows/commit/2348546641e2d8795c010d417f89ff641872de1b), [ingress and certificates](https://github.com/hectorproko/mercury-workflows/commit/cf3de4c04e94916ecb255e05e6897481e8d11527) and [the finished phase](https://github.com/hectorproko/mercury-workflows/commit/824ecd370fbc320a40afbed4e9f2e63ba6a0bf8d)

## The problem

After [[Section 03 Azure Kubernetes Service|the previous phase]], n8n worked, but its database password was readable in a ConfigMap and people logged in over plain HTTP at an IP address. I wouldn't ask a customer to use that. This phase fixes both.

## Part 1: Moving the password to Key Vault

Terraform creates the vault, stores the database credentials in it, and hands out two roles. I can manage secrets, and the cluster can only read them:

```hcl
resource "azurerm_role_assignment" "aks_keyvault_secrets_provider" {
  scope                = azurerm_key_vault.mercury_vault.id
  role_definition_name = "Key Vault Secrets User"
  principal_id         = azurerm_kubernetes_cluster.main.key_vault_secrets_provider[0].secret_identity[0].object_id
}
```
%%[[Container Storage Interface (CSI)|CSI Driver]]%%
Inside the cluster, the **Secrets Store CSI driver** fetches the values and turns them into a Kubernetes Secret with the variable names n8n expects. n8n itself didn't need to change.

![[Pasted image 20261201182040.png]]

![[Pasted image 20261201190010.png]]

> [!question] Review: more Key Vault screenshots, keep any?
> The cluster's identity and the secret in the portal. **Check these for IDs, your name and visible secret values.**
>
> ![[Pasted image 20261201190150.png]]
> ![[Pasted image 20261201190431.png]]
>
> The driver running in the cluster:
>
> ```bash
> $ az account show --query tenantId -o tsv
> <tenant-id>
> $ az aks get-credentials -g rg-cloud-course-aks -n mercury-cluster --overwrite-existing
> Merged "mercury-cluster" as current context in /home/hector/.kube/config
> $ k get pods -n kube-system | grep secrets-store
> aks-secrets-store-csi-driver-2627w               3/3     Running   0          6m9s
> aks-secrets-store-provider-azure-z2g2g           1/1     Running   0          6m9s
> $ 
> ```

### What went wrong: the pod never started

The pod sat in `ContainerCreating` for 17 minutes. A container that hasn't started has no logs, so I read the pod's events:

```
FailedMount: failed to get objectType:secret, objectName:db-user
ManagedIdentityCredential authentication failed.
"error_description": "Identity not found"
```

The cluster was trying to sign in with an identity that didn't exist. I compared the ID in three places: Terraform's output, Azure, and the object in the cluster.

```
<client-id>                                            # Terraform
<client-id>                                            # Azure
<aks_keyvault_secrets_provider_client_id output>       # the cluster
```

The third line was the answer. I had left the placeholder text in my manifest. With the real ID in place, the pod started in under a minute.

> [!question] Review: output after the fix, keep any?
> The Secret, the decoded demo password, and n8n in the browser. I'd leave out the password, even though it's a dead one.
>
> ![[Pasted image 20261201200444.png]]
>
> ```bash
> $ k get pods -n n8n -w
> NAME                   READY   STATUS    RESTARTS   AGE
> n8n-66746d6cfd-zvgns   1/1     Running   0          44s
>
> $ k get secretproviderclass,secret -n n8n
> NAME                                                         AGE
> secretproviderclass.secrets-store.csi.x-k8s.io/n8n-secrets   64s
> NAME                       TYPE     DATA   AGE
> secret/n8n-container-env   Opaque   2      63s
>
> $ k get secret n8n-container-env -n n8n -o yaml
> apiVersion: v1
> data:
>   DB_POSTGRESDB_PASSWORD: bjhuLXBhc3N3b3JkLTEyMw==
>   DB_POSTGRESDB_USER: bjhuYWRtaW4=
> kind: Secret
> metadata:
>   creationTimestamp: "2026-12-02T00:59:19Z"
>   labels:
>     secrets-store.csi.k8s.io/managed: "true"
>   name: n8n-container-env
>   namespace: n8n
>   ownerReferences:
>   - apiVersion: apps/v1
>     kind: ReplicaSet
>     name: n8n-66746d6cfd
>     uid: 241643d2-3171-490b-8082-7a15eaa02794
>   resourceVersion: "20738"
>   uid: d3cfe872-826c-42ee-9a43-6777d0c3f34a
> type: Opaque
>
> $ k get secret n8n-container-env -n n8n -o jsonpath='{.data.DB_POSTGRESDB_PASSWORD}' | base64 -d; echo
> n8n-password-123
>
> $ k describe pod -n n8n -l app=n8n | grep -A4 -E "Environment Variables from|Mounts"
>     Environment Variables from:
>       n8n-configmap      ConfigMap  Optional: false
>       n8n-container-env  Secret     Optional: false
>     Environment:         <none>
>     Mounts:
>       /home/node/.n8n from n8n-data (rw)
>       /mnt/secrets-store from secrets-store (ro)
>       /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-zfhr5 (ro)
> Conditions:
>
> $ k logs -n n8n deploy/n8n | tail -5
> [license SDK] Skipping renewal on init: license cert is not initialized
> Version: 1.118.2
>
> Editor is now accessible via:
> http://localhost:3008
> ```

### Testing how it fails

I ran two experiments, because I wanted to know this setup's failure modes before depending on it.

**What if the volume is removed?** n8n reads its password from environment variables, so the mounted volume looks unused. I removed it, and the pod failed with `secret "n8n-container-env" not found`. The driver only creates the Secret while a pod mounts the volume. Someone tidying up that "unused" mount would take the application down.

![[Pasted image 20261201200920.png]]

**What if someone saves a wrong password?** I stored a new value in the vault that Postgres didn't know. After a restart, n8n reported `password authentication failed`. Then I tried the obvious undo, which was to disable the new version so that the old one would be used:

```
"message": "Operation get is not allowed on a disabled secret."
"code": "SecretDisabled"
```

Key Vault doesn't fall back to an older version. The real way back is to save the old value again as a **new** version. I'd rather learn that in a test than during an outage.

![[Pasted image 20261201204058.png]]

> [!question] Review: evidence for both experiments, keep any?
> Without the mount, and with it restored:
>
> ```
> $ k get secretproviderclass -n n8n
> NAME          AGE
> n8n-secrets   10s
>
> $ k get secret -n n8n
> No resources found in n8n namespace. ❌
>
> $ k get pods -n n8n
> NAME                   READY   STATUS                       RESTARTS   AGE
> n8n-697f4cf7c9-pr5lz   0/1     CreateContainerConfigError   0          32s
>
> $ k describe pod -n n8n -l app=n8n | tail -5
>   ----     ------                  ----              ----                     -------
>   Normal   Scheduled               45s               default-scheduler        Successfully assigned n8n/n8n-697f4cf7c9-pr5lz to aks-default-21194790-vmss000000
>   Normal   SuccessfulAttachVolume  31s               attachdetach-controller  AttachVolume.Attach succeeded for volume "pvc-0660adf3-f69f-4ab3-aba2-0b982f730a43"
>   Normal   Pulled                  3s (x4 over 30s)  kubelet                  spec.containers{n8n}: Container image "docker.n8n.io/n8nio/n8n:1.118.2" already present on machine and can be accessed by the pod
>   Warning  Failed                  3s (x4 over 30s)  kubelet                  spec.containers{n8n}: Error: secret "n8n-container-env" not found
> $ 
> ```
>
> ```
> $ k apply -k .
> namespace/n8n unchanged
> configmap/n8n-configmap unchanged
> service/n8n unchanged
> persistentvolumeclaim/n8n-data unchanged
> deployment.apps/n8n configured
> secretproviderclass.secrets-store.csi.x-k8s.io/n8n-secrets unchanged
>
> $ k get secret -n n8n
> NAME                TYPE     DATA   AGE
> n8n-container-env   Opaque   2      11s ✅
> $ 
> ```
>
> The wrong password, step by step:
>
> ![[Pasted image 20261201201803.png]]
> ![[Pasted image 20261201201837.png]]
> ![[Pasted image 20261201202738.png]]
>
> ```
> $ k delete secret n8n-container-env -n n8n
> secret "n8n-container-env" deleted from n8n namespace
> $ k rollout restart deployment n8n -n n8n
> deployment.apps/n8n restarted
> $ k get secret n8n-container-env -n n8n -o jsonpath='{.data.DB_POSTGRESDB_PASSWORD}' | base64 -d; echo
> a-much-stronger-password
> $ k logs -n n8n deploy/n8n | tail -5
> Last session crashed
> Initializing n8n process
> Error tracking disabled because this release is older than 6 weeks.
> There was an error initializing DB
> password authentication failed for user "n8nadmin"
> $ 
> ```
>
> ```
> $ k delete secret n8n-container-env -n n8n
> secret "n8n-container-env" deleted from n8n namespace
>
> $ k rollout restart deployment n8n -n n8n
> deployment.apps/n8n restarted
>
> $ k get pods -n n8n
> NAME                   READY   STATUS              RESTARTS       AGE
> n8n-6b469dcbdb-lfjkx   0/1     CrashLoopBackOff    7 (5m6s ago)   18m
> n8n-79d8947b47-fcj99   0/1     ContainerCreating   0              9m26s
>
> $ k describe pod n8n-79d8947b47-fcj99 -n n8n | sed -n '/Events:/,$p'
> Events:
>   Type     Reason       Age                 From               Message
>   ----     ------       ----                ----               -------
>   Normal   Scheduled    10m                 default-scheduler  Successfully assigned n8n/n8n-79d8947b47-fcj99 to aks-default-21194790-vmss000000
>   Warning  FailedMount  14s (x13 over 10m)  kubelet            MountVolume.SetUp failed for volume "secrets-store" : rpc error: code = Unknown desc = failed to mount secrets store objects for pod n8n/n8n-79d8947b47-fcj99, err: rpc error: code = Unknown desc = failed to mount objects, error: failed to get objectType:secret, objectName:db-password, objectVersion:: GET https://kv-n8n-mercury-har.vault.azure.net/secrets/db-password/
> --------------------------------------------------------------------------------
> RESPONSE 403: 403 Forbidden
> ERROR CODE: Forbidden
> --------------------------------------------------------------------------------
> {
>   "error": {
>     "code": "Forbidden",
>     "message": "Operation get is not allowed on a disabled secret.",
>     "innererror": {
>       "code": "SecretDisabled"
>     }
>   }
> }
> --------------------------------------------------------------------------------
>
> $ k get events -n n8n --sort-by=.lastTimestamp | tail -10
> 19m         Normal    Killing                  pod/n8n-66746d6cfd-ggr22         Stopping container n8n
> 19m         Normal    ScalingReplicaSet        deployment/n8n                   Scaled down replica set n8n-66746d6cfd from 1 to 0
> 10m         Normal    Scheduled                pod/n8n-79d8947b47-fcj99         Successfully assigned n8n/n8n-79d8947b47-fcj99 to aks-default-21194790-vmss000000
> 10m         Normal    SuccessfulCreate         replicaset/n8n-79d8947b47        Created pod: n8n-79d8947b47-fcj99
> 10m         Normal    ScalingReplicaSet        deployment/n8n                   Scaled up replica set n8n-79d8947b47 from 0 to 1
> 82s         Normal    Pulled                   pod/n8n-6b469dcbdb-lfjkx         Container image "docker.n8n.io/n8nio/n8n:1.118.2" already present on machine and can be accessed by the pod
> 82s         Normal    Started                  pod/n8n-6b469dcbdb-lfjkx         Container started
> 82s         Normal    Created                  pod/n8n-6b469dcbdb-lfjkx         Container created
> 66s         Warning   BackOff                  pod/n8n-6b469dcbdb-lfjkx         Back-off restarting failed container n8n in pod n8n-6b469dcbdb-lfjkx_n8n(33af8c7d-27b5-426d-8c41-69859e556f42)
> 28s         Warning   FailedMount              pod/n8n-79d8947b47-fcj99         MountVolume.SetUp failed for volume "secrets-store" : rpc error: code = Unknown desc = failed to mount secrets store objects for pod n8n/n8n-79d8947b47-fcj99, err: rpc error: code = Unknown desc = failed to mount objects, error: failed to get objectType:secret, objectName:db-password, objectVersion:: GET https://kv-n8n-mercury-har.vault.azure.net/secrets/db-password/...
> ```
>
> ```
> $ k delete secret n8n-container-env -n n8n
> secret "n8n-container-env" deleted from n8n namespace
> $ k rollout restart deployment n8n -n n8n
> deployment.apps/n8n restarted
> $ k get pods -n n8n
> NAME                  READY   STATUS    RESTARTS   AGE
> n8n-b96dd7fc4-l4ln4   1/1     Running   0          32s
> $ 
> ```

## Part 2: HTTPS on a real domain

I installed two components with Helm. **Traefik** receives all web traffic on one public IP and routes it by host name. **cert-manager** requests and renews certificates from Let's Encrypt.

From here on, n8n itself no longer has a public address. Its Service is internal, and Traefik is the only way in.

> [!question] Review: Helm install output, keep any?
> ```
> $ helm repo add traefik https://traefik.github.io/charts
> "traefik" has been added to your repositories
>
> $ helm repo update
> Hang tight while we grab the latest from your chart repositories...
> ...Successfully got an update from the "traefik" chart repository
> Update Complete. ⎈Happy Helming!⎈
>
> $ helm install traefik traefik/traefik
> NAME: traefik
> LAST DEPLOYED: Tue Dec  1 20:50:13 2026
> NAMESPACE: default
> STATUS: deployed
> REVISION: 1
> TEST SUITE: None
> NOTES:
> traefik with docker.io/traefik:v3.8.0 has been deployed successfully on default namespace!
>
> $ k get pods
> NAME                       READY   STATUS    RESTARTS   AGE
> traefik-59499c76c4-hk9zm   1/1     Running   0          13s
> $ k get ingressclasses
> NAME      CONTROLLER                      PARAMETERS   AGE
> traefik   traefik.io/ingress-controller   <none>       28s
> $ k get svc traefik -w
> NAME      TYPE           CLUSTER-IP   EXTERNAL-IP     PORT(S)                      AGE
> traefik   LoadBalancer   10.0.86.15   52.189.24.143   80:32396/TCP,443:30400/TCP   39s
> ```
>
> ```
> $ k get pods -n cert-manager
> NAME                                       READY   STATUS    RESTARTS   AGE
> cert-manager-7b64759498-b7drh              1/1     Running   0          79s
> cert-manager-cainjector-5d85cc9c99-r4w82   1/1     Running   0          79s
> cert-manager-webhook-674b6c7468-mltzz      1/1     Running   0          79s
> $ helm list -A
> NAME                                    NAMESPACE       REVISION        UPDATED                                 STATUS          CHART                                                           APP VERSION
> aks-managed-overlay-upgrade-data        kube-system     84              2026-12-02 01:55:40.695381862 +0000 UTC deployed        overlay-upgrade-data-addon-0.1.0-v20261028-addon-261125-1
> cert-manager                            cert-manager    1               2026-12-01 20:55:33.910620833 -0500 EST deployed        cert-manager-v1.21.3                                            v1.21.3
> traefik                                 default         1               2026-12-01 20:50:13.393880182 -0500 EST deployed        traefik-43.0.0                                                  v3.8.0
> ```
>
> ```
> $ k get clusterissuer
> NAME                  READY   AGE
> letsencrypt-prod      True    3m33s
> letsencrypt-staging   True    43s
> ```

### Tracing a stuck certificate

I published n8n at `customer1.mercury.hectorprokos.com` before creating the DNS record, to see how a failed certificate looks and how to find the reason. The certificate only said that it wasn't ready.

cert-manager works through a chain of objects, and each one creates the next:

```mermaid
flowchart LR
  I[Ingress] --> C[Certificate] --> R[CertificateRequest] --> O[Order] --> H[Challenge]
```

I followed it down with `kubectl describe`. The first four only said they were waiting for the next one. The last one gave the reason:

```
Reason:  Waiting for HTTP-01 challenge propagation: failed to perform self check
         dial tcp: lookup customer1.mercury.hectorprokos.com on 10.0.0.10:53: no such host
```

Let's Encrypt proves that you own a name by visiting it, and this name led nowhere yet. I added a wildcard record in Cloudflare that points to Traefik's IP. One record covers every future customer:

![[Pasted image 20261201214012.png]]

I didn't have to restart anything. cert-manager retried by itself:

```
$ kubectl get certificates
NAME           READY   SECRET         AGE
n8n-tls-prod   True    n8n-tls-prod   30m
```

![[Pasted image 20261201214803.png]]

> [!question] Review: more certificate evidence, keep any?
> Your diagram of the certificate chain (it could replace mine), a second browser screenshot, and the output of each step.
>
> ![[Pasted image 20261201204916.png]]
> ![[Pasted image 20261201214753.png]]
>
> ```
> $ k get pods
> NAME                        READY   STATUS    RESTARTS   AGE
> cm-acme-http-solver-f8zkw   1/1     Running   0          29s
> n8n-b96dd7fc4-l4ln4         1/1     Running   0          32m
> ```
>
> ```
> $ k get ingress
> NAME                        CLASS     HOSTS                                ADDRESS         PORTS     AGE
> cm-acme-http-solver-kdwb6   <none>    customer1.mercury.hectorprokos.com   52.189.24.143   80        61s
> n8n-ingress                 traefik   customer1.mercury.hectorprokos.com   52.189.24.143   80, 443   62s
> $ k get certificate
> ....
> ....
> ....
> Events:
>   Type    Reason              Age   From                                                Message
>   ----    ------              ----  ----                                                -------
>   Normal  WaitingForApproval  90s   cert-manager-certificaterequests-issuer-selfsigned  Not signing CertificateRequest until it is Approved
>   Normal  WaitingForApproval  90s   cert-manager-certificaterequests-issuer-venafi      Not signing CertificateRequest until it is Approved
>   Normal  WaitingForApproval  90s   cert-manager-certificaterequests-issuer-vault       Not signing CertificateRequest until it is Approved
>   Normal  WaitingForApproval  90s   cert-manager-certificaterequests-issuer-acme        Not signing CertificateRequest until it is Approved
>   Normal  WaitingForApproval  90s   cert-manager-certificaterequests-issuer-ca          Not signing CertificateRequest until it is Approved
>   Normal  cert-manager.io     90s   cert-manager-certificaterequests-approver           Certificate request has been approved by cert-manager.io
>   Normal  OrderCreated        90s   cert-manager-certificaterequests-issuer-acme        Created Order resource n8n/n8n-tls-prod-1-1049984938
>   Normal  OrderPending        90s   cert-manager-certificaterequests-issuer-acme        Waiting on certificate issuance from order n8n/n8n-tls-prod-1-1049984938: ""
> $ 
> ```
>
> ```
> $ k get order
> NAME                        STATE     AGE
> n8n-tls-prod-1-1049984938   pending   3m3s
> $ k describe order
> ....
> ....
> ....
> Events:
>   Type    Reason   Age    From                 Message
>   ----    ------   ----   ----                 -------
>   Normal  Created  3m10s  cert-manager-orders  Created Challenge resource "n8n-tls-prod-1-1049984938-1456900037" for domain "customer1.mercury.hectorprokos.com"
> $ 
> ```
>
> ```
> $ resolvectl query customer1.mercury.hectorprokos.com
> customer1.mercury.hectorprokos.com: 52.189.24.143
>
> -- Information acquired via protocol DNS in 97.9ms.
> -- Data is authenticated: no; Data was acquired via local or encrypted transport: no
> -- Data from: network
> ```

## Part 3: Postgres on Kubernetes

The managed Postgres server works, but one server per customer gets expensive, and I also wanted control over backups and restores. I tested **CloudNativePG**, an operator that runs Postgres inside the cluster. Eight lines of YAML describe a database with two replicas:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: cluster-example
spec:
  instances: 3
  storage:
    size: 1Gi
```

The operator created the primary, copied it to two standbys, and set up replication:

```
$ kubectl cnpg status cluster-example
Status:            Cluster in healthy state
Instances:         3
Ready instances:   3

Name                Replication role   Status   Node
cluster-example-1   Primary            OK       aks-default-21194790-vmss000000
cluster-example-2   Standby (async)    OK       aks-default-21194790-vmss000000
cluster-example-3   Standby (async)    OK       aks-default-21194790-vmss000000
```

The last column shows the limit of this test: all three copies run on the same machine. That protects against a failed pod, but not against a failed node. I add a second node in the next phase.

> [!question] Review: full CloudNativePG output, keep any?
> ```
> $ k get pods -n default -w
> NAME                             READY   STATUS      RESTARTS   AGE
> cluster-example-1                1/1     Running     0          49s
> cluster-example-1-initdb-7drhg   0/1     Completed   0          86s
> cluster-example-2                1/1     Running     0          19s
> cluster-example-2-join-b5j5j     0/1     Completed   0          37s
> cluster-example-3-join-m6cdq     0/1     Init:0/1    0          6s
> traefik-59499c76c4-hk9zm         1/1     Running     0          64m
> ```
>
> ```
> $ k get clusters -n default
> NAME              AGE     INSTANCES   READY   STATUS                     PRIMARY
> cluster-example   2m31s   3           3       Cluster in healthy state   cluster-example-1
> $ k cnpg status cluster-example -n default
> Cluster Summary
> Name                     default/cluster-example
> System ID:               7714534453468880915
> PostgreSQL Image:        ghcr.io/cloudnative-pg/postgresql:18.0-system-trixie
> Primary instance:        cluster-example-1
> Primary promotion time:  2026-12-02 02:54:00 +0000 UTC (2m0s)
> Status:                  Cluster in healthy state
> Instances:               3
> Ready instances:         3
> Size:                    128M
> Current Write LSN:       0/6000060 (Timeline: 1 - WAL File: 000000010000000000000006)
>
> Continuous Backup not configured
>
> Streaming Replication status
> Replication Slots Enabled
> Name               Sent LSN   Write LSN  Flush LSN  Replay LSN  Write Lag  Flush Lag  Replay Lag  State     Sync State  Sync Priority  Replication Slot
> ----               --------   ---------  ---------  ----------  ---------  ---------  ----------  -----     ----------  -------------  ----------------
> cluster-example-2  0/6000060  0/6000060  0/6000060  0/6000060   00:00:00   00:00:00   00:00:00    streaming  async       0              active
> cluster-example-3  0/6000060  0/6000060  0/6000060  0/6000060   00:00:00   00:00:00   00:00:00    streaming  async       0              active
>
> Instances status
> Name               Current LSN  Replication role  Status  QoS         Manager Version  Node
> ----               -----------  ----------------  ------  ---         ---------------  ----
> cluster-example-1  0/6000060    Primary           OK      BestEffort  1.27.1           aks-default-21194790-vmss000000
> cluster-example-2  0/6000060    Standby (async)   OK      BestEffort  1.27.1           aks-default-21194790-vmss000000
> cluster-example-3  0/6000060    Standby (async)   OK      BestEffort  1.27.1           aks-default-21194790-vmss000000
> ```

## Why I deleted it all

Everything worked, and I still wasn't happy with it. Helm knew about Traefik and cert-manager, but not about the database operator, the database or n8n. Nothing recorded the order I had installed things in, and nobody else could have rebuilt this cluster from what I had written down.

So I destroyed it, and rebuilt it properly in the next phase.

> [!question] Review: the state of the cluster before I deleted it
> ```
> $ helm ls -A
> NAME                                    NAMESPACE       REVISION        UPDATED                                 STATUS          CHART                                                           APP VERSION
> aks-managed-overlay-upgrade-data        kube-system     123             2026-12-02 02:55:51.266497306 +0000 UTC deployed        overlay-upgrade-data-addon-0.1.0-v20261028-addon-261125-1
> cert-manager                            cert-manager    1               2026-12-01 20:55:33.910620833 -0500 EST deployed        cert-manager-v1.21.3                                            v1.21.3
> traefik                                 default         1               2026-12-01 20:50:13.393880182 -0500 EST deployed        traefik-43.0.0                                                  v3.8.0
> $ k get pods -A | grep -E "cnpg|traefik|cert-manager|n8n|cluster-example"
> cert-manager   cert-manager-7b64759498-b7drh                    1/1     Running   0          62m
> cert-manager   cert-manager-cainjector-5d85cc9c99-r4w82         1/1     Running   0          62m
> cert-manager   cert-manager-webhook-674b6c7468-mltzz            1/1     Running   0          62m
> cnpg-system    cnpg-controller-manager-58745fc76c-pqfmh         1/1     Running   0          7m34s
> default        cluster-example-1                                1/1     Running   0          3m55s
> default        cluster-example-2                                1/1     Running   0          3m25s
> default        cluster-example-3                                1/1     Running   0          2m51s
> default        traefik-59499c76c4-hk9zm                         1/1     Running   0          67m
> n8n            n8n-b96dd7fc4-l4ln4                              1/1     Running   0          76m
> $ 
> ```

## What I would change for production

- **Secret rotation** was off, so a changed password only arrives after a restart. In production I would turn it on and test what the application does.
- **The database password was still typed into Terraform.** In the next phase Terraform generates it, so nobody has to know it.
- **The managed identity belongs to the nodes.** Workload identity would limit secret access to individual pods.

**Previous:** [[Section 03 Azure Kubernetes Service|Section 03: Azure Kubernetes Service]] | **Next:** [[Section 05 GitOps|Section 05: GitOps]]

---

*I built this project while following the "Kubernetes in the Cloud" course from KubeCraft, which provided the scenario and the starting manifests. I adapted them to my own subscription, region, domain and quota limits. The deployment, output and troubleshooting shown here are from my own environment.*
