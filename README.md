<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/snip-dark.svg">
  <img src="pictures/snip.svg" width="96" alt="">
</picture>

# Snip for Windows

**Your screen. Your rules.**<br>
A private screen studio: take screenshots, record your screen, mark up pictures and edit videos.

<a href="https://github.com/locelapps/snip-releases/releases/latest/download/locel-snip_setup.exe"><img src="pictures/download-windows.svg" width="300" alt="Download Snip for Windows"></a>

This button always gives you the newest version. Snip needs Windows 11, 64-bit.<br>
Free for 30 days, with no account. After that, Snip carries on as Snip Free.<br>
[See what's new](https://github.com/locelapps/snip-releases/releases/latest) · [About Snip](https://locel.in/snip/) · [Get help](https://locel.in/support/)

<img src="pictures/snip.png" width="820" alt="Snip with a map open in the editor, the drawing tools on top and the style choices on the right">

</div>

## Install
1. Open **locel-snip_setup.exe** from your Downloads folder.
2. If Windows shows "Windows protected your PC", choose **More info**, then **Run anyway**.
3. Accept the licence and choose **Install**. It installs just for you, with no administrator prompt.
4. Press **Print Screen** to take your first capture.

**Already have Snip?** Run the new setup. It updates Snip and keeps your settings, captures, trial and key.

On Windows 11 N editions, Snip also needs the Media Feature Pack.

Windows can warn you because Snip isn't signed with a certificate yet.

<details>
<summary><b>Check your download first</b> (recommended)</summary>

In PowerShell, in the folder you saved it to, run this. The result must be the same as the checksum in [the newest release](https://github.com/locelapps/snip-releases/releases/latest).

```powershell
(Get-FileHash .\locel-snip_setup.exe -Algorithm SHA256).Hash
```
</details>

## About this place
This page is only for official installers. Snip's source code is not public. GitHub adds two "Source code" files to every release by itself. They hold only this front page, not the app, so you don't need them.

Help and bug reports: [locel.in/support](https://locel.in/support/) or support@locel.in.

© 2026 locel
