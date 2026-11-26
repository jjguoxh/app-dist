WW# Importing a Certificate on Windows

Applies to: trusting a self-signed code-signing certificate, distributing an MSIX through App Installer, and internal test apps.

---

## 0. Decide the target store first

| Store | Authority required | Purpose |
|---|---|---|
| `Cert:\LocalMachine\TrustedPeople` | Administrator | MSIX / App Installer / package signing trust, most common |
| `Cert:\LocalMachine\Root` | Administrator | Root CA of the certificate chain |
| `Cert:\LocalMachine\CA` | Administrator | Intermediate certificates |
| `Cert:\CurrentUser\TrustedPeople` | None | Current user only, App Installer ignores it |
| `Cert:\CurrentUser\My` | None | Signing cert with private key |

Two hard rules:

- `0x80070005 Access is denied` is an elevation problem, not an OS limitation. Windows 10 Home supports all of this.
- App Installer validates signatures only against `LocalMachine\TrustedPeople`. Installing into CurrentUser does nothing.

---

## 1. Method 1: certlm.msc GUI (recommended)

Open as Administrator:

```powershell
certlm.msc
```

Steps:

1. In the left tree expand **Trusted People** → **Certificates**.
2. Right-click **Certificates** → **All Tasks** → **Import**.
3. Select the `.cer` file and keep the store as-is (this snap-in targets LocalMachine).
4. Next → Finish. "The import was successful."

Why it works best: independent of PowerShell execution policy and of elevated shells being blocked by security software. The MMC snap-in writes straight into the store, which gives the best compatibility.

Current user only, no elevation:

```powershell
certmgr.msc
```

Same path: **Trusted People** → **Certificates** → **All Tasks** → **Import**. Note that App Installer does not read this store.

---

## 2. Method 2: Elevated PowerShell with Import-Certificate

Search `powershell` in the Start menu, then right-click **Run as administrator**.

```powershell
$cer = "C:\Downloads\AudioSlicer\AudioSlicer.cer"
Import-Certificate -FilePath $cer -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"
```

Import and verify in one go:

```powershell
Import-Certificate -FilePath $cer -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"
Get-ChildItem "Cert:\LocalMachine\TrustedPeople" | Where-Object { $_.Subject -like "*AudioSlicer*" } | Format-List Subject, Thumbprint, NotAfter
```

Current user, no elevation:

```powershell
Import-Certificate -FilePath $cer -CertStoreLocation "Cert:\CurrentUser\TrustedPeople"
```

Confirm elevation before attempting anything:

```powershell
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
```

If it returns `False`, you are not elevated. Relaunch in an administrator window instead of retrying in a normal one.

---

## 3. Method 3: certutil from an elevated shell

Fewer permission and module-loading pitfalls than the PowerShell cmdlet, and a single command does the job. Requires elevation.

```powershell
certutil -addstore TrustedPeople "C:\Downloads\AudioSlicer\AudioSlicer.cer"
```

Root CA:

```powershell
certutil -addstore Root "C:\Downloads\AudioSlicer\AudioSlicer.cer"
```

Intermediate CA:

```powershell
certutil -addstore CA "C:\Downloads\AudioSlicer\Intermediate.cer"
```

List what is already in the store:

```powershell
certutil -store TrustedPeople
```

Export a Base64 copy for distribution:

```powershell
certutil -encode "C:\Downloads\AudioSlicer\AudioSlicer.cer" "C:\Downloads\AudioSlicer\AudioSlicer.b64.cer"
```

---

## 4. Method 4: Create the store key if it is missing

On some trimmed or freshly installed systems the `TrustedPeople` store registry key is absent, and the import fails with a missing-store error. Create it first from an elevated shell:

```powershell
New-Item -Path "HKLM:\Software\Microsoft\SystemCertificates\TrustedPeople" -Force
New-Item -Path "HKLM:\Software\Microsoft\SystemCertificates\TrustedPeople\Certificates" -Force
```

Then repeat Method 1, 2 or 3.

---

## 5. Method 5: Get the certificate file itself

The `.cer` usually ships next to the installer. If it does not, export it yourself.

Export the public certificate from a PFX that has a password:

```powershell
$pwd = Read-Host "PFX password" -AsSecureString
$c = Get-PfxCertificate -FilePath "C:\Downloads\AudioSlicer\AudioSlicer.pfx" -Password $pwd
Export-Certificate -Cert $c -FilePath "C:\Downloads\AudioSlicer\AudioSlicer.cer" -Type CERT
```

Extract the signature blob from a signed MSIX:

```powershell
Add-Type -AssemblyName System.IO.Compression.FileSystem
$zip = [System.IO.Compression.ZipFile]::OpenRead("C:\Downloads\AudioSlicer\AudioSlicer.msix")
$entry = $zip.Entries | Where-Object { $_.FullName -like "AppxSignature.p7x" }
[System.IO.Compression.ZipFileExtensions]::ExtractToFile($entry, "C:\Downloads\AudioSlicer\AppxSignature.p7x", $true)
$zip.Dispose()
```

Inspect subject, thumbprint and validity to confirm you have the signing certificate:

```powershell
Get-PfxCertificate -FilePath "C:\Downloads\AudioSlicer\AudioSlicer.cer" | Format-List Subject, Thumbprint, NotBefore, NotAfter
```

---

## 6. Method 6: Install the full chain (multi-level signing)

If the signing certificate was issued by your own CA, the intermediate must be installed too, otherwise chain validation fails.

```powershell
Import-Certificate -FilePath "C:\Downloads\AudioSlicer\Intermediate.cer" -CertStoreLocation "Cert:\LocalMachine\CA"
Import-Certificate -FilePath "C:\Downloads\AudioSlicer\Intermediate.cer" -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"
```

Install the root into both Root and TrustedPeople:

```powershell
Import-Certificate -FilePath "C:\Downloads\AudioSlicer\RootCA.cer" -CertStoreLocation "Cert:\LocalMachine\Root"
Import-Certificate -FilePath "C:\Downloads\AudioSlicer\RootCA.cer" -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"
```

---

## 7. Verify the import

List the store contents:

```powershell
Get-ChildItem "Cert:\LocalMachine\TrustedPeople" | Format-Table Subject, Thumbprint, NotAfter -AutoSize
```

Confirm the signer thumbprint matches the package signature:

```powershell
(Get-AuthenticodeSignature "C:\Downloads\AudioSlicer\AudioSlicer.msix").SignerCertificate.Thumbprint
(Get-AuthenticodeSignature "C:\Downloads\AudioSlicer\AudioSlicer.msix").Status
```

`Status` should read `Valid`. `NotTrusted` means the certificate never reached `LocalMachine\TrustedPeople`; repeat Method 1 or 2.

Retry the install:

```powershell
Add-AppxPackage -Path "C:\Downloads\AudioSlicer\AudioSlicer.msix"
```

---

## 8. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `0x80070005 Access is denied` | Not elevated | Elevated PowerShell, or use certlm.msc |
| Store cannot be found | Store registry key missing | See Method 4 |
| Import succeeds but still `NotTrusted` | Imported to CurrentUser, Root or My | Re-import into `LocalMachine\TrustedPeople` |
| `Add-AppxPackage` fails with `0x800B0109` | Certificate not in TrustedPeople | Repeat Method 1 or 2 |
| PFX import prompts for a password | PFX contains a private key | Use `Get-PfxCertificate -Password`, or use the exported `.cer` |
| `0x800B0101` certificate expired | Validity period has passed | Reissue the signing certificate |
| Install breaks shortly after | No timestamp at signing time | Re-sign with a `/t` timestamp |
| Chain validation fails | Intermediate missing | See Method 6 |

---

## 9. Remove the certificate

```powershell
$thumb = "AB12CD34EF56..."
Remove-Item "Cert:\LocalMachine\TrustedPeople\$thumb"
```

Or right-click and delete in `certlm.msc`. Always confirm the thumbprint first; never remove a system root CA by mistake.

---

## 10. Summary

- The GUI (certlm.msc) is the most reliable path with the fewest prerequisites, so make it the default.
- The command line (certutil, Import-Certificate) is for scripting and bulk rollout.
- Every method must land in `LocalMachine\TrustedPeople`, otherwise App Installer still refuses to install.
- `0x80070005` is purely an elevation issue;

