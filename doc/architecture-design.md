# 概要设计文档：YouTube → B站 视频搬运工具

| 版本 | 日期 | 说明 |
|------|------|------|
| v0.1 | 2026-05-18 | 初稿：基于 PRD v0.2，模块划分、依赖关系、数据流与里程碑映射 |

> **文档定位**：本文档为**概要设计（架构层）**，描述模块职责、边界与协作关系。接口定义、目录结构、IPC 通道明细、测试策略等见 [detailed-design.md](./detailed-design.md)。

> **需求来源**：[PRD.md](./PRD.md)

---

## 1. 系统概述

### 1.1 产品目标

面向个人创作者的 **Electron 桌面应用**，将单个 YouTube 视频经「下载 → AI 翻译 → 上传 B站草稿箱」完成搬运。核心能力为 **DeepSeek 驱动的字幕与元数据本地化**。

### 1.2 架构约束（来自 PRD）

| 约束 | 说明 |
|------|------|
| 处理模式 | 串行稳定、单任务，无队列与历史 |
| 目标平台 | Windows 10/11、macOS（Apple Silicon + Intel）；**不含 Linux** |
| B站接入 | **方案 A**：Web 扫码登录态 + 社区投稿接口（抽象适配层，接口待验证） |
| AI | DeepSeek API，Key 仅读环境变量 `DEEPSEEK_API_KEY` |
| 字幕上传 | **优先随稿上传**；接口不支持时降级为本地 SRT + 成功页手动上传指引 |

### 1.3 技术栈（已确认）

| 层 | 选型 |
|----|------|
| 桌面框架 | Electron |
| 构建 | Vite（electron-vite） |
| 前端 | React 18 + TypeScript + Ant Design |
| 下载 | 内嵌 yt-dlp + ffmpeg |
| AI | DeepSeek API（OpenAI 兼容） |
| 测试 | Vitest（单元 + 集成，详见详细设计） |

---

## 2. 逻辑架构

### 2.1 分层视图

```
┌─────────────────────────────────────────────────────────────┐
│                    表现层 (Renderer)                       │
│   React UI：链接输入、预览、进度、分区/版权、登录、设置       │
└───────────────────────────┬─────────────────────────────────┘
                            │ IPC（invoke / send / push）
┌───────────────────────────▼─────────────────────────────────┐
│                    应用层 (Main Process)                     │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────────┐ │
│  │ IPC 网关    │  │ Pipeline     │  │ Config / 生命周期   │ │
│  │ (Handlers)  │──│ 流程编排器   │  │                     │ │
│  └─────────────┘  └──────┬───────┘  └─────────────────────┘ │
└──────────────────────────┼──────────────────────────────────┘
                           │ 调用
┌──────────────────────────▼──────────────────────────────────┐
│                    领域层 (Core Modules)                     │
│  URL │ 元数据 │ 下载 │ 字幕 │ 翻译 │ B站认证 │ B站上传 │ 文件 │
│  校验│                                              │ 配置  │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                    基础设施层                                │
│  yt-dlp │ ffmpeg │ DeepSeek HTTP │ B站 HTTP │ 本地 FS │ 加密存储 │
└─────────────────────────────────────────────────────────────┘
```

**设计原则**（与详细设计一致）：

- 渲染进程**仅展示与交互**，不直接访问 FS、子进程或外网。
- 主进程集中所有 I/O、子进程与 HTTP。
- 领域模块**单向依赖**：仅 Pipeline 编排各模块，模块间不互相引用，共享类型通过 `shared/types` 传递。

---

## 3. 模块划分

### 3.1 模块清单

| 模块 ID | 名称 | 职责摘要 | 主要外部依赖 |
|---------|------|----------|--------------|
| **M-UI** | 渲染层 UI | 主界面、设置、登录二维码、进度与错误展示 | IPC |
| **M-IPC** | IPC 网关 | 注册通道、参数校验、事件推送 | Electron |
| **M-PL** | Pipeline 编排器 | 串行驱动全流程，产出阶段事件，支持取消 | 全部 Core 模块 |
| **M-URL** | URL 解析 | 校验 YouTube URL、提取 videoId | 无 |
| **M-MD** | 元数据 | 拉取标题、时长、格式、字幕可用性 | yt-dlp |
| **M-DL** | 下载 | 视频下载、字幕下载、ffmpeg 转 MP4 | yt-dlp、ffmpeg |
| **M-SP** | 字幕处理 | SRT/VTT 解析、分批、重建中文 SRT | 无 |
| **M-TR** | AI 翻译 | 字幕/标题/描述/标签，含重试策略 | DeepSeek API |
| **M-BA** | B站认证 | 扫码登录、Token 加密存取、登录态校验 | B站 HTTP、safeStorage |
| **M-BU** | B站上传适配层 | 草稿投稿、分区列表；字幕随稿或降级 | B站 HTTP |
| **M-FM** | 文件管理 | 工作目录、清理、磁盘空间检查 | 本地 FS |
| **M-CFG** | 配置 | 用户设置持久化、环境变量 Key 状态 | FS、process.env |
| **M-VL** | 约束校验 | 4GB、时长、MP4 等 B站侧约束 | FS、元数据 |

### 3.2 模块依赖关系

```mermaid
flowchart TD
    subgraph Renderer
        MUI[M-UI 渲染层]
    end

    subgraph MainProcess["Main Process"]
        MIPC[M-IPC 网关]
        MPL[M-PL Pipeline]
        MCFG[M-CFG 配置]

        MURL[M-URL]
        MMD[M-MD 元数据]
        MDL[M-DL 下载]
        MSP[M-SP 字幕]
        MTR[M-TR 翻译]
        MBA[M-BA B站认证]
        MBU[M-BU B站上传]
        MFM[M-FM 文件]
        MVL[M-VL 校验]
    end

    MUI <-->|IPC| MIPC
    MIPC --> MPL
    MIPC --> MCFG
    MIPC --> MBA

    MPL --> MURL
    MPL --> MMD
    MPL --> MDL
    MPL --> MSP
    MPL --> MTR
    MPL --> MBA
    MPL --> MBU
    MPL --> MFM
    MPL --> MVL
    MPL --> MCFG

    MDL --> YTDLP[yt-dlp]
    MDL --> FFMPEG[ffmpeg]
    MMD --> YTDLP
    MTR --> DS[DeepSeek API]
    MBA --> BAPI[B站 API]
    MBU --> BAPI
```

**依赖规则**：

| 规则 | 说明 |
|------|------|
| 编排集中 | 仅 **M-PL** 按序调用 M-URL → M-MD → … → M-BU |
| 模块解耦 | Core 模块之间无直接 import，仅共享类型 |
| 适配隔离 | **M-BU** 对 B站非官方接口做适配，变更时只替换该层 |
| 横切能力 | **M-CFG**、**M-FM**、**M-VL** 被 Pipeline 按需调用，不反向依赖 Pipeline |

### 3.3 模块协作说明

#### 3.3.1 输入与采集链（M-URL → M-MD → M-DL）

1. **M-URL** 校验链接并解析 `videoId`。
2. **M-MD** 拉取预览元数据（标题、时长、最高画质、字幕有无）。
3. **M-DL** 在用户确认后下载视频（优先 1080p）及字幕文件；**M-FM** 创建 `{workDir}/{videoId}/` 工作目录。

#### 3.3.2 内容与本地化链（M-SP → M-TR）

1. **M-DL** 输出原始字幕文件（若有）；无字幕则跳过 **M-SP / M-TR** 字幕阶段，UI 明确提示。
2. **M-SP** 解析 cue、按批分组（约 50–100 条/批）。
3. **M-TR** 串行翻译：字幕 → 标题 → 描述 → 标签；失败可重试当前阶段（最多 2 次），仍失败则中止并保留已下载文件。
4. **M-SP** 用翻译结果重建 UTF-8 中文 SRT。

#### 3.3.3 发布链（M-BA → M-VL → M-BU）

1. **M-BA** 提供扫码登录；上传前 **verifyLogin**，失效则中断并引导重新登录。
2. **M-VL** 在上传前校验文件 ≤ 4GB、时长 < 5h、MP4。
3. **M-BU** 将视频 + 中文元数据 + 分区/版权投稿至**草稿箱**：
   - **字幕**：优先调用随稿上传；不支持或失败 → 保留本地 SRT，成功页提示用户至 B站 Web 手动上传。
4. 成功后 **M-FM** 按用户选择执行清理或保留工作目录。

---

## 4. 核心数据流

### 4.1 主流程数据流

```mermaid
sequenceDiagram
    participant U as 用户
    participant UI as M-UI
    participant IPC as M-IPC
    participant PL as M-PL
    participant Core as Core 模块群
    participant Ext as 外部系统

    U->>UI: 输入 URL + 分区/版权
    UI->>IPC: 解析/开始搬运
    IPC->>PL: run(url, publishOptions)

    PL->>Core: URL 校验 + 元数据
    Core->>Ext: yt-dlp --dump-json
    Ext-->>Core: VideoMetadata
    Core-->>UI: 预览（IPC 推送）

    PL->>Core: 下载视频/字幕
    Core->>Ext: yt-dlp + ffmpeg
    Ext-->>Core: MP4 + 原始字幕

    PL->>Core: 解析 + 翻译 + 重建 SRT
    Core->>Ext: DeepSeek API
    Ext-->>Core: 中文元数据 + SRT

    PL->>Core: 校验 + 上传
    Core->>Ext: B站登录态/投稿接口
    Ext-->>Core: 草稿创建结果

    PL-->>UI: cleanup.ask（是否删除本地）
    U->>UI: 删除 / 保留 / 稍后
    UI->>IPC: file:cleanup
```

### 4.2 核心领域对象（概念模型）

| 对象 | 产生阶段 | 消费阶段 | 说明 |
|------|----------|----------|------|
| `videoId` | M-URL | 全流程 | YouTube 视频唯一标识 |
| `VideoMetadata` | M-MD | UI 预览、M-VL | 原标题/时长/格式/字幕标志 |
| 本地工作目录 | M-FM | M-DL、M-BU、清理 | 默认 `{用户文档}/youtube-to-bilibili/{videoId}/` |
| 原始字幕文件 | M-DL | M-SP | SRT/VTT，人工优先于自动 |
| `SubtitleCue[]` | M-SP | M-TR、M-SP | 带时间轴的字幕条目 |
| `TranslationResult` | M-TR | M-BU、M-SP | 中文标题/描述/标签/字幕 |
| `PublishOptions` | UI | M-BU | tid、版权类型、转载来源 |
| `AuthToken` | M-BA | M-BU | 加密本地存储的登录态 |
| `PipelineEvent` | M-PL | M-UI | 阶段状态与进度（详见详细设计） |

### 4.3 配置与密钥流

| 数据 | 存储位置 | 模块 |
|------|----------|------|
| 用户设置（工作目录、默认分区、来源链接开关） | `{userData}/config.json` | M-CFG |
| B站 Token | `{userData}/auth.json`（safeStorage 加密） | M-BA |
| DeepSeek API Key | **仅** `process.env.DEEPSEEK_API_KEY` | M-CFG 只读状态，不落盘 |

---

## 5. 进程边界与 IPC 概览

### 5.1 职责划分

| 进程 | 职责 | 禁止 |
|------|------|------|
| **Renderer** | 展示状态、收集用户输入（URL、分区、版权、清理选择） | 直接调用 yt-dlp、读写业务目录、持有机密 Token |
| **Main** | 子进程、HTTP、文件、Pipeline、加密存储 | 操作 DOM |
| **Preload** | `contextBridge` 暴露受限 API | 暴露 Node 全量能力 |

### 5.2 IPC 能力分组（概要）

| 分组 | 方向 | 典型能力 | 负责模块 |
|------|------|----------|----------|
| Pipeline | Renderer → Main；Main → Renderer 推送 | 开始/取消搬运、阶段事件流 | M-IPC + M-PL |
| Auth | 双向 invoke | 二维码、轮询登录、状态、登出 | M-IPC + M-BA |
| Config | invoke | 读写设置、API Key 是否已配置 | M-IPC + M-CFG |
| File | send / invoke | 清理目录、打开工作目录 | M-IPC + M-FM |
| Categories | invoke | 分区列表（供下拉框） | M-IPC + M-BU |

> 通道命名、preload API 签名见 [detailed-design.md §4](./detailed-design.md#4-ipc-协议设计)。

### 5.3 与 UI 的阶段对齐

Pipeline 推送的阶段与 PRD 主流程一一对应：

```
parse → download → subtitle → translate → upload → cleanup(ask)
```

渲染层按 `PipelineEvent` 驱动进度面板；失败态支持重试本阶段、查看日志、打开文件夹（PRD §5.2）。

---

## 6. 部署与打包架构

### 6.1 运行时组成

```
应用安装包
├── Electron 壳 (Main + Renderer 编译产物)
├── extraResources/
│   └── bin/{platform}/{arch}/
│       ├── yt-dlp
│       └── ffmpeg
└── assets/ (图标等)
```

### 6.2 构建流水线（概要）

```mermaid
flowchart LR
    A[scripts: 按 OS/架构下载 binary] --> B[Vite/tsc 编译]
    B --> C[electron-builder 打包]
    C --> D1[Windows NSIS/便携]
    C --> D2[macOS DMG]
```

| 步骤 | 说明 |
|------|------|
| Binary 准备 | 构建前下载 yt-dlp、ffmpeg 至 `bin/`，打包时 `extraResources` 打入 |
| 首次启动 | Main 校验 binary 存在性；设置页展示内嵌版本号 |
| 分发产物 | Windows：安装包或便携版（实现阶段二选一）；macOS：DMG（签名/公证属发布风险，非 v1 功能） |

### 6.3 平台差异（架构关注）

| 平台 | 架构注意点 |
|------|------------|
| Windows | DPAPI 等 OS 级辅助加密（与 safeStorage 配合） |
| macOS | Gatekeeper / Notarization 影响分发，不改变模块划分 |
| Linux | **不构建、不打包** |

---

## 7. 里程碑与模块交付映射

与 PRD §9 对齐，按模块聚合交付物：

| 里程碑 | 交付目标 | 涉及模块 | 验收侧重 |
|--------|----------|----------|----------|
| **M1** | 链接解析 + 下载 + 本地目录 | M-URL、M-MD、M-DL、M-FM、M-VL（部分）、M-IPC（最小）、M-UI（预览+下载进度） | 合法链接可下 MP4；1080p 或回退提示 |
| **M2** | DeepSeek 字幕/元数据翻译 | M-SP、M-TR、M-CFG（Key 状态）、M-PL（至 translate 止） | 中文 SRT、标题/描述/标签符合 PRD |
| **M3** | B站扫码 + 草稿上传 | M-BA、M-BU、M-PL（完整）、M-UI（分区/版权/登录） | 草稿箱可见稿件；登录持久化 |
| **M4** | UI/异常/安装包 | 全模块联调、M-IPC 完整、打包脚本 | PRD §8 验收表 |

**建议实施顺序**：M1 → M2 → M3 → M4；**M-BU 适配层**应在 M3 启动前完成接口可行性验证（见 §8）。

---

## 8. 风险与待决事项

| # | 事项 | 影响模块 | 状态 | 对策 |
|---|------|----------|------|------|
| 1 | B站 Web 投稿/草稿接口可用性 | M-BU、M-BA | **待验证** | 保持上传适配层抽象；M3 前 spike |
| 2 | 字幕随稿上传是否支持 | M-BU | **待验证** | 已确认策略：优先 API，失败则本地 SRT + 手动指引 |
| 3 | yt-dlp 对 YouTube 变更 | M-MD、M-DL | 持续 | 随版本发布更新 binary |
| 4 | DeepSeek 限流/不可用 | M-TR | 已知 | 重试 + 阶段失败保留媒体 |
| 5 | 非官方 B站接口变更 | M-BA、M-BU | 持续 | 适配层独立替换 |
| 6 | macOS 代码签名与公证 | 打包 | **发布前** | 不影响开发期模块划分 |
| 7 | 版权与平台 ToS | 产品 | 已知 | 免责声明；不提供绕过限制能力 |

---

## 9. 范围边界（架构视角）

以下能力**不纳入** v1 模块设计（与 PRD §6 一致）：

- 批量队列、任务历史与恢复
- 应用内 DeepSeek Key 配置
- 封面下载/上传、视频剪辑、自动选分区
- Linux 客户端、双语字幕、系统托盘通知
- 内置代理、多账号、权限系统

---

## 10. 文档关系

```mermaid
flowchart TB
    PRD[PRD.md 产品需求]
    HLD[architecture-design.md 本文档]
    DD[detailed-design.md 详细设计]

    PRD --> HLD
    HLD --> DD
```

| 文档 | 内容层级 |
|------|----------|
| PRD | 做什么、验收标准、范围 |
| **本文档** | 模块是什么、如何协作、部署与里程碑 |
| detailed-design | 怎么做：接口、目录、IPC 明细、测试 |

---

## 附录 A：确认记录

| 确认项 | 结论 |
|--------|------|
| 与 detailed-design 关系 | 概要在上，详细设计保持现状，并存 |
| 文档文件名 | `architecture-design.md` |
| 字幕上传策略 | 优先随稿上传，失败降级本地 SRT + 手动指引 |
| B站设计粒度 | 认证 + 上传适配层职责边界，不写具体 HTTP |
| 概要章节范围 | 模块与依赖、数据流、IPC 概览、部署、里程碑、风险 |
| 前端技术栈 | Vite + React 18 + Ant Design + TypeScript |
