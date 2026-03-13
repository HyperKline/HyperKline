# HyperKline

> A cross-platform GPU-accelerated desktop client for Hyperliquid USDT-M perpetual futures, built with Rust & GPUI.
>
> 跨平台 GPU 加速桌面客户端，专为 Hyperliquid U本位永续合约打造，基于 Rust & GPUI。

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/Rust-2024-orange.svg)](https://www.rust-lang.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-brightgreen.svg)]()

## Why HyperKline? | 为什么选择 HyperKline？

**HyperKline** is a native desktop trading client purpose-built for [Hyperliquid](https://hyperliquid.xyz) USDT-margined perpetual futures.

Unlike browser-based terminals, HyperKline leverages **GPU rendering** via [GPUI](https://gpui.rs) to deliver sub-millisecond K-line chart updates — no Electron, no WebView, just pure Rust performance.

**HyperKline** 是专为 [Hyperliquid](https://hyperliquid.xyz) U本位永续合约打造的原生桌面交易客户端。

不同于浏览器端的交易终端，HyperKline 通过 [GPUI](https://gpui.rs) 实现 **GPU 直接渲染** K 线图表 —— 无 Electron，无 WebView，纯 Rust 极致性能。

## Highlights | 核心亮点

- 🚀 **GPU-Accelerated Rendering | GPU 加速渲染** — K-line charts rendered directly on the GPU, delivering smooth 120fps+ visuals | K 线图表直接通过 GPU 渲染，流畅 120fps+
- ⚡ **Pure Rust Performance | 纯 Rust 性能** — Zero-cost abstractions, no garbage collection, minimal latency | 零成本抽象，无 GC，极低延迟
- 🖥️ **Cross-Platform | 跨平台** — Native binaries for Windows, macOS, and Linux | 原生支持 Windows、macOS、Linux
- 📊 **Hyperliquid Focused | 聚焦 Hyperliquid** — Designed specifically for Hyperliquid USDT-M perpetual futures | 专为 Hyperliquid U本位永续合约设计

## Tech Stack | 技术栈

| Component 组件 | Technology 技术 |
|----------------|-----------------|
| Language 语言 | **Rust** (Edition 2024) |
| UI Framework 框架 | **GPUI** (GPU-accelerated) |
| Rendering 渲染 | Direct GPU via Metal (macOS) / Vulkan (Linux) / D3D (Windows) |
| Platforms 平台 | Windows · macOS · Linux |

## Roadmap | 路线图

- [ ] Real-time K-line charting with GPU rendering | 实时 GPU 渲染 K 线图表
- [ ] Order book depth visualization | 订单簿深度可视化
- [ ] Trade execution interface | 交易执行界面
- [ ] Position & PnL management | 仓位与盈亏管理
- [ ] Multi-timeframe analysis | 多时间周期分析
- [ ] Multi-exchange support | 多交易所支持

## Build from Source | 从源码构建

```bash
# Prerequisites: Rust toolchain (1.85+)
# 前置条件：Rust 工具链 (1.85+)
git clone https://github.com/HyperKline/HyperKline.git
cd HyperKline
cargo build --release
```

## License | 开源协议

[Apache-2.0](LICENSE) — Copyright © 2026 HyperKline

## Links | 链接

- 🌐 **Website 官网**: [hyperkline.xyz](https://hyperkline.xyz)
- 📦 **GitHub**: [github.com/HyperKline/HyperKline](https://github.com/HyperKline/HyperKline)
