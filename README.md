# Windows 重装工具（甩手掌柜特别版）

一个「点一下就好」的 Windows 重装工具：自动找镜像、自动部署 PE、自动重启装机，装完自动把驱动装回去。面向内部批量装机场景，界面与代码均为独立实现。

> 本仓库只发布**成品与文档**。源码在单独的私有仓库中维护，不对外公开。

---

## 下载

前往 [Releases](../../releases) 下载最新版 `SZG-Reinstall-v2.6.2.zip`，解压后**整个文件夹一起用**：

```
Windows重装工具(甩手掌柜特别版) v2.6.2\
├─ Windows重装工具(甩手掌柜特别版).exe
├─ 使用说明.txt
└─ PE\
   ├─ boot.wim
   └─ boot.sdi
```

`boot.wim` 体积约 215 MB，超过 Git 仓库单文件限制，因此只随 Release 附件提供，不放在仓库目录里。仓库 `bin/` 目录中单独放了 exe，方便直接取用。

---

## 使用方法

1. 把 Windows 安装镜像（ESD/WIM/ISO 中的 `install.esd` 或 `install.wim`）放在任意本地磁盘，或用程序内置的在线下载功能获取；
2. 双击 `Windows重装工具(甩手掌柜特别版).exe`；
3. 程序自动检查镜像和 PE 状态，点「一键重装」；
4. 看一次确认清单（镜像、目标分区、将格式化 C 盘），确认；
5. 程序释放 PE → 写入装机参数 → 写入一次性引导 → 倒计时重启；
6. 重启后自动进 PE，自动分区、展开镜像，完成后自动重启到新系统；
7. 新系统首次开机时自动装回本机原有网卡驱动，进桌面即可上网。

完整图文步骤见 [使用说明.txt](使用说明.txt) 和 [操作演示文档](Windows重装工具v2.6-操作演示.docx)。

---

## 它能做什么

- **一键部署**：把「找镜像 → 做启动盘 → 改 BIOS → 手工分区 → 点下一步」压缩成一次确认。
- **驱动回灌**：重装前备份网卡驱动（可切换为全部第三方驱动），新系统首次开机由 `SetupComplete.cmd` 调用 `pnputil` 自动装回，日志在 `C:\SZG-driver-restore.log`。
- **PE 内自动装机**：PE 入口直接调用安装器并传入完整参数，不依赖会溢出的旧版交互外壳。
- **可离线使用**：装机与驱动回灌都在本机完成，不需要联网。

![主界面](docs/ui1_ready.png)

<table>
<tr>
<td width="50%"><img src="docs/ui2_confirm.png" alt="确认清单"><br><sub>唯一一次确认</sub></td>
<td width="50%"><img src="docs/ui3_deploy.png" alt="部署进度"><br><sub>释放 PE / 写参数 / 写引导</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/ui25_version_sel.png" alt="版本选择"><br><sub>镜像版本选择</sub></td>
<td width="50%"><img src="docs/ui4_countdown.png" alt="倒计时"><br><sub>倒计时重启</sub></td>
</tr>
</table>

---

## 版本历史

见 [CHANGELOG.md](CHANGELOG.md)。当前发布版本：**v2.6.2**（修复 PE 内 `welcome.exe` 在大于 2TB 磁盘上出现的 `Run-time error '6': Overflow`，改为在 PE 入口直接调用安装器）。

---

## 免责声明

- 使用本工具会**格式化系统盘并覆盖现有 Windows 安装**，请务必提前备份个人数据。
- 请在自己的设备上、以自己的责任使用；作者不对数据丢失、系统不可用或硬件兼容性问题负责。
- 镜像版权归各权利人所有，本工具不分发任何 Windows 安装镜像。
