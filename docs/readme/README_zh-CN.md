<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | 打印机耗材追踪器 (Printer Supply Tracker)" width="300" />
</a>

<h1>打印机耗材追踪器 (Printer Supply Tracker)</h1>

<p>专为企业办公室、总务采购与电脑网络管理员打造的打印机耗材自动监控与 Google 表格同步工具</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <strong>简体中文</strong> ·
  <a href="README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/printer-supply-tracker/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/printer-supply-tracker?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本软件为闭源免费软件（Freeware），授权条款请见 [LICENSE](../../LICENSE)。

<p align="center"><img src="../../images/應用程式執行畫面.png" alt="打印机耗材追踪器操作界面" width="640" /></p>

## 主要功能

### 1. 自动扫描多品牌打印机状态 (SNMP 协议)
- 通过局域网以 SNMP 协议自动查询所有网络打印设备。
- 完整获取：设备型号、序列号、放置物理位置、黑白打印总张数、彩色打印总张数、CMYK 各色碳粉剩余百分比。
- **具体支持品牌与型号适配清单**：
  - **Ricoh (理光)**：
    - 彩色机型：全系列商用彩色数码复合机（支持黑白/彩色独立计数与 CMYK 4 色碳粉刻度）
    - 黑白机型：MP 3554、MP 3555、IM 3500、MP 6054、MP 6055、MP 6502、MP 6503、MP 7502、MP 7503
  - **Fuji Xerox / FUJIFILM (富士施乐 / 富士胶片)**：
    - 彩色机型：ApeosPort 系列、DocuCentre 系列彩色复合机
    - 黑白机型：ApeosPort 3060、ApeosPort 3560、DocuCentre 3060
  - **SHARP (夏普)**：
    - 彩色机型：MX 彩色系列、BP 彩色系列数码复合机
    - 黑白机型：MX-M 系列（包含 MX-M365N）、BP-M 系列
- 防卡死设计：若某台设备离线或无响应，自动标注“连接失败”并继续轮询下一台，查询过程绝不挂起中断。

### 2. 自动同步至 Google 表格 (云端集中汇总)
- 轮询完成后，自动将所有设备的计数、碳粉剩余值与时间戳格式化上传至 Google 表格。
- 支持轻量级 Google Apps Script Web App 接口集成，无需在本地配置笨重的 Python 或 Node.js 运行环境。
- 提供完备的上传格式验证，若接口地址错误或权限受限，界面清晰提示精准报错原因，便于快速定位。

### 3. ⏰ 智能排程与开机补登机制 (告别任务计划程序)
- **内置轻量排程引擎**：放弃易受系统休眠干扰的 Windows Task Scheduler，改由程序内部常驻计时，精准唤醒。
- **支持每月多日排程**：可灵活勾选每月固定多个日期执行（如每月 1 号、15 号、25 号）。
- **周末自动提前**：遇周六、周日自动提前至前一个工作日执行。
- **节假日智能识别**：自动比对台湾行政假期日历，遇法定节假日提前至前一个工作日执行。
- **开机自动补查机制**：若排程预定时刻电脑处于关机状态，开机启动后程序会自动检测错过的任务并立即补跑，防止报表开天窗。

### 4. 系统托盘 (System Tray) 常驻与三色状态指示灯
- 最小化至任务栏右下角系统托盘，不占用桌面任务栏空间。
- 实时状态 LED 指示灯：
  -  **蓝灯**：正在执行 SNMP 轮询或向表格上传中
  -  **绿灯**：所有设备连接正常且排程就绪
  -  **红灯**：存在设备连接异常或尚未配置 IP 列表
- 双击托盘图标随时呼出主窗口；右键快捷菜单支持“立即执行”与“安全退出”。

### 5. 手动测试与立即执行
- **测试 SNMP 连接**：即刻探测指定 IP 列表连通性与 SNMP 响应，不会触发云端数据写入。
- **立即执行与上传**：随时手动完整走完一次扫描与云端上传流程，无需苦等排程触发。

### 6. 完整本地审计日志 (Log)
每次查询状态、上传返回、时间记录与网络报错信息均详细持久化于本地日志文件（`PST_Unattended.log`），便于管理员追溯排查。

## 下载与验证

前往 [GitHub Releases](https://github.com/robert820/printer-supply-tracker/releases/latest) 下载最新版本与查看更新记录。

| 文件 | 大小 | VirusTotal |
| --- | --- | --- |
| `PrinterSupplyTracker-v1.0.0.exe` | `12.56 MB` | [VirusTotal](https://www.virustotal.com/gui/file/d419ed9d998cdbb12fdad70a467e36e7e2a5f1c09a81d010f88e2d98b5082ffd) |

<details><summary><strong>SHA-256 哈希值与验证指令</strong></summary>

`d419ed9d998cdbb12fdad70a467e36e7e2a5f1c09a81d010f88e2d98b5082ffd`

```powershell
certutil -hashfile PrinterSupplyTracker-v1.0.0.exe SHA256
```

</details>

## 快速上手

1. **设置目标打印机列表**：进入“目标设备与 SNMP”页面，逐行输入要监控的打印机 IP 地址，并设置 SNMP Community 团体字串（通常默认为 `public`）。
2. **配置 Google 表格同步**：进入“一般设定”页面，粘贴 Google Apps Script Web App 部署地址（以 `https://.../exec` 结尾）并填写目标工作表名称。
3. **连接测试**：点击“测试 SNMP 连接”按钮，验证所有打印设备网络连通与响应正常。
4. **设置执行周期**：进入“执行时间参数”页面，选择每月执行日期与时刻，勾选**周末提前**、**节假日提前**与**开机补查**。
5. **开启开机自启**：在“系统设置”页面开启“开机自动启动”，即可在电脑开机后自动常驻后台无感运行。

## 系统兼容性与需求

- **操作系统**：Windows 11 / 10（64 位已实测可启动）；**不支持 Windows 7 / 8 / 8.1**（依赖 Windows 10/11 系统 DLL：`combase.dll`、`dwrite.dll`、`api-ms-win-core-*`）
- **可执行文件架构**：PE `0x014C`（x86 32 位可执行文件），可在 64 位 Windows 10 / 11 通过 WOW64 正常运行
- **网络环境**：本机需与打印机处于同一局域网 (LAN) 并具备外网访问权限以上传 Google 表格
- **依赖环境**：原生 Rust 编译单文件，无须安装 .NET Framework、VC++ 运行库或 Python

## 软件简介

在企业、学校、办公室或租用复印机管理中，行政总务与 IT 人员每逢月底或固定结算周期，往往面临繁琐的手工流程：
1. **逐台抄表耗时费力**：必须亲自走到每台打印机/复印机前调出计数器菜单，逐一记录黑白与彩色打印张数。
2. **耗材库存猝不及防**：无法实时掌握黑色、青色、品红、黄色（CMYK）碳粉消耗速度，常等到打印机亮红灯停机才紧急采购。
3. **传统任务计划容易漏跑**：使用 Windows 自带的任务计划程序执行脚本时，常因电脑休眠、密码过期、权限不一致或节假日断电而错过排程，导致整期报表数据脱节。

**“打印机耗材追踪器 (Printer Supply Tracker)”** 是一款专为 Windows 平台打造的原生免安装绿色常驻工具。本工具通过标准 SNMP 网络协议定期自动轮询所有网络打印设备，准确读取打印总张数与各色碳粉剩余百分比，并通过 Web API 自动同步写入指定的 **Google 表格 (Google Sheets)**。

内置自研的**智能排程与补登引擎**，能够自动提前至前一个工作日避开周末与公众假日。若开机时检测到错过指定排程时间，程序将立即主动触发“开机补查”，确保报表统计万无一失！

## 常见问题 (FAQ)

<details>
<summary><b>Q1: 这款软件完全免费吗？企业内部可以使用吗？</b></summary>
A: 是的！本软件基于专有免费软件协议（Freeware）发布，完全免费供个人、企业机构及电脑维保服务商在内部或客户现场使用。严禁单独售卖或重新打包捆绑商业付费产品牟利。
</details>

<details>
<summary><b>Q2: 目前具体支持哪些打印机品牌与型号？</b></summary>
A: 本工具核心已针对办公复合机三大主力品牌建立专属 OID 解析规则，具体支持机型涵盖：
- **Ricoh (理光)**：
  - 彩色机型：全系列商用彩色多功能数码复合机（黑白与彩色打印张数、CMYK 四色碳粉剩余量）
  - 黑白机型：MP 3554、MP 3555、IM 3500、MP 6054、MP 6055、MP 6502、MP 6503、MP 7502、MP 7503
- **Fuji Xerox / FUJIFILM (富士施乐 / 富士胶片)**：
  - 彩色机型：ApeosPort 系列、DocuCentre 系列彩色复合机
  - 黑白机型：ApeosPort 3060、ApeosPort 3560、DocuCentre 3060
- **SHARP (夏普)**：
  - 彩色机型：MX 彩色系列、BP 彩色系列数码复合机
  - 黑白机型：MX-M 系列（含 MX-M365N）、BP-M 系列
只要设备开启标准 SNMP 服务，程序即可自动识别机型并提取正确字段数据。
</details>

<details>
<summary><b>Q3: 为什么不直接使用 Windows 任务计划程序？</b></summary>
A: 任务计划程序在系统休眠、用户密码变动时极易静默失败，且无智能补登机制。本软件自带轻量常驻引擎，彻底解决漏报问题。
</details>

## 支持与官方专页

- DEI 3C 官方博客（介绍、教程与更新）：[blog.dei3c.com](https://blog.dei3c.com/2026/10/printer-supplies-tracker.html)
- 下载与更新记录：[GitHub Releases](https://github.com/robert820/printer-supply-tracker/releases/latest)
- 问题反馈与建议：[GitHub Issues](https://github.com/robert820/printer-supply-tracker/issues)

## 授权与第三方声明

- 授权条款：[LICENSE](../../LICENSE)
- 第三方组件授权声明：[THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
