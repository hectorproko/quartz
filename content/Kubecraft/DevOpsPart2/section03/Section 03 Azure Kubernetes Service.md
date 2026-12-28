---
title: Running n8n on Azure Kubernetes Service
description: I build an AKS cluster in Terraform, deploy n8n, trace the traffic through Azure, and lose the data on purpose before moving it to Postgres.
date: 2026-11-30
tags:
  - kubernetes
  - azure
  - aks
  - terraform
  - postgres
  - draft
hardlinked: "True"
linkedin: "False"
quartz: "True"
refactored: "True"
pluralsight: "false"
hands-on: "True"
completed: "True"
---

> [!abstract] Mercury Workflows, part 3 of 10
> [[Mercury Workflows|Mercury Workflows]] is a fictional company that hosts n8n, a workflow automation tool, for paying customers. I'm building its platform on Azure in ten phases.
>
> **In this phase:** I move from single VMs to Kubernetes, and give n8n a public address and a proper database.
>
> **Stack:** AKS, Terraform, Kustomize, Cilium, Azure Load Balancer, Azure Database for PostgreSQL
>
> **Code:** [n8n with SQLite](https://github.com/hectorproko/mercury-workflows/commit/581d5f387010269fdbc9225f10836bcdd60b354e) and [n8n with Postgres](https://github.com/hectorproko/mercury-workflows/commit/7f571babfae7737c36112c5914936cd2d85e0748)

## The problem

One VM per customer is simple, but every VM has to be patched, monitored and paid for, even when it does nothing. Kubernetes lets many customers share the same machines while keeping their applications apart. I wanted a cluster in code, n8n running on it, and customer data that survives when the application is replaced.

## Building the cluster

### Checking the limits first

My trial subscription allowed 4 vCPUs per region and blocked many VM sizes. Before writing any code, I asked Azure what I could use:

```bash
az vm list-skus --location centralus --size Standard_D2as_v7 \
  --query "[].{size:name, restrictions:restrictions[].reasonCode}" -o table
az vm list-usage --location centralus -o table | grep "Total Regional vCPUs"
az aks get-versions --location centralus -o table
```

I chose `Standard_D2as_v7` nodes, because AKS needs at least 2 vCPUs and 4 GB of memory per node. I also chose Kubernetes 1.35 instead of the newest version, to leave room to practice an upgrade later.

> [!example]- VM sizes available to my subscription
> ```bash
> $ az vm list-skus --location $REGION --resource-type virtualMachines --query "[?starts_with(name,'Standard_D2')].{size:name, restricted:length(restrictions)}" -o table
> Size                 Restricted
> -------------------  ------------
> Standard_D248ds_v7   0
> Standard_D248lds_v7  0
> Standard_D248ls_v7   0
> Standard_D248s_v7    0
> Standard_D2ads_v7    0
> Standard_D2alds_v7   0
> Standard_D2als_v7    0
> Standard_D2as_v7     0
> Standard_D2ds_v7     0
> Standard_D2lds_v7    0
> Standard_D2ls_v7     0
> Standard_D2pds_v5    1
> Standard_D2pds_v7    0
> Standard_D2plds_v5   1
> Standard_D2plds_v7   0
> Standard_D2pls_v5    1
> Standard_D2pls_v7    0
> Standard_D2ps_v5     1
> Standard_D2ps_v7     0
> Standard_D2s_v7      0
> ```
> From your list, that leaves `Standard_D2as_v7`, `Standard_D2s_v7`, `Standard_D2ads_v7` and `Standard_D2ds_v7`. All four work for AKS

> [!question]- Quota output
> ```bash
> $ az vm list-skus --location $REGION --size Standard_D2as_v7 --query "[].{size:name, restrictions:restrictions[].reasonCode}" -o table
> Size
> ----------------
> Standard_D2as_v7
> $ az vm list-usage --location $REGION -o table | grep -iE "Total Regional vCPUs|DSv3"
> Total Regional vCPUs                         0               4
> Standard DSv3 Family vCPUs                   0               4
> Standard NDSv3 Family vCPUs                  0               0
> $ 
> ```
> 
> *The first command confirms that my subscription can use the `Standard_D2as_v7` VM size in this region: it's listed with no restrictions. The second shows my quota: I'm using 0 of the 4 vCPUs I'm allowed in the region. Each `Standard_D2as_v7` has 2 vCPUs, so I have room for two nodes at most.*
> 

### By hand once, then in code

I created a small cluster in the portal first to see every option, connected to it, and deleted it. Then I wrote it in Terraform, starting with almost nothing and letting the errors from `terraform plan` tell me which blocks are required.

One block is not required, and that's the trap. Without a `network_profile`, the plan succeeds and you get a default network that can't be changed later without replacing the whole cluster. So I set it from the start:

```hcl
network_profile {
  network_plugin     = "azure"
  network_policy     = "cilium"
  network_data_plane = "cilium"
}
```

Cilium also enforces network policies, which I need in [[Section 08 Production Grade Application Deployment|Section 08]] to keep customers apart.

```
$ kubectl get nodes
NAME                              STATUS   ROLES    AGE   VERSION
aks-default-40922755-vmss000000   Ready    <none>   91s   v1.35.9
```

> [!question]- The portal cluster
> A screenshot of the **Connect** page and the output from the cluster I made by hand.
>
> ![[Pasted image 20261126142734.png]]
>
> ```bash
> $ az account set --subscription $ARM_SUBSCRIPTION_ID
> $ az aks get-credentials --resource-group aks-manual --name aks-manual --overwrite-existing
> Merged "aks-manual" as current context in /home/hector/.kube/config
> $ k get pods -A
> NAMESPACE     NAME                                                   READY   STATUS        RESTARTS        AGE
> kube-system   azure-cns-68fp9                                        1/1     Running       0               7m26s
> kube-system   azure-ip-masq-agent-pk2v6                              1/1     Running       0               7m26s
> kube-system   azure-wi-webhook-controller-manager-789596b98c-5tp6d   1/1     Running       1 (6m18s ago)   7m35s
> kube-system   azure-wi-webhook-controller-manager-789596b98c-5v7zw   1/1     Running       1 (6m18s ago)   7m35s
> kube-system   cilium-operator-7bdd48b6d-tc2nm                        1/1     Running       0               7m35s
> kube-system   cilium-xd7tf                                           3/3     Running       0               7m26s
> kube-system   cloud-node-manager-tnrz5                               1/1     Running       0               7m26s
> kube-system   coredns-5bf45f87d-bcsv9                                1/1     Running       0               6m19s
> kube-system   coredns-5bf45f87d-kjc5b                                1/1     Running       0               7m35s
> kube-system   coredns-autoscaler-7467554f77-zgxjx                    1/1     Running       0               7m35s
> kube-system   csi-azuredisk-node-qnxnt                               3/3     Running       0               7m26s
> kube-system   csi-azurefile-node-vfdtz                               4/4     Running       0               7m26s
> kube-system   eraser-aks-agentpool-33966209-vms1-clqjs               0/3     Completed     0               6m13s
> kube-system   eraser-controller-manager-7dc8f88bd-9sbxd              1/1     Running       1 (6m18s ago)   7m31s
> kube-system   konnectivity-agent-856d5f4786-vv22p                    1/1     Terminating   0               6m14s
> kube-system   konnectivity-agent-856d5f4786-x9fbk                    1/1     Running       0               7m33s
> kube-system   konnectivity-agent-autoscaler-76b9cd65dd-v2ffs         1/1     Running       0               7m33s
> kube-system   konnectivity-agent-c677467cd-844pq                     0/1     Running       0               3s
> kube-system   metrics-server-7bc9cd4bc6-72tws                        2/2     Running       0               3m17s
> kube-system   metrics-server-7bc9cd4bc6-mwmht                        2/2     Running       0               3m17s
> $ k get nodes
> NAME                          STATUS   ROLES    AGE     VERSION
> aks-agentpool-33966209-vms1   Ready    <none>   7m38s   v1.36.5
> $ 
> ```

> [!question]- All system pods on the Terraform cluster
> ```bash
> Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
>
> $ az aks get-credentials --resource-group rg-cloud-course-aks --name mercury-cluster --overwrite-existing
> Merged "mercury-cluster" as current context in /home/hector/.kube/config
>
> $ k get pods -A
> NAMESPACE     NAME                                             READY   STATUS    RESTARTS   AGE
> kube-system   azure-cns-q2g6x                                  1/1     Running   0          84s
> kube-system   azure-ip-masq-agent-2x7z7                        1/1     Running   0          84s
> kube-system   cilium-dtl8g                                     3/3     Running   0          84s
> kube-system   cilium-operator-86cc484d5b-mn84k                 1/1     Running   0          3m16s
> kube-system   cloud-node-manager-mn2ns                         1/1     Running   0          84s
> kube-system   coredns-6f47c64d69-mhsch                         1/1     Running   0          43s
> kube-system   coredns-6f47c64d69-p82k6                         1/1     Running   0          3m16s
> kube-system   coredns-autoscaler-6d6c94b896-6b7x5              1/1     Running   0          3m16s
> kube-system   csi-azuredisk-node-6jlxw                         3/3     Running   0          84s
> kube-system   csi-azurefile-node-ndx6r                         4/4     Running   0          84s
> kube-system   konnectivity-agent-58fb698f55-8mmhn              1/1     Running   0          39s
> kube-system   konnectivity-agent-58fb698f55-rnqg4              1/1     Running   0          3m13s
> kube-system   konnectivity-agent-autoscaler-8577fb6887-6bcnw   1/1     Running   0          3m13s
> kube-system   metrics-server-85776ff795-4x69b                  1/2     Running   0          3m13s
> kube-system   metrics-server-85776ff795-vpl6c                  1/2     Running   0          3m13s
>
> $ k get nodes
> NAME                              STATUS   ROLES    AGE   VERSION
> aks-default-40922755-vmss000000   Ready    <none>   91s   v1.35.9
> $ 
> ```

## Deploying n8n

I wrote the Kubernetes manifests one file at a time and built them with `kubectl kustomize` after each one, so a mistake could only be in the file I had just added. The container runs as a normal user, can't gain extra privileges, and uses a fixed image version instead of `latest`:

```yaml
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
  containers:
    - name: n8n
      image: docker.n8n.io/n8nio/n8n:1.118.2
      securityContext:
        allowPrivilegeEscalation: false
```

### Following the storage

n8n asks for a 1 GB volume. I wanted to know what that means in Azure, so I looked in the resource group that AKS manages for itself, and found a real disk with the volume's name:

```
$ az disk list -g $NODE_RG -o table
Name                                      ResourceGroup                                     Location    Zones    Sku              SizeGb    ProvisioningState
----------------------------------------  ------------------------------------------------  ----------  -------  ---------------  --------  -------------------
pvc-1e6a7580-f827-4068-b804-567822b86b9c  MC_rg-cloud-course-aks_mercury-cluster_centralus  centralus            StandardSSD_LRS  1         Succeeded
```

![[Pasted image 20261130092049.png]]

I then tested how it behaves. Deleting the application %%`kubectl delete -k .`%%also deleted the disk and everything on it. Changing the disk type on an existing volume was refused, because that part of a volume claim can't be edited after creation. The way around it is to delete and recreate the volume, which is only safe if the data lives somewhere else or has a backup.

> [!question]- storage evidence
> The disk gone after the delete, the matching Kubernetes volume, and the error for changing the disk type.
>
> ![[Pasted image 20261130092708.png]]
>
> ```bash
> $ k get pv
> NAME                                       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM          STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
> pvc-1e6a7580-f827-4068-b804-567822b86b9c   1Gi        RWO            Delete           Bound    n8n/n8n-data   default        <unset>                          10m
> ```
>
> ```bash
> $ k delete -k .
> namespace "n8n" deleted
> configmap "n8n-configmap" deleted from n8n namespace
> persistentvolumeclaim "n8n-data" deleted from n8n namespace
> deployment.apps "n8n" deleted from n8n namespace
>
> $ k get pv
> No resources found
> ```
>
> ```bash
> $ k apply -k .
> namespace/n8n unchanged
> configmap/n8n-configmap unchanged
> deployment.apps/n8n unchanged
> The PersistentVolumeClaim "n8n-data" is invalid: spec: Forbidden: spec is immutable after creation except resources.requests and volumeAttributesClassName for bound claims
> @@ -10,7 +10,7 @@
>    }
>   },
>   "VolumeName": "pvc-e366c1b2-75c1-49b6-af15-78397b5be95d",
> - "StorageClassName": "managed-csi-premium",
> + "StorageClassName": null,
>   "VolumeMode": "Filesystem",
>   "DataSource": null,
>   "DataSourceRef": null,
>
> $ 
> ```

> [!question]- pod startup output
> The pod running, and its events with the disk being attached. The first warning is normal: the pod was created a moment before its volume claim.
>
> ```bash
> $ k get pods -n n8n -w
> NAME                   READY   STATUS    RESTARTS   AGE
> n8n-677dbd7ffc-9xkq8   1/1     Running   0          4m47s
> ```
>
> ```bash
>     DownwardAPI:             true
> QoS Class:                   BestEffort
> Node-Selectors:              <none>
> Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
>                              node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
> Events:
>   Type     Reason                  Age   From                     Message
>   ----     ------                  ----  ----                     -------
>   Warning  FailedScheduling        5m9s  default-scheduler        0/1 nodes are available: persistentvolumeclaim "n8n-data" not found. not found
>   Normal   Scheduled               110s  default-scheduler        Successfully assigned n8n/n8n-677dbd7ffc-9xkq8 to aks-default-15819678-vmss000000
>   Normal   SuccessfulAttachVolume  102s  attachdetach-controller ➡️AttachVolume.Attach succeeded for volume "pvc-1e6a7580-f827-4068-b804-567822b86b9c"
>   Normal   Pulling                 101s  kubelet                  spec.containers{n8n}: Pulling image "docker.n8n.io/n8nio/n8n:1.118.2"
>   Normal   Pulled                  72s   kubelet                  spec.containers{n8n}: Successfully pulled image "docker.n8n.io/n8nio/n8n:1.118.2" in 28.514s (28.514s including waiting). Image size: 270582140 bytes.
>   Normal   Created                 72s   kubelet                  spec.containers{n8n}: Container created
>   Normal   Started                 72s   kubelet                  spec.containers{n8n}: Container started
> $ 
> ```

### Testing it with a real workflow

Before giving n8n a public address, I reached it through a private tunnel (`kubectl port-forward`) and built a small workflow that calls a public API and runs a command inside the container.

![[Pasted image 20261130094656.png]]

I wanted the result to appear in the container's logs, but a plain `echo` from the workflow never did. `kubectl logs` only shows what the container's **main process** writes to its output, and n8n doesn't pass on what its commands print. Writing straight to that process's output solved it:

```bash
echo "hello from n8n" > /proc/1/fd/1
```

```
Editor is now accessible via:
http://localhost:3008
Owner was set up successfully
hello from n8n
```

It's a small trick, but it explains a common mystery: an application that clearly does something while its logs stay empty.

> [!question]- workflow screenshots
> In order: the n8n sign-up page (check it for an email address), the command that shows the container's OS, the `echo` that doesn't reach the logs, the one that does, and the workflow with the API result.
>
> ![[Pasted image 20261130093546.png]]
> ![[Pasted image 20261130094801.png]]
> ![[Pasted image 20261130094852.png]]
> ![[Pasted image 20261130095305.png]]
> ![[Pasted image 20261130100426.png]]
> ![[Pasted image 20261130102047.png]]
>
> Final log output, and what I saw inside the container:
>
> ```
> Editor is now accessible via:
> http://localhost:3008
> (node:7) [DEP0060] DeprecationWarning: The `util._extend` API is deprecated. Please use Object.assign() instead.
> (Use `node --trace-deprecation ...` to show where the warning was created)
> Owner was set up successfully
> hello from n8n
> The extinct animal of today is
> The extinct animal of today is Bali tiger
> ```
>
> ```bash
> $ k exec -it -n n8n deploy/n8n -- sh
> ~ $ ps
> PID   USER     TIME  COMMAND
>     1 node      0:00 tini -- /docker-entrypoint.sh
>     7 node      0:14 node /usr/local/bin/n8n
>    32 node      0:00 sh
>    38 node      0:00 ps
> ~ $ cat /docker-entrypoint.sh
> #!/bin/sh
> if [ -d /opt/custom-certificates ]; then
>   echo "Trusting custom certificates from /opt/custom-certificates."
>   export NODE_OPTIONS="--use-openssl-ca $NODE_OPTIONS"
>   export SSL_CERT_DIR=/opt/custom-certificates
>   c_rehash /opt/custom-certificates
> fi
>
> if [ "$#" -gt 0 ]; then
>   # Got started with arguments
>   exec n8n "$@"
> else
>   # Got started without arguments
>   exec n8n
> fi
> ~ $ ls -l /proc/1/fd
> total 0
> lrwx------    1 node     node            64 Nov 30 15:08 0 -> /dev/null
> l-wx------    1 node     node            64 Nov 30 14:52 1 -> pipe:[222731]
> l-wx------    1 node     node            64 Nov 30 15:08 2 -> pipe:[222732]
> ~ $ ls /home/node/.n8n/
> binaryData       config           crash.journal    database.sqlite  git              lost+found       n8nEventLog.log  nodes            ssh
> ~ $
> ```

## Opening it to the internet

One field in a Kubernetes Service, `type: LoadBalancer`, was enough to get a public IP:

```bash
$ kubectl get svc -n n8n
NAME   TYPE           CLUSTER-IP    EXTERNAL-IP     PORT(S)          AGE
n8n    LoadBalancer   10.0.89.158   9.234.117.213   3008:32211/TCP   53s
```

![[Pasted image 20261130103359.png]]

When a public service stops responding, I need to know where to look, so I traced what Azure had created from that one field:

1. **A frontend IP** on the cluster's load balancer: the public address.
2. **A load balancing rule** that forwards port 3008.
3. **A backend pool** that contains the cluster's nodes.
4. **A firewall rule** in the network security group that lets the traffic in.

![[Pasted image 20261130104332.png]]

If any of those four is missing, the application can be healthy and still unreachable.

> [!question]- the rest of the trace
> The cluster view (events and services), then the frontend IP, the backend pool and the firewall rule.
>
> ![[Pasted image 20261130103637.png]]
> ![[Pasted image 20261130103547.png]]
> ![[Pasted image 20261130104215.png]]
> ![[Pasted image 20261130104441.png]]
> ![[Pasted image 20261130105708.png]]
> ![[Pasted image 20261130105820.png]]
> ![[Pasted image 20261130110131.png]]
>
> The same trace from the terminal:
>
> ```bash
> $ NODE_RG=$(az aks show -g rg-cloud-course-aks -n mercury-cluster --query nodeResourceGroup -o tsv)
>
> $ az network lb frontend-ip list -g $NODE_RG --lb-name kubernetes -o table
> Name                                  PrivateIPAllocationMethod    ProvisioningState    ResourceGroup
> ------------------------------------  ---------------------------  -------------------  ------------------------------------------------
> 8358b092-eff1-4e9a-9704-1ae7bc1c9d9d  Dynamic                      Succeeded            mc_rg-cloud-course-aks_mercury-cluster_centralus
> adffbd6cb0902433ebeaed0402a989a3      Dynamic                      Succeeded            mc_rg-cloud-course-aks_mercury-cluster_centralus
> $ az network lb rule list -g $NODE_RG --lb-name kubernetes -o table
> BackendPort    DisableOutboundSnat    EnableFloatingIP    EnableTcpReset    FrontendPort    IdleTimeoutInMinutes    LoadDistribution    Name                                       Protocol    ProvisioningStateResourceGroup
> -------------  ---------------------  ------------------  ----------------  --------------  ----------------------  ------------------  -----------------------------------------  ----------  -------------------------------------------------------------------
> 3008           True                   True                True              3008            4                       Default             adffbd6cb0902433ebeaed0402a989a3-TCP-3008  Tcp         Succeededmc_rg-cloud-course-aks_mercury-cluster_centralus
>
> $ az network nsg list -g $NODE_RG --query "[].securityRules[].{name:name, port:destinationPortRange, access:access}" -o table
> Name                                                      Access
> --------------------------------------------------------  --------
> k8s-azure-lb_allow_IPv4_3d513bed8280bc807fff095536479f37  Allow
>
> $ 
> ```

> [!question]- diagram of the traffic path
> It could replace the numbered list above.
>
> ![[Pasted image 20261130101455.png]]

## Losing the data on purpose

By default, n8n stores everything in SQLite, a single file on that one disk. I deleted the application and deployed it again to see what a customer would experience. n8n asked me to create the owner account from scratch. The account and the workflow were gone.

![[Pasted image 20261130111434.png]]

That is the case for a separate database, shown in one test.

> [!question]- output of the delete and redeploy
> ```bash
> $ k exec -it -n n8n deploy/n8n -- ls /home/node/.n8n
> binaryData       database.sqlite  n8nEventLog.log
> config           git              nodes
> crash.journal    lost+found       ssh
> 
> $ k delete -k .
> namespace "n8n" deleted
> configmap "n8n-configmap" deleted from n8n namespace
> service "n8n" deleted from n8n namespace
> persistentvolumeclaim "n8n-data" deleted from n8n namespace
> deployment.apps "n8n" deleted from n8n namespace
> 
> $ k get pvc -n n8n
> No resources found in n8n namespace.
> 
> $ k apply -k .
> namespace/n8n created
> configmap/n8n-configmap created
> service/n8n created
> persistentvolumeclaim/n8n-data created
> deployment.apps/n8n created
> 
> $ k get svc -n n8n -w
> NAME   TYPE           CLUSTER-IP     EXTERNAL-IP       PORT(S)          AGE
> n8n    LoadBalancer   10.0.196.109   128.203.149.176   3008:31181/TCP   15s
> ```

## Moving to Postgres

I added a managed Postgres server to the same Terraform file: the server, a database, a firewall rule and one server setting.

![[Pasted image 20261130115545.png]]

On the Kubernetes side, only the ConfigMap changed. The Deployment, storage and Service stayed the same, which is the benefit of keeping configuration out of the container image.

A running application doesn't prove that it's using the new database, so I checked from both sides:

- **On the disk:** the `database.sqlite` file no longer existed, even after I created a new account.
- **In Postgres:** I started a temporary `psql` pod inside the cluster and found n8n's tables, all owned by the new database user.

```
...
Starting migration ReplaceDataStoreTablesWithDataTables1754475614602
Finished migration ReplaceDataStoreTablesWithDataTables1754475614602
Starting migration AddTimestampsToRoleAndRoleIndexes1756906557570
Finished migration AddTimestampsToRoleAndRoleIndexes1756906557570
...
```

> [!question]- Postgres evidence
> Portal pages for the SSL setting, the database and the firewall rule:
>
> ![[Pasted image 20261130115646.png]]
> ![[Pasted image 20261130115802.png]]
> ![[Pasted image 20261130120204.png]]
>
> The Terraform result, n8n's folder without SQLite, and the table list:
>
> ```bash
> Apply complete! Resources: 4 added, 1 changed, 0 destroyed.
>
> Outputs:
>
> db_host = "psql-n8n-mercury-har.postgres.database.azure.com"
> db_name = "n8n"
> db_user = "n8nadmin"
> ```
>
> ```bash
> $ k exec -it -n n8n deploy/n8n -- ls -la /home/node/.n8n
> total 44
> drwxrwsr-x    7 root     node          4096 Nov 30 17:11 .
> drwxr-sr-x    1 node     node          4096 Nov 30 17:11 ..
> drwxr-sr-x    2 node     node          4096 Nov 30 17:11 binaryData
> -rw-------    1 node     node            56 Nov 30 17:11 config
> -rw-r--r--    1 node     node             0 Nov 30 17:11 crash.journal
> drwxr-sr-x    2 node     node          4096 Nov 30 17:11 git
> drwxrws---    2 root     node         16384 Nov 30 17:11 lost+found
> -rw-r--r--    1 node     node             0 Nov 30 17:11 n8nEventLog.log
> drwxr-sr-x    2 node     node          4096 Nov 30 17:11 nodes
> drwxr-sr-x    2 node     node          4096 Nov 30 17:11 ssh
>
> $ k get svc -n n8n
> NAME   TYPE           CLUSTER-IP    EXTERNAL-IP      PORT(S)          AGE
> n8n    LoadBalancer   10.0.183.64   172.170.80.187   3008:31684/TCP   13m
> $ 
> ```
>
> ```bash
>  Schema |            Name            | Type  |  Owner
> --------+----------------------------+-------+----------
>  public | annotation_tag_entity      | table | n8nadmin
>  public | auth_identity              | table | n8nadmin
>  public | auth_provider_sync_history | table | n8nadmin
>  public | chat_hub_messages          | table | n8nadmin
>  public | chat_hub_sessions          | table | n8nadmin
>  public | credentials_entity         | table | n8nadmin
>  public | data_table                 | table | n8nadmin
>  public | data_table_column          | table | n8nadmin
>  public | event_destinations         | table | n8nadmin
>  public | execution_annotation_tags  | table | n8nadmin
>  public | execution_annotations      | table | n8nadmin
>  public | execution_data             | table | n8nadmin
>  public | execution_entity           | table | n8nadmin
>  public | execution_metadata         | table | n8nadmin
>  public | folder                     | table | n8nadmin
>  public | folder_tag                 | table | n8nadmin
>  public | insights_by_period         | table | n8nadmin
>  public | insights_metadata          | table | n8nadmin
>  public | insights_raw               | table | n8nadmin
>  public | installed_nodes            | table | n8nadmin
>  public | installed_packages         | table | n8nadmin
>  public | invalid_auth_token         | table | n8nadmin
>  public | migrations                 | table | n8nadmin
>  public | processed_data             | table | n8nadmin
>  public | project                    | table | n8nadmin
>  public | project_relation           | table | n8nadmin
>  public | role                       | table | n8nadmin
>  public | role_scope                 | table | n8nadmin
>  public | scope                      | table | n8nadmin
>  public | settings                   | table | n8nadmin
>  public | shared_credentials         | table | n8nadmin
> :
> ```

One thing did stay on the disk: the key that n8n uses to encrypt saved credentials. Moving the database isn't a complete backup plan, because without that key the stored credentials can't be read.
%%
Yes. It's in a small file called `config`, inside n8n's folder on that disk. You can see it in your own Section 03 output, after the move to Postgres:

```
-rw-------    1 node     node            56 Nov 30 17:11 config
```

n8n generates a random encryption key the first time it starts and saves it there. That folder, `/home/node/.n8n`, is where your 1 GB Azure disk is mounted, so the key lives on the disk.

**What the key is for:** when you save a credential in n8n, such as an API key or a Gmail login, n8n encrypts it with this key before storing it in the database.
%%
## What I would change for production

I left these gaps open on purpose in this phase, and most of them drive the next one:

- **The database password is in the code and in a ConfigMap.** It moves to Key Vault in [[Section 04 Kubernetes Infrastructure|Section 04]].
- **There is no HTTPS.** Logging in over plain HTTP is not acceptable for customers. Also Section 04.
- **Encrypted database connections were turned off** to keep the first setup simple. In production they stay on.
- **There is a single node.** If it fails, everything on it goes down.

I finished by destroying everything, and confirmed that nothing was left running.
%%
> [!question] Review: proof of the cleanup
> ```
> $ az group list -o table
> Name              Location    Status
> ----------------  ----------  ---------
> NetworkWatcherRG  centralus   Succeeded
> $ 
> ```

%%
**Previous:** [[Section 02 Terraform Modules|Section 02: Terraform Modules]] | **Next:** [[Section 04 Kubernetes Infrastructure|Section 04: Kubernetes Infrastructure]]

---

%%*I built this project while following the "Kubernetes in the Cloud" course from KubeCraft, which provided the scenario and the starting manifests. I adapted them to my own subscription, region, domain and quota limits. The deployment, output and troubleshooting shown here are from my own environment.*
%%