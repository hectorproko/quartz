---
title: From the Azure portal to Terraform
description: I create the same kind of VM twice, by hand and in code, then test what happens when someone changes the infrastructure behind Terraform's back.
date: 2026-11-22
tags:
  - azure
  - terraform
  - infrastructure-as-code
  - draft
hardlinked: "True"
linkedin: "True"
quartz: "True"
refactored: "True"
pluralsight: "False"
hands-on: "True"
completed: "True"
---

> [!abstract] Mercury Workflows, part 1 of 10
> [[Mercury Workflows|Mercury Workflows]] is a fictional company that hosts n8n, a workflow automation tool, for paying customers. I'm building its platform on Azure in ten phases.
>
> **In this phase:** I move from clicking in the Azure portal to describing infrastructure in Terraform.
>
> **Stack:** Azure, Terraform, Azure CLI, GitHub CLI, WSL2 Ubuntu
>
> **Code:** [Phase 1: VM with Terraform](https://github.com/hectorproko/mercury-workflows/commit/b8491aa168d571f6cc8e4c0176ecc3d7278888ef)

## The problem

Creating a server in a cloud portal is easy. Creating the same server again six months later, without forgetting a setting, is not. Before building a platform for paying customers, I wanted every resource described in code that I can review, repeat and delete.

I started by hand anyway. You can't describe infrastructure in code until you know what the portal does for you.

## What one VM really creates

I created an Ubuntu 24.04 VM called `test01` in the portal, using a small B1s size and an SSH key instead of a password.

I asked for one resource and got a whole set: a virtual network, a subnet, a network interface, a public IP, a network security group and a disk. The portal fills in whatever you leave out.

> [!question]- screenshots
> The two above make the point. These show the resource group list, the virtual network and the network interface in detail.
>
> ![[Pasted image 20261122112645.png]]
> ![[Pasted image 20261122112723.png]]
> ![[Pasted image 20261122112738.png]]
> ![[Pasted image 20261122112748.png]]

The VM's JSON view shows what is behind the form. Everything I typed is a field in a JSON document that describes the resource to Azure Resource Manager, Azure's API. The portal, Terraform and a plain HTTP request all talk to that same API, which means Infrastructure as Code isn't a special route into Azure. It's the same request, saved in a file.

![[Pasted image 20261122112446.png]]

## Setting up the project

I keep the whole platform in one repository, with a folder per phase. The first commit was a `.gitignore`, before any Terraform ran. Terraform's state file can contain passwords in plain text, so it must never reach GitHub:

```
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfvars.json
crash.log
.terraform.tfstate.lock.info
```

I installed Terraform from HashiCorp's signed package repository, and used the Azure CLI to sign in. Terraform then uses that login, so no Azure password is stored in the project. The device code login failed for me, but signing in to a named tenant worked:

```bash
az login --tenant <tenant-id>
az account list -o table
```

%%> [!question]- Review: setup details, keep any?
> Routine for most readers, so I'd leave these out: the GitHub CLI login and the failed Azure login.
>
> ![[Pasted image 20261122095352.png]]
> ![[Pasted image 20261122115106.png]]
>
> The install commands:
>
> ```bash
> sudo apt install -y gnupg software-properties-common curl
> wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
> echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
> sudo apt update && sudo apt install -y terraform
> terraform version
> ```
>
> ```bash
> curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
> which az
> ```

%%
## Starting small in Terraform

I didn't apply the full VM file at once. I began with two resource groups, so that I could check the provider, the login and the workflow with almost nothing to go wrong:

```bash
terraform init     # download the Azure provider
terraform plan     # show what would change
terraform apply    # make the change
```

![[Pasted image 20261122134855.png]]

![[Pasted image 20261122135123.png]]

## Testing drift

Terraform remembers what it created in a state file. I wanted to see what happens when reality stops matching it, so I played the colleague who doesn't know about the code: I deleted one of the resource groups in the portal.

The next `terraform plan` noticed that the group was missing and offered to create it again, and `terraform apply` brought it back.

That was an easy case. With connected networks or a database, repairing drift can mean replacing resources that hold data. The rule I took from it is simple: if Terraform manages something, nobody changes it by hand.

## The same VM, in code

I then wrote each piece the portal had created for me as its own resource: network, subnet, static public IP, security group with an SSH rule, network interface and VM. Resources refer to each other instead of repeating values, so the region is set in one place and everything else follows.

At the end, Terraform prints the public IP and a ready-made SSH command. I used it to log in and confirm that the VM was running Ubuntu 24.04. That one login tests the network, the firewall rule, the public IP and the key together.

Then I removed all of it with one command:

```bash
terraform destroy
```

This is what makes experimenting affordable: I can build something, test it, delete it and rebuild it whenever I need it. The portal VM wasn't in the code, so I had to find and delete that one myself.

## What went wrong: I pushed my subscription ID

My first commit contained my Azure subscription ID inside the provider block. It isn't a password, but it identifies my account and has no place in a public repository.

Deleting the line wouldn't have been enough, because Git keeps every earlier version. I fixed it in two steps.

**1. Take it out of the code.** The Azure provider can read the ID from an environment variable, so I set it from my active login:

```bash
echo 'export ARM_SUBSCRIPTION_ID=$(az account show --query id -o tsv 2>/dev/null)' >> ~/.bashrc
```

![[Pasted image 20261122160337.png]]

**2. Take it out of the history.** The repository was only a commit or two old, so I replaced the history with one clean commit:

```bash
cd ~/repos/mercury-workflows
git checkout --orphan clean
git add -A
git status          # check: no .tfstate, no .terraform/
git commit -m "Phase 1: VM with Terraform"
git branch -D main
git branch -m main
git push -f origin main
```

A force push rewrites history for everyone, so I would only do this on a repository that nobody else uses yet. If the leak had been a real credential, I would have replaced the credential first. Cleaning up Git doesn't make a leaked secret safe again.

%%
> [!question] Review: do NOT publish this link
> Your notes also link the **original** commit, the one that contains the subscription ID. I checked on 2026-12-27, and GitHub **still serves it to anyone who has the address**, even though you rewrote the history. Ask GitHub Support to remove it, or delete and recreate the repository.
>
> [Phase 1: VM with Terraform (old commit)](https://github.com/hectorproko/mercury-workflows/commit/eb9e61416005ee82c549c3ab0d0c2f97198a5bfd)

%%

%%
> [!question] Review: the budget alert
> Your notes mark the budget alert (emails at 50% and 75% of a monthly amount) as skipped, so I left it out. If you set one up, it's worth a sentence here: cost control is something employers care about.

%%
## What I took away

Reading a plan before applying it became a habit in this phase, and it pays off in the next one, where a plan shows a change I never asked for.

**Next:** [[Section 02 Terraform Modules|Section 02: Terraform Modules]]

---

%%*I built this project while following the "Kubernetes in the Cloud" course from KubeCraft, which provided the scenario and the starting manifests. I adapted them to my own subscription, region, domain and quota limits. The deployment, output and troubleshooting shown here are from my own environment.*%%
