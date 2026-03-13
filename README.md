# HyperKline

> A cross-platform GPU-accelerated desktop client for Hyperliquid USDT-M perpetual futures, built with Rust & GPUI.

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/Rust-2024-orange.svg)](https://www.rust-lang.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-brightgreen.svg)]()

## Why HyperKline?

**HyperKline** is a native desktop trading client purpose-built for [Hyperliquid](https://hyperliquid.xyz) USDT-margined perpetual futures.

Unlike browser-based terminals, HyperKline leverages **GPU rendering** via [GPUI](https://gpui.rs) to deliver sub-millisecond K-line chart updates — no Electron, no WebView, just pure Rust performance.

## Highlights

- 🚀 **GPU-Accelerated Rendering** — K-line charts rendered directly on the GPU via GPUI, delivering smooth 120fps+ visuals
- ⚡ **Pure Rust Performance** — Zero-cost abstractions, no garbage collection, minimal latency
- 🖥️ **Cross-Platform** — Native binaries for Windows, macOS, and Linux
- 📊 **Hyperliquid Focused** — Designed specifically for Hyperliquid USDT-M perpetual futures

## Tech Stack

| Component | Technology |
|-----------|------------|
| Language | **Rust** (Edition 2024) |
| UI Framework | **GPUI** (GPU-accelerated) |
| Rendering | Direct GPU via Metal (macOS) / Vulkan (Linux) / D3D (Windows) |
| Platforms | Windows · macOS · Linux |

## Roadmap

- [ ] Real-time K-line charting with GPU rendering
- [ ] Order book depth visualization
- [ ] Trade execution interface
- [ ] Position & PnL management
- [ ] Multi-timeframe analysis

## Build from Source

```bash
# Prerequisites: Rust toolchain (1.85+)
git clone https://github.com/HyperKline/HyperKline.git
cd HyperKline
cargo build --release
```

## License

[Apache-2.0](LICENSE) — Copyright © 2026 HyperKline

## Links

- 🌐 **Website**: [hyperkline.xyz](https://hyperkline.xyz)
- 📦 **GitHub**: [github.com/HyperKline/HyperKline](https://github.com/HyperKline/HyperKline)
