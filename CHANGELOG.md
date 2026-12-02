# Changelog

## v1.5.0 (October 2026, updated December 2026) - Restructure into packs (54 -> 45 policies)

The baseline went from 54 to 45 policies to make it easier to implement and manage: related policies are merged, overlapping and redundant policies are removed, and everything that needs an extra licence or a customer decision is separated into packs.

**Structure**
- Policies are grouped into packs: **Essential** (10), **Hardening** (21) and **Add-on** (14, separate `ConditionalAccess/AddOn/` folder). Core = Essential + Hardening = 31 policies for Microsoft 365 Business Premium (Entra ID P1).
- Deployment state: every policy is deployed Off. The catalog gives a recommended first step per policy (Report-only for low-impact policies, Off until agreed for everything that needs a customer decision, user-action policies and continuous access evaluation).

**Administrator roles**
- One standard list of 40 roles (35 built-in roles that Microsoft marks as privileged, plus Exchange, SharePoint, Teams, Billing and Groups Administrator), identical in every policy that includes or excludes admin roles.
- New privileged roles added: Entra SOC Identity Responder, Partner Tier1 Support, Partner Tier2 Support, Tenant Governance Administrator, Groups Administrator.
- Sync roles: only `Directory Synchronization Accounts`, and only on policies that could stop directory synchronization.

**Policies merged or removed**
- CA004 now blocks device code flow and authentication transfer (CA007 merged).
- Guest MFA is its own policy, CA301. CA201 covers members only (guests and external users are excluded there), so each audience has its own exclusion group and rollout.
- Compliance and app protection stay separate per mobile platform: CA209 (iOS) and CA210 (Android) for compliance, CA213 (Android) and CA214 (iOS) for app protection, so a customer that uses only one platform can enable only that policy.
- Token protection is one policy per platform: CA216 (Windows) and CA218 (macOS).
- Removed: CA102 (passwordless admins, covered by CA101/CA103), CA202, CA105, CA206, CA303, CA406 (separate CAE policies replaced by CA009), old CA301 (MFA for service accounts).
- Audience ranges changed: guests now use 3xx (CA301 guest MFA, CA302 app allow-list block, CA303 session limits, CA304 application-enforced restrictions; previously CA401, CA402, CA404, CA405) and the single service-account policy is CA401 (previously CA302/CA301). The restore script renames existing policies and groups in place.
- CA005 and CA006 merged into CA005 (`RegDevSecInfo`): one user-action policy for registering or joining devices and registering security information, using the Temporary Access Pass authentication strength.
- CA008 (Linux block) merged into CA002: unsupported platforms and Linux are blocked (the baseline covers Windows, macOS, iOS and Android; a customer that needs Linux uses the CA002 exclusion group together with the Add-on policy CA211).
- CA403 merged into CA204: one admin-portal block for non-administrator users and guests; service provider users are excluded.
- Linux compliance (CA211) is an optional Add-on policy: platform Linux, all resources, require compliant device, own `-EXCL` group, deployed Off. Deploy it when users are exempted from CA002.
- CA504 merged into CA501 (sign-in risk medium and high) and CA505 merged into CA502 (user risk medium and high).

**New**
- CA009: global continuous access evaluation (strict location) for users and administrators.
- CA219 (Add-on): Defender for Cloud Apps download block, replacing the session control in CA212-CA215.
- `CA000-GLB-ADM-ServiceProvider-Admins-EXCL`: shared group for privileged service provider administrators, excluded only from CA106, CA216 and CA218.

**Renamed for clarity**
- Shorter, clearer names: CA004 (`DevCodeAuthTransf`), CA103 and CA501 (`ReqPhishResMFA`), CA104, CA205 and CA303 (`SignInFrqPersistSess`), CA217 (`IntuEnrl-...-Always`). The restore script renames existing objects in place.

**Changed**
- CA203 now uses the Passwordless MFA strength (accepts phishing-resistant methods too); CA103 stays Phishing-resistant MFA. Raise CA203 to Phishing-resistant MFA when users are ready.
- CA104 sign-in frequency is 8 hours.
- CA212, CA213, CA214, CA215: the Defender for Cloud Apps control moved to the Add-on policy CA219.
- App references that a policy really needs are listed in `MigrationTable.json`, so the restore script creates the service principals when they are missing in the target tenant. AADReporting and Microsoft Account Controls V2 are not referenced.
- `MigrationTable.json` rebuilt from the group files; stale group names fixed.
- README and SETTINGSOUTPUT regenerated from the JSON files.

**Script**
- The rename map and the baseline-number matching apply only when the restore folder is this baseline (BaselineId in MigrationTable.json). Backups from other tenants are matched by exact display name only. The number-based match also requires the same audience code.
- Folder layout: policies are in ConditionalAccess/Core and ConditionalAccess/AddOn; groups, named locations and authentication strengths are shared at the root. The restore script asks which pack to restore.

**Updated December 2026 (same version)**
Changes after the first v1.5.0 publication. Existing policies and groups are renamed in place by the restore script.
- CA004: the Device Registration Service resource is excluded (Microsoft enforces authentication-flow policies on it for policies that target All resources). Teams devices that need device code flow go in `CA004-...-EXCL`.
- CA207 and CA208: Edge Sync is excluded so Microsoft Edge profile sign-in works on a device that is not yet compliant.
- CA208: Microsoft App Access Panel is excluded, the same as in CA207.
- CA216 is Windows only again (renamed `CA216-USR-M365-Win-Desktop-AnyLoc-ReqTokenProt`) and macOS token protection is its own Core policy, CA218 (`CA218-USR-M365-macOS-Desktop-AnyLoc-ReqTokenProt`, own `-EXCL` group, Off). Microsoft's Windows and Apple deployment guides use separate policies, and macOS needs MDM plus the Enterprise SSO plug-in or Platform SSO. Policies: 44 (Core 30, Add-on 14); groups: 40. The restore script renames the v1.5.0 `WinMac` policy and group in place.
- Readiness guide and README: CA005 prerequisites added (device setting "Require Multifactor Authentication to register or join devices" must be No; since 6 July 2026 CA005 also applies to Windows Hello for Business and macOS Platform SSO setup, so users need an accepted method or a TAP). No policy change.
- CA104: administrator sign-in frequency lowered from 12 to 8 hours. Customers with Entra ID P2 who want the Zero Trust Assessment to pass set it to 4 hours (documented in the README).
- CA501: requires the built-in **Multifactor authentication** strength (plus sign-in frequency every time) instead of Phishing-resistant MFA, as in Microsoft's sign-in-risk template, so a risky user can recover with any registered MFA method. Renamed `CA501-IDP-AllApps-AnyOS-AnyCli-SignInRisk-ReqMFA`; the restore script renames the existing policy and group in place.
- New CA402 (`CA402-SVC-DirSync-AllApps-AnyOS-AnyCli-UntrustLoc-Block`, Hardening, Off, own `-EXCL` group): blocks the role Directory Synchronization Accounts outside the tenant's trusted locations (Microsoft Zero Trust guidance). Hybrid customers must first mark the Entra Connect egress IP as a trusted named location. Policies: 45 (Core 31, Add-on 14); groups: 41.
- README: optional hardening note for an administrator trusted-location lock (guide text only, no policy).
- CA216: also targets Azure Virtual Desktop, Windows 365 and Windows Cloud Login (the Windows App resources in Microsoft's Windows token-protection guide), and a device filter excludes the Entra-joined device types Microsoft lists as unsupported (Cloud PCs, AVD session hosts, Power Automate hosted machines, Azure VMs). Service principals for Azure Virtual Desktop and Windows 365 added to the migration table.
- README: optional hardening note for protected actions on Conditional Access changes (guide text only).
- CA215: targets the Office 365 app group instead of All resources, as in Microsoft's application-enforced-restrictions template and the guest policy CA304. Renamed `CA215-USR-O365-macOS-Browser-BYOD-AppEnfRestrict`; the restore script renames the existing policy and group in place.
- README: optional hardening note for Terms of Use (guide text only).
- CA212: unmanaged Windows browsers now get application-enforced restrictions (web-only, no downloads) instead of the Edge app-protection requirement, the same approach as CA215 for macOS and CA304 for guests. This works on Entra ID P1 (Business Premium) without Defender for Cloud Apps, and other browsers on personal PCs are limited instead of blocked. Renamed `CA212-USR-O365-Win-Browser-BYOD-AppEnfRestrict`; the restore script renames the existing policy and group in place. Exchange and SharePoint limited-access settings must be configured first.
- CA106 and CA207: a device filter excludes Entra-joined Azure Virtual Desktop session hosts, which cannot satisfy user-device compliance (Microsoft Learn: Azure Virtual Desktop troubleshooting, AADSTS530002).
- CA501 and CA502: the Azure Virtual Desktop app is excluded, because Microsoft says sign-in frequency "every time" must not be applied to it.
- README: optional hardening notes for keeping admin accounts out of Office 365, blocking administrator roles on phones, and the behaviour of the risk policies for service accounts (guide text only).
- Naming: CA212, CA215 and CA304 all use the suffix `AppEnfRestrict` (CA304 is now `CA304-GST-O365-AnyOS-Browser-AnyLoc-AppEnfRestrict`). The restore script renames existing policies and groups in place.
- CA211: the empty `devices` condition was removed (`devices: null`). Microsoft Graph rejects an empty devices condition when a policy is created.
- `MigrationTable.json`: added service-principal entries for Device Registration Service, Edge Sync, Azure Virtual Desktop and Windows 365, so the restore script creates them when they are missing in the target tenant.
