# Snip downloads

This page holds the official installers for **Snip**, the private screen studio for Windows by [locel](https://locel.in).

**Get Snip from [locel.in/downloads](https://locel.in/downloads/#snip).** The Download button there gives you the newest version straight from this page's Releases.

- Each release has `locel-snip_setup.exe` and `locel-snip_setup.exe.sha256`, its SHA-256 checksum. Versions before 1.5.3 use the old name, `SnipSetup.exe`.
- To check a download, run this in PowerShell in the folder you saved it to, and compare the result with the checksum:
  ```powershell
  (Get-FileHash .\locel-snip_setup.exe -Algorithm SHA256).Hash
  ```
- Snip's source code isn't published here. This repository only holds release files.

Help and bug reports: [locel.in/support](https://locel.in/support/) or support@locel.in.

© 2026 locel
