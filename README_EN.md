# AI Toy Bridge (AIToyBridge)

> **Zero-code remote MCP server & Bluetooth controller connecting your BLE adult toys and heart-rate wearables to Claude, ChatGPT, Grok, Cursor, Cherry Studio, RikkaHub, or any MCP-compatible AI client.**
>
> [简体中文](./README.md) | **English** | [Official Website](https://aitoy.funnysaltyfish.top/en) | [Supported Devices](./SUPPORTED_DEVICES_EN.md) | [Help Center](https://aitoy.funnysaltyfish.top/help?locale=en) | [Download App](https://aitoy.funnysaltyfish.top/download?locale=en)

[![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Windows-F2A7C0?style=flat-square)](https://aitoy.funnysaltyfish.top/download?locale=en)
[![Protocol](https://img.shields.io/badge/Protocol-Remote%20MCP%20(Streamable%20HTTP)-7C3AED?style=flat-square)](https://aitoy.funnysaltyfish.top/help/setup?locale=en)
[![Devices](https://img.shields.io/badge/Verified%20Models-140%2B%20across%2030%2B%20Brands-10B981?style=flat-square)](./SUPPORTED_DEVICES_EN.md)
[![Age](https://img.shields.io/badge/Audience-Adults%2018%2B-EF4444?style=flat-square)](#safety-privacy--compliance)

> **About this repository**: This repository serves as the official public overview, documentation hub, supported hardware catalog, MCP configuration reference, and issue tracker for **AI Toy Bridge**. The client and server applications are maintained as closed-source commercial software. Intended for **adults aged 18 and over**.

---

## Download

| Platform | Capabilities | Download |
| --- | --- | --- |
| **Android** | BLE GATT + **BLE advertising control**, standard Bluetooth heart-rate wearables, **on-device audio perception** | [Official Download Center (APK)](https://aitoy.funnysaltyfish.top/download?locale=en) |
| **iOS (iPhone / iPad)** | BLE GATT, standard Bluetooth heart-rate wearables, **Apple Watch heart-rate sync**, **on-device audio perception** | [App Store](https://apps.apple.com/app/aitoybridge/id6812974137) · [TestFlight Beta](https://testflight.apple.com/join/TwHjyqR4) |
| **Windows** | BLE GATT, standard Bluetooth heart-rate wearables | [Official Download Center](https://aitoy.funnysaltyfish.top/download?locale=en) |

- **Step-by-step guide**: [Help Center](https://aitoy.funnysaltyfish.top/help?locale=en)
- **One-click MCP config generator**: [MCP Setup Wizard](https://aitoy.funnysaltyfish.top/help/setup?locale=en)
- **Diagnostics**: [Troubleshooting Wizard](https://aitoy.funnysaltyfish.top/help/fix?locale=en)

---

## What Is AI Toy Bridge?

**AI Toy Bridge** is a mobile-first **BLE-to-WebSocket relay + Remote MCP (Model Context Protocol) Server**:

1. **Local-first Bluetooth execution**: The app pairs directly with your Bluetooth hardware on your own Android phone, iPhone, or Windows PC.
2. **Zero-code remote MCP integration**: Paste your personal Streamable HTTP MCP URL into Claude, ChatGPT, Grok, Claude Code, Codex, Cursor, Cherry Studio, Chatbox, RikkaHub, or any remote MCP client.
3. **Interactive control + real-time sensor feedback**: The AI sends control intents (intensity, patterns, timed routines, saved presets) and can read live **heart-rate updates** (fitness bands, smartwatches, chest straps, Apple Watch) and optional **on-device audio perception** (local speech transcription & sound events).

---

## Key Features

- **140+ Verified Models across 30+ Brands**: Supports 20+ BLE protocol families, including both standard **BLE GATT** and **BLE advertising-only** toys (on Android).
- **Works with Any Remote MCP Client**: Standard Streamable HTTP MCP at `https://aitoy.funnysaltyfish.top/mcp` with compatibility routes (`/mcp_json`, `/mcp_device`, `/mcp_device_json`) for strict or quirky clients.
- **Heart-Rate Wearable Integration**: Reads live heart rate from standard Bluetooth Heart Rate Service bands/watches/straps (Mi Band 9/10/11, Huawei, Garmin/Polar straps, etc.) plus **Apple Watch (watchOS 10+)** via the companion Watch app on iOS.
- **On-Device Audio Perception**: Runs locally on 64-bit Android and iPhone to provide speech transcription and sound-event updates (e.g., laughter, breathing, sighs) on demand. Optional temporary media links auto-expire after 24 hours.
- **Always-Free Safety Stop & Manual Control**: Pairing, scanning, idle time, local manual control, and emergency stop never consume quota and are never blocked by an empty balance.

---

## Supported Hardware

Over **31 brands and 142 verified Bluetooth toy models** are confirmed (see [SUPPORTED_DEVICES_EN.md](./SUPPORTED_DEVICES_EN.md) or the [live compatibility page](https://aitoy.funnysaltyfish.top/device-compatibility?locale=en)):

- **Popular Brands**: [We-Vibe](https://aitoy.funnysaltyfish.top/device-compatibility/brand/we-vibe?locale=en), [SVAKOM](https://aitoy.funnysaltyfish.top/device-compatibility/brand/svakom?locale=en), [KissToy](https://aitoy.funnysaltyfish.top/device-compatibility/brand/kisstoy?locale=en), [Monster Pub](https://aitoy.funnysaltyfish.top/device-compatibility/brand/monster-pub?locale=en), [GALAKU](https://aitoy.funnysaltyfish.top/device-compatibility/brand/galaku?locale=en), [Cachito](https://aitoy.funnysaltyfish.top/device-compatibility/brand/cachito?locale=en), [BeYourLover](https://aitoy.funnysaltyfish.top/device-compatibility/brand/beyourlover?locale=en), [MizzZee / Ankni](https://aitoy.funnysaltyfish.top/device-compatibility/brand/mizzzee-ankni?locale=en), Lovense-compatible protocols, and many more.
- **Heart-Rate Wearables**: Mi Band 9/10/11, Huawei Band / Watch, Honor Band, Apple Watch (watchOS 10+), and any wearable broadcasting standard Bluetooth Heart Rate.
- **Machine-Readable Data**: [supported-devices.json](./supported-devices.json) · [Live JSON API](https://aitoy.funnysaltyfish.top/api/device-compatibility?locale=en)

---

## Quick Start (MCP Configuration)

1. Install **AI Toy Bridge** on Android, iOS, or Windows and pair your Bluetooth device inside the app.
2. Confirm the app shows **AI online** and copy your personal `userToken`.
3. Add the remote MCP server to your AI client (or use the [Setup Wizard](https://aitoy.funnysaltyfish.top/help/setup?locale=en)):

```json
{
  "mcpServers": {
    "ai-toy-bridge": {
      "url": "https://aitoy.funnysaltyfish.top/mcp",
      "headers": {
        "X-User-Token": "YOUR_USER_TOKEN"
      }
    }
  }
}
```

- **URL-only clients (no custom headers)**: `https://aitoy.funnysaltyfish.top/mcp?x-user-token=YOUR_USER_TOKEN`
- **Compatibility endpoints**:
  - `/mcp_json` — for clients that show 0 tools on SSE responses
  - `/mcp_device` — neutral `device_*` tool naming
  - `/mcp_device_json` — both combined

See [`examples/`](./examples/) for ready-to-paste client configs.

---

## How It Compares to Buttplug.io / Intiface Central

| Feature | AI Toy Bridge | Buttplug.io / Intiface Central |
| --- | --- | --- |
| **Primary Focus** | Mobile-first, zero-code **remote MCP** for AI clients | PC-centric low-level device bridge & developer library |
| **LLM / AI Setup** | Paste one remote MCP URL into Claude, ChatGPT, Grok, Cursor, etc. | Requires extra third-party MCP wrappers or custom scripting |
| **BLE Advertising Toys** | Native Android support for broadcast-only Bluetooth protocols | Primarily GATT/desktop-focused |
| **Heart Rate & Audio** | Built-in BLE heart-rate wearables, Apple Watch, and on-device audio perception | Not built in |
| **Cross-Device Relay** | Pair on your phone, chat with AI from any browser, phone, or desktop | Mostly local WebSocket workflows |

---

## FAQ

- **Does AI Toy Bridge include a built-in AI chatbot?** No. It connects your Bluetooth devices to whichever MCP-capable AI client you already use.
- **What is the free tier?** Every account includes **40 free minutes of AI control per month**. Pairing, scanning, idle time, manual control, and stopping are always free.
- **Are conversations stored?** No. Conversations are never stored on the server and no ad profiling is performed.
- **Where can LLMs/agents fetch structured docs?** See [`https://aitoy.funnysaltyfish.top/llms.txt`](https://aitoy.funnysaltyfish.top/llms.txt) and [`https://aitoy.funnysaltyfish.top/llms-full.txt`](https://aitoy.funnysaltyfish.top/llms-full.txt).

---

## Safety, Privacy & Compliance

- Intended strictly for **adults aged 18+**.
- Heart-rate data is for interactive pacing and status display only — **not for medical diagnosis or treatment**.
- [Privacy Policy](https://aitoy.funnysaltyfish.top/privacy?locale=en) · [User Agreement](https://aitoy.funnysaltyfish.top/user_agreement?locale=en)

---

## Community & Support

- **Help Center**: [https://aitoy.funnysaltyfish.top/help?locale=en](https://aitoy.funnysaltyfish.top/help?locale=en)
- **Discord (18+)**: [https://discord.gg/BuSap3Pa9](https://discord.gg/BuSap3Pa9)
- **Device Requests & Issues**: [Open an Issue](https://github.com/FunnySaltyFish/aitoy_client/issues)
