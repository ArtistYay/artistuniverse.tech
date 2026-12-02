---
layout: post
title: 'Syncing AD to Entra ID with Cloud Sync on a dedicated server'
date: 2026-11-08 12:00:00 -0500
categories: Sysadmin
tags:
  - active directory
  - cybersecurity
  - microsoft entra id
  - identity and access management
  - cloud
  - microsoft
---

I wanted on-prem Active Directory users to sign in to Microsoft Entra ID with the same password, without running a federation server. That's Microsoft Entra Cloud Sync with password hash synchronization. I first installed the sync agent on the domain controller to get it working, then moved it to its own server.
 
## Why hybrid identity, and why this way
 
One identity per person means one password, one place to disable an account, and cloud sign-in logs tied to the same user as on-prem logs. Password hash synchronization syncs a hash of the user's password hash to Entra ID, so users sign in to cloud services with the password they already use on-prem [[1]](https://learn.microsoft.com/entra/identity/hybrid/connect/whatis-phs). Cloud sign-in keeps working even if the on-prem network is down, because nothing on-prem is in the sign-in path. It also turns on leaked credential detection for those accounts [[1]](https://learn.microsoft.com/entra/identity/hybrid/connect/whatis-phs).
 
Cloud Sync uses a lightweight provisioning agent, and the configuration lives in the Entra admin center instead of on a sync server.
 
## A separate account for the sync agent
 
Installing the agent asks for two sets of credentials. The cloud side needs an Entra account with at least the **Hybrid Identity Administrator** role, and it can't be a guest account [[2]](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-prerequisites). The AD side needs Domain Admin or Enterprise Admin credentials, because the installer creates the group managed service account (gMSA) the agent runs as [[2]](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-prerequisites) [[3]](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-install).
 
I didn't want my Global Admin account doing day-to-day sync work, so I created a separate Entra account and gave it the Hybrid Identity Administrator role. In the Entra admin center that's **Entra ID > Roles & admins > Hybrid Identity Administrator > Add assignments**. This role covers what Cloud Sync needs: it can create, manage and deploy the AD to Entra provisioning configuration, manage password hash sync, and read the provisioning logs [[4]](https://learn.microsoft.com/entra/identity/role-based-access-control/permissions-reference#hybrid-identity-administrator). It's still marked as a privileged role [[4]](https://learn.microsoft.com/entra/identity/role-based-access-control/permissions-reference#hybrid-identity-administrator), so the account gets the same protection as any other admin account.
 
A different admin role doesn't stand in for it. When I opened the Cloud Sync configuration with my Security Administrator account, the portal showed "Invalid configuration" and a license warning instead of a permissions error. The configuration was fine. That account just didn't have the right role.
 
## Scope sync to a group, and use its DN
 
Not everything in AD should reach the cloud. Admin accounts in particular should stay on-prem only. A Cloud Sync configuration's scoping filter is one of three choices: all users, selected security groups, or selected organizational units [[5]](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-configure). My OU structure wasn't designed around sync yet, so I scoped to a security group called `<sync-group>`. Only its direct members sync. Nested groups aren't followed [[5]](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-configure).
 
The scoping filter needs the group's **distinguished name**, not its display name [[5]](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-configure). I typed the plain name first. The portal accepted it, nothing synced, and **Provision on demand** said there was nothing to do for the user. Getting the DN fixed it:
 
```powershell
Get-ADGroup -Identity "<sync-group>" -Properties DistinguishedName | Select-Object DistinguishedName
Get-ADGroupMember -Identity "<sync-group>"
```
 
**Provision on demand** is the fastest way to test a single object instead of waiting for a sync cycle. It also asks for the DN:
 
```powershell
Get-ADUser -Identity "<user>" -Properties DistinguishedName | Select-Object DistinguishedName
```
 
## Fix the UPN before the user syncs
 
My first synced test user showed up in Entra ID with an `onmicrosoft.com` address. Its on-prem UPN still ended in the `.local` forest name, and Entra ID can't use a domain it can't verify, so it falls back to the tenant's default domain [[6]](https://learn.microsoft.com/microsoft-365/enterprise/prepare-a-non-routable-domain-for-directory-synchronization). Setting the UPN to the verified public domain and syncing again fixed it:
 
```powershell
Set-ADUser -Identity "<user>" -UserPrincipalName "<user>@<public-domain>"
```
 
New AD users default to the forest's suffix, so this is a step for every new account that should sync.
 
The test that matters: sign in to Microsoft's cloud sign-in page as the synced user, with the on-prem password. That worked, which confirmed password hash sync end to end.
 
## Move the agent off the domain controller
 
The agent runs fine on a domain controller, and Microsoft supports that [[2]](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-prerequisites). I moved it anyway, to keep the domain controller doing only domain controller work.
 
Microsoft says the agent server should be treated as a Tier 0 server and hardened like one, with admin access limited to domain admins or other tightly controlled groups [[2]](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-prerequisites). That decided where it lives. My first idea was the management VLAN, since it's "admin infrastructure". But Tier 0 assets shouldn't share a network with lower-tier admin tools, so the new server went on the same server segment as the domain controller.
 
The server is Windows Server 2025 with a static IP on that segment, joined to the domain, with no extra roles. The migration was:
 
1. Download the provisioning agent from **Entra ID > Entra Connect > Cloud sync** and install it on the new server.
2. Confirm both agents show as active in the Cloud Sync agent list.
3. Run **Provision on demand** for a test user, so the new agent is proven before anything is removed.
4. Uninstall the provisioning agent from the domain controller.
5. Confirm the domain controller's agent drops out of the list, then test sync again with only the new agent.
Doing it in that order means there's never a moment without a working agent.
 
## References
 
1. [What is password hash synchronization with Microsoft Entra ID?](https://learn.microsoft.com/entra/identity/hybrid/connect/whatis-phs)
2. [Prerequisites for Microsoft Entra Cloud Sync](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-prerequisites)
3. [Install the Microsoft Entra provisioning agent](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-install)
4. [Microsoft Entra built-in roles: Hybrid Identity Administrator](https://learn.microsoft.com/entra/identity/role-based-access-control/permissions-reference#hybrid-identity-administrator)
5. [Provision Active Directory to Microsoft Entra ID: Configuration](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-configure)
6. [Prepare a nonroutable domain for directory synchronization](https://learn.microsoft.com/microsoft-365/enterprise/prepare-a-non-routable-domain-for-directory-synchronization)