<div align="center">

# Nodebox Desktop IDE

### Lightweight, Native Desktop Code Studio for Node.js, TypeScript, Express, NestJS & Next.js

[![Release](https://img.shields.io/github/v/release/nobotech-labs/nodebox-release?color=68A063&label=Release&logo=github)](https://github.com/nobotech-labs/nodebox-release/releases/latest)
[![Download .exe (Windows v1.0.20)](https://img.shields.io/badge/Download-.exe%20(Windows%20v1.0.20)-0078D4?logo=windows&logoColor=white)](https://github.com/nobotech-labs/nodebox-release/releases/download/v1.0.20/Nodebox_1.0.20_x64-setup.exe)
[![Architecture](https://img.shields.io/badge/Built%20With-Tauri%202%20(Rust)%20%2B%20React%2018-f97316)](https://nobotech.org/nodebox)
[![Installer Size](https://img.shields.io/badge/Installer%20Size-3.43%20MB-10b981)](https://github.com/nobotech-labs/nodebox-release/releases/tag/v1.0.20)
[![Facebook](https://img.shields.io/badge/Facebook-Nobo%20Tech-1877F2?logo=facebook&logoColor=white)](https://www.facebook.com/NobotechLab)
[![Publisher](https://img.shields.io/badge/Publisher-Nobo%20Tech-68A063)](https://nobotech.org)

**[Official Website](https://nobotech.org/nodebox)** • **[Direct Windows v1.0.20 (.exe)](https://github.com/nobotech-labs/nodebox-release/releases/download/v1.0.20/Nodebox_1.0.20_x64-setup.exe)** • **[Latest Releases](https://github.com/nobotech-labs/nodebox-release/releases/latest)** • **[Facebook Page](https://www.facebook.com/NobotechLab)** • **[Nobo Tech](https://nobotech.org)**

</div>

---

## ⚡ What is Nodebox?

**Nodebox** is a fast, native desktop IDE built specifically for **Node.js**, **TypeScript**, **JavaScript (ESM / CommonJS)**, **Express**, **Fastify**, **NestJS**, and **Next.js** development. Powered by **Tauri 2 (Rust)**, **React 18**, and **CodeMirror 6**, Nodebox delivers focused IDE tooling in a compact **3.43 MB** installer without bundling Electron or JVM runtimes.

---

## 🚀 Key Capabilities

### 🧠 TypeScript & JavaScript Intelligence
- **TypeScript Language Server (`typescript-language-server` / `tsserver`)**: Live diagnostics, type hover tooltips, go-to-definition, find usages, auto-imports, and unused symbol dimming across `.js`, `.jsx`, `.ts`, `.tsx`, `.mjs`, and `.cjs` files with complete LSP `initialize`/`initialized` handshake support.
- **Fast Native Search & Parallel Word Index**: Multi-threaded parallel Rust project indexing and regex Find in Files alongside symbol, class, and file navigation (`Ctrl+Shift+N`).

### 🐞 Node Inspector DAP Debugging
- **Built-In `js-debug` DAP Adapter**: Launch and debug Node.js scripts, tests, and npm scripts over the V8 Inspector protocol (`node --inspect`) with Node < 22 WebSocket fallback.
- **Full Debug Workflow**: Clickable gutter breakpoints, exception breakpoints, call stack inspection, expandable local variables, watch expressions, interactive debug console REPL evaluation, and step controls (`Step Over`, `Step Into`, `Step Out`, `Resume`).

### 🧪 Test Runner & Package Manager Scripts
- **Integrated Test Frameworks**: Native execution and structured JSON/JUnit reporting for **Jest**, **Vitest**, and Node's built-in **`node:test`** runner with clickable gutter run/debug icons.
- **npm / yarn / pnpm / bun Explorer**: Automatically detects your project's lockfile/package manager and lists every `package.json` script for one-click run or debug execution.

### 🛣️ Framework Routes Explorer & Database Studio
- **Multi-Framework Route Discovery**: Automatically extracts HTTP endpoints (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), route mount prefixes, path parameters, handlers, source locations, and ready-to-copy **cURL** snippets across **Express**, **Fastify**, **NestJS**, and **Next.js** (App Router & Pages Router).
- **Database Panel**: Connect to **PostgreSQL**, **MySQL**, and **SQLite** databases directly inside the studio with schema exploration, interactive SQL console, and data grid views.

### 🔀 Complete Git Studio & 3-Way Merge Resolver
- **Git Workflow**: `.gitignore`-aware status tracking, bulk multi-select **Git Add** (`Ctrl+Alt+A`), `autostash` pull recovery, staged folders, commit editor, branch validation with live typing, blame-to-log jump navigation, commit graph log, shelf/patches, and local file history.
- **Reworked 3-Way Merge Conflict Resolver**: Line-wrapping toggle, inline manual editing, mouse selection & context-menu copy, `↑ 1/N ↓` conflict navigation on both Local & Remote headers, conflicted-files filtering, collapsed unchanged lines, and instant hunk resolution.
- **ConPTY Terminal, Keymaps & AI Agents**: Multi-tab xterm.js terminal, **Nodebox Standard**, **VS Code**, and **PhpStorm** keymap presets (`Ctrl+Alt+S`), plus **ACP** agent integration (**Claude**, **Antigravity**, **Codex**) with live tool/thinking activity and instant history loading.

---

## 📥 Download & Requirements

Get the latest signed installer from the [Releases](https://github.com/nobotech-labs/nodebox-release/releases/latest) page:

| Platform | Architecture | File | Size | Direct Link |
| :--- | :--- | :--- | :--- | :--- |
| **Windows 10 / 11** | x64 | `Nodebox_1.0.20_x64-setup.exe` | 3.43 MB | [**Download v1.0.20 Installer**](https://github.com/nobotech-labs/nodebox-release/releases/download/v1.0.20/Nodebox_1.0.20_x64-setup.exe) |
| **Linux (Debian / Ubuntu)** | x64 | `nodebox_<version>_amd64.deb` | Planned | *Coming in a future release* |

### System Requirements
- **OS:** Windows 10 or Windows 11 (x64) with Microsoft Edge WebView2 Runtime (auto-bootstrapped by installer if absent)
- **Runtime:** Node.js installed on `PATH` (or configured in **Settings -> Node.js**) for running, debugging, testing, and TypeScript LSP (`typescript-language-server`)

---

## 🔒 Security & Checksum Verification

Every official Nodebox release ships with an Ed25519 detached signature (`.sig`) verified in-app against the pinned Nodebox release public key before applying any update.

**Verify SHA-256 on Windows (PowerShell):**
```powershell
Get-FileHash -Path "Nodebox_1.0.20_x64-setup.exe" -Algorithm SHA256
# Expected: be79d7e2119b52aa77c4d0be6552569252af9b413561034dc4320d553dac2c9b
```

### App Service Discovery (`endpoints.json`)
`endpoints.json` in this repository is read by Nodebox at startup to locate signed service endpoints. It is generated and signed by release tooling—**do not edit it by hand**.

---

## 🌐 Official Resources & Community

| Resource | Description | Link |
| :--- | :--- | :--- |
| 🌍 **Nodebox Official Page** | Product overview, capabilities & download links | [**nobotech.org/nodebox**](https://nobotech.org/nodebox) |
| 🏢 **Nobo Tech Ecosystem** | Explore Phpbox, Pybox, Netbox, Javabox & Nodebox | [**nobotech.org**](https://nobotech.org) |
| 📢 **Nobo Tech Facebook** | Release announcements & developer updates | [**Nobo Tech on Facebook**](https://www.facebook.com/NobotechLab) |
| 🐛 **Issue Tracker** | Bug reports, feature requests & feedback | [**GitHub Issues**](https://github.com/nobotech-labs/nodebox-release/issues) |
| 🛡️ **Security** | Responsible vulnerability disclosure | [`security@nobotech.org`](mailto:security@nobotech.org) |

---

<div align="center">

**Nodebox Desktop IDE** is engineered and maintained by **Solayman Ali** at **[Nobo Tech](https://nobotech.org)**.

<sub>© 2026 Nobotech Labs. All rights reserved.</sub>

</div>
