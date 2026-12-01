<div align="center">

# wtools

**一个进程，替代你菜单栏里的一排小工具。**

轻量、原生、性能优先的 macOS 启动器与效率工具箱。

[![Platform](https://img.shields.io/badge/platform-macOS%2012%2B-lightgrey?logo=apple)](#系统要求)
[![Tauri](https://img.shields.io/badge/Tauri-2-24C8DB?logo=tauri&logoColor=white)](https://tauri.app)
[![Rust](https://img.shields.io/badge/Rust-2024-B7410E?logo=rust&logoColor=white)](https://www.rust-lang.org)
[![Svelte](https://img.shields.io/badge/Svelte-5-FF3E00?logo=svelte&logoColor=white)](https://svelte.dev)
[![License](https://img.shields.io/badge/license-MIT-blue)](#许可证)

[功能](#功能) · [安装](#安装) · [使用](#使用) · [开发](#开发) · [架构](#架构) · [贡献](#贡献)

</div>

---

## 为什么是 wtools

macOS 用户常常同时开着启动器、剪贴板管理、截图 OCR、系统监控、滚动增强、输入法切换、窗口切换……每个都是独立进程，各占一份内存。

wtools 把这些功能合进**一个 Tauri 进程**，用 Rust + objc2 直接调用 AppKit、CoreGraphics、Accessibility 等系统 API，只在复杂、按需打开的界面上使用 WebView。

| 指标 | 数据 |
|---|---|
| 主进程稳态内存 | 约 **34 MB**（含 WebKit 辅助进程约 57–64 MB） |
| 被替代的 7 个工具常驻合计 | 约 200 MB（估算） |
| 安装包体积 | 约 5 MB |
| 空闲 CPU | ≈ 0%，空闲唤醒约 5 次 / 15 秒 |
| 窗口列表获取 | 18–21 ms |
| 3 MB JSON 解析 + 格式化 | 约 160 ms |

> 设计优先级：**性能 > 功能 > 外观**。

## 功能

### 🔍 启动器

按 `⌥Space` 呼出搜索框，一个入口完成所有操作。

- **应用搜索**：读取应用中文名，支持模糊匹配、拼音全拼 / 首字母、英文缩写
- **智能排序**：按使用频率与最近使用加权
- **自动更新**：通过 FSEvents 监听应用目录，安装 / 卸载后自动重建索引
- **全局快捷键**：任何命令都可以在设置中绑定快捷键，带冲突检测

### 📋 剪贴板历史

- 记录文本、图片、文件，SQLite 存储，按条数 / 天数自动清理
- 收藏、标签、类型筛选、全文搜索（包括图片中 OCR 识别出的文字）
- 多条组合粘贴、快捷键粘贴第 N 条
- 自定义操作：一键打开网址、运行命令
- 可自定义数据目录

### ✂️ 截图与 OCR

- 框选区域或自动吸附窗口，放大镜取色
- 标注工具：矩形、椭圆、箭头、直线、画笔、荧光笔、马赛克、文字、序号
- 复制、保存，或直接识别文字
- 基于 Apple Vision 的离线 OCR：网址、电话、金额、日期保持完整；支持滑动连选、`Shift` 区间选择

### 🧩 JSON 工具

- **格式化**：格式化 / 压缩 / 转义，自动读取剪贴板
- **宽松解析**：兼容注释、尾逗号、单引号和被转义过的 JSON
- **大整数不丢精度**：19 位 ID 原样保留（`JSON.parse` 做不到）
- **结构对比**：比较两段 JSON 的差异，忽略键的顺序

### ⚙️ 系统增强

常驻后台的系统级功能。每项独立开关，默认关闭。

| 功能 | 可替代 | 一键导入原应用设置 |
|---|---|:---:|
| 菜单栏系统监控（CPU / 内存 / 磁盘） | Stats | ✅ |
| 鼠标平滑滚动 + 反向 | Mos | ✅ |
| 按应用自动切换输入法 + 光标指示器 | Input Source Pro / TypeRelay | ✅（TypeRelay 除外） |
| 窗口切换器（原生界面，`⌃Tab`） | AltTab | ✅ |
| 阻止「音乐」自动打开 | noTunes | — |

如果原应用仍在运行，设置页会提示冲突并提供「退出原应用」按钮，避免重复生效（例如滚动方向被反转两次）。

## 安装

### 系统要求

- macOS 12 Monterey 或更高版本
- 从源码构建需要：[Rust](https://rustup.rs)（支持 2024 edition）、Node.js 22.6+、[pnpm](https://pnpm.io)、Xcode Command Line Tools

### 从源码构建

```bash
git clone https://github.com/Waverly-W/wtools.git
cd wtools
pnpm install
```

首次构建前，建议先创建本机签名证书。签名固定后，重新打包不会让已授予的系统权限失效：

```bash
pnpm setup-signing
```

打包、安装到 `/Applications` 并启动：

```bash
pnpm release
```

> 不创建证书也能构建，但会使用临时签名，每次重新打包后都需要重新授予系统权限。

### 系统权限

| 权限 | 用于 |
|---|---|
| 屏幕录制 | 截图、窗口切换器读取窗口标题 |
| 辅助功能 | 剪贴板自动粘贴、鼠标滚动、输入法切换、窗口切换 |

请在「系统设置 → 隐私与安全性」中为 wtools 授予上述权限。

## 使用

| 操作 | 方式 |
|---|---|
| 呼出搜索框 | `⌥Space`（可在设置中修改） |
| 打开设置 | 菜单栏图标 → 设置，或搜索「wtools 设置」 |
| 剪贴板 / 截图 / OCR / JSON | 在搜索框输入命令名，或在设置中绑定全局快捷键 |
| 开机自启 | 设置 → 通用（通过 `SMAppService` 注册，与系统设置保持同步） |

### 数据位置

| 内容 | 路径 |
|---|---|
| 配置文件 | `~/Library/Application Support/com.wtools.app/config.json` |
| 剪贴板数据 | `~/Library/Application Support/com.wtools.app/clipboard/` |
| 图标缓存 | `~/Library/Caches/com.wtools.app/icons/` |

## 开发

### 常用命令

```bash
pnpm tauri dev                     # 开发模式
pnpm tauri build --bundles app     # 打包 .app（产物在 src-tauri/target/release/bundle/macos/）
pnpm release                       # 打包 → 安装到 /Applications → 重启 wtools
pnpm check                         # Svelte / TypeScript 类型检查
```

### 测试

```bash
cd src-tauri && cargo test                         # Rust 单元测试
cd src-tauri && cargo test -- --ignored --nocapture  # 在本机真实扫描应用并打印搜索结果
node --test src/json/core.test.ts                  # JSON 核心库测试（Node 22.6+ 直接运行 TS）
```

### 在浏览器中调试界面

不启动 Tauri，只调前端界面：

```bash
pnpm dev
```

开发模式会自动加载 `src/dev/tauriMock.ts` 提供的模拟数据（生产包不包含）。

| 界面 | 地址 / 方法 |
|---|---|
| 搜索框 | http://localhost:1420 |
| 剪贴板视图 | 在控制台执行 `__mockEmit("launcher:show", "clipboard")` |
| JSON 工具 | http://localhost:1420/json.html |
| 截图遮罩 | http://localhost:1420/shot.html（加 `?mode=ocr` 进入识别文字模式；`__mockShot()` 重新开始） |

## 架构

```
┌──────────────────────────────────────────────────────────────┐
│                       wtools（单进程）                        │
│                                                              │
│  WebView（按需创建）             原生 AppKit（常驻）           │
│  ├─ 搜索框（预热，只隐藏）       ├─ 窗口切换器 NSPanel         │
│  ├─ 设置                         ├─ 输入法指示器 NSPanel       │
│  ├─ JSON 工具                    └─ 菜单栏系统监控             │
│  └─ 截图遮罩                                                  │
│                  ▲ invoke / event                             │
│  Rust 核心 ──────┴──────────────────────────────────────────  │
│  模块注册表 · 全局快捷键 · 模糊匹配 · 配置 · CGEventTap · AX   │
└──────────────────────────────────────────────────────────────┘
          │ 子进程：wtools --ocr（Vision 框架，用完即退出）
```

核心原则：

1. **网页只用在复杂、按需打开的界面上**；常驻、高频弹出的小界面使用原生控件
2. **常驻窗口只隐藏、不销毁**；工具窗口用时创建、关闭即销毁
3. **重框架放进子进程**：Vision OCR 在子进程中运行，主进程常驻内存从 70 MB 降到 25 MB
4. **后台线程真正休眠**：事件拦截线程无限阻塞，tokio 工作线程限制为 2

<details>
<summary><b>目录结构</b></summary>

```
src-tauri/src/
├── lib.rs              启动流程：插件、状态、托盘、快捷键
├── config.rs           配置读写（JSON，原子写入）
├── hotkey.rs           全局快捷键注册 / 分发 / 冲突检测 / 录制时暂停
├── window.rs           搜索框常驻预热、工具窗口按需创建
├── tray.rs             菜单栏图标
├── matcher.rs          模糊匹配 + 拼音 + 英文缩写
├── usage.rs            使用频率与最近使用加权
├── icons.rs            wicon:// 协议：按需渲染应用图标并缓存
├── ocr.rs              Vision 识别 + 系统分词
├── commands.rs         暴露给前端的 invoke 命令
├── modules/            功能模块（每个功能一个模块）
│   ├── mod.rs          Module 协议与注册表
│   ├── apps.rs         应用搜索
│   ├── clipboard/      剪贴板历史（监听、SQLite 存储、自定义操作、系统剪贴板读写）
│   ├── screenshot/     截图（遮罩窗口、CoreGraphics 截取、窗口吸附）
│   ├── json.rs         JSON 工具入口
│   ├── builtin.rs      wtools 自身命令
│   └── system.rs       系统命令
└── enhance/            系统增强
    ├── mod.rs          配置、按变化启停、原应用冲突检测
    ├── import.rs       从原应用导入设置
    ├── tap.rs          CGEventTap 封装（独立线程 + RunLoop，超时自动恢复）
    ├── ax.rs           Accessibility 接口封装
    ├── stats.rs        系统监控
    ├── scroll.rs       平滑滚动（约 120 Hz 动画线程）
    ├── input_source.rs 输入法自动切换 + 指示器
    ├── switcher.rs     窗口切换器逻辑（SkyLight 切换窗口）
    ├── switcher_ui.rs  窗口切换器原生界面
    └── music_block.rs  阻止「音乐」自动打开

src/
├── launcher/           搜索框窗口：SearchView / ClipboardView / OcrPanel
├── settings/           设置窗口
├── shot/               截图遮罩：框选、吸附、取色、标注
├── json/               JSON 工具：宽松解析器、CodeMirror 编辑器、格式化 / 对比页
├── lib/                invoke 封装、快捷键格式化、共用组件
└── styles/             设计令牌与组件样式
```

</details>

### 新增功能模块

1. 在 `src-tauri/src/modules/` 新建文件，实现 `Module` trait：
   - `commands()`：返回静态命令，自动进入搜索结果，并出现在设置页、可绑定快捷键
   - `search()`：返回动态结果（如应用列表）
   - `execute()`：执行命令
2. 在 `lib.rs` 的 `Registry::new(vec![...])` 中注册。
3. 需要独立界面时：新增 `xxx.html` 入口并加入 `vite.config.ts` 的 `input`，在 Rust 端用 `WebviewWindowBuilder` 按需创建，关闭即销毁。

## 贡献

欢迎提交 Issue 和 Pull Request。开始之前请阅读：

- [DESIGN.md](DESIGN.md)：设计规范。所有界面共用 `src/styles/base.css` 与 `src/styles/components.css` 中的设计令牌和组件类，新界面只使用其中的变量
- [docs/01_wtools复盘.md](docs/01_wtools复盘.md)：关键设计决策、踩坑记录、测试方法与性能数据

提交前请确认：

- [ ] `pnpm check` 通过
- [ ] `cargo test` 通过
- [ ] 新功能没有明显增加常驻内存和空闲唤醒

## 致谢

wtools 的功能设计参考了以下优秀的工具，感谢它们的作者：

[uTools](https://u.tools) · [Stats](https://github.com/exelban/stats) · [Mos](https://github.com/Caldis/Mos) · [Input Source Pro](https://inputsource.pro) · [AltTab](https://github.com/lwouis/alt-tab-macos) · [noTunes](https://github.com/tombonez/noTunes)

基于 [Tauri](https://tauri.app)、[Svelte](https://svelte.dev)、[CodeMirror](https://codemirror.net) 与 [objc2](https://github.com/madsmtm/objc2) 构建。

## 许可证

[MIT](LICENSE)
