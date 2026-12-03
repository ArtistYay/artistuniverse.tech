---
layout: post
title: 'Single sign-on from a hybrid-joined workstation'
date: 2026-12-02 18:30:00 -0500
categories: Sysadmin
tags:
  - active directory
  - cybersecurity
  - microsoft entra id
  - identity and access management
  - microsoft
---

The identity goal for my lab was easy to say and took weeks to finish: one account per person, kept in on-prem Active Directory, and one sign-in. A user signs in to a domain workstation and reaches Microsoft's cloud apps without typing a password again. This post connects the pieces that make that work and shows the test that proved it.

## Why one sign-in matters

Every extra password prompt trains people to type their password whenever a sign-in page appears. A phishing page that looks like Microsoft's gets the same reflex. With single sign-on, a prompt becomes unusual, so people are more likely to stop and wonder why it's there.

One identity also means one place to manage it. The cloud account is a synced copy of the AD account, so changes like disabling a user start in AD and flow to Entra ID on the next sync, instead of depending on someone remembering a second console.

## The chain

Five pieces have to work, in order. Most of them were earlier posts:

| Piece | What it does | Covered in |
|---|---|---|
| AD user account | The source of truth: password, group membership, enabled or disabled | [Standing up a domain controller](/cybersecurity/2026/10/18/standing-up-a-domain-controller-with-dns-and-dhcp.html) |
| Cloud Sync with password hash sync | Copies the user to Entra ID, along with a hash of the password hash, so the same password works in the cloud [[1]](https://learn.microsoft.com/entra/identity/hybrid/connect/whatis-phs) | [Syncing AD to Entra ID with Cloud Sync](/cybersecurity/2026/11/08/syncing-ad-to-entra-id-with-cloud-sync-on-a-dedicated-server.html) |
| Hybrid join | Gives the workstation an identity in Entra ID as well as in AD | [Getting Windows 11 Pro security events into Sentinel](/cybersecurity/2026/11/10/getting-windows-11-pro-security-events-into-sentinel.html) |
| Primary Refresh Token (PRT) | A token Windows gets at sign-in and uses to sign the user in to cloud apps [[2]](https://learn.microsoft.com/entra/identity/devices/concept-primary-refresh-token) | This post |
| Microsoft Edge | Passes the PRT to Microsoft sign-in pages, so they don't prompt [[3]](https://learn.microsoft.com/deployedge/microsoft-edge-security-identity) | This post |

The user account also needs a UPN on the verified public domain. A `.local` UPN syncs with an `onmicrosoft.com` address instead, and the user can't sign in to the cloud with the name they use on-prem.

## Where the token comes from

When a user signs in to a hybrid-joined Windows device, the Microsoft Entra CloudAP plugin takes the credentials they typed, requests a PRT from Entra ID, and caches it. After that, the WAM plugin uses the PRT to get tokens for apps and adds it to browser requests, which is what gives Edge single sign-on without an extension [[2]](https://learn.microsoft.com/entra/identity/devices/concept-primary-refresh-token).

The PRT is tied to the device it was issued to. On Windows, the secret that binds it is stored in the TPM [[4]](https://learn.microsoft.com/entra/identity/devices/protecting-tokens-microsoft-entra-id), and Windows refreshes the PRT in the background every four hours [[5]](https://learn.microsoft.com/entra/identity/devices/troubleshoot-primary-refresh-token). It also carries the device and user claims that Conditional Access evaluates [[2]](https://learn.microsoft.com/entra/identity/devices/concept-primary-refresh-token). My tenant is on the free tier, so there's no Conditional Access here yet, but this token is what a device-based policy would check.

## The test

I signed in to the workstation as a synced test user. That was a normal domain user, not an admin account. Admin accounts don't belong on workstations, and a normal user is the experience I wanted to test anyway.

First, the device needs a PRT for that user. Run this and look at the **SSO State** section [[6]](https://learn.microsoft.com/entra/identity/devices/troubleshoot-device-dsregcmd):

```cmd
dsregcmd /status
```

The line that matters:

```
AzureAdPrt : YES
```

Second, open Edge and go to `https://myapps.microsoft.com`. The apps dashboard opened, signed in as the test user, with no password prompt. That's the whole chain working: the account came from AD, Cloud Sync put it in Entra ID with the same password, the hybrid-joined device got a PRT at Windows sign-in, and Edge used it.

If you try this yourself, don't use a private window. Browser SSO doesn't apply in InPrivate mode [[2]](https://learn.microsoft.com/entra/identity/devices/concept-primary-refresh-token), so you'd get a prompt and think something was broken.

## Most of the work was fixing things

The test took a few minutes. Getting to it took a `.local` UPN that synced with the wrong address, three wrong clocks that broke hybrid join, and a sync scope that pointed at a group after the group had moved. Each of those is in the earlier posts, along with how I found it.

## References

1. [What is password hash synchronization with Microsoft Entra ID?](https://learn.microsoft.com/entra/identity/hybrid/connect/whatis-phs)
2. [Understanding Primary Refresh Token (PRT)](https://learn.microsoft.com/entra/identity/devices/concept-primary-refresh-token)
3. [Microsoft Edge identity support and configuration](https://learn.microsoft.com/deployedge/microsoft-edge-security-identity)
4. [Protecting tokens in Microsoft Entra](https://learn.microsoft.com/entra/identity/devices/protecting-tokens-microsoft-entra-id)
5. [Troubleshoot primary refresh token issues on Windows devices](https://learn.microsoft.com/entra/identity/devices/troubleshoot-primary-refresh-token)
6. [Troubleshoot devices by using the dsregcmd command](https://learn.microsoft.com/entra/identity/devices/troubleshoot-device-dsregcmd)
