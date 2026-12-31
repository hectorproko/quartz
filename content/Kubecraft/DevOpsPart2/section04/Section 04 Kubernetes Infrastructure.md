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
linkedin: "true"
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
%%[[SecretProviderClass (SPC)]], [[CSI ephemeral inline volume]], [[Container Storage Interface (CSI)|CSI Driver]]%%
![[Pasted image 20261201190010.png]]

> [!info]- more Key Vault screenshots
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
> 
> # Connect kubectl to the AKS cluster: download its address and login details from Azure,
> # add them to ~/.kube/config (replacing any old entry from a previous build), and make it the active cluster.
> $ az aks get-credentials -g rg-cloud-course-aks -n mercury-cluster --overwrite-existing
> Merged "mercury-cluster" as current context in /home/hector/.kube/config
> 
> $ k get pods -n kube-system | grep secrets-store
> aks-secrets-store-csi-driver-2627w               3/3     Running   0          6m9s
> aks-secrets-store-provider-azure-z2g2g           1/1     Running   0          6m9s
>  
> ```

^c182a1

### What went wrong: the pod never started

The pod sat in `ContainerCreating` for 17 minutes. A container that hasn't started has no logs, so I read the pod's events:

```
FailedMount: failed to get objectType:secret, objectName:db-user
ManagedIdentityCredential authentication failed.
"error_description": "Identity not found"
```

%%so basically the attempt to mount the volumen went thru all the way to the csi driver which applied the secretprovider class instructions and thats there i fiaeld?

---
Yes, exactly. The request went all the way down the chain and failed at the last link, talking to Azure:

1. **kubelet** (on the node): "this pod needs the `secrets-store` volume" → calls the **CSI driver**. ✅
2. **Secrets Store CSI driver**: reads the pod's volume, finds `secretProviderClass: julius-secrets`, loads that SecretProviderClass → hands it to the **Azure provider** plugin. ✅
3. **Azure provider**: reads `parameters` (vault, tenant, `userAssignedIdentityID`) and asks Azure for a login token **as that identity**. ❌ **Here.** Azure answers "Identity not found", because no identity with that client ID is attached to this node.
4. (never reached) Fetch `julius-db-user` from the vault, write the files, create the Kubernetes Secret.

Kubernetes, the driver and the SecretProviderClass all did their jobs. The instructions were followed, but one value in them, the client ID, points to an identity that doesn't exist on this cluster. So the fix is just that one GUID, not anything in the vault or the rest of the YAML.%%

The cluster was trying to sign in with an identity that didn't exist. I compared the ID in three places: Terraform's output, Azure, and the object in the cluster.

**How I found it:** I compared the client ID in three places. They should all show the same GUID.
```bash
# 1. What Terraform created (from the environment's Terraform folder)
terraform output -raw aks_keyvault_secrets_provider_client_id

# 2. What Azure actually has attached to the cluster (source of truth)
az aks show -g rg-cloud-course-aks -n mercury-staging \
  --query addonProfiles.azureKeyvaultSecretsProvider.identity.clientId -o tsv

# 3. What the cluster is actually using to log in
kubectl get secretproviderclass -A \
  -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,ID:.spec.parameters.userAssignedIdentityID
```

**Result:**
```
1. Terraform:  3f2a...-....-....   (GUID)
2. Azure:      3f2a...-....-....   (same GUID, so the identity exists)
3. Cluster:    <aks_keyvault_secrets_provider_client_id output>   (placeholder text, not a GUID)
```

The third line was the answer. I had left the placeholder text in my manifest. With the real ID in place, the pod started in under a minute.

> [!info]- userAssignedIdentityID
> **userAssignedIdentityID** is the key vault secrets user![[Pasted image 20261201190150.png]]
> 

> [!info]- output after the fix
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
%% the pod is the owner of the secret created from secretProviderClass, no owner secret is garbage collected, removing volume recreated pods hence ownership disapears

**A pod's volumes can't be changed while it runs.** Most of a pod's spec, including `volumes` and `volumeMounts`, is fixed once the pod is created. There's no "unmount this from the running container" in Kubernetes. If you try to edit a running pod directly (`kubectl edit pod ...`) and remove the volume, the API rejects it with a `Forbidden: pod updates may not change fields other than ...` error.

**So you edited the Deployment, not the pod.** That set off a chain:

1. You remove the volume from the Deployment's pod **template**.
2. The template changed, so the Deployment starts a **rollout**: it creates a new ReplicaSet with new pods built from the new template (no volume).
3. As part of the rollout, it **deletes the old pods**. With his `Recreate` strategy, it deletes them first.
4. Old pod deleted, then its PodStatus deleted, then the Secret has no owners and is garbage-collected.
5. The new pod (no mount, so no owner) can't find the Secret.

So you never deleted a pod yourself, but the Deployment did it for you. "Removing the volume" really means "replacing the pods with ones that don't have it." Replacing the pods is what removed the last owner.
%%
**What if someone saves a wrong password?** I stored a new value in the vault that Postgres didn't know. After a restart, n8n reported `password authentication failed`. Then I tried the obvious undo, which was to disable the new version so that the old one would be used:

```
"message": "Operation get is not allowed on a disabled secret."
"code": "SecretDisabled"
```

Key Vault doesn't fall back to an older version. The real way back is to save the old value again as a **new** version. I'd rather learn that in a test than during an outage.

![[Pasted image 20261201204058.png]]
%%Yes, that's right. With your setup, the fetch happens **once, when the pod starts and the CSI volume is mounted**. After that, changes in Key Vault don't reach that pod.

To get the new value, you create a new pod, which mounts the volume again and fetches again. The normal way is:
```bash
kubectl rollout restart deploy <name> -n <namespace>
```

That replaces the pods one by one. Deleting a pod works too, because its Deployment makes a new one.%%
> [!info]- Review: evidence for both experiments
> Without the mount, and with it restored:
>
> ```bash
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
> ```bash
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

I installed two components with Helm. **Traefik** receives all web traffic on one public IP and routes it by host name. **[[cert-manager]]** requests and renews certificates from Let's Encrypt. 

From here on, n8n itself no longer has a public address. Its Service is internal, and Traefik is the only way in.

> [!info]- install output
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
> 
> $ k get ingressclasses
> NAME      CONTROLLER                      PARAMETERS   AGE
> traefik   traefik.io/ingress-controller   <none>       28s
> 
> $ k get svc traefik -w
> NAME      TYPE           CLUSTER-IP   EXTERNAL-IP     PORT(S)                      AGE
> traefik   LoadBalancer   10.0.86.15   52.189.24.143   80:32396/TCP,443:30400/TCP   39s
> ```
>
> ```
> $ helm install cert-manager oci://quay.io/jetstack/charts/cert-manager \
>     --version v1.21.3 \
>     --namespace cert-manager --create-namespace \
>     --set crds.enabled=true
> 
> $ k get pods -n cert-manager
> NAME                                       READY   STATUS    RESTARTS   AGE
> cert-manager-7b64759498-b7drh              1/1     Running   0          79s
> cert-manager-cainjector-5d85cc9c99-r4w82   1/1     Running   0          79s
> cert-manager-webhook-674b6c7468-mltzz      1/1     Running   0          79s
> 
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

%%[[ClusterIssuer]]%%
### Tracing a stuck certificate

I published n8n at `customer1.mercury.hectorprokos.com` before creating the DNS record, to see how a failed certificate looks and how to find the reason. The certificate only said that it wasn't ready.

**cert-manager** works through a chain of objects, and each one creates the next:

```mermaid
flowchart LR
  I[Ingress] --> C[Certificate] --> R[CertificateRequest] --> O[Order] --> H[Challenge]
```

> [!info]- You create only the Ingress. cert-manager creates the other four.
> 
> | Object                 | Created by                                                         | Triggered by                                                                          |
> | ---------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
> | **Ingress**            | You, with `kubectl apply -k .` (Flux does this from Section 05 on) | Your `ingress.yaml`                                                                   |
> | **Certificate**        | cert-manager (ingress-shim)                                        | The `cert-manager.io/cluster-issuer` annotation plus the `tls:` block on your Ingress |
> | **CertificateRequest** | cert-manager                                                       | The Certificate has no valid certificate yet, or it's due for renewal                 |
> | **Order**              | cert-manager (ACME issuer)                                         | The CertificateRequest points to a Let's Encrypt issuer                               |
> | **Challenge**          | cert-manager                                                       | Let's Encrypt wants proof that you control the host name                              |
> 

I followed it down with `kubectl describe`. The Certificate, CertificateRequest and Order only showed that they weren't finished. The Challenge gave the reason: 

```
Reason:  Waiting for HTTP-01 challenge propagation: failed to perform self check
         dial tcp: lookup customer1.mercury.hectorprokos.com on 10.0.0.10:53: no such host
```

To prove that I control the name, **[[cert-manager]]** publishes a small file at an address under it, and Let's Encrypt fetches that file:

```
http://customer1.mercury.hectorprokos.com/.well-known/acme-challenge/<token>
```

Before asking **Let's Encrypt** to look, **cert-manager** checks that it can reach the file itself. That self check is what failed here: the name had no DNS record yet, so there was no server to ask for the file.

> [!info]- It isn't really a file
> It isn't really a file on a disk. cert-manager starts a tiny web server pod whose only job is to answer that one URL with one line of text. You saw its pieces in your own output:
> 
> - **Pod** `cm-acme-http-solver-f8zkw`: the web server. cert-manager also creates a Service in front of it.
> - **Ingress** `cm-acme-http-solver-kdwb6`: tells Traefik to send that one path to the pod.
> - **`Key:`** in your `describe challenges` output: the text it answers with.
> 
> So it's hosted **inside your cluster**, but it can be reached from the internet because Traefik has a public IP. All of it is deleted after the check passes.
> 
> ---
> 
> **cert-manager** doesn't talk to Traefik directly. It creates an **Ingress** object in Kubernetes, and Traefik is always watching for those. When a new one appears, Traefik adds the route by itself.
> 
> 1. cert-manager creates the solver pod, a Service and a temporary Ingress.
> 2. Traefik notices the new Ingress and starts routing that path.
> 3. When the check passes, cert-manager deletes all three, and Traefik drops the route.

I added a wildcard record in Cloudflare that points to Traefik's IP. One record covers every future customer:

![[Pasted image 20261201214012.png]]

I didn't have to restart anything. **cert-manager** retried by itself:
%%defined in ingress [codeblock](https://raw.githubusercontent.com/hectorproko/mercury-workflows/cf3de4c04e94916ecb255e05e6897481e8d11527/phase-4-k8s-infra/manifests-v2/n8n/ingress.yaml#:~:text=tls%3A%0A%20%20%20%20%2D%20hosts%3A%0A%20%20%20%20%20%20%20%20%2D%20customer1.mercury.hectorprokos.com%20%20%20%23%20your%20host%0A%20%20%20%20%20%20secretName%3A%20n8n%2Dtls%2Dprod)%%
```bash
$ kubectl get certificates
NAME           READY   SECRET         AGE
n8n-tls-prod   True    n8n-tls-prod   30m
```

![[Pasted image 20261201214803.png]]

> [!info]- more certificate evidence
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
> ```
>
> ```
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
> ```
>
> ```
> $ k get order
> NAME                        STATE     AGE
> n8n-tls-prod-1-1049984938   pending   3m3s
> 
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

The managed Postgres server works, but one server per customer gets expensive, and I also wanted control over backups and restores. I tested **CloudNativePG**, an operator that runs Postgres inside the cluster. Eight lines of YAML describe a database with two replicas: [[Custom Resource Definition (CRD)|kubernetes operator]]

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

```bash
$ kubectl cnpg status cluster-example
Status:            Cluster in healthy state
Instances:         3
Ready instances:   3

Name                Replication role   Status   Node
cluster-example-1   Primary            OK       aks-default-21194790-vmss000000
cluster-example-2   Standby (async)    OK       aks-default-21194790-vmss000000
cluster-example-3   Standby (async)    OK       aks-default-21194790-vmss000000
```

The last column shows the limit of this test: all three copies run on the same machine. That protects against a failed pod, but not against a failed node. I add a second node in the [[Section 05 GitOps|next phase]].

> [!info]- full CloudNativePG output
> ``` bash
> $ k get pods -n default -w
> NAME                             READY   STATUS      RESTARTS   AGE
> cluster-example-1                1/1     Running     0          49s #Instance 1, the first one, so it starts as the **primary**
> cluster-example-1-initdb-7drhg   0/1     Completed   0          86s #Job that creates the new, empty database. Finished.
> cluster-example-2                1/1     Running     0          19s #Instance 2, a **standby** (replica)
> cluster-example-2-join-b5j5j     0/1     Completed   0          37s #Job that copies the primary's data for instance 2. Finished.
> cluster-example-3-join-m6cdq     0/1     Init:0/1    0          6s #Job that copies the data for instance 3. Still starting (`Init:0/1`)
> traefik-59499c76c4-hk9zm         1/1     Running     0          64m
> ```
>
> ```bash
> $ k get clusters -n default
> NAME              AGE     INSTANCES   READY   STATUS                     PRIMARY
> cluster-example   2m31s   3           3       Cluster in healthy state   cluster-example-1
> 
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

> [!info]- the state of the cluster before I deleted it
> ```bash
> $ helm ls -A
> NAME                                    NAMESPACE       REVISION        UPDATED                                 STATUS          CHART                                                           APP VERSION
> aks-managed-overlay-upgrade-data        kube-system     123             2026-12-02 02:55:51.266497306 +0000 UTC deployed        overlay-upgrade-data-addon-0.1.0-v20261028-addon-261125-1
> cert-manager                            cert-manager    1               2026-12-01 20:55:33.910620833 -0500 EST deployed        cert-manager-v1.21.3                                            v1.21.3
> traefik                                 default         1               2026-12-01 20:50:13.393880182 -0500 EST deployed        traefik-43.0.0                                                  v3.8.0
> 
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


