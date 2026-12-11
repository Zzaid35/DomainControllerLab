# Build Log

Step-by-step record of connecting the ZaidCo on-premises domain to Microsoft Entra ID and Microsoft 365. Each stage covers what was configured, how it was verified, and any problems hit along the way.

**Starting point:** the `lab.local` domain from [DomainControllerLab](https://github.com/Zzaid35/DomainControllerLab). It has `DC01` (Windows Server 2025 Core) with the ZaidCo OU structure, department users and groups, and PowerShell onboarding and offboarding scripts.

## Contents

1. [Tenant setup](#1-tenant-setup)
2. [Sync server and provisioning agent](#2-sync-server-and-provisioning-agent)
3. [Custom domain and UPN migration](#3-custom-domain-and-upn-migration)
4. [Sync configuration and group-based licensing](#4-sync-configuration-and-group-based-licensing)
5. [Password hash sync, SSPR and password writeback](#5-password-hash-sync-sspr-and-password-writeback)
6. [Conditional Access](#6-conditional-access)
7. [Least privilege](#7-least-privilege)
8. [Intune enrollment](#8-intune-enrollment)
9. [Compliance policy](#9-compliance-policy)

---

## 1. Tenant setup

- Started a **Microsoft 365 Business Premium** trial for ZaidCo (25 licenses, including Entra ID P1, Intune and Exchange Online). I turned off recurring billing the same day so the trial doesn't convert to a paid plan.
- Created a second Global Administrator as a **break-glass (emergency access) account**, so a misconfigured policy or a lost MFA device can't lock me out of the tenant.
- Created two cloud-only test users: **James Soul** and **Mark Brenton**.
- Created the security group **`LIC-M365BusinessPremium`** and assigned the Business Premium license to the group instead of to individual users.

---

## 2. Sync server and provisioning agent

Built a dedicated server to run the Entra Cloud Sync provisioning agent.

| Setting | Value |
|---|---|
| Name | `Sync01` |
| OS | Windows Server 2022 (Desktop Experience) |
| Host | Hyper-V |
| Resources | 8 GB RAM, 64 GB disk |
| DNS | Pointed at `DC01` |
| Domain | Joined to `lab.local`, placed in `OU=Servers,OU=ZaidCo` |

I installed the **Entra Cloud Sync provisioning agent** with the domain admin account. The agent runs as a group Managed Service Account (gMSA), so there's no service account password to manage.

### Issue: agent registration failed

- **Symptom:** The agent wizard connected to both AD and Entra but failed at the final confirmation step: *"Connector registration failed: Make sure your computer can connect to the Azure Active Directory Application Proxy Service."*
- **Ruled out:** Outbound access to the required Microsoft endpoints, DNS resolution, and missing Windows updates.
- **Cause:** The **Private network connectors** page in Entra showed that private network access was disabled for the tenant.
- **Fix:** Downloaded, installed and configured the connector service. The agent then registered and sync worked.

---

## 3. Custom domain and UPN migration

**Why:** `lab.local` isn't a routable domain, so Entra can't verify it. Users synced with a `@lab.local` UPN would fall back to `@<tenant>.onmicrosoft.com`, which isn't a usable sign-in name.

1. Registered **`zaidco.org`** through Cloudflare.
2. Added the DNS records Microsoft provided and verified the domain in Entra.
3. In **Active Directory Domains and Trusts**, added `zaidco.org` as an alternative UPN suffix.
4. Wrote a PowerShell script that takes every active employee and keeps the username prefix but changes the suffix to `@zaidco.org`.
5. Updated the onboarding script so new hires get `@zaidco.org` instead of the domain default.

The built-in Administrator account was left on `lab.local` on purpose.

**Verification:** every active employee's UPN shows the `@zaidco.org` suffix in AD.

---

## 4. Sync configuration and group-based licensing

### Licensing group

Changed `LIC-M365BusinessPremium` from **Assigned** to **Dynamic** membership with this rule:

```
(user.userPrincipalName -endsWith "zaidco.org")
```

Any synced employee joins the group automatically and receives the license. There's no manual license assignment for new hires.

### Cloud Sync configuration

- Created a new **AD to Entra ID** sync configuration using the agent on `Sync01`.
- Scoped sync to active employees only:
  ```
  OU=Users,OU=ZaidCo,DC=lab,DC=local
  ```
  Disabled accounts, servers and workstations stay on-premises.

**Verification:** all users in the scoped OU appeared in Entra ID, and were added to `LIC-M365BusinessPremium` automatically.

---

## 5. Password hash sync, SSPR and password writeback

| Feature | What it does |
|---|---|
| **Password hash sync** | Syncs a hash of each user's AD password to Entra ID, so users sign in to Microsoft 365 with the same password they use on-premises |
| **Self-service password reset (SSPR)** | Lets users reset a forgotten password themselves after verifying their identity with two methods |
| **Password writeback** | Writes passwords reset in the cloud (through SSPR or by an admin) back to on-prem AD, so both stay in sync |

### Test: user resets a forgotten password

Test user: **Alex Banana** (synced from AD)

| Step | Result |
|---|---|
| User starts a password reset from the Microsoft sign-in page | Prompted to verify with two methods |
| Verifies with an Authenticator app code and a personal email code | Reset allowed, new password set |
| Signs in to Microsoft 365 with the new password | ✅ Success |
| Signs in to a domain-joined computer with the new password | ✅ Success (writeback confirmed) |

---

## 6. Conditional Access

Built five policies.
<!-- TODO: add what report-only showed and how you tested with What If and the sign-in logs before turning each policy on. -->

| Policy | Users | Resources | Conditions | Grant |
|---|---|---|---|---|
| Block legacy authentication | All users | All resources | Client apps: Exchange ActiveSync, other clients | Block |
| MFA for all users | All users except break-glass | All resources | None | Require MFA |
| MFA for admins | 14 admin directory roles, except break-glass | All resources | None | Require MFA |
| Block sign-ins outside the US | All users | All resources | Locations: all except United States | Block |
| Require compliant Windows devices | All users | All resources | Device platforms: Windows, Windows Phone | Require device marked compliant |

**Why each one:**

- **Block legacy authentication.** Legacy protocols like POP, IMAP, SMTP AUTH and older ActiveSync clients send only a username and password and can't show an MFA prompt. Leaving them open would let a stolen password skip MFA entirely.
- **MFA for all users.** A stolen password alone isn't enough to sign in.
- **MFA for admins.** Targets admin roles directly, so admin accounts stay covered even if the all-users policy is changed or excludes someone.
- **Block sign-ins outside the US.** ZaidCo has no staff abroad, so foreign sign-ins are almost certainly attackers.
- **Require compliant Windows devices.** Enforces the [compliance policy](#9-compliance-policy). Intune only flags noncompliant devices; this policy is what blocks them.

---

## 7. Least privilege

Created a help desk test account, **HelpDeskAdministrator**, with only the **Helpdesk Administrator** role instead of Global Administrator. I signed in as that account to confirm what it can and can't do.

| Test | Expected | Result |
|---|---|---|
| Reset a standard user's password | Allowed | ✅ Allowed |
| Reset the Global Administrator's password | Denied | ✅ Denied |
| View tenant-wide Entra properties | Denied | ✅ Denied |
| Open Conditional Access | Denied | ✅ Denied |

The denials are the intended result. Help desk staff can handle routine password resets but can't take over an admin account or change security policy.

---

## 8. Intune enrollment

Built a Windows 11 test device to manage with Intune.

| Setting | Value |
|---|---|
| OS | Windows 11 Pro (latest release) |
| Host | Hyper-V |
| Resources | 8 GB RAM, 64 GB disk |
| Join type | Microsoft Entra joined |

Configured **automatic enrollment** in Intune so devices enroll in MDM when a user signs in and joins them to Entra.

### Issue: device joined Entra but didn't enroll

- **Symptom:** The device appeared under Entra **Devices** with *Microsoft Entra joined* = Yes, but never showed up in Intune.
- **Workaround:** Enrolled the device manually from the device settings.
- **Cause and fix:** <!-- TODO: what was wrong, and what you changed so it auto-enrolls now -->

---

## 9. Compliance policy

Created a compliance policy for **Windows 10 and later**, assigned to all users. Noncompliant devices are marked noncompliant immediately. On its own the policy only reports noncompliance; the [Conditional Access policy](#6-conditional-access) is what blocks access.

### Device Health

These settings are checked by Device Health Attestation when the device boots.

| Setting | Value | Why |
|---|---|---|
| BitLocker | Required | Encrypts the drive, so data stays protected if the device is lost or stolen |
| Secure Boot | Required | Only lets signed, trusted boot software load before Windows starts, which blocks bootkits and rootkits |
| Code Integrity | Required | Checks that drivers and system files are signed and unmodified, which blocks malicious or tampered drivers |

### System Security

| Setting | Value | Why |
|---|---|---|
| Encryption of data storage on device | Required | Confirms the drive is encrypted. Unlike the BitLocker check above, this one doesn't depend on the boot-time health report. |
| Firewall | Required | Controls inbound and outbound traffic and blocks connections the device shouldn't accept |
| TPM | Required | Requires a Trusted Platform Module, the chip (virtual, on a VM) that stores encryption keys and verifies the boot process. BitLocker uses it to hold its keys. |
| Antivirus | Required | Requires an antivirus product that is installed, running and reporting to Windows Security |
| Antispyware | Required | Same check for antispyware, which catches malware that collects keystrokes, passwords or browsing data |
| Microsoft Defender Antimalware | Required | Requires Defender specifically, not just any antivirus product |
| Defender security intelligence up to date | Required | Defender is only as good as its definitions, and outdated ones miss new threats |
| Real-time protection | Required | Defender scans files and processes as they open and run, not only during scheduled scans |

---

## Next steps

- Work common Microsoft 365 admin tickets: shared mailbox, distribution list, MFA reset, missing license
- Export Conditional Access policies with Microsoft Graph PowerShell before the trial ends
