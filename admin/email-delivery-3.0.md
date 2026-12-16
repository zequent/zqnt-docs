# E-mail delivery: Microsoft 365 or SMTP (3.0)

The platform sends e-mail when an approval opens or a task is due. How it sends is set once per
installation by a system admin: through **Microsoft 365** (Exchange Online, the default) or through
**your own SMTP server**. Until the chosen way is complete, nothing is sent and the console shows
the mail settings as *not configured*.

Each organization still decides whether its people get e-mail and with which sender name, reply-to
address and language (Manage → Follow & Relief Settings → E-mail notifications).

## Where it is set

Manage → **E-mail Delivery** (system admins only). The screen shows the status, the provider and
its fields, and a **Send test e-mail** button that sends to your own address with the saved
settings and tells you whether it went out or what the mail server answered.

The settings are stored in OpenBao (`zqnt/infrastructure/smtp`). Passwords and client secrets are
write-only: the console shows whether one is set, never the value; leave the field blank to keep
the stored one. The services use saved settings within a minute, without a restart. Every save and
every test e-mail is in the audit log (resource `secret`, kind `mail-server`).

An installation without OpenBao shows the settings read-only; set them in the configuration (below).

## Microsoft 365 (recommended)

The platform sends through Microsoft Graph (`POST /users/{sender}/sendMail`) as an app
registration of your tenant, signed in with its client secret (OAuth 2.0 client credentials).
It does not use SMTP with a username and password: Exchange Online is retiring basic
authentication for SMTP AUTH, so that would stop working.

### 1. Register the app (Microsoft Entra admin center)

1. **Identity → Applications → App registrations → New registration.** Name it, e.g.
   "Zequent mail"; supported account types: *this organizational directory only*; no redirect URI.
2. On the app's **Overview**, note the **Application (client) ID** and the **Directory (tenant) ID**.
3. **API permissions → Add a permission → Microsoft Graph → Application permissions →
   Mail.Send → Add permissions**, then **Grant admin consent for <your tenant>**. The status must
   show a green check. (Delegated permissions do not work: the platform sends without a person
   signed in.)
4. **Certificates & secrets → Client secrets → New client secret.** Choose an expiry, copy the
   **Value** (not the Secret ID) right away; it is shown only once. Put a reminder in your calendar
   before it expires: a new secret is entered on the E-mail Delivery screen.

### 2. Limit the app to the sender mailbox

Mail.Send as an application permission lets the app send as *any* mailbox of the tenant. Limit it
to the one mailbox the platform sends as (for example `noreply@your-company.com`, a shared
mailbox needs no license):

With an **application access policy** (Exchange Online PowerShell, `Connect-ExchangeOnline`):

```powershell
# A mail-enabled security group that contains only the sender mailbox
New-DistributionGroup -Name "Zequent mail senders" -Type Security -Members noreply@your-company.com
New-ApplicationAccessPolicy -AppId <client-id> -PolicyScopeGroupId "Zequent mail senders" `
  -AccessRight RestrictAccess -Description "Zequent may send only as noreply"
# Granted for the sender, denied for anyone else
Test-ApplicationAccessPolicy -Identity noreply@your-company.com -AppId <client-id>
Test-ApplicationAccessPolicy -Identity someone.else@your-company.com -AppId <client-id>
```

Microsoft is replacing application access policies with **RBAC for Applications** in Exchange
Online. With it, instead of the policy: remove the Mail.Send consent from the app registration,
then `New-ServicePrincipal -AppId <client-id> -ObjectId <enterprise-app-object-id>`, a management
scope for the sender (`New-ManagementScope -Name "Zequent sender" -RecipientRestrictionFilter
"PrimarySmtpAddress -eq 'noreply@your-company.com'"`) and `New-ManagementRoleAssignment -App
<client-id> -Role "Application Mail.Send" -CustomResourceScope "Zequent sender"`. Changes take up to
an hour (policies) or a few minutes to two hours (RBAC) before Graph applies them.

### 3. Enter it in the console

Manage → E-mail Delivery: **Mail server** *Microsoft 365*, **Sender address** the mailbox from
step 2, **Tenant ID**, **Client ID**, **Client Secret** from step 1. Save, then **Send test
e-mail**.

Typical answers of a failed test:

| Message | Cause |
| --- | --- |
| `Microsoft sign-in answered 401: AADSTS7000215 …` | Wrong client secret (or the Secret ID instead of its value) |
| `Microsoft sign-in answered 400: AADSTS700016 …` / `AADSTS90002 …` | Wrong client ID / tenant ID |
| `Microsoft Graph sendMail answered 403: ErrorAccessDenied …` | Mail.Send missing or without admin consent, or the access policy does not include the sender |
| `Microsoft Graph sendMail answered 404: ErrorInvalidUser …` | The sender address is not a mailbox of this tenant |

The installation must reach `login.microsoftonline.com` and `graph.microsoft.com` on port 443
(the Helm chart's network policies allow it for mission-autonomy and admin-console).

## Your own SMTP server

**Mail server** *SMTP server*: host, port, encryption (STARTTLS required, STARTTLS if offered, TLS
from the start on port 465, or none), and a username and password if the server wants a sign-in.
Leave the username empty for a relay that accepts the installation without one.

*Use Office 365 SMTP* fills in `smtp.office365.com`, port 587, STARTTLS. That only works while your
tenant still allows SMTP AUTH with basic authentication for the mailbox; prefer Microsoft 365 above.

## In the configuration instead (Compose, Helm)

The same settings can come from the environment of mission-autonomy and admin-console; a value
saved in the console (OpenBao) wins field by field.

| Variable | Meaning |
| --- | --- |
| `MAIL_PROVIDER` | `microsoft365` or `smtp`; empty: `smtp` when `SMTP_HOST` is set, otherwise `microsoft365` |
| `MAIL_FROM` | Sender address; empty: `noreply@zequent.com` |
| `MAIL_SENDER_NAME` | Sender name when an organization has none of its own; empty: `Zequent` |
| `MS365_TENANT_ID`, `MS365_CLIENT_ID`, `MS365_CLIENT_SECRET` | The app registration (Microsoft 365) |
| `SMTP_HOST`, `SMTP_PORT` (587), `SMTP_USERNAME`, `SMTP_PASSWORD` | The SMTP server |
| `SMTP_START_TLS` (`REQUIRED`), `SMTP_TLS` (`false`) | STARTTLS `DISABLED`/`OPTIONAL`/`REQUIRED`; `SMTP_TLS=true` for TLS from the start |

Helm: `services.missionAutonomy.mail.{provider, from, senderName, tenantId, clientId, host, port,
username, startTls, tls}`; secrets only through `services.missionAutonomy.mail.existingSecret`, a
Secret with the keys `client-secret` and/or `password`:

```bash
kubectl -n <namespace> create secret generic zqnt-mail --from-literal=client-secret='<value>'
```

With OpenBao the console needs write access to `zqnt/data/infrastructure/smtp` (policy
`zqnt-admin-console`, set by the chart's and the Compose file's OpenBao configuration).
