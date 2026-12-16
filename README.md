<p align="center">
  <img src="images/logo.png" width="84" alt="JaxLink">
</p>
<h1 align="center">JaxLink</h1>
<p align="center">Remote desktops, SSH terminals and file transfers from one Windows client.</p>
<p align="center">
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a>
</p>
<p align="center">
  <a href="https://github.com/ChangxinYe/JaxLink/releases/latest/download/JaxLink-Setup-x64.exe"><img src="images/download.svg" width="286" alt="Download for Windows x64 (.exe)"></a>
</p>
<p align="center">
  <a href="https://github.com/ChangxinYe/JaxLink/releases/latest">Release notes</a> ·
  <a href="docs/quick-start.md">Quick start</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/ChangxinYe/JaxLink/issues/new/choose">Feedback</a>
</p>

JaxLink remembers how to reach each server. Pick an Ubuntu host and open its desktop without typing a port-forwarding command. Pick a Windows PC and use direct RDP or an SSH tunnel. Open a terminal or transfer files using the same profile.

![JaxLink server manager with a sample Ubuntu host and a Windows PC](images/servers.png)

## Get started

**Preview 0.1.1** · Windows x64 · Simplified Chinese interface · No JaxLink account required

1. Download [**JaxLink-Setup-x64.exe**](https://github.com/ChangxinYe/JaxLink/releases/latest/download/JaxLink-Setup-x64.exe) directly.
2. Run the installer, review the license and privacy notice, and follow the prompts. Open **JaxLink** from the Start menu.
3. Select **添加服务器** (Add server), save a profile and click **检测连接** (Test connection). The [illustrated guide](docs/quick-start.md) maps the Chinese controls to English.

**Upgrading from 0.1.0?** Finish any transfers and exit JaxLink. Run the installer, check both versions and click **立即更新** (Update now). Your profiles and saved credentials stay on this PC.

| What you want to do | What the remote machine needs |
| --- | --- |
| Open a Linux desktop | SSH forwarding, a desktop environment and xrdp. On Ubuntu, review the proposed setup before applying changes. |
| Open a Windows desktop | Remote Desktop enabled and reachable directly or through an SSH tunnel. |
| Browse files or open a shell | SSH access, plus SFTP for file transfers. No graphical desktop required. |

## Transfer files

Browse local and remote folders side by side. Queue uploads or downloads, pause a task and retry failed transfers. Remote items moved to the recovery area can be restored from their original directory.

![SFTP file manager showing an upload in progress and a queued download](images/transfer.png)

Use **服务器直传** (Direct transfer) to copy files between two folders on the same Linux server or between two Linux servers that can reach each other. File contents stay off your PC. [Check the requirements](docs/quick-start.md#direct-transfer).

## Profiles and privacy

- Profiles are stored locally. Saved SSH passwords use Windows Credential Manager.
- Move profiles to a new PC with an encrypted `.jaxlink` backup. It excludes passwords and trusted host keys.
- **关于 JaxLink** (About) lets you manually check for updates and preview a diagnostic report before saving it. Do not post credentials, profile files or real server details in [public issues](https://github.com/ChangxinYe/JaxLink/issues).

This repository hosts documentation, feedback and binary releases. JaxLink is proprietary. See the agreement and third-party notices in the distribution for applicable terms. Screenshots show the Windows client with sample data.
