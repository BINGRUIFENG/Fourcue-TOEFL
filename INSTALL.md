# 在 Windows x64 上使用四拍

[English](INSTALL.en.md) · [返回首页](README.md)

下载[安装版](https://github.com/BINGRUIFENG/Fourcue-TOEFL/releases/download/v3.0.0/Fourcue-V3.0.0-Setup.exe)或[免安装版](https://github.com/BINGRUIFENG/Fourcue-TOEFL/releases/download/v3.0.0/Fourcue-V3.0.0-Portable.zip)，同时下载 [SHA256.txt](https://github.com/BINGRUIFENG/Fourcue-TOEFL/releases/download/v3.0.0/SHA256.txt)。在下载目录打开 PowerShell，运行对应的一行，和[校验表](SECURITY.md)逐位比对。程序未签名，来源不明或校验不符时请停止，保持系统防护开启。

    Get-FileHash .\Fourcue-V3.0.0-Setup.exe -Algorithm SHA256
    Get-FileHash .\Fourcue-V3.0.0-Portable.zip -Algorithm SHA256

## 安装版

双击安装程序。默认安装到当前账户，也可以展开「自定义安装选项」，选择磁盘、浏览文件夹或手动输入可写的本地空目录。默认创建桌面快捷方式。若有重名，请确认使用「四拍 Fourcue（客户版）」或取消勾选。待进度完成后点「立即启动四拍」，也可在开始菜单搜索「四拍 Fourcue V3.0.0」。

![安装首页](assets/setup.png)

## 免安装版

把整个 ZIP 解压到单独的可写目录，再打开 Fourcue.exe。不要直接在压缩包中运行。记录位于程序旁的 UserData，移动时一起带走，删除目录前先导出备份。不要把用过的文件夹发给别人。

## 首次打开与更新

两版均使用 [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)，启动后自动最大化。按 Esc 跳过动画，或在「设置 → 开场动画」关闭。两版数据独立。

更新前请导出备份并关闭程序。识别到支持的旧客户版时，安装器可在原位置更新。RC2 请先保留数据卸载。不要混合覆盖不同版本。保留同版本安装包以便修复。

## 从体验到交卷

点「开始体验」试做每种题型各一道。也可以点「进入首页」，稍后从侧栏返回「四拍初体验」。首次建议戴上耳机，试音并回听试录，再进入模考。

打开「试卷库」，选择一套卷，回到首页点「开始模考」。阅读和听力会按首模块表现分流。写作和口语按界面提示操作。完整模考在交卷后开放复盘，分科练习单独保存。中途离开请先保存，计时可能继续。请勿同时打开多份考试。

## 保存记录和换电脑

在「设置 → 个人数据 → 导出与恢复」选择「导出备份」，保存到程序外。ZIP 含答题、录音、配置及体验进度，未加密，请勿上传到 Issues。换电脑后，在相同入口选择「恢复备份」。只使用自己的四拍备份。

恢复会替换当前记录。程序先校验，再创建保护副本。安装版回退时，请将保护 ZIP 从 `%LOCALAPPDATA%\Fourcue\V3Installed\Client\backups` 复制到其他文件夹再恢复。

## 排查问题

- **没有声音或录音**　检查 Windows 的输出设备、麦克风权限和默认输入设备，再回到设置试录。
- **某套试卷不可用**　进入「设置 → 试卷管理 → 修复内置试卷」，选择同版本原始安装程序。该操作只读取安装包中的资源。不要选择个人备份。
- **需要卸载**　在四拍设置或安装版的 Windows 已安装的应用中选择卸载。默认保留个人数据，选择清除前先导出备份。
