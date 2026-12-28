# OpenSSH for Windows 10.7p1

A Windows build of [OpenSSH 10.7p1](https://www.openssh.com/txt/release-10.7) based on the [PowerShell/openssh-portable](https://github.com/PowerShell/openssh-portable) Win32 fork.

The official Win32-OpenSSH release is currently at 10.4p1 (Preview). This project merges upstream OpenSSH 10.7p1 into the Win32 fork to bring post-quantum cryptography support and other improvements to Windows ahead of the official release.

## What's included

- **OpenSSH 10.7p1** features merged into the Win32 fork
- **Post-quantum key exchange**: ML-KEM (mlkem768x25519-sha256) offered by default, plus mlkem768nistp256-sha256
- **Post-quantum signatures**: `ssh-mldsa44-ed25519` and, new in 10.7, `ssh-mldsa87-p384` host and user keys, preferred over the classic types since 10.7 (mldsa44 keys made under the earlier experimental `@openssh.com` name must be regenerated, see [Upgrading from 10.4](#upgrading-from-104))
- **PQC negotiation warnings** when connecting to servers that don't support post-quantum key exchange
- **DSA and XMSS support removed** (aligned with upstream)
- **Key defaults aligned with upstream**: plain `ssh-keygen` creates an ECDSA P-384 key since 10.7 (ed25519 before). That key is **not** post-quantum; for one that is, use `ssh-keygen -t mldsa44-ed25519` or `-t mldsa87-p384`
- **PKCS#11 rewrite**: keyblob-based dispatch replacing legacy RSA_METHOD/EC_KEY_METHOD

All 14 binaries and all unit tests build cleanly: `ssh`, `sshd`, `sshd-auth`, `sshd-session`, `scp`, `sftp`, `sftp-server`, `ssh-agent`, `ssh-add`, `ssh-keygen`, `ssh-keyscan`, `ssh-shellhost`, `ssh-sk-helper`, `ssh-pkcs11-helper`.

## Building

### Prerequisites

- **Visual Studio 2026** with the C++ desktop development workload
- **C++ Spectre-mitigated libraries for x64/x86 (Latest MSVC, toolset v145)** (install via VS Installer, Individual Components)
- **Windows SDK 10.0.22621.0** or later
- **[vcpkg](https://github.com/microsoft/vcpkg)** -- clone anywhere, run `bootstrap-vcpkg.bat`, then `vcpkg integrate install`
- **[.NET SDK](https://dotnet.microsoft.com/download) 6.0 or later** (only needed for the MSI installer)

vcpkg handles all library dependencies automatically: LibreSSL 4.4.1, zlib 1.3.2, libfido2 1.17.0, libcbor 0.14.0.

### Build

```powershell
cd <repo-root>
Import-Module .\contrib\win32\openssh\OpenSSHBuildHelper.psm1 -Force
Start-OpenSSHBuild -Configuration Release -NativeHostArch x64
```

Binaries are written to `bin\x64\Release\`.

### Package (ZIP)

```powershell
Start-OpenSSHPackage -Configuration Release -NativeHostArch x64
```

Produces `bin\x64\Release\OpenSSH-Win64.zip` and a symbols archive.

### Package (MSI)

WiX v6 and its extensions are pulled in automatically via NuGet -- no separate WiX install needed.

```powershell
dotnet build contrib\win32\install\openssh.wixproj -t:Rebuild `
  -p:Platform=x64 -p:Configuration=Release `
  -p:ProductVersion=10.7.1
```

Produces `contrib\win32\install\bin\x64\Release\openssh.msi`.

## Upgrading from 10.4

10.6 renamed the post-quantum key type from `ssh-mldsa44-ed25519@openssh.com` to `ssh-mldsa44-ed25519`, and keys made under the old name no longer load. `sshd` reports a host key it cannot load from the default path only at debug level, so after the upgrade the server silently stops offering it. Replace it from an elevated PowerShell 7:

```powershell
cd C:\ProgramData\ssh
Remove-Item ssh_host_mldsa44_ed25519_key, ssh_host_mldsa44_ed25519_key.pub
& "C:\Program Files\OpenSSH\ssh-keygen.exe" -t mldsa44-ed25519 -f ssh_host_mldsa44_ed25519_key -N ''
icacls ssh_host_mldsa44_ed25519_key /setowner SYSTEM
icacls ssh_host_mldsa44_ed25519_key /remove "$env:USERDOMAIN\$env:USERNAME"
Restart-Service sshd
```

- `-N ''` is the empty passphrase in PowerShell 7.3 and later. `-N '""'` sets a literal `""` passphrase there, and `sshd` cannot use an encrypted host key.
- `sshd` runs as SYSTEM and refuses a host key owned by another account. An elevated `ssh-keygen` can leave the key owned by your account, hence the two `icacls` lines.
- To check: elevated `sshd.exe -t -d` lists each host key it loads and why one fails; `ssh-keyscan -t ssh-mldsa44-ed25519 localhost` shows the key is served.

User keys made under 10.4 (`id_mldsa44_ed25519`) must be regenerated too, and their `authorized_keys` entries replaced.

## Upgrading to 10.7

- The first start of `sshd` creates the new host key `ssh_host_mldsa87_p384_key` next to the existing ones.
- `ssh-agent` no longer lets forwarded connections remove PKCS#11 providers or add FIDO keys. To allow that again, add `-Oallow-remote-pkcs11` or `-Oallow-remote-fido` to the command line of the `ssh-agent` service.

## Origin

This is a merge of:

- **Base**: [PowerShell/openssh-portable](https://github.com/PowerShell/openssh-portable) `latestw_all` branch (Win32 fork, at OpenSSH 10.6p1 since December 2026)
- **Upstream**: [openssh/openssh-portable](https://github.com/openssh/openssh-portable) tag `V_10_7_P1`

Win32-specific changes (Windows service integration, process spawning via `posix_spawn`, Windows authentication, path handling) are preserved. Upstream changes to shared code (SOCKS parsing, certificate validation, PKCS#11 dispatch, key exchange) are taken from 10.7p1.

### Windows compat layer additions

The merge required new compat headers in `contrib/win32/win32compat/inc/` to satisfy upstream includes that assume Unix system headers: `sys/queue.h`, `sys/tree.h`, `sys/mount.h`, `endian.h`, `ifaddrs.h`, `netgroup.h`, `nlist.h`, `paths.h`, `util.h`, plus `glob.h` one level up. These are either redirectors to existing `openbsd-compat` implementations or empty stubs for functionality guarded by `#ifdef`.

## Known issues

- The PKCS#11 client (`ssh-pkcs11-client.c`) uses the new upstream keyblob-based dispatch. The Windows agent's PKCS#11 key management in `keyagent-request.c` provides backward-compatible local key tracking.
- Agent forwarding into this `sshd` (`ssh -A` to a Windows server) does not work, and neither does `ControlMaster`: the Windows compatibility layer has no Unix-domain server sockets. `ssh -A` from Windows to other servers is unaffected.
- Since 10.6p1 `ssh` refuses a `$` in a username given on the command line. `DOMAIN\user` keeps working, also for jump hosts: this build exempts the backslash that upstream also refuses. For an account name containing `$`, set `User` in `ssh_config`. Since 10.7p1 `*`, `?`, `[` and `]` are refused as well, also in host names.
- `hvc.exe ssh ...` fails with `'C:\Program' is not recognized` when this build is on `PATH` in a folder with spaces, such as the default one. Install it elsewhere: `msiexec /i openssh.msi INSTALLFOLDER=C:\OpenSSH ADD_PATH=1`. Give `INSTALLFOLDER` again on every upgrade.

## Disclaimer

This is an unofficial build and is not affiliated with or endorsed by the OpenSSH project or Microsoft. Use at your own risk. For production environments, evaluate thoroughly before deployment. Security issues in the underlying OpenSSH code should be reported to the upstream project.

## License

OpenSSH is released under a [BSD license](LICENCE).

## Security

Security issues in OpenSSH should be reported to [openssh@openssh.com](mailto:openssh@openssh.com). See [OpenSSH Security](https://www.openssh.com/security.html).
