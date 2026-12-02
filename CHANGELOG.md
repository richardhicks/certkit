# Changelog

All notable changes to `New-CertKitAppProxyIdentity.ps1` and its companion script, `Remove-CertKitAppProxyIdentity.ps1`, are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2.0.1] - December 1, 2026

### Added

- With certificate authentication, a warning when the `Microsoft.Graph.Authentication` module (2.0.0 or later) isn't installed for all users on the agent server. The CertKit agent runs as Local System and signs in with `Connect-MgGraph`, as it does for managed identity authentication, so it needs the module in an all-users location.

### Changed

- The help text now states that certificate authentication, like managed identity authentication, requires the `Microsoft.Graph.Authentication` module to be installed for all users on the CertKit agent server.

## [2.0] - December 1, 2026

### Breaking Changes

- Certificate authentication is now the default. Running the script without `-UseClientSecret` or `-ManagedIdentityId` creates a certificate, and must be done in an elevated session on the server running the CertKit agent. Add `-UseClientSecret` to scripts and procedures that relied on client secret authentication by default.
- The maximum value of `-SecretExpirationMonths` is now 12, down from 24. A client secret, the weaker credential, can no longer outlive the one-year maximum lifetime of a certificate.

### Added

- Certificate authentication. The script creates a self-signed certificate in `Cert:\LocalMachine\My` with the subject `CN=CertKit App Proxy Agent` and no subject alternative names. The certificate uses an RSA 2048 key, a SHA256 signature, and the Digital Signature key usage. It's uploaded to the app registration with the name `CertKit Agent - <computer name>`, so certificates from different agent servers can be told apart.
- The private key is non-exportable and is created in the TPM (Microsoft Platform Crypto Provider) when available, otherwise by the Microsoft Software Key Storage Provider, with a warning that includes the reason.
- The `-RequireTpm` switch, which stops with an error instead of falling back to the software key storage provider. The certificate is created before anything is changed in Entra, so this failure leaves the tenant untouched.
- The `-CertificateValidityDays` parameter, which accepts 30, 90, 180, or 365 days. The default is 365.
- The `-CustomEku` parameter, which uses an EKU under the organization's IANA private enterprise number instead of Client Authentication. The OID must be in the form `1.3.6.1.4.1.<PEN>.<arc>[.<arc>...]`, with a non-zero PEN, at least one arc after the PEN, and no leading zeros, or the script stops with an error.
- The `-RemoveExistingCertificates` switch, which removes the older certificates the current server uploaded to the app registration, and deletes them and their private keys from the local computer's store, after the new certificate is uploaded. Certificates uploaded by other servers aren't removed.
- The `-UseClientSecret` switch, which selects client secret authentication.
- Expired certificates and client secrets are now always removed from the app registration, and expired CertKit certificates are deleted from the local computer's store, along with their private keys.
- If a new certificate isn't uploaded, because of an error or a declined `-Confirm` prompt, it's deleted from the local computer's store.
- `CertificateThumbprint`, `CertificateSubject`, `CertificateEku`, `CertificateExpires`, `KeyStorageProvider`, `OldCertificatesRemoved`, `ExpiredCertificatesRemoved`, and `LocalCertificatesRemoved` properties in the output for certificate authentication.
- An `ExpiredSecretsRemoved` property in the output for certificate and client secret authentication.
- With certificate authentication, a warning when the app registration still has valid client secrets, and a message reporting how many valid certificates were uploaded by other servers or sources.

### Changed

- The script now has three parameter sets: `Certificate` (default), `ClientSecret`, and `ManagedIdentity`. `-DisplayName` applies to certificate and client secret authentication.
- When adding a certificate, the script sends the app registration's complete certificate list back to Entra, with each existing certificate unchanged, because Entra replaces the list rather than adding to it. If an existing certificate can't be read, the script stops without changing any certificates.

### Fixed

- `-WhatIf` with `-RemoveExistingSecrets` now lists the client secrets that would be removed. Previously, the removals weren't shown, because no new secret is created during a `-WhatIf` run, and the script warned that older secrets remained instead.

### Remove-CertKitAppProxyIdentity.ps1 1.3

#### Added

- The `-RemoveLocalCertificates` switch, which deletes the app registration's certificates and their private keys from the local computer's store after the app registration is deleted. Only self-signed `CN=CertKit App Proxy Agent` certificates whose thumbprints match a certificate on the app registration are deleted. The switch requires an elevated session on Windows, which is checked before signing in.
- A `LocalCertificatesRemoved` property in the output.

#### Changed

- The default parameter set is renamed from `ClientSecret` to `AppRegistration`, because it now covers both certificate and client secret authentication. Existing commands are unaffected.
- The help text now describes certificate authentication. Deleting the app registration already removed its certificates in Entra.

## [1.4] - November 23, 2026

### Added

- Managed identity authentication. The new `-ManagedIdentityId` parameter takes the object (principal) ID or client ID of an existing user-assigned or system-assigned managed identity attached to the server running the CertKit agent. The script grants the managed identity the `Application.Read.All` permission and assigns it the custom role, directly or through PIM. No app registration or client secret is created.
- The script verifies that the identity specified with `-ManagedIdentityId` is a managed identity, and stops with an error if its service principal is any other type.
- A `ManagedIdentity` property in the output when managed identity authentication is used.

### Changed

- The script now has two parameter sets: `ClientSecret` (default) and `ManagedIdentity`. `-DisplayName`, `-SecretExpirationMonths`, and `-RemoveExistingSecrets` apply to client secret authentication only and can't be combined with `-ManagedIdentityId`.
- With managed identity authentication, the script requests the delegated scope `Application.Read.All` instead of `Application.ReadWrite.All`, because it doesn't create an app registration.
- With managed identity authentication, the output omits `SecretExpires` and `OldSecretsRemoved`, and `ClientId` is the managed identity's client ID.
- The custom role is looked up, and checked against built-in role names, before the app registration is created or the managed identity is looked up. An invalid `-RoleName` stops the script before any changes are made, for both authentication methods.

### Fixed

- In PowerShell 7, `-WhatIf` runs now stop the transcript. Previously, `-WhatIf` also applied to `Stop-Transcript`, which left the transcript running.

### Remove-CertKitAppProxyIdentity.ps1 1.2

#### Added

- Managed identity support with the `-ManagedIdentityId` parameter. The script removes the custom role assignment and the `Application.Read.All` permission from the managed identity, but doesn't delete the managed identity, which is an Azure resource.
- The `-KeepRole` switch, which keeps the custom Entra role.
- `Identity` and `PermissionRemoved` properties in the output.

#### Changed

- The custom role is no longer deleted while it has active or eligible assignments to another identity, such as when client secret and managed identity deployments share the role. The script warns instead.
- Only assignments of the custom role are removed from the identity. Previously, every directory role assigned to the CertKit service principal was removed. That made no difference for a dedicated app registration, but a managed identity can hold other roles.
- `-DisplayName` and `-KeepDeletedApp` now apply to client secret authentication only.
- If `-RoleName` matches the name of a built-in Entra role, the script stops with an error before making any changes.

#### Fixed

- App registration and role names that contain apostrophes are now found correctly.
- In PowerShell 7, `-WhatIf` runs now stop the transcript. Previously, `-WhatIf` also applied to `Stop-Transcript`, which left the transcript running.
