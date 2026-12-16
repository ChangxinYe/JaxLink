[Home](../README.md) · [简体中文](quick-start.zh-CN.md)

# JaxLink quick start

Download and run `JaxLink-Setup-x64.exe` from [Releases](https://github.com/ChangxinYe/JaxLink/releases). Review the license and privacy notice, install for your Windows user account and open JaxLink from the Start menu. Only connect to devices you have permission to manage. The current client uses Simplified Chinese.

To upgrade, finish transfers, exit JaxLink and run the new installer. Check the installed and target versions, then choose **立即更新** (Update now). If the versions match, the button reads **重新安装** (Reinstall). Open **关于 JaxLink → 本次更新** (About → What's new) to review the changes.

Upgrading or uninstalling through Windows Settings leaves local profiles and saved credentials intact. See **关于 JaxLink → 隐私说明** (About → Privacy) for cleanup instructions.

## Connect to Ubuntu

Suppose you normally use `ssh -p 2222 demo@lab.example.org`. Replace these sample values with your own.

1. Choose **添加服务器** (Add server) and Linux / Ubuntu. Paste the SSH command under **粘贴 SSH 信息，自动识别**, then choose **自动识别并填写** (Fill from command). Keep passwords out of the clipboard.
2. Check the address (`lab.example.org`), SSH port (`2222`) and user (`demo`). For port mapping, use the external SSH port reachable from your PC. If xrdp runs on the SSH host, its RDP target is typically `127.0.0.1:3389`.
3. Save, select the server and choose **检测连接** (Test connection). Verify the host fingerprint with the administrator through a trusted channel. Stop if it does not match.
4. Choose **连接桌面** (Connect desktop). Sign in separately in the Remote Desktop window. JaxLink does not pass the SSH password to the desktop login screen.

![Connection and setup controls](../images/servers.png)

**Missing components?** The connection test is read-only. **一键准备** (Prepare Ubuntu) can install packages, start services or change session settings. Review the plan and obtain authorization before confirming. File transfers do not require a desktop.

**Disconnecting:** Close the desktop window and select **断开 / 取消** to release the SSH tunnel. Disconnecting does not sign you out. To reload desktop settings, save your work and sign out on the remote desktop first.

## Connect to Windows

- **Direct RDP:** If the remote PC accepts RDP and is reachable, choose Windows and **直接 RDP**. Enter its address and RDP port. SSH is optional. Sign in and disconnect in the Windows Remote Desktop client.
- **SSH tunnel:** Choose **通过 SSH 隧道**. Supply the SSH endpoint and username, plus the RDP target as seen from the server. SSH must allow forwarding. JaxLink does not enable Windows services for you.
- **Shell and files:** These require SSH settings even for a direct RDP profile. **SSH 终端** opens the system SSH client, which can ask for credentials and fingerprint verification separately.

## Move files

Choose **文件传输** (File transfer). The left pane is local; the right pane is remote. Open the destination folder, then select files or folders on the other side. Choose **上传选中项** (Upload) or **下载选中项** (Download). Use **暂停** (Pause), **继续** (Resume), **取消任务** (Cancel) or **重试** (Retry) in the queue. Closing the transfer window cancels unfinished jobs.

Double-click a yellow folder to open it. Double-click `..` at the top of the list to go up one level. This row stays out of transfers and deletions, even when you select all.

![SFTP browser with the transfer queue](../images/transfer.png)

Remote items moved using **删除（可还原）** still occupy space. Open **回收区** (Recovery area) in the original directory to restore them. Resolve any name conflicts first.

## Direct transfer

Choose **服务器直传** (Direct transfer). Each Linux host needs SSH, SFTP, permission to run commands and Python 3.8+ with SSL support.

- **One server.** Select the same profile in both panes and connect each side. Open different folders. JaxLink copies on the server using the same SSH account, without opening a transfer port. A folder cannot be copied into itself or any of its subfolders.
- **Two servers.** Connect one host in each pane. Check the receiving host and temporary listening port. The sender must be able to reach that port directly, even if your PC can connect to both hosts. JaxLink does not fall back to routing files through your PC.

Select the source items, click the arrow pointing toward the destination and confirm the paths. JaxLink keeps the originals and stops on a name conflict. Use the queue to pause, resume or cancel a copy.

## Backups and feedback

Choose **导出配置** (Export profiles) and keep the backup password safe. On the new PC, select **导入配置** (Import profiles) and open the encrypted `.jaxlink` file. Duplicate connections are skipped. Passwords, trusted host keys and setup records are not transferred.

For help, check **关于 JaxLink** (About) for the version and diagnostic preview, then [report a problem](https://github.com/ChangxinYe/JaxLink/issues/new/choose). Reports are public. Never include secrets, raw connection commands or screenshots with real addresses.
