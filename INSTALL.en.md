# Fourcue for Windows x64

[中文](INSTALL.md) · [English home](README.en.md)

Download the [installer](https://github.com/BINGRUIFENG/Fourcue-TOEFL/releases/download/v3.0.0/Fourcue-V3.0.0-Setup.exe) or [portable ZIP](https://github.com/BINGRUIFENG/Fourcue-TOEFL/releases/download/v3.0.0/Fourcue-V3.0.0-Portable.zip) and [SHA256.txt](https://github.com/BINGRUIFENG/Fourcue-TOEFL/releases/download/v3.0.0/SHA256.txt). In PowerShell, run the matching command below in your downloads folder. Compare every digit with [the release checksums](SECURITY.md). These files are unsigned. Stop if the source or hash is uncertain. Do not disable security protections.

    Get-FileHash .\Fourcue-V3.0.0-Setup.exe -Algorithm SHA256
    Get-FileHash .\Fourcue-V3.0.0-Portable.zip -Algorithm SHA256

## Install for everyday practice

Open Setup. Choose 自定义安装选项 to select a drive or enter a writable, empty local folder. The desktop shortcut is selected by default. If the name is taken, confirm the alternative name or clear the checkbox. Follow the progress bar and click 立即启动四拍. You can also search Windows Start for 四拍 Fourcue V3.0.0.

![Installer](assets/setup.png)

## Run without installing

Extract the entire ZIP into its own writable folder. Open Fourcue.exe. Keep UserData with the folder when moving it. Back it up before deleting anything. Share only the original ZIP. The installed edition uses %LOCALAPPDATA%\Fourcue\V3Installed separately.

## Before you start

Both editions need [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/). Press Esc to skip the opening animation or use 设置 → 开场动画 to disable it. Both open maximized.

Export a backup outside the app folder before updating. Close Fourcue first. If Setup recognizes a supported installation, update in place. For RC2, uninstall while keeping data first. Never merge different releases in one folder. Keep the matching installer for repairs.

## Chinese controls

- 开始体验 starts the walkthrough. 进入首页 skips it. Reopen it under 四拍初体验.
- 设置 opens Settings. Test audio and play back a microphone recording before starting.
- 试卷库 opens the library. Choose a test, then 开始模考 on Home. Save before leaving. Timers may continue. Keep only one test open.
- 历史记录 shows previous sessions. In Settings use 个人数据 → 导出与恢复 → 导出备份 to export an unencrypted ZIP outside the app. Restore only trusted backups with 恢复备份.
- To repair tests use 试卷管理 → 修复内置试卷 and select the original installer. To uninstall use Settings or, for the installed edition, Windows Installed apps. Personal data is kept by default.

[Back to Fourcue](README.en.md)
