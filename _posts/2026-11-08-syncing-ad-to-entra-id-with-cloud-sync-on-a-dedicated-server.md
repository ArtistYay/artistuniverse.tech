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
 
I didn't want my Global Admin account doing day-to-day sync work, so I created a separate Entra account and gave it the Hybrid Identity Administrator role. That's the account the agent's configuration wizard signs in with. In the Entra admin center that's **Entra ID > Roles & admins > Hybrid Identity Administrator > Add assignments**. This role covers what Cloud Sync needs: it can create, manage and deploy the AD to Entra provisioning configuration, manage password hash sync, and read the provisioning logs [[4]](https://learn.microsoft.com/entra/identity/role-based-access-control/permissions-reference#hybrid-identity-administrator). It's still marked as a privileged role [[4]](https://learn.microsoft.com/entra/identity/role-based-access-control/permissions-reference#hybrid-identity-administrator), so the account gets the same protection as any other admin account.
 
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
 
## Update, Dec 2: the scope broke when the group moved
 
A few weeks later I reorganized AD into an OU structure with a parent OU for users and workstations, and separate OUs for each admin tier. The sync group moved into the new structure along with everything else. After that, a new test user wouldn't sync.
 
**Provision on demand** passed the first three steps, then skipped the user with this message and a `SkipReason` of `JoinNotFound`:
 
```
No action required. User '<object-guid>' is not a newly discovered entry to be provisioned in the target application, nor one with an update that should flow to a target entry with which it was previously matched.
```
 
That reads like the user already exists in Entra ID. It didn't. The provisioning logs had the real clue. You can search them by the AD object's `ObjectGuid` [[7]](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-troubleshoot), and the GUID from the message maps back to the user with:
 
```powershell
Get-ADUser -Identity "<object-guid>" | Select-Object DistinguishedName, Enabled, UserPrincipalName
```
 
Every log entry for the user had **Action: Delete**, and the first step said the agent had received a change of type Delete from Active Directory. So the agent on the sync server was reporting the user as gone, even though it was enabled and a direct member of the sync group. `JoinNotFound` only meant there was nothing in Entra ID to delete.
 
The cause was the scoping filter. It still held the group's old distinguished name, and moving the group into the new OU changed its DN. With the filter pointing at a group that no longer existed at that path, nothing counted as a member, so every object looked out of scope. Microsoft documents the rename version of this as a known limitation: when a group or OU in scope is renamed, the sync job doesn't recognize the change, doesn't go into quarantine, and stays healthy. A move changes the DN the same way [[2]](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-prerequisites). The configuration showed no error at all. The timing also lines up with an earlier surprise: a disabled test user and the workstation's device record had been deleted from Entra ID right after the reorganization.
 
### A detour: the agent went quiet
 
While troubleshooting, the configuration went into quarantine with `HybridIdentityServiceNoActiveAgents`, which means Entra ID couldn't find a working agent. I reran the agent's configuration wizard on the sync server and hit two errors.
 
The first was on the **Configure Service Account** screen. A gMSA from the original install already existed, and this lists it:
 
```powershell
Get-ADServiceAccount -Filter * | Select-Object Name, ObjectClass, DistinguishedName
```
 
So I chose **Use custom gMSA** and typed its name, and the wizard said it didn't exist or wasn't a gMSA. The option that works is **Create gMSA**, even when one already exists. Microsoft's install guide says the wizard detects the existing account and adds the permissions the new agent needs to use it [[3]](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-install).
 
The second error came at the end: "Current security context is not associated with an Active Directory domain or forest." Setting gMSA permissions means writing to AD, and I was signed in to the server with an account that couldn't do that. Signing in with a domain admin account and running the wizard again fixed it, and the agent came back. That's acceptable on the sync server because it's Tier 0, the same as a domain controller. Domain admin credentials still never go near a workstation.
 
### The fix: OU scoping
 
Updating the filter's DN would have fixed the scope problem. Instead I switched to OU scoping, which Microsoft recommends over group scoping outside of pilots [[5]](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-configure). The filter now lists two OUs:
 
```
OU=Users,OU=<org-ou>,DC=<domain>,DC=<tld>
OU=Workstations,OU=<org-ou>,DC=<domain>,DC=<tld>
```
 
Nested OUs are included [[2]](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-prerequisites), but I didn't scope the parent OU. Its groups OU still holds default groups that don't need to be in the cloud, and the admin tier OUs stay out entirely so admin accounts never sync. After saving, I restarted provisioning, as Microsoft says to do after any scope change [[5]](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-configure). Both users showed up in Entra ID with **On-premises sync: Yes**, and the sync group isn't needed anymore.
 
The lesson: Cloud Sync scopes by distinguished name, so moving or renaming a scoped group or OU breaks the filter without a single warning. Check the scoping filter after any AD reorganization.
 
## References
 
1. [What is password hash synchronization with Microsoft Entra ID?](https://learn.microsoft.com/entra/identity/hybrid/connect/whatis-phs)
2. [Prerequisites for Microsoft Entra Cloud Sync](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-prerequisites)
3. [Install the Microsoft Entra provisioning agent](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-install)
4. [Microsoft Entra built-in roles: Hybrid Identity Administrator](https://learn.microsoft.com/entra/identity/role-based-access-control/permissions-reference#hybrid-identity-administrator)
5. [Provision Active Directory to Microsoft Entra ID: Configuration](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-configure)
6. [Prepare a nonroutable domain for directory synchronization](https://learn.microsoft.com/microsoft-365/enterprise/prepare-a-non-routable-domain-for-directory-synchronization)
7. [Microsoft Entra Cloud Sync troubleshooting](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-troubleshoot)