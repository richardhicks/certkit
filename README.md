# New-CertKitAppProxyIdentity

[![PowerShell Gallery](https://img.shields.io/badge/PowerShell%20Gallery-New--CertKitAppProxyIdentity-blue)](https://www.powershellgallery.com/packages/New-CertKitAppProxyIdentity)
[![Version](https://img.shields.io/powershellgallery/v/New-CertKitAppProxyIdentity?label=Version)](https://www.powershellgallery.com/packages/New-CertKitAppProxyIdentity)
[![License](https://img.shields.io/github/license/richardhicks/certkit?label=License)](https://github.com/richardhicks/certkit/blob/main/LICENSE)

PowerShell script that creates or configures a least-privilege Microsoft Entra identity for [CertKit](https://certkit.io/) to deploy TLS certificates to Microsoft Entra Application Proxy applications, using certificate, client secret, or managed identity authentication. A companion script, `Remove-CertKitAppProxyIdentity.ps1`, removes everything it configures.

> **Version 2.0 changes the default authentication method.** Running the script without parameters now configures certificate authentication, and must be done elevated on the server running the CertKit agent. Add `-UseClientSecret` to keep using client secret authentication. The maximum client secret lifetime is now 12 months. See the [changelog](New-CertKitAppProxyIdentity_CHANGELOG.md) for details.

## Features

- **Least privilege** - CertKit receives a custom Entra role that can only read Application Proxy settings and update the Application Proxy SSL certificate, plus the read-only Microsoft Graph application permission `Application.Read.All`. It does not need Application Administrator, Cloud Application Administrator, or any write permission to app registrations.
- **Certificate, client secret, or managed identity** - By default, the script creates a dedicated app registration for CertKit and authenticates it with a self-signed certificate created on the CertKit agent server. With `-UseClientSecret`, it uses a client secret instead. With `-ManagedIdentityId`, it grants the same permissions to an existing managed identity attached to the server running the CertKit agent, so there is no credential to store or rotate.
- **Hardware-protected private key** - The certificate's private key is non-exportable and is created in the TPM when one is available. Otherwise, it's created by the Microsoft Software Key Storage Provider, with a warning. `-RequireTpm` fails instead of falling back.
- **Custom EKU** - The certificate has the Client Authentication EKU by default. Organizations with an IANA private enterprise number (PEN) can use `-CustomEku` to use their own EKU instead, which prevents the certificate from being used for general client authentication and documents its purpose.
- **Safe to run more than once** - Existing objects with the same names are reused, and existing role and permission assignments are not duplicated. Each run creates a new certificate or client secret, so the script can also be used to rotate the credential.
- **Credential rotation** - `-RemoveExistingCertificates` removes the older certificates uploaded by the same server, and `-RemoveExistingSecrets` removes all older client secrets, after the new credential is in place. Without them, older valid credentials are kept and the script warns how many remain.
- **Expired credential cleanup** - Expired certificates and client secrets are always removed from the app registration, and expired CertKit certificates are deleted from the local computer's certificate store, along with their private keys.
- **Direct or PIM role assignment** - The custom role is assigned tenant-wide, either directly or, with `-UsePim`, through Privileged Identity Management (PIM) as a permanent active assignment.
- **Secret handling** - The client secret is copied to the clipboard and is never displayed on screen or written to the transcript.
- **Replication-aware** - Requests that can fail while new objects replicate across Entra ID are retried automatically, up to six times at ten-second intervals. Only "not found" replication errors, throttling (429), and service errors (5xx) are retried. Other errors, such as a missing license or insufficient permissions, fail immediately. The PIM role assignment is retried for up to ten minutes, because PIM can take several minutes to recognize a newly created custom role.
- **Preview with -WhatIf** - `-WhatIf` connects to Microsoft Graph and reports the objects and credentials that would be created or removed without making any changes.
- **Clean removal** - `Remove-CertKitAppProxyIdentity.ps1` removes the role assignments, permission, app registration, and custom role, and keeps the custom role when another identity still uses it. With `-RemoveLocalCertificates`, it also deletes the app registration's certificates from the CertKit agent server.
- **Transcript logging** - Every run of either script, including `-WhatIf` runs, is recorded in a transcript in `$env:ProgramData\RMHCI\PowerShell`.

## Description

[CertKit](https://certkit.io/) can deploy renewed TLS certificates to Microsoft Entra Application Proxy applications. To do that, it needs an identity in the tenant that can find App Proxy applications and update their certificates. Configuring that identity by hand, with a custom role and the correct permissions, involves several steps in the Entra admin center.

`New-CertKitAppProxyIdentity.ps1` configures everything CertKit needs in one run. It supports three authentication methods.

### Certificate Authentication (Default)

The private key is created on the computer that runs the script and can't be moved, so **run the script elevated on the server running the CertKit agent**. The script stops if it isn't running elevated on Windows.

1. A self-signed certificate in the local computer's personal store (`Cert:\LocalMachine\My`). It's created before anything is changed in Entra, so a TPM failure with `-RequireTpm` leaves the tenant untouched.
2. A custom Entra role, `App Proxy Certificate Manager` by default.
3. A single-tenant app registration, `CertKit App Proxy Deployment` by default, and its service principal.
4. The Microsoft Graph application permission `Application.Read.All`, granted with admin consent, which CertKit uses to find App Proxy applications.
5. A tenant-wide assignment of the custom role to the service principal, made directly or through PIM.
6. The public certificate, uploaded to the app registration and named `CertKit Agent - <computer name>`.
7. The removal of expired certificates and client secrets from the app registration, and of expired CertKit certificates from the local computer's store.
8. Optionally, with `-RemoveExistingCertificates`, the removal of older certificates uploaded by this server.

If the new certificate isn't uploaded, because of an error or a declined `-Confirm` prompt, the script deletes it from the local computer's store.

When it finishes, the script returns the tenant ID, client ID, and certificate thumbprint to enter in CertKit. The CertKit agent runs as Local System, which can use the certificate's private key without any changes to its permissions.

#### Certificate Details

| Setting | Value |
|---|---|
| Subject | `CN=CertKit App Proxy Agent`, with no subject alternative names |
| Friendly name | `CertKit App Proxy Agent` |
| Key | RSA 2048, non-exportable |
| Signature algorithm | SHA256 |
| Key usage | Digital Signature |
| Enhanced key usage | Client Authentication (`1.3.6.1.5.5.7.3.2`), or the OID specified with `-CustomEku` |
| Validity | 365 days by default, or 30, 90, or 180 days with `-CertificateValidityDays` |
| Store | `Cert:\LocalMachine\My` |

#### Key Storage

The script first tries to create the private key with the Microsoft Platform Crypto Provider, which stores it in the TPM. If that fails, such as on a computer or virtual machine without a TPM, or when the TPM is disabled or not ready, the script shows a warning with the reason and creates the key with the Microsoft Software Key Storage Provider instead. Use `-RequireTpm` to stop with an error instead of falling back.

The `KeyStorageProvider` output property shows the provider that holds the key, read from the key itself.

A TPM-protected key can't be copied off the computer. A non-exportable software key can't be exported through normal tools, but is less resistant to an attacker with administrative access to the computer.

If the TPM is cleared or the server's motherboard is replaced, the private key is lost. Run the script again to create and upload a new certificate.

#### Custom EKU

Microsoft Entra ID doesn't check a certificate's enhanced key usage (EKU). It verifies only that the client assertion is signed by the private key of an uploaded certificate. The EKU limits what else the certificate can be used for and documents its purpose.

With `-CustomEku`, the specified OID replaces Client Authentication. Client Authentication isn't added. The OID must be under an IANA private enterprise number, in the form `1.3.6.1.4.1.<PEN>.<arc>[.<arc>...]`:

- The PEN must not be `0`.
- At least one arc must follow the PEN.
- No arc can have a leading zero.

The script stops with an error if the OID doesn't follow this format. It checks the format only, and can't confirm that the PEN is assigned to your organization. Windows shows a private EKU as "Unknown Key Usage" followed by the OID, which is expected.

#### Certificate Lifetime

The default and maximum lifetime is one year. Shorter lifetimes of 180, 90, or 30 days can be selected with `-CertificateValidityDays`. Because the script requires an interactive sign-in as a Privileged Role Administrator, lifetimes shorter than 90 days are practical only when certificate rotation is automated.

### Client Secret Authentication

With `-UseClientSecret`, the script can run on any computer, and creates:

1. A custom Entra role, `App Proxy Certificate Manager` by default.
2. A single-tenant app registration, `CertKit App Proxy Deployment` by default, and its service principal.
3. The Microsoft Graph application permission `Application.Read.All`, granted with admin consent, which CertKit uses to find App Proxy applications.
4. A tenant-wide assignment of the custom role to the service principal, made directly or through PIM.
5. A client secret named `CertKit`, copied to the clipboard.
6. The removal of expired client secrets from the app registration.
7. Optionally, with `-RemoveExistingSecrets`, the removal of all older client secrets from the app registration.

When it finishes, the script returns the tenant ID and client ID to enter in CertKit, along with the secret expiration date.

### Managed Identity Authentication

With `-ManagedIdentityId`, the script uses an existing user-assigned or system-assigned managed identity attached to the server running the CertKit agent. The script doesn't create the managed identity, which is an Azure resource, and doesn't create an app registration or credential.

1. A custom Entra role, `App Proxy Certificate Manager` by default.
2. The Microsoft Graph application permission `Application.Read.All`, granted to the managed identity.
3. A tenant-wide assignment of the custom role to the managed identity, made directly or through PIM.

The managed identity can be specified by its object (principal) ID or its client ID. Both are shown on the managed identity's **Overview** page in the Azure portal. The script verifies that the service principal it finds is a managed identity, and stops with an error if it isn't, so the permissions are never granted to another type of identity.

When it finishes, the script returns the tenant ID and the managed identity's client ID to enter in the CertKit deployment.

### Custom Role Permissions

The custom role grants only the following permissions:

| Permission | Purpose |
|---|---|
| `microsoft.directory/applications/applicationProxy/read` | Read Application Proxy settings of applications |
| `microsoft.directory/applications/applicationProxySslCertificate/update` | Update the Application Proxy SSL certificate of applications |
| `microsoft.directory/connectorGroups/allProperties/read` | Read the properties of Application Proxy connector groups |

## Installation

### PowerShell Gallery

```powershell
Install-Script -Name New-CertKitAppProxyIdentity -Scope CurrentUser
```

On PowerShell 7.4 and later, `Install-PSResource -Name New-CertKitAppProxyIdentity` can be used instead. Update to the latest version with `Update-Script -Name New-CertKitAppProxyIdentity`.

Installed scripts are saved to the PowerShell `Scripts` folder for the selected scope. If that folder is not in your `PATH`, `Install-Script` offers to add it. Once it is, run the script by name:

```powershell
New-CertKitAppProxyIdentity.ps1
```

`Remove-CertKitAppProxyIdentity.ps1` isn't published to the PowerShell Gallery. Download it from [https://github.com/richardhicks/certkit](https://github.com/richardhicks/certkit).

### Manual Installation

For computers without access to the PowerShell Gallery:

1. On a computer with internet access, save the script with `Save-Script -Name New-CertKitAppProxyIdentity -Path C:\Temp`, or download `New-CertKitAppProxyIdentity.ps1` from [https://github.com/richardhicks/certkit](https://github.com/richardhicks/certkit).
2. Copy `New-CertKitAppProxyIdentity.ps1` to the offline computer.
3. If the file was downloaded from the internet, unblock it before running it:

```powershell
Unblock-File -Path .\New-CertKitAppProxyIdentity.ps1
```

### Prerequisites

The scripts require the `Microsoft.Graph.Authentication` module, version 2.0.0 or later. No other Microsoft Graph modules are needed.

```powershell
Install-Module -Name Microsoft.Graph.Authentication -Scope CurrentUser
```

For certificate and managed identity authentication, the module must also be installed for all users on the server running the CertKit agent. The agent runs as Local System and signs in with `Connect-MgGraph`, so it can't load a module installed for a single user:

```powershell
Install-Module -Name Microsoft.Graph.Authentication -Scope AllUsers
```

With certificate authentication, the script runs on the agent server and shows a warning when the module isn't installed for all users.

## Usage

When the script runs, it signs in to Microsoft Graph interactively and requests the following delegated scopes. It then displays the name and ID of the connected tenant, so it's clear where the objects will be created.

| Authentication method | Delegated scopes |
|---|---|
| Certificate | `Application.ReadWrite.All`, `AppRoleAssignment.ReadWrite.All`, `RoleManagement.ReadWrite.Directory` |
| Client secret | `Application.ReadWrite.All`, `AppRoleAssignment.ReadWrite.All`, `RoleManagement.ReadWrite.Directory` |
| Managed identity | `Application.Read.All`, `AppRoleAssignment.ReadWrite.All`, `RoleManagement.ReadWrite.Directory` |

The managed identity method doesn't create an app registration, so it requests only read access to applications.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `-TenantId` | String | No | The tenant ID (GUID) or a verified domain name of the tenant to configure. Specify this when your account has access to more than one tenant, such as a guest account in a customer tenant, or when the session is already connected to Microsoft Graph in another tenant. Default: the tenant of the account you sign in with |
| `-DisplayName` | String | No | Certificate and client secret only. The display name of the CertKit app registration. Default: `CertKit App Proxy Deployment` |
| `-CertificateValidityDays` | Int | No | Certificate only. The lifetime of the certificate in days: `30`, `90`, `180`, or `365`. Default: `365` |
| `-CustomEku` | String (OID) | No | Certificate only. A custom EKU under your organization's IANA private enterprise number, used instead of Client Authentication. See [Custom EKU](#custom-eku). Default: Client Authentication (`1.3.6.1.5.5.7.3.2`) |
| `-RequireTpm` | Switch | No | Certificate only. Stop with an error instead of falling back to the software key storage provider when the private key can't be created in the TPM. Default: fall back, with a warning |
| `-RemoveExistingCertificates` | Switch | No | Certificate only. After the new certificate is uploaded, remove the older certificates this server uploaded to the app registration, and delete them and their private keys from the local computer's store. Certificates uploaded by other servers aren't removed. Default: older valid certificates are kept |
| `-UseClientSecret` | Switch | No | Selects client secret authentication. Using `-SecretExpirationMonths` or `-RemoveExistingSecrets` also selects it |
| `-SecretExpirationMonths` | Int | No | Client secret only. The lifetime of the client secret in months (1 to 12). Default: `12` |
| `-RemoveExistingSecrets` | Switch | No | Client secret only. Remove all other client secrets from the app registration after the new client secret is created. Use this when rotating the secret or replacing a lost one. CertKit can't authenticate with a removed secret, so update CertKit with the new secret right away. Default: older valid secrets are kept |
| `-ManagedIdentityId` | String (GUID) | Yes, for managed identity | The object (principal) ID or client ID of an existing managed identity. Selects managed identity authentication. The managed identity must already exist and be attached to the server running the CertKit agent |
| `-RoleName` | String | No | The display name of the custom Entra role. Default: `App Proxy Certificate Manager` |
| `-UsePim` | Switch | No | Assign the custom role through PIM as a permanent active assignment. Requires Microsoft Entra ID P2 or Microsoft Entra ID Governance. Default: the role is assigned directly. When the custom role is newly created, PIM can take several minutes to recognize it, and the script waits up to 10 minutes |

Parameters for one authentication method can't be combined with parameters for another. For example, `-CustomEku` can't be used with `-UseClientSecret`, and `-DisplayName` can't be used with `-ManagedIdentityId`.

The script also supports `-WhatIf`, `-Confirm`, and `-Verbose`. Use `-Verbose` to see which objects were created and which existing objects were reused.

### Output

The script returns one object. Its properties depend on the authentication method.

| Property | Certificate | Client secret | Managed identity | Description |
|---|---|---|---|---|
| `TenantName` | Yes | Yes | Yes | The display name of the tenant |
| `TenantId` | Yes | Yes | Yes | The tenant ID |
| `ManagedIdentity` | | | Yes | The display name of the managed identity |
| `ClientId` | Yes | Yes | Yes | The application (client) ID of the CertKit app registration, or the client ID of the managed identity |
| `CertificateThumbprint` | Yes | | | The thumbprint of the new certificate. Empty when the certificate wasn't uploaded, such as with `-WhatIf` |
| `CertificateSubject` | Yes | | | The subject of the certificate |
| `CertificateEku` | Yes | | | The EKU of the certificate |
| `CertificateExpires` | Yes | | | The expiration date of the certificate |
| `KeyStorageProvider` | Yes | | | The provider holding the private key: `Microsoft Platform Crypto Provider` (TPM) or `Microsoft Software Key Storage Provider` |
| `SecretExpires` | | Yes | | The expiration date of the client secret |
| `CustomRole` | Yes | Yes | Yes | The display name of the custom Entra role |
| `RoleAssigned` | Yes | Yes | Yes | What this run did: `Directly` or `Through PIM` when the role was assigned, `Already assigned` when an existing active assignment was found, or `Not assigned` when the assignment was skipped, such as with `-WhatIf` |
| `OldCertificatesRemoved` | Yes | | | The number of older valid certificates removed from the app registration. Always `0` unless `-RemoveExistingCertificates` is used |
| `ExpiredCertificatesRemoved` | Yes | | | The number of expired certificates removed from the app registration |
| `LocalCertificatesRemoved` | Yes | | | The number of certificates deleted from the local computer's store |
| `OldSecretsRemoved` | | Yes | | The number of older valid client secrets removed. Always `0` unless `-RemoveExistingSecrets` is used |
| `ExpiredSecretsRemoved` | Yes | Yes | | The number of expired client secrets removed from the app registration |

For certificate authentication, enter the `TenantId`, the `ClientId`, and the `CertificateThumbprint` in CertKit.

For client secret authentication, enter the `TenantId`, the `ClientId`, and the client secret from the clipboard in CertKit.

> **Important:** Paste the client secret into CertKit immediately, then clear the clipboard with `Set-Clipboard -Value $null`. The secret cannot be retrieved again. If it is lost, run the script again to create a new one.

For managed identity authentication, enter the `TenantId` and the managed identity's `ClientId` in the CertKit deployment.

### Examples

```powershell
# Run elevated on the CertKit agent server. Create the CertKit identity with the default names and a one-year,
# TPM-protected certificate with the Client Authentication EKU, and assign the custom role directly
.\New-CertKitAppProxyIdentity.ps1

# Create a 90-day certificate, and stop if the private key can't be created in the TPM
.\New-CertKitAppProxyIdentity.ps1 -CertificateValidityDays 90 -RequireTpm

# Create a certificate with a custom EKU instead of Client Authentication. Replace 32473, the PEN reserved for
# documentation, with your organization's PEN
.\New-CertKitAppProxyIdentity.ps1 -CustomEku 1.3.6.1.4.1.32473.1.1

# Create a new certificate, and remove the older certificates this server uploaded from Entra and the local store
.\New-CertKitAppProxyIdentity.ps1 -RemoveExistingCertificates

# Create the CertKit identity with a 6-month client secret, and assign the custom role through PIM
.\New-CertKitAppProxyIdentity.ps1 -UseClientSecret -SecretExpirationMonths 6 -UsePim

# Create a new client secret for the existing CertKit identity and remove all older client secrets
.\New-CertKitAppProxyIdentity.ps1 -UseClientSecret -RemoveExistingSecrets

# Sign in to a specific tenant and create the CertKit identity there, regardless of the account's home tenant
.\New-CertKitAppProxyIdentity.ps1 -TenantId contoso.onmicrosoft.com

# Configure an existing managed identity, identified by its client ID, and assign the custom role through PIM
.\New-CertKitAppProxyIdentity.ps1 -ManagedIdentityId e7ceec4e-6431-429a-8a17-c6127b14d3ef -UsePim

# Report the objects and credentials that would be created or removed without making any changes
.\New-CertKitAppProxyIdentity.ps1 -WhatIf

# Show which objects were created and which were reused
.\New-CertKitAppProxyIdentity.ps1 -Verbose
```

### Renewing the Certificate

This section applies to certificate authentication only.

Run the script again on the same server, elevated, with the same `-DisplayName` and `-RoleName`, before the current certificate expires. The existing app registration, role, and assignments are reused, and a new certificate is created and uploaded. By default, older certificates are kept and the script warns how many this server has uploaded. There are two ways to remove them:

- **Two-step rotation (no downtime)** - Run the script without `-RemoveExistingCertificates`, update the certificate thumbprint in CertKit, then delete the old certificates from the app registration's **Certificates & secrets** page in the Entra admin center. Don't run the script again with `-RemoveExistingCertificates` for this step: it creates another new certificate and removes the one CertKit is now using. The old certificates in the local store are deleted by the first run of the script after they expire.
- **One-step rotation** - Run the script with `-RemoveExistingCertificates`. The older certificates this server uploaded are removed from Entra and deleted from the local store right after the new certificate is uploaded, so CertKit can't authenticate until it's updated with the new thumbprint. This is also the way to replace a certificate whose private key was lost.

Each certificate is named in Entra after the server that uploaded it, `CertKit Agent - <computer name>`, so several CertKit agent servers can share one app registration. `-RemoveExistingCertificates` removes only the certificates uploaded by the server it runs on. Expired certificates are removed no matter which server uploaded them, since none of them work.

A certificate in the local store is deleted only when it's a self-signed certificate with the subject `CN=CertKit App Proxy Agent`, and either it was just removed from Entra, or it has expired and has the Client Authentication EKU or the EKU specified with `-CustomEku`.

### Renewing the Client Secret

This section applies to client secret authentication only. A managed identity has no secret to renew.

Run the script again with `-UseClientSecret` and the same `-DisplayName` and `-RoleName` before the current secret expires. The existing app registration, role, and assignments are reused, and a new client secret is created and copied to the clipboard. Expired secrets are removed automatically. By default, older valid secrets are kept and the script warns how many remain. There are two ways to remove them:

- **Two-step rotation (no downtime)** - Run the script without `-RemoveExistingSecrets`, update the secret in CertKit, then delete the old secrets from the app registration's **Certificates & secrets** page in the Entra admin center. Don't run the script again with `-RemoveExistingSecrets` for this step: it creates another new secret and removes the one CertKit is now using.
- **One-step rotation** - Run the script with `-RemoveExistingSecrets`. All older secrets are removed right after the new secret is created, so CertKit can't authenticate until it's updated with the new secret. This is also the way to replace a secret that was lost.

Older secrets are removed only after the new secret is created successfully. With `-WhatIf`, the secrets that would be removed are listed. `-RemoveExistingSecrets` removes every other secret on the app registration, including any not created by this script.

### Switching from a Client Secret to a Certificate

To move an existing CertKit deployment from a client secret to a certificate:

1. On the server running the CertKit agent, run `New-CertKitAppProxyIdentity.ps1` elevated, with the same `-DisplayName` and `-RoleName`. The existing app registration and role are reused, and a certificate is added. The script warns that the app registration still has client secrets.
2. Update CertKit to use the certificate thumbprint.
3. Delete the client secrets from the app registration's **Certificates & secrets** page in the Entra admin center.

### Switching to a Managed Identity

To move an existing CertKit deployment from a certificate or client secret to a managed identity:

1. Run `New-CertKitAppProxyIdentity.ps1 -ManagedIdentityId <id>` with the same `-RoleName`. The existing custom role is reused.
2. Update the CertKit deployment to use the managed identity.
3. Run `Remove-CertKitAppProxyIdentity.ps1 -KeepRole` to delete the old app registration. Even without `-KeepRole`, the role isn't deleted while the managed identity still uses it. If the old deployment used a certificate, run it elevated on the CertKit agent server and add `-RemoveLocalCertificates` to also delete the certificate from that server.

### Logging

Each run is recorded in a transcript in `$env:ProgramData\RMHCI\PowerShell`, named `New-CertKitAppProxyIdentity_<yyyyMMdd-HHmmss>.log`. The folder is created if it doesn't exist. The client secret is never written to the transcript.

## Removing the CertKit Identity

`Remove-CertKitAppProxyIdentity.ps1` removes what `New-CertKitAppProxyIdentity.ps1` configures in Entra, returning the tenant to a clean state for testing or decommissioning. After it runs, CertKit can no longer deploy certificates to Application Proxy until a new identity is configured and the CertKit deployment is updated.

For certificate and client secret authentication (default), the script:

1. Removes the custom role assignment, whether it was made through PIM or directly.
2. Deletes the CertKit app registration, which also removes its service principal, the `Application.Read.All` permission grant, and all certificates and client secrets.
3. Permanently deletes the app registration from the Entra ID recycle bin, unless `-KeepDeletedApp` is used.
4. Deletes the custom role, unless `-KeepRole` is used or the role is still assigned to another identity.
5. With `-RemoveLocalCertificates`, deletes the app registration's certificates and their private keys from the local computer's store.

#### Removing Certificates from the Agent Server

Certificates in Entra are deleted with the app registration, but their copies and private keys on the CertKit agent server aren't, unless `-RemoveLocalCertificates` is used. That switch requires an elevated session, so run the script on the agent server. The script reads the app registration's certificate thumbprints before deleting it, and then deletes only the self-signed `CN=CertKit App Proxy Agent` certificates in `Cert:\LocalMachine\My` with matching thumbprints. Other CertKit certificates in the store are left alone and reported. Local certificates are deleted only after the app registration is deleted, so a declined prompt or a failure never breaks a working certificate.

If several agent servers used the app registration, run the script with `-RemoveLocalCertificates` on the first server, which deletes the app registration. The app registration no longer exists for the other servers to read, so delete their certificates manually, in an elevated session:

```powershell
Get-ChildItem -Path Cert:\LocalMachine\My |
    Where-Object { $_.Subject -eq 'CN=CertKit App Proxy Agent' -and $_.Issuer -eq $_.Subject } |
    ForEach-Object { Remove-Item -Path $_.PSPath -DeleteKey -Verbose }
```

The same command cleans up an agent server after the app registration was deleted without `-RemoveLocalCertificates`. It deletes every CertKit certificate on the server, so don't use it on a server that also uses another CertKit app registration.

For managed identity authentication (`-ManagedIdentityId`), the script:

1. Removes the custom role assignment, whether it was made through PIM or directly.
2. Removes the `Application.Read.All` permission grant from the managed identity.
3. Deletes the custom role, unless `-KeepRole` is used or the role is still assigned to another identity.

The managed identity itself isn't deleted, because it's an Azure resource. Delete it in the Azure portal if it's no longer needed.

Only assignments of the custom role are removed. Other Entra roles assigned to the identity, such as roles a managed identity holds for other purposes, aren't changed.

PIM doesn't allow an active assignment to be removed until 5 minutes after it starts. If the PIM assignment is newer than that, the script waits and retries for up to 6 minutes.

The script prompts for confirmation before each removal. Use `-Confirm:$false` to skip the prompts, or `-WhatIf` to see what would be removed without making changes. It is safe to run more than once: objects that no longer exist are skipped. If more than one app registration or custom role matches the specified names, the script stops without making any changes.

The custom role is kept, with a warning, when it has active or eligible assignments to any other identity, such as when app registration and managed identity deployments share the role. Deleting the role is retried up to six times at ten-second intervals while the assignment removal replicates.

### Removal Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `-TenantId` | String | No | The tenant ID (GUID) or a verified domain name of the tenant to clean up. Default: the tenant of the account you sign in with |
| `-DisplayName` | String | No | Certificate and client secret only. The display name of the CertKit app registration to remove. Default: `CertKit App Proxy Deployment` |
| `-ManagedIdentityId` | String (GUID) | Yes, for managed identity | The object (principal) ID or client ID of the managed identity to remove CertKit's permissions from. The managed identity itself isn't deleted |
| `-RoleName` | String | No | The display name of the custom Entra role to remove. Default: `App Proxy Certificate Manager` |
| `-KeepDeletedApp` | Switch | No | Certificate and client secret only. Leave the deleted app registration in the Entra ID recycle bin, where it can be restored for 30 days. Default: the app registration is permanently deleted |
| `-RemoveLocalCertificates` | Switch | No | Certificate only. After the app registration is deleted, delete its certificates and their private keys from the local computer's store. Requires an elevated session on the CertKit agent server. See [Removing Certificates from the Agent Server](#removing-certificates-from-the-agent-server). Default: local certificates aren't changed |
| `-KeepRole` | Switch | No | Keep the custom Entra role. Default: the role is deleted unless it's still assigned to another identity |

The script signs in with the delegated scopes `Application.ReadWrite.All` and `RoleManagement.ReadWrite.Directory` for certificate and client secret authentication, or `Application.Read.All`, `AppRoleAssignment.ReadWrite.All`, and `RoleManagement.ReadWrite.Directory` for managed identity authentication.

### Removal Output

| Property | Description |
|---|---|
| `TenantName` | The display name of the tenant |
| `TenantId` | The tenant ID |
| `Identity` | The display name of the app registration or managed identity |
| `RoleAssignmentsRemoved` | The number of role assignments removed |
| `PermissionRemoved` | Whether the `Application.Read.All` permission was removed |
| `AppRegistrationDeleted` | Whether the app registration was deleted |
| `AppRegistrationPurged` | Whether the app registration was permanently deleted from the recycle bin |
| `CustomRoleDeleted` | Whether the custom role was deleted |
| `LocalCertificatesRemoved` | The number of certificates deleted from the local computer's store. Always `0` unless `-RemoveLocalCertificates` is used |

### Removal Examples

```powershell
# Remove the CertKit identity, custom role, and role assignments that use the default names, prompting before each removal
.\Remove-CertKitAppProxyIdentity.ps1

# Sign in to a specific tenant and remove everything without prompting
.\Remove-CertKitAppProxyIdentity.ps1 -TenantId contoso.onmicrosoft.com -Confirm:$false

# Show what would be removed without making any changes
.\Remove-CertKitAppProxyIdentity.ps1 -WhatIf

# Remove the app registration but keep the custom role, such as after switching CertKit to a managed identity
.\Remove-CertKitAppProxyIdentity.ps1 -KeepRole

# Run elevated on the CertKit agent server. Remove everything, including the app registration's certificates and
# private keys in the local computer's store
.\Remove-CertKitAppProxyIdentity.ps1 -RemoveLocalCertificates

# Remove the custom role assignment and Application.Read.All permission from a managed identity
.\Remove-CertKitAppProxyIdentity.ps1 -ManagedIdentityId e7ceec4e-6431-429a-8a17-c6127b14d3ef
```

Each run is recorded in a transcript in `$env:ProgramData\RMHCI\PowerShell`, named `Remove-CertKitAppProxyIdentity_<yyyyMMdd-HHmmss>.log`.

## Notes

- Existing objects are found by display name. If more than one app registration or custom role has the same name, `New-CertKitAppProxyIdentity.ps1` uses the first one returned, and `Remove-CertKitAppProxyIdentity.ps1` stops without making changes. Use unique names with `-DisplayName` and `-RoleName` to avoid this. Names can contain any characters, including apostrophes.
- A built-in Entra role is never used. If `-RoleName` matches the name of a built-in role, either script stops with an error before making any changes.
- The existing role assignment check looks for active assignments only. When `-UsePim` is used, the PIM assignment is permanent and active, so it is detected on later runs.
- The role is assigned at the tenant scope (`/`), so CertKit can update the certificate of any Application Proxy application in the tenant.
- Certificate, client secret, and managed identity deployments can share the same custom role.
- When adding a certificate, the script sends the app registration's complete certificate list back to Entra, because Entra replaces the list rather than adding to it. Certificates uploaded by other servers or in the Entra admin center are kept unchanged. If an existing certificate can't be read, the script stops without changing any certificates.
- Certificate names in Entra use the server's NetBIOS computer name. Agent servers with the same computer name, such as in different domains, can't be told apart by `-RemoveExistingCertificates`.
- A tenant app management policy that limits credential lifetimes can reject a certificate or client secret that's longer than the policy allows. Choose a shorter lifetime if that happens.

## Requirements

- Windows PowerShell 5.1 or PowerShell 7.
- The `Microsoft.Graph.Authentication` PowerShell module, version 2.0.0 or later.
- Microsoft Entra ID P1 or higher, which is required for Application Proxy and custom roles.
- Microsoft Entra ID P2 or Microsoft Entra ID Governance when `-UsePim` is used.
- An account with at least the Privileged Role Administrator role in the target tenant.
- For certificate authentication, and for `Remove-CertKitAppProxyIdentity.ps1 -RemoveLocalCertificates`, an elevated session on the Windows server running the CertKit agent. A TPM is recommended, and is required when `-RequireTpm` is used.
- For certificate and managed identity authentication, the `Microsoft.Graph.Authentication` module installed for all users on the server running the CertKit agent.
- For managed identity authentication, an existing user-assigned or system-assigned managed identity attached to the server running the CertKit agent.

## Author

**Richard M. Hicks** - [Richard M. Hicks Consulting, Inc.](https://www.richardhicks.com/)

- Website: [https://www.richardhicks.com/](https://www.richardhicks.com/)
- GitHub: [https://github.com/richardhicks/certkit](https://github.com/richardhicks/certkit)
- X: [@richardhicks](https://x.com/richardhicks)

## License

This project is licensed under the [MIT License](https://github.com/richardhicks/certkit/blob/main/LICENSE).

## Copyright

&copy; 2026 Richard M. Hicks Consulting, Inc.
