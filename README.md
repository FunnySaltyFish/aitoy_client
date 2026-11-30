# AI Toy Bridge（AIToyBridge）

> **零代码远程 MCP 硬件桥接层：把你手边的蓝牙成人玩具与心率穿戴设备，直接接入 Claude、ChatGPT、Grok、RikkaHub、Cherry Studio 等任意支持 MCP 的 AI 客户端。**
>
> **简体中文** | [English](./README_EN.md) | [官网（中文）](https://aitoy.funnysaltyfish.fun/) | [Official Site (EN)](https://aitoy.funnysaltyfish.top/en) | [兼容设备列表](./SUPPORTED_DEVICES.md) | [帮助中心](https://aitoy.funnysaltyfish.fun/help) | [下载客户端](https://aitoy.funnysaltyfish.fun/download)

[![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Windows-F2A7C0?style=flat-square)](https://aitoy.funnysaltyfish.fun/download)
[![Protocol](https://img.shields.io/badge/Protocol-Remote%20MCP%20(Streamable%20HTTP)-7C3AED?style=flat-square)](https://aitoy.funnysaltyfish.fun/help/setup)
[![Devices](https://img.shields.io/badge/Verified%20Models-140%2B%20across%2030%2B%20Brands-10B981?style=flat-square)](./SUPPORTED_DEVICES.md)
[![Age](https://img.shields.io/badge/Audience-Adults%2018%2B-EF4444?style=flat-square)](#安全隐私与合规说明)

> **关于本仓库**：本仓库是 **AI Toy Bridge** 的官方公开介绍、文档导航、兼容设备清单与问题反馈入口。客户端与服务端源码目前为闭源商业维护，最新版本安装包与在线文档请直接通过下方官方入口获取。本软件仅面向 **18 岁以上成年人**。

---

## 立即下载

| 平台 | 支持能力 | 下载入口 |
| --- | --- | --- |
| **Android** | BLE GATT + **BLE 广播控制**、标准蓝牙心率设备、**端侧录音感知** | [官网下载中心（最新 APK）](https://aitoy.funnysaltyfish.fun/download) |
| **iOS (iPhone / iPad)** | BLE GATT、标准蓝牙心率设备、**Apple Watch 心率联动**、**端侧录音感知** | [App Store 正式版](https://apps.apple.com/cn/app/aitoybridge/id6812974137) · [TestFlight 测试版](https://testflight.apple.com/join/TwHjyqR4) |
| **Windows 桌面端** | BLE GATT、标准蓝牙心率设备 | [官网下载中心（桌面安装包）](https://aitoy.funnysaltyfish.fun/download) |

- **快速上手向导**：[三站上手指南（设备 → 手机 → AI）](https://aitoy.funnysaltyfish.fun/help)
- **MCP 一键配置生成器**：[接入 AI 向导](https://aitoy.funnysaltyfish.fun/help/setup)
- **连接排查**：[在线故障排查向导](https://aitoy.funnysaltyfish.fun/help/fix)

---

## AI Toy Bridge 是什么？

**AI Toy Bridge** 是 AI 客户端与实体蓝牙硬件之间的**协议桥接层（BLE-to-WebSocket 中继 + 远程 MCP Server）**：

1. **手机 / 电脑本地直连蓝牙**：客户端 App 在你自己的 Android、iPhone 或 Windows 设备上直接通过蓝牙（BLE GATT / BLE Advertising 广播）连接硬件。
2. **标准远程 MCP 接入**：你在任意支持远程 MCP（Model Context Protocol）的 AI 工具中粘贴一条专属 MCP 地址，无需写代码、无需部署本地服务。
3. **意图控制 + 多模态反馈**：AI 下发强度、模式、节奏、定时、预设等控制意图，并可按需读取**实时心率（手环/手表/Apple Watch）**与**端侧录音感知（语音转写/笑声/喘息/叹气）**，形成自然流畅的互动体验。

---

## 核心功能亮点

- **广泛的蓝牙协议与品牌适配**：覆盖 **20+ 蓝牙协议族、31 个品牌、142+ 款已验证设备**；Android 端同时支持 **BLE GATT** 与国内主流品牌常用的 **BLE 广播控制**。
- **开箱即用的远程 MCP Server**：标准 Streamable HTTP 协议，一条地址直连 **Claude（网页/App/桌面）、ChatGPT（网页版自定义 MCP）、Grok（文本模式）、Claude Code、Codex、RikkaHub、Cherry Studio、Chatbox、Operit、小手机、Kelivo** 等任意远程 MCP 客户端。
- **心率穿戴设备联动**：支持读取开启标准蓝牙心率广播的运动手环、手表与心率带（如小米手环 9/10/11、华为手环/手表、荣耀手环等），iOS 端另支持配套 **Apple Watch App（watchOS 10+）** 读取实时心率与 HRV 健康摘要。
- **手机端侧录音感知**：支持 64 位 Android 与 iPhone。语音转写（ASR）与声音事件识别完全在手机本机运行，AI 按需读取增量文字与声音状态；可选是否附带临时音频片段或波形图（24 小时自动删除），隐私可控。
- **安全停止永远优先**：连接、扫描、待机、本地手动控制和停止指令**永久免费、不消耗额度**，且停止功能永远不会被余额不足拦截；App 内随时可一键停止或本地接管。

---

## 支持哪些蓝牙玩具与穿戴设备？

当前已通过实机验证 **31 个品牌、142 款型号**，涵盖国内外主流品牌（完整清单见 [SUPPORTED_DEVICES.md](./SUPPORTED_DEVICES.md) 或 [在线实时检索页](https://aitoy.funnysaltyfish.fun/device-compatibility)）：

- **国内主流品牌**：[谜姬/安可尼（Ankni）](https://aitoy.funnysaltyfish.fun/device-compatibility/brand/%E8%B0%9C%E5%A7%AC-%E5%AE%89%E5%8F%AF%E5%B0%BC)、[礼物猫](https://aitoy.funnysaltyfish.fun/device-compatibility/brand/%E7%A4%BC%E7%89%A9%E7%8C%AB)、[小怪兽（Monster Pub）](https://aitoy.funnysaltyfish.fun/device-compatibility/brand/%E5%B0%8F%E6%80%AA%E5%85%BD)、[加乐谷（GALAKU）](https://aitoy.funnysaltyfish.fun/device-compatibility/brand/%E5%8A%A0%E4%B9%90%E8%B0%B7)、[KissToy](https://aitoy.funnysaltyfish.fun/device-compatibility/brand/kisstoy)、[司沃康（SVAKOM）](https://aitoy.funnysaltyfish.fun/device-compatibility/brand/%E5%8F%B8%E6%B2%83%E5%BA%B7)、暮瑟、久爱、羞羞哒、大人糖、雷霆暴风、大人玩物、甜爱路、涩井、啵啵贝、魅语 / 醉清风生态等。
- **国际与通用品牌**：[We-Vibe](https://aitoy.funnysaltyfish.fun/device-compatibility/brand/we-vibe)、[Cachito](https://aitoy.funnysaltyfish.fun/device-compatibility/brand/cachito)、Lovense 等主流协议族。
- **心率穿戴设备**：小米手环 9/9 Pro/10/10 Pro/11、红米 Watch 5、华为手环 9 / WATCH 6 / WATCH D / Fit 4、荣耀手环 11 / 11 Pro、Vivo WATCH GT、Apple Watch（watchOS 10+）以及所有支持标准蓝牙“心率广播”的设备。
- **机器可读清单**：[supported-devices.json](./supported-devices.json) · [实时 API](https://aitoy.funnysaltyfish.fun/api/device-compatibility)

> 你的设备不在列表里？建议先安装 App 直接尝试扫描连接（同协议族设备常可直接控制）；如果仍无法控制，欢迎[提交设备适配申请 Issue](https://github.com/FunnySaltyFish/aitoy_client/issues/new?template=device-request.yml)。

---

## 三步快速接入 AI（MCP 配置示例）

1. **连接设备**：安装并打开 AI Toy Bridge，允许蓝牙权限，在「设备 → 添加设备」中连上你的蓝牙设备并测试控制。
2. **保持在线**：保存设备后，App 自动进入「AI 在线」状态，复制应用内提供的个人 `userToken`。
3. **粘贴 MCP 配置**：将以下配置添加到你的 MCP 客户端（或直接使用 [在线接入向导](https://aitoy.funnysaltyfish.fun/help/setup) 按软件一键生成）：

```json
{
  "mcpServers": {
    "ai-toy-bridge": {
      "url": "https://aitoy.funnysaltyfish.fun/mcp",
      "headers": {
        "X-User-Token": "替换为你的_USER_TOKEN"
      }
    }
  }
}
```

- **海外 / 英文站节点**：将域名换为 `https://aitoy.funnysaltyfish.top/mcp`。
- **仅支持填单个 URL（无法填 Header）的客户端**：使用 `https://aitoy.funnysaltyfish.fun/mcp?x-user-token=你的_USER_TOKEN`。
- **兼容路径**：
  - `/mcp_json`：适用于连接后工具列表显示为 0 的客户端
  - `/mcp_device`：使用中性 `device_*` 工具命名（适合对敏感词较严格的客户端）
  - `/mcp_device_json`：同时启用以上两项

更多客户端配置示例见 [`examples/`](./examples/)。

---

## 与 Buttplug.io / Intiface Central 的区别

很多用户会对比 **AI Toy Bridge** 与开源的 **Buttplug.io / Intiface Central**，两者的定位有明显差异：

| 对比维度 | AI Toy Bridge | Buttplug.io / Intiface Central |
| --- | --- | --- |
| **核心定位** | 面向普通用户的**移动端直连 + 开箱即用远程 MCP** | 偏桌面端/开发者的底层硬件抽象与驱动框架 |
| **接入 AI 门槛** | 零代码，复制一条 MCP 地址粘进 Claude / ChatGPT / RikkaHub 即可 | 通常需要额外安装第三方 MCP 桥接程序或自行编写脚本 |
| **移动端与广播协议** | Android / iOS 原生 App；Android 原生支持大量国内品牌依赖的 **BLE 广播控制协议** | 以桌面端 GATT/Intiface 协议为主，移动端与国内广播型设备覆盖较弱 |
| **多模态感知** | 原生集成蓝牙心率手环、Apple Watch 心率与手机端侧录音感知 | 不内置心率与端侧语音/声音感知 |
| **异地 / 跨设备对话** | 手机连设备、电脑或另一部手机和 AI 对话，天然支持中继 | 偏局域网/本机 WebSocket 连接 |

---

## 常见问题（FAQ）

**Q：AI Toy Bridge 自带 AI 聊天吗？**
不自带。AI Toy Bridge 专注于把你的蓝牙设备安全可靠地桥接到外部 AI 客户端，你可以自由使用 Claude、ChatGPT、Grok、RikkaHub、Cherry Studio、Chatbox、Cursor 等任何支持 MCP 的软件。

**Q：收费模式是什么？手动控制或停止收费吗？**
每个账号**每月自带 40 分钟免费 AI 控制时长**。连接、扫描、待机、本地手动控制和停止指令**永久免费、不消耗额度**；超出免费额度后可按需购买月度会员或 180 天有效的加量包。

**Q：会上传我的聊天内容吗？**
不会。服务端不保存对话内容，不做广告画像；仅在需要排查硬件连接问题时记录必要的连接诊断信息。设备只连接在你自己的手机或电脑上。

**Q：Android、iOS 和 Windows 端有什么区别？**
三端都支持标准 BLE GATT 玩具和标准蓝牙心率设备。需要发送 BLE 广播帧的**广播型设备**请优先使用 Android 端；**Apple Watch** 心率联动需使用 iOS 端。

**Q：适合大模型或 Agent 自动检索的文档入口在哪里？**
请访问 [`https://aitoy.funnysaltyfish.fun/llms.txt`](https://aitoy.funnysaltyfish.fun/llms.txt) 或包含全量型号清单的 [`https://aitoy.funnysaltyfish.fun/llms-full.txt`](https://aitoy.funnysaltyfish.fun/llms-full.txt)。

---

## 安全、隐私与合规说明

- 仅面向 **18 岁以上成年人** 使用。
- 心率与健康摘要仅用于互动节奏参考与设备状态展示，**不用于任何医疗诊断或治疗用途**。
- [隐私政策](https://aitoy.funnysaltyfish.fun/privacy) · [用户协议](https://aitoy.funnysaltyfish.fun/user_agreement)

---

## 社区与反馈

- **在线帮助中心**：[https://aitoy.funnysaltyfish.fun/help](https://aitoy.funnysaltyfish.fun/help)
- **QQ 交流二群**：[点击加群（群号 1045268533）](https://qm.qq.com/q/e6AP8wU2k0)
- **Discord 国际社区（18+）**：[https://discord.gg/BuSap3Pa9](https://discord.gg/BuSap3Pa9)
- **设备适配申请 / 问题反馈**：直接在本仓库提交 [GitHub Issue](https://github.com/FunnySaltyFish/aitoy_client/issues)
