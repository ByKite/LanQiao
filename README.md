# LanQiao · Browser 8051 MCU Simulator

[![Live Demo](https://img.shields.io/badge/demo-live-1a7f37?style=flat-square)](https://lanqiao.thecode.blog/)
[![CI](https://github.com/ByKite/LanQiao/actions/workflows/ci.yml/badge.svg)](https://github.com/ByKite/LanQiao/actions/workflows/ci.yml)
[![License: AGPL v3](https://img.shields.io/badge/license-AGPL--3.0-blue?style=flat-square)](LICENSE)

Cycle-accurate Intel 8051 microcontroller board simulator compiled from Rust to `wasm32-unknown-unknown` and rendered with React + TypeScript. Drag and drop any Keil-compiled Intel `.hex` binary directly into the browser; firmware runs 100% client-side with zero backend uploads.

- **[Live Simulator](https://lanqiao.thecode.blog/)** · **[Sample Keypad Firmware (`key_seg.hex`)](https://github.com/ByKite/LanQiao/raw/refs/heads/main/engine/samples/key_seg/prj/Objects/key_seg.hex)**
- **Peripherals emulated**: 7-segment display with PWM brightness integration, 4×4 matrix / independent keypad (`S4`–`S19`), LED bank, buzzer/relay latches, and configurable clock UART baud-rate timing.

```sh
git clone https://github.com/ByKite/LanQiao.git
cd LanQiao && npm ci && npm run dev
```

---

## 中文说明（蓝桥杯单片机在线仿真器）

[打开仿真器](https://lanqiao.thecode.blog/) · [下载按键示例 HEX](https://github.com/ByKite/LanQiao/raw/refs/heads/main/engine/samples/key_seg/prj/Objects/key_seg.hex)

把 Keil 编译的 HEX 拖进网页，就能在浏览器里操作虚拟实验板，固件仅在浏览器本地运行。试用按键示例时，保持 **KBD · 矩阵** 模式，按住 **S4**，数码管显示 **1**；松开恢复 **0**。

### 本地运行前端

需要 Node.js 22.12+。仓库已内置编译好的 WASM 与板级资源，可直接启动：

```sh
npm ci
npm run dev
```

打开 <http://127.0.0.1:5179/>。运行 `npm run build` 会执行 TypeScript 类型检查并将静态站点输出至 `dist/`。

### 重建 Rust/WASM 仿真引擎

修改 `engine/` 源码时，在 Linux 或 WSL 仓库根目录运行：

```sh
rustup target add wasm32-unknown-unknown
cargo install wasm-bindgen-cli --version 0.2.122 --locked
bash engine/crates/web/build.sh "$PWD/src/generated/engine"
cargo test --locked --workspace --manifest-path engine/Cargo.toml
```

### 许可与致谢

本项目采用 [AGPL-3.0-or-later](LICENSE) 授权。`engine/` 基于 **azazo1** 及贡献者的 [lanqiao-mcu-judge（提交 f814150）](https://github.com/azazo1/lanqiao-mcu-judge/tree/f814150d173d3bbb54893f58be814e55b8d59fb8)，新增浏览器 WASM 绑定、V2 板级交互、数码管/LED 亮度积分与可调主频串口时序；测试固件源码见[上游示例](https://github.com/azazo1/lanqiao-mcu-judge/tree/f814150d173d3bbb54893f58be814e55b8d59fb8/samples)。底层 [i8051](https://github.com/mmastrac/i8051) 核心由 Matt Mastracci 开发（MIT / Apache-2.0）。
