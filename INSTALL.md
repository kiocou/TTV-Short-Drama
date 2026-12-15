# 安装与使用说明 — TTV Short Drama

本指南面向桌面端最终用户与本地调试维护者，说明 **TTV Short Drama（v0.0.7）** 在 Windows 与 macOS 下的下载选包、安装放行、硬件增强要求、应用内更新、数据隔离及常见问题处理。

---

## 1. 系统与运行环境要求

| 平台 | 架构 | 系统版本要求 | 说明 |
|---|---|---|---|
| **Windows x64** | `x86_64` | Windows 10 (1903+) / Windows 11 | 完整桌面版：随包内置独立 MPV 播放器（`ttv-player.exe` + `libmpv-2.dll`）与 FFmpeg，支持 GPU 4 级光流补帧、NVIDIA RTX VSR 超分与全部内置源 |
| **Windows ARM64** | `aarch64` | Windows 11 ARM64 | 原生 ARM64 主程序，内置 WebView 播放器与纯 Rust 原生源可用；独立 `ttv-player` 与 Windows x64 专属 DLL 源不启用 |
| **macOS Apple Silicon** | `arm64` (`aarch64`) | macOS 12+ | 原生 Apple Silicon 构建，自动使用内置播放器，支持全量纯 Rust 原生源与选集/追剧/历史 |
| **macOS Intel** | `x86_64` | macOS 12+ | 原生 Intel Mac 构建，功能与 Apple Silicon 版一致 |

### 额外硬件与系统组件提示（Windows）

- **WebView2 Runtime**：Windows 11 默认自带；如使用精简版 Windows 10 启动时白屏或提示缺少 WebView2，请从 [Microsoft Edge WebView2 官方下载页](https://developer.microsoft.com/microsoft-edge/webview2/) 安装「常青独立引导程序（Evergreen Bootstrapper）」。
- **HEVC (H.265) 内置播放解码**：程序已开启平台硬解支持，若内置 WebView 播放器提示个别高码率视频无法解码，可从 Microsoft Store 安装 **HEVC 视频扩展**，或直接在系统设置中启用 **独立 MPV 播放器（默认推荐）**，由内置 `libmpv` 原生硬解。
- **GPU 光流补帧与 RTX VSR 超分**：
  - 光流补帧（2X–5X / 自适应显示器刷新率）支持主流 DX11 独立或集成显卡；
  - RTX VSR 超分需 **NVIDIA RTX 20 / 30 / 40 / 50 系列显卡**、较新版 NVIDIA 驱动，并在 Windows 系统图形设置中保持由高性能独显运行（程序首次启动会自动写入当前可执行文件的高性能 GPU 首选项）。

---

## 2. 下载与选择安装包

前往公开分发仓库的 **[Releases 页面](https://github.com/kiocou/TTV-Short-Drama/releases)** 下载对应版本的安装文件：

| 平台 / 芯片 | 文件名格式 | 建议选择 |
|---|---|---|
| Windows 10 / 11（常规 PC / 笔记本） | `TTV Short Drama_<版本>_x64-setup.exe` | **绝大多数 Windows 用户选此项** |
| Windows 11（骁龙 / ARM 笔记本） | `TTV Short Drama_<版本>_arm64-setup.exe` | 仅 ARM64 设备选择 |
| Mac（M1 / M2 / M3 / M4 系列） | `TTV Short Drama_<版本>_aarch64.dmg` | Apple Silicon Mac 选择 |
| Mac（Intel 芯片） | `TTV Short Drama_<版本>_x64.dmg` | Intel Mac 选择 |

---

## 3. 分平台安装步骤

### 3.1 Windows 安装与首次运行

1. 下载对应的 `*-setup.exe` 安装包（个人免费开源项目，未购买商业代码签名证书）。
2. 双击运行安装程序；若弹出 **「Windows 已保护你的电脑」（Microsoft Defender SmartScreen）**：
   - 点击弹窗左侧的 **「更多信息」**；
   - 点击右下角 **「仍要运行」**。
3. 在安装向导中按提示完成安装（默认安装到当前用户目录 `%LOCALAPPDATA%\TTV Short Drama`，无需管理员权限）。
4. 安装完成后从开始菜单或桌面快捷方式启动即可；首次进入发现页与设置页时会自动初始化本地缓存目录。

### 3.2 macOS 安装与首次运行

1. 双击打开对应架构的 `.dmg` 镜像，将 **TTV Short Drama.app** 拖入 **应用程序（Applications）** 文件夹。
2. 因应用未经过 Apple 付费开发者公证，首次双击打开若提示 **「已损坏，无法打开」** 或 **「无法验证开发者」**，请打开「终端（Terminal）」，粘贴执行以下命令移除隔离属性后重新打开：

```bash
xattr -cr "/Applications/TTV Short Drama.app"
```

---

## 4. 升级与版本更新

- **方式一：应用内自动更新（推荐）**
  - 打开 **系统设置 → 检查更新**，或点击顶栏版本号徽章旁的更新提示；
  - 程序会自动检测所属系统与 CPU 架构的产物；Windows 安装版可优先选择 **免安装热更新**（仅下载主程序补丁，校验 SHA-256 后自动替换并重启），也可以选择完整安装包；
  - 下载走并发测速与最快可用镜像，完成后自动校验并应用；当前版本、更新日志与下载进度都会在更新弹窗中展示。
- **公告通知提醒**
  - 应用启动后会自动检查维护者公告（每 6 小时节流），也可以进入 **系统设置 → 版本与更新 → 检查公告** 手动拉取；
  - 带有更新动作的公告可直接点击按钮打开更新弹窗，完成热更新或安装包更新。
- **方式二：手动覆盖安装**
  - 直接运行新版本 `*-setup.exe` 或拖拽覆盖 `.app` 即可，已有观看历史、追剧收藏与系统设置会自动保留。

---

## 5. 本地数据目录与开发调试隔离

- **正式安装版（Windows）**：应用运行期缓存、SQLite 数据库与 WebView2 用户数据存放在系统用户数据目录（如 `%LOCALAPPDATA%\com.ttv.shortdrama` 或 `%APPDATA%\com.ttv.shortdrama`），程序文件位于 `%LOCALAPPDATA%\TTV Short Drama`。
- **源码开发态（`npm run tauri dev`）**：从源码调试运行时，数据自动隔离在仓库内 `src-tauri/.app-data/`，与本机已安装版本互不串库、互不覆盖；若需自定义运行目录，可设置环境变量 `TTV_APP_DATA_DIR`。

---

## 6. 卸载与清理

- **Windows**：打开 **系统设置 → 应用 → 已安装的应用**，找到 **TTV Short Drama** 执行卸载。如需一并清理观看记录、缓存与登录凭证，可再手动删除 `%LOCALAPPDATA%\com.ttv.shortdrama`（或 `%APPDATA%\com.ttv.shortdrama`）。
- **macOS**：将 `/Applications/TTV Short Drama.app` 移入废纸篓；如需清理配置与缓存，删除 `~/Library/Application Support/com.ttv.shortdrama` 与 `~/Library/Caches/com.ttv.shortdrama`。

---

## 7. 常见安装与运行排查

| 现象 | 可能原因与处理方式 |
|---|---|
| 启动后列表一直加载 / 封面空白 | 进入 **系统设置 → 网络设置**，核对连接模式（自动 / 直连 / 本地代理），或关闭失效的系统代理后重试 |
| 应用内更新下载慢或超时 | 更新器支持并发多线路测速与自动镜像选择；若网络环境切换过代理，点击**重新测速/重试下载**即可 |
| 独立 MPV 播放器无法切集或小窗无画面 | 升级到 **v0.0.7** 或更高版本；检查安装目录 `resources/ttv-player/` 下 `ttv-player.exe` 与 `libmpv-2.dll` 是否完整 |
| 从旧版本升级后材质或配色显示异常 | 进入 **系统设置 → 外观** 重新切换一次主题模式（浅色 / 暗色）或界面材质（云母 / 液态玻璃 / 拟物）即可刷新缓存 |
| 构建源码时报缺失运行库或图标失败 | 先运行 `powershell -NoProfile -ExecutionPolicy Bypass -File scripts/ensure-integrity.ps1` 检查 LFS 资源与 `ttv-player.exe` 暂存状态 |
