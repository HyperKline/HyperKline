# HyperKline

> A cross-platform GPU-accelerated desktop client for Hyperliquid perpetual futures — **Full-Stack Rust**.
>
> 跨平台 GPU 加速桌面客户端，专为 Hyperliquid U本位永续合约打造 —— **全栈 Rust**。

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/Rust-2024-orange.svg)](https://www.rust-lang.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-brightgreen.svg)]()

## Why HyperKline? | 为什么选择 HyperKline？

**HyperKline** is a **100% Rust** native desktop trading client purpose-built for [Hyperliquid](https://hyperliquid.xyz) USDC-margined perpetual futures.

No Electron. No JavaScript. No WebView. Everything — from GPU-rendered K-line charts to WebSocket data streams to the UI framework itself — is written in **pure Rust**.

**HyperKline** 是**全栈 Rust** 打造的原生桌面交易客户端，专为 [Hyperliquid](https://hyperliquid.xyz) U本位永续合约设计。

无 Electron、无 JavaScript、无 WebView。从 GPU 渲染的 K 线图表，到 WebSocket 实时数据流，再到 UI 框架本身 —— 一切皆由**纯 Rust** 驱动。

## Highlights | 核心亮点

- 🦀 **Full-Stack Rust | 全栈 Rust** — UI, networking, data processing, rendering — all Rust, zero foreign language dependencies | UI、网络、数据处理、渲染全部 Rust 实现，零跨语言依赖
- 🚀 **GPU-Accelerated Rendering | GPU 加速渲染** — K-line charts rendered directly on the GPU via GPUI, 120fps+ | K 线图表通过 GPUI 直接 GPU 渲染，120fps+
- ⚡ **Zero-Overhead Performance | 零开销性能** — No garbage collection, no runtime, no interpreter — just native machine code | 无 GC、无运行时、无解释器，直接编译为原生机器码
- 🖥️ **Cross-Platform | 跨平台** — Single codebase, native binaries for Windows, macOS, and Linux | 一套代码，原生支持 Windows、macOS、Linux
- 📊 **Hyperliquid Focused | 聚焦 Hyperliquid** — Purpose-built for Hyperliquid perpetual futures | 专为 Hyperliquid 永续合约设计

## Tech Stack | 技术栈

| Layer 层级 | Technology 技术 | Language 语言 |
|------------|-----------------|---------------|
| UI Framework 框架 | **GPUI** (GPU-accelerated) | 🦀 Rust |
| Rendering 渲染 | Metal (macOS) / Vulkan (Linux) / D3D (Windows) | 🦀 Rust |
| Networking 网络 | WebSocket + REST | 🦀 Rust |
| Data Processing 数据处理 | K-line aggregation, order book | 🦀 Rust |
| Build System 构建 | Cargo | 🦀 Rust |

> **100% Rust from top to bottom. | 从上到下，100% Rust。**

## Roadmap | 路线图

- [ ] Real-time K-line charting with GPU rendering | 实时 GPU 渲染 K 线图表
- [ ] Order book depth visualization | 订单簿深度可视化
- [ ] Trade execution interface | 交易执行界面
- [ ] Position & PnL management | 仓位与盈亏管理
- [ ] Multi-timeframe analysis | 多时间周期分析
- [ ] Multi-exchange support | 多交易所支持

## Build from Source | 从源码构建

```bash
# Prerequisites: Rust toolchain (latest stable)
# 前置条件：Rust 工具链（最新稳定版）
git clone https://github.com/HyperKline/HyperKline.git
cd HyperKline
cargo build --release
```

## License | 开源协议

[Apache-2.0](LICENSE) — Copyright © 2026 HyperKline

## Links | 链接

- 🌐 **Website 官网**: [hyperkline.xyz](https://hyperkline.xyz)
- 📦 **GitHub**: [github.com/HyperKline/HyperKline](https://github.com/HyperKline/HyperKline)
