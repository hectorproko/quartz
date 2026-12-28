---
title: Reusable customer environments with Terraform modules
description: I turn a single VM into a module that creates a full customer environment, and catch Terraform trying to change a live database.
date: 2026-11-25
tags:
  - azure
  - terraform
  - postgres
  - draft
hardlinked: "True"
linkedin: "False"
quartz: "True"
refactored: "True"
pluralsight: "False"
hands-on: "True"
completed: "True"
---

> [!abstract] Mercury Workflows, part 2 of 10
> [[Mercury Workflows|Mercury Workflows]] is a fictional company that hosts n8n, a workflow automation tool, for paying customers. I'm building its platform on Azure in ten phases.
>
> **In this phase:** I package one customer's infrastructure as a module and deploy it twice.
>
> **Stack:** Terraform modules, Azure Virtual Machines, Azure Database for PostgreSQL
>
> **Code:** [Phase 2: customer module](https://github.com/hectorproko/mercury-workflows/commit/01ceeb8c934737531b2708aade0ef276067ec37e)

## The problem

In [[Section 01 From the portal to Terraform|the first phase]], one VM took more than a hundred lines of Terraform. A hosting company needs the same set of resources for every customer. Copying the file for each one would mean making every later fix in every copy.

I wanted adding a customer to look like this:

```hcl
module "cicero" {
  source = "./modules/customer-infrastructure"

  customer_name           = "cicero"
  location                = "centralus"
  vnet_cidr               = "10.2.0.0/16"
  ssh_public_key          = file("~/.ssh/mercury.pub")
  postgres_admin_password = "..."
  name_suffix             = "jd42"
}
```

## The design

The module creates eight resources per customer: a resource group, a network, a subnet, a network interface, a public IP, a VM, a Postgres server and a firewall rule.

![[Pasted image 20261125135647.png]]

```bash
phase-2-modules/
  main.tf                        #one short block per customer
  modules/customer-infrastructure/
    main.tf                      #the resources every customer gets
    variables.tf                 #the inputs
    outputs.tf                   #the values handed back
```

A few choices in it:

- **Names come from one input.** `customer_name = "cato"` becomes `rg-cato`, `vm-cato` and so on, so resources are easy to trace back to a customer.
- **Networks never overlap.** Each customer has a separate address range, which keeps the option open to connect the networks later.
- **I added a name suffix.** Postgres server names must be unique across all of Azure, so a name like `psql-cato` can already be taken by a stranger.

## What went wrong: no Postgres in my region

I started in East US. The apply failed on the database with a confusing message:

```
ParameterOutOfRange: The value of the 'Version' should be in: [].
```

It looks like a wrong version number, but the clue is the empty list. Azure wasn't rejecting version 16. It was offering my trial subscription **no** versions in that region, so trying other version numbers would have been a waste of time.

I checked eight regions with a short loop:

```bash
for r in eastus eastus2 centralus westus2 westus3 southcentralus northcentralus canadacentral; do
  echo "== $r"
  az postgres flexible-server list-skus --location $r -o table 2>&1 | head -4
done
```

Four of them offered Postgres. I chose Central US because it is a large region with availability zones, and confirmed that my VM size was allowed there too before trying again.

> [!example]- Output of the region check
> output:
> ```
> == eastus
> WARNING: For prices please refer to https://aka.ms/postgres-pricing
>
> == eastus2
> WARNING: For prices please refer to https://aka.ms/postgres-pricing
>
> == centralus✅
> WARNING: For prices please refer to https://aka.ms/postgres-pricing
> SKU                  Tier             VCore    Memory    Max Disk IOPS
> -------------------  ---------------  -------  --------  ---------------
> Standard_B1ms        Burstable        1        2 GiB     640
> == westus2
> WARNING: For prices please refer to https://aka.ms/postgres-pricing
>
> == westus3✅
> WARNING: For prices please refer to https://aka.ms/postgres-pricing
> SKU                  Tier             VCore    Memory    Max Disk IOPS
> -------------------  ---------------  -------  --------  ---------------
> Standard_B1ms        Burstable        1        2 GiB     640
> == southcentralus
> WARNING: For prices please refer to https://aka.ms/postgres-pricing
>
> == northcentralusv✅
> WARNING: For prices please refer to https://aka.ms/postgres-pricing
> SKU                 Tier             VCore    Memory    Max Disk IOPS
> ------------------  ---------------  -------  --------  ---------------
> Standard_B1ms       Burstable        1        2 GiB     640
> == canadacentral✅
> WARNING: For prices please refer to https://aka.ms/postgres-pricing
> SKU                  Tier             VCore    Memory    Max Disk IOPS
> -------------------  ---------------  -------  --------  ---------------
> Standard_B1ms        Burstable        1        2 GiB     640
> ```

> [!question]- Supporting output
> The full error message:
>
> ```
> │ ❌Error: creating Flexible Server (Subscription: "<subscription-id>"
> │ Resource Group Name: "rg-cato"
> │ Flexible Server Name: "psql-cato-jd42"): performing CreateOrUpdate: unexpected status 400 (400 Bad Request) with error: ParameterOutOfRange: The value of the 'Version' should be in: []. Verify that the specified parameter value is correct.
> │
> │   with module.cato.azurerm_postgresql_flexible_server.customer,
> │   on modules/customer-infrastructure/main.tf line 84, in resource "azurerm_postgresql_flexible_server" "customer":
> │   84: resource "azurerm_postgresql_flexible_server" "customer" {
> │
> ```
>
> The VM size check in the new region:
>
> ```
> $ az vm list-skus --location centralus --size Standard_F1als_v7 -o table
> ResourceType     Locations    Name               Zones    Restrictions
> ---------------  -----------  -----------------  -------  --------------
> virtualMachines  centralus    Standard_F1als_v7  1,2,3    None ✅
> ```

The second attempt worked:

```
Apply complete! Resources: 8 added, 0 changed, 0 destroyed.

Outputs:

cato_postgres = "psql-cato-jd42.postgres.database.azure.com"
cato_ssh = "ssh -i ~/.ssh/mercury azureuser@20.12.207.162"
cato_vm_ip = "20.12.207.162"
```

![[Pasted image 20261125182537.png]]

## The plan that wanted to change a live database

Next I added a second customer, Cicero. The plan should have contained only new resources. It also wanted to **change Cato's existing database**, which I hadn't touched.

The cause was a setting I had left out. I never chose an availability zone for Cato's database, so Azure picked zone 1. My code still said nothing about a zone, and Terraform read that as "this server should have no zone" and planned to remove it. Azure refuses that change on an existing server, so the mismatch would have come back with every apply.

![[Pasted image 20261125182708.png]]

The database was fine. The code was wrong, so that's what I fixed. I added the zone to the module, to match what was really running:

```hcl
zone = "1"
```

The next plan showed no changes for Cato and eight new resources for Cicero:

```
Outputs:

cato_postgres = "psql-cato-jd42.postgres.database.azure.com"
cato_ssh = "ssh -i ~/.ssh/mercury azureuser@52.165.97.51"
cato_vm_ip = "52.165.97.51"
cicero_postgres = "psql-cicero-jd42.postgres.database.azure.com"
cicero_ssh = "ssh -i ~/.ssh/mercury azureuser@130.131.217.42"
cicero_vm_ip = "130.131.217.42"
```

This particular change could not have caused any damage, because Azure blocks it. The habit is what matters: a plan that touches something I didn't mean to change is a reason to stop and find out why.

%%
> [!question] Review: your own explanation of the zone problem
> This is from your notes, partly in your own words. If you prefer your version, swap it in.
>
> >zone problem explained in my words, when we create cato we did not specify a zone, zone was null. Then we click applied a zone was picked for us zone 1, when we do a plan or apply with cicero, terraform compares what is there with what we have in state in the state zone was null cuse we did not give it anything but now actual infra has zone 1, a mismatch
>
> Yes. The result of the mismatch is **an error, and nothing changes**:
>
> 1. **Terraform sees the mismatch** between your code (no zone) and Azure (zone 1).
> 2. **It tries to change the setting** on the existing server, to remove the zone.
> 3. **Azure can't do it**, so it refuses with the `zone can only be changed...` error.
> 4. **The server stays exactly as it was:** zone 1, with all its data.
> 5. **The mismatch is still there**, so every future apply tries again and fails again, until you add `zone = "1"` to the code.

> [!question] Review: SSH test, keep it?
> You also logged in with the SSH command the module returned.
>
> ```
> $ terraform output cato_ssh
> "ssh -i ~/.ssh/mercury azureuser@52.165.97.51"
> $ ssh -i ~/.ssh/mercury azureuser@52.165.97.51
> The authenticity of host '52.165.97.51 (52.165.97.51)' can't be established.
> ED25519 key fingerprint is: SHA256:Ab1N5Ukiol547jB5RYsYVqK2e8vVhdv+BWTmJI6lAo0
> This key is not known by any other names.
> Are you sure you want to continue connecting (yes/no/[fingerprint])?
> ```

%%
## What I would change for production

- **Passwords in code.** The database passwords were in `main.tf`. The servers existed only for this exercise and are gone, but it's still the wrong place. In [[Section 04 Kubernetes Infrastructure|Section 04]] I move secrets to Azure Key Vault.
- **Public databases.** The servers had public network access, limited by a firewall rule. A real customer database belongs on a private network.
- **One shared zone.** Hard-coding the zone fixed the mismatch, but it should be an input that each customer can set.
%%
> [!question] Review: a push error, keep it?
> After pushing, Git reported that `main` had no upstream branch, because I had replaced `main` in Section 01. `git push -u origin main` fixed it. I'd leave this out: it's minor.
>
> ```
> ❌fatal: The current branch main has no upstream branch.
> To push the current branch and set the remote as upstream, use
>
>     git push --set-upstream origin main
>
> To have this happen automatically for branches without a tracking
> upstream, see 'push.autoSetupRemote' in 'git help config'.
>
> $ ✅ git push -u origin main
> ```

> [!question] Review: before this commit link goes public
> The commit in the header contains the demo passwords. They only matter if you use them anywhere else.

%%
## What I took away

A module saves typing, but its real value is that a fix in one place reaches every customer. I use the same idea in [[Section 10 Production cluster and customer onboarding|Section 10]], where one line onboards a customer onto the finished platform.

**Previous:** [[Section 01 From the portal to Terraform|Section 01: From the portal to Terraform]] | **Next:** [[Section 03 Azure Kubernetes Service|Section 03: Azure Kubernetes Service]]

---

%%*I built this project while following the "Kubernetes in the Cloud" course from KubeCraft, which provided the scenario and the starting manifests. I adapted them to my own subscription, region, domain and quota limits. The deployment, output and troubleshooting shown here are from my own environment.*%%
