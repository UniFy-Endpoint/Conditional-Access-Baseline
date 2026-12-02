# Security Info Registration Readiness Guide

This guide defines the operational checks to complete before enabling `CA203` for a user. Use it when onboarding new users, moving users into stronger authentication enforcement, or troubleshooting blocked MFA/security-info registration.

## Scope

Relevant baseline policies:

- `CA005-GLB-RegDevSecInfo-AnyOS-AnyCli-AnyLoc-ReqTAPorMFA`
- `CA203-USR-AllApps-AnyOS-AnyCli-AnyLoc-ReqPwdlessMFA`

`CA005` is the bootstrap policy for the `Register security information` and `Register or join devices` user actions. `CA203` is a normal sign-in enforcement policy and should not be applied to a user until the user can satisfy their required authentication strength.

## Registration Complete Criteria

Mark a user as registration complete only when all applicable checks below are true.

| Check | Required Evidence |
| :--- | :--- |
| User can sign in with baseline MFA | Successful interactive sign-in requiring MFA, or equivalent helpdesk validation |
| User has a passwordless method for `CA203` | Microsoft Authenticator passwordless, FIDO2, Windows Hello for Business, or another method included in the Passwordless MFA strength |
| User has a phishing-resistant method for `CA203` | FIDO2, Windows Hello for Business, or certificate-based authentication, matching the tenant authentication strength configuration |
| User can access Security info | User can open `https://mysignins.microsoft.com/security-info` and view registered methods |
| User no longer needs bootstrap TAP | Temporary Access Pass is expired, revoked, or no longer required for sign-in or registration |
| No blocking CA result is present | Recent sign-in logs show success or expected report-only behavior for the user |

Do not enable or include the user in `CA203` until the required method for that policy is present and tested. When moving `CA203` from Passwordless MFA to Phishing-resistant MFA, validate the stronger method first.

## CA005 Prerequisites: Device Setting and Windows Hello / Platform SSO Setup

Check these before enabling `CA005`:

| Check | Why |
| :--- | :--- |
| Entra admin center > Devices > Device settings: **Require Multifactor Authentication to register or join devices with Microsoft Entra** is set to **No** | `CA005` uses the `Register or join devices` user action. Microsoft documents that this tenant setting must be **No**, otherwise the policy is not enforced correctly. |
| Temporary Access Pass is enabled for the users in scope | `CA005` accepts a TAP as the bootstrap method for users who have no usable MFA method yet. |
| Users have an accepted method before they set up Windows Hello for Business or macOS Platform SSO | Since **6 July 2026** Microsoft also applies `Register security information` policies while a user sets up Windows Hello for Business or macOS Platform SSO. The user must satisfy the `CA005` strength at that moment. |

Methods accepted by the `Temp Access Pass - Strength` authentication strength: Temporary Access Pass (one-time and multi-use), password + Microsoft Authenticator push, device-based push (Authenticator passwordless), FIDO2 security key or passkey, Windows Hello for Business, and certificate-based authentication (multifactor).

Not accepted: password + SMS, voice, software OATH code or hardware OATH token. A user whose only MFA method is one of these cannot finish Windows Hello for Business or Platform SSO setup, or add a new method, until an accepted method exists. Issue a short-lived TAP (Operational Steps, step 2) or have the user register Authenticator first. This keeps registration protected by the same standard for everyone; the baseline deliberately does not add the weaker methods to the strength.

Plan Autopilot and new-device rollouts around this: check the registered methods of the users in the wave, and issue a TAP to users without an accepted method before the device is handed over.

## Operational Steps

1. Create or confirm the user account and licensing.
2. Issue a short-lived Temporary Access Pass if the user has no usable MFA method.
3. Have the user register security information through `https://mysignins.microsoft.com/security-info`.
4. Confirm the user registered the method required by the target policy:
   - For `CA203`, confirm a method allowed by the Passwordless MFA strength.
   - For `CA203`, confirm a phishing-resistant method.
5. Test a fresh sign-in in a private browser session or clean device session.
6. Review sign-in logs for the registration and test sign-in.
7. Remove or let the Temporary Access Pass expire.
8. Add the user to the scope that enables `CA203`, or remove the user from the applicable temporary exclusion group.
9. Run a final What If simulation for the user.

## What If Validation

Use the Conditional Access What If tool before enabling `CA203` for the user.

Recommended simulations:

| Simulation | Settings |
| :--- | :--- |
| Security-info registration | User = target user; Cloud app/action = `Register security information`; client app = browser; location = expected onboarding location |
| Normal untrusted sign-in | User = target user; Cloud app = All cloud apps or expected app; client app = modern client/browser; location = untrusted or external |
| Normal trusted sign-in | User = target user; Cloud app = expected app; client app = expected client; location = trusted/corporate, if applicable |

Expected result:

- `CA005` applies to `Register security information` and `Register or join devices`.
- `CA203` does not create an impossible registration path for an unregistered user.
- After registration is complete, the user can satisfy `CA203`.
- No unexpected block policy applies.

## Sign-In Log Review

Use Microsoft Entra sign-in logs for both successful and failed attempts.

Recommended filters:

| Filter | Value |
| :--- | :--- |
| User principal name | Target user |
| Application / resource | `My Signins`, `My Profile`, or the app shown during the registration attempt |
| User action | `Register security information`, when available |
| Status | Failure and Interrupted |
| Conditional Access status | Failure, Not applied, Report-only failure |
| Error code | `53003`, `53010`, or other CA/MFA-related errors shown in the failed attempt |
| Time range | Start 30 minutes before the reported failure and include the full onboarding window |

Open each relevant event and review:

- **Conditional Access tab**: policies applied, policies not applied, report-only result, grant controls, and session controls.
- **Authentication details**: method attempted, MFA requirement, and whether authentication strength was satisfied.
- **Device info**: join type, compliance state, platform, browser/client.
- **Location**: named location match, country, IP, and whether the location is trusted.
- **Failure reason and error code**: especially CA block, MFA registration interruption, or auth-strength failure.

If no event appears for the exact registration attempt, check normal interactive sign-ins first, then non-interactive sign-ins around the same timestamp. Also confirm the user reached Microsoft Entra authentication and was not blocked earlier by network, proxy, browser, or device controls.

## Conditional Access Insights

Use the Conditional Access insights and reporting workbook before broad enablement and during pilot rollout.

Recommended workbook review:

| Review | Purpose |
| :--- | :--- |
| Policy filter = `CA005` | Confirm registration policy impact and failures |
| Policy filter = `CA203` | Identify users who would fail Passwordless MFA enforcement |
| Policy filter = `CA203` | Identify users who would fail phishing-resistant MFA enforcement |
| User filter = pilot user/group | Validate onboarding behavior before expansion |
| Result filter = Failure / Report-only failure | Find users that would be blocked |
| Application/resource breakdown | Confirm whether failures are registration, all-app sign-in, or specific app access |
| Device platform/client/location breakdown | Detect patterns such as unmanaged devices, unsupported clients, or unexpected locations |

Keep `CA203` in report-only or scoped pilot mode until the workbook shows the target population can satisfy the required methods.

## Common Failure Patterns

| Symptom | Likely Cause | Action |
| :--- | :--- | :--- |
| User cannot reach MFA registration | User is already in scope for `CA203` without the required method | Complete registration using `CA005` bootstrap flow before enforcing `CA203` |
| Error `53003` | A Conditional Access policy blocked token issuance | Open the sign-in event and identify the blocking policy on the Conditional Access tab |
| Error `53010` or registration interruption | Registration action is blocked or cannot satisfy required controls | Run What If with `Register security information`; verify CA005 and authentication strength configuration |
| No useful sign-in log appears | Attempt may not have reached Entra sign-in logging, or the wrong log category/time range is selected | Expand time range, check interactive and non-interactive logs, and verify browser/network path |
| Windows Hello for Business or macOS Platform SSO setup is blocked (since 6 July 2026) | The user has only SMS, voice or OATH MFA, which the `CA005` strength does not accept | Issue a short-lived TAP or have the user register Authenticator, then retry the setup |
| User can register but later cannot sign in | Registered method does not satisfy `CA203` | Compare the user's method with the allowed combinations in the target authentication strength |

## Completion Record

Record this information before enabling `CA203` for the user:

| Field | Value |
| :--- | :--- |
| User | |
| Registration date/time | |
| Registered passwordless method | |
| Registered phishing-resistant method | |
| TAP expired/revoked | |
| What If result reviewed | |
| Sign-in log event IDs reviewed | |
| CA Insights workbook reviewed | |
| Approved for `CA203` | |

## References

- Microsoft Learn: Conditional Access What If tool - https://learn.microsoft.com/en-us/entra/identity/conditional-access/what-if-tool
- Microsoft Learn: Conditional Access insights and reporting workbook - https://learn.microsoft.com/en-us/entra/identity/conditional-access/howto-conditional-access-insights-reporting
- Microsoft Learn: Troubleshoot sign-in problems with Conditional Access - https://learn.microsoft.com/en-us/entra/identity/conditional-access/troubleshoot-conditional-access
- Microsoft Learn: Targeting resources and user actions in Conditional Access - https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-cloud-apps


