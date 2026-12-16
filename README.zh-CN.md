<p align="center">
  <img src="images/logo.png" width="84" alt="JaxLink">
</p>
<h1 align="center">JaxLink</h1>
<p align="center">在 Windows 上连接远程桌面、打开 SSH 终端、管理服务器文件。</p>
<p align="center">
  <a href="README.md">English</a> · <b>简体中文</b>
</p>
<p align="center">
  <a href="https://github.com/ChangxinYe/JaxLink/releases/latest/download/JaxLink-Setup-x64.exe"><img src="images/download.zh-CN.svg" width="286" alt="下载 Windows x64 版 (.exe)"></a>
</p>
<p align="center">
  <a href="https://github.com/ChangxinYe/JaxLink/releases/latest">版本说明</a> ·
  <a href="docs/quick-start.zh-CN.md">快速上手</a> ·
  <a href="CHANGELOG.md">更新日志</a> ·
  <a href="https://github.com/ChangxinYe/JaxLink/issues/new/choose">反馈问题</a>
</p>

把常用服务器保存到 JaxLink，下次选择服务器就能连接。访问 Ubuntu 桌面时，JaxLink 会自动建立 SSH 隧道，不必每次输入端口转发命令。连接 Windows 可以直接使用 RDP，也可以通过 SSH 隧道。终端和文件传输共用同一份服务器配置。

![服务器管理界面，示例包含 Ubuntu 和 Windows 设备](images/servers.png)

## 第一次使用

**0.1.1 测试版** · Windows x64 · 简体中文界面 · 无需注册

1. 直接下载 [**JaxLink-Setup-x64.exe**](https://github.com/ChangxinYe/JaxLink/releases/latest/download/JaxLink-Setup-x64.exe)。普通用户只需下载这个文件。
2. 双击安装程序，阅读许可协议与隐私说明，按照向导安装。从开始菜单打开 **JaxLink**。
3. 点击「添加服务器」，保存后点击「检测连接」。不知道端口怎么填？查看[图文指南](docs/quick-start.zh-CN.md)。

**从 0.1.0 升级？** 完成传输并退出 JaxLink，运行新版安装程序，核对当前版本和目标版本后点击「立即更新」。本机配置和已保存的凭据都会保留。

| 你想做什么 | 远端需要准备什么 |
| --- | --- |
| 打开 Linux 桌面 | SSH 允许转发，已安装桌面环境和 xrdp。Ubuntu 缺少组件时可先查看「一键准备」方案。 |
| 打开 Windows 桌面 | 目标已启用远程桌面，且能够直连或通过 SSH 隧道访问。 |
| 传文件或打开终端 | 需要 SSH；传文件还需要 SFTP。无需安装图形桌面。 |

## 文件传输

左侧浏览本机文件，右侧浏览服务器文件。可同时加入多项任务，查看进度和剩余时间，暂停、继续或重试。通过 JaxLink 移到回收区的远端文件，可以回到原目录还原。

![双栏文件管理和传输队列，包含传输中、排队中和已完成的任务](images/transfer.png)

「服务器直传」支持在**同一台 Linux 服务器的两个目录间复制**，也支持在两台网络互通的 Linux 服务器之间直传。文件内容无需经过 Windows 电脑。使用前请确认[直传条件](docs/quick-start.zh-CN.md#服务器直传)。

## 配置与隐私

- 服务器配置保存在本机。勾选记住 SSH 密码后，密码由 Windows 凭据管理器保存。
- 换电脑时可以导出加密的 `.jaxlink` 文件。备份不含密码和已信任的主机指纹。
- 在「关于 JaxLink」中可手动检查更新、预览并导出诊断报告。提交[公开反馈](https://github.com/ChangxinYe/JaxLink/issues)前，请移除账号、真实地址和其他敏感信息，切勿上传配置文件。

本仓库用于文档、反馈及二进制软件发布，不包含客户端源码。JaxLink 为专有软件，使用条款和第三方许可声明见发行包。上述截图使用演示数据。
