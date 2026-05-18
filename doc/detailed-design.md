# 详细设计文档：YouTube → B站 视频搬运工具

| 版本 | 日期 | 说明 |
|------|------|------|
| v0.1 | 2026-05-18 | 初稿：架构、模块拆解、接口定义、数据流、测试策略 |
| v0.2 | 2026-05-18 | 确认前端技术选型：Vite + Ant Design + React |

---

## 1. 架构总览

### 1.1 进程模型

```
┌──────────────────────────────────────────────────┐
│                  Electron App                     │
│                                                  │
│  ┌──────────┐       IPC         ┌─────────────┐ │
│  │ Renderer │ ◄──────────────► │ Main Process│ │
│  │ (React)  │                   │  (Node.js)  │ │
│  └──────────┘                   └──────┬──────┘ │
│                                        │         │
│              ┌─────────────────────────┼─────┐   │
│              │     Core Modules        │     │   │
│              │  ┌──────┐ ┌────────┐   │     │   │
│              │  │pipeline│ │config │   │     │   │
│              │  └──┬───┘ └────────┘   │     │   │
│              │     │                   │     │   │
│              │  ┌──┼───────┬──────────┼──┐  │   │
│              │  │url│download│subtitles│..│  │   │
│              │  └──┴───────┴──────────┴──┘  │   │
│              └──────────────────────────────┘   │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │  External Dependencies                    │   │
│  │  yt-dlp  │  ffmpeg  │  DeepSeek API  │ B站 │   │
│  └──────────────────────────────────────────┘   │
└──────────────────────────────────────────────────┘
```

- **Renderer Process**：React UI，仅负责展示与用户交互，所有业务逻辑通过 IPC 委托给 Main Process。
- **Main Process**：运行所有 Core Modules，调用 yt-dlp、ffmpeg、DeepSeek API、B站接口，管理文件系统。

### 1.2 设计原则

| 原则 | 说明 |
|------|------|
| 模块独立 | 每个 Core Module 仅通过接口对外暴露，可单独 mock 测试 |
| 单向依赖 | Pipeline 依赖各模块，模块间不互相依赖 |
| 主进程集中 | 所有 I/O、子进程、HTTP 调用集中在 Main Process |
| 渲染进程纯展示 | Renderer 不直接访问文件系统、网络或子进程 |

---

## 2. 目录结构

```
youtube-to-bilibili/
├── doc/
│   └── detailed-design.md          # 本文档
├── docs/
│   └── PRD.md                      # 产品需求文档
├── src/
│   ├── shared/                     # 共享类型与常量
│   │   ├── types.ts                # VideoMetadata, SubtitleCue, PipelineEvent 等
│   │   ├── errors.ts               # 自定义异常类
│   │   ├── ipc-channels.ts         # IPC 通道名称常量
│   │   └── constants.ts            # 业务常量（大小限制、重试次数等）
│   │
│   ├── core/                       # 核心业务模块（每个目录为一个独立模块）
│   │   ├── url-parser/
│   │   │   ├── index.ts            # 模块入口，导出 public API
│   │   │   ├── url-parser.ts       # URL 解析实现
│   │   │   └── url-parser.test.ts
│   │   ├── metadata/
│   │   │   ├── index.ts
│   │   │   ├── metadata-fetcher.ts # 通过 yt-dlp 拉取元数据
│   │   │   └── metadata-fetcher.test.ts
│   │   ├── downloader/
│   │   │   ├── index.ts
│   │   │   ├── downloader.ts       # yt-dlp 下载器
│   │   │   └── downloader.test.ts
│   │   ├── subtitle/
│   │   │   ├── index.ts
│   │   │   ├── subtitle-parser.ts  # SRT/VTT 解析
│   │   │   ├── subtitle-writer.ts  # SRT 重建
│   │   │   ├── subtitle-parser.test.ts
│   │   │   └── subtitle-writer.test.ts
│   │   ├── translator/
│   │   │   ├── index.ts
│   │   │   ├── translator.ts       # DeepSeek API 调用
│   │   │   ├── prompt-templates.ts # 翻译 Prompt 模板
│   │   │   └── translator.test.ts
│   │   ├── bilibili/
│   │   │   ├── auth/
│   │   │   │   ├── index.ts
│   │   │   │   ├── auth.ts         # 扫码登录、Token 管理
│   │   │   │   └── auth.test.ts
│   │   │   └── uploader/
│   │   │       ├── index.ts
│   │   │       ├── uploader.ts     # 稿件上传
│   │   │       └── uploader.test.ts
│   │   ├── file-manager/
│   │   │   ├── index.ts
│   │   │   ├── file-manager.ts     # 工作目录、清理
│   │   │   └── file-manager.test.ts
│   │   ├── config/
│   │   │   ├── index.ts
│   │   │   ├── config-store.ts     # 设置读写
│   │   │   └── config-store.test.ts
│   │   ├── pipeline/
│   │   │   ├── index.ts
│   │   │   ├── pipeline.ts         # 流程编排
│   │   │   ├── pipeline.test.ts
│   │   │   └── integration.test.ts # 集成测试
│   │   └── validators/
│   │       ├── index.ts
│   │       ├── video-validator.ts  # B站规格校验（大小、时长、格式）
│   │       └── video-validator.test.ts
│   │
│   ├── main/                       # Electron 主进程
│   │   ├── index.ts                # 主进程入口
│   │   ├── window.ts               # 窗口管理
│   │   ├── ipc/
│   │   │   ├── index.ts            # IPC 注册
│   │   │   ├── pipeline-handlers.ts
│   │   │   ├── auth-handlers.ts
│   │   │   ├── config-handlers.ts
│   │   │   └── file-handlers.ts
│   │   └── preload.ts              # contextBridge 暴露给渲染进程
│   │
│   └── renderer/                   # React 前端
│       ├── index.html
│       ├── index.tsx
│       ├── App.tsx
│       ├── components/
│       │   ├── UrlInput.tsx
│       │   ├── MetadataPreview.tsx
│       │   ├── ProgressPanel.tsx
│       │   ├── PublishOptions.tsx  # 分区选择、版权声明
│       │   ├── QrLogin.tsx
│       │   ├── FileCleanupDialog.tsx
│       │   ├── SettingsPanel.tsx
│       │   └── ErrorDisplay.tsx
│       ├── hooks/
│       │   ├── usePipeline.ts      # 流程状态管理
│       │   ├── useAuth.ts          # 登录状态
│       │   └── useConfig.ts        # 设置
│       └── services/
│           └── ipc-client.ts       # IPC 调用封装
│
├── assets/                         # 静态资源（图标等）
├── scripts/                        # 构建/打包/下载二进制脚本
├── package.json
├── tsconfig.json
├── electron-builder.yml            # 打包配置
└── vitest.config.ts                # 测试配置
```

> 注：`src/shared/` 仅供类型引用，不包含运行时逻辑，不引入第三方依赖。

---

## 3. 模块详细设计

### 3.1 模块依赖关系图

```mermaid
flowchart TD
    subgraph "Renderer (React)"
        UI[React Components]
    end

    subgraph "Main Process"
        IPC[IPC Handlers]
        PL[pipeline]
        CFG[config]

        PL --> UP[url-parser]
        PL --> MD[metadata]
        PL --> DL[downloader]
        PL --> SP[subtitle]
        PL --> TR[translator]
        PL --> BA[bilibili/auth]
        PL --> BU[bilibili/uploader]
        PL --> FM[file-manager]
        PL --> VL[validators]
        PL --> CFG
    end

    UI <-->|IPC| IPC
    IPC --> PL

    DL -->|exec| YT[yt-dlp binary]
    DL -->|exec| FF[ffmpeg binary]
    MD -->|exec| YT
    TR -->|HTTP| DS[DeepSeek API]
    BA -->|HTTP| BL[B站 API]
    BU -->|HTTP| BL
```

**依赖规则**：
- 核心模块之间**不直接互相引用**，仅通过 `shared/types.ts` 共享类型。
- `pipeline` 是唯一的编排层，持有所有模块的引用。
- 每个模块暴露统一的 `index.ts`，内部实现不导出。

---

### 3.2 模块接口定义

#### 3.2.1 shared/types.ts（核心类型）

```typescript
// ===== 视频相关 =====
export interface VideoMetadata {
  videoId: string;           // YouTube video ID
  title: string;             // 原标题
  description: string;       // 原描述
  durationSeconds: number;
  availableFormats: VideoFormat[];
  hasManualSubtitle: boolean;
  hasAutoSubtitle: boolean;
  thumbnailUrl: string;
}

export interface VideoFormat {
  formatId: string;
  resolution: string;        // "1080p", "720p", etc.
  filesizeBytes: number | null;
  ext: string;               // "mp4", "webm"
}

export type QualityPreference = '1080p' | '720p' | 'best';

// ===== 字幕相关 =====
export interface SubtitleCue {
  index: number;
  start: string;             // "00:00:01,500"
  end: string;
  text: string;
}

export interface SubtitleDownloadResult {
  filePath: string;          // 下载的原始字幕路径
  format: 'srt' | 'vtt';
  isManual: boolean;         // 是否人工字幕
  cues: SubtitleCue[];
}

// ===== 翻译相关 =====
export interface TranslationResult {
  translatedSubtitles: SubtitleCue[] | null;  // null = 无字幕
  translatedTitle: string;
  translatedDescription: string;
  tags: string[];            // 3-10 个
}

// ===== B站上传相关 =====
export interface PublishOptions {
  tid: number;               // 分区 ID
  copyright: 1 | 2;         // 1=自制 2=转载
  source?: string;           // 转载来源说明（转载时必填）
}

export interface UploadResult {
  success: boolean;
  message: string;
}

// ===== 管线事件（通过 IPC 推送到 UI） =====
export type PipelineEvent =
  | { stage: 'parse';       status: 'start' | 'done' | 'error'; data?: VideoMetadata; error?: string }
  | { stage: 'download';    status: 'start' | 'progress' | 'done' | 'error'; progress?: DownloadProgress; error?: string }
  | { stage: 'subtitle';    status: 'start' | 'done' | 'error'; data?: SubtitleInfo; error?: string }
  | { stage: 'translate';   status: 'start' | 'progress' | 'done' | 'error'; progress?: TranslationProgress; error?: string }
  | { stage: 'upload';      status: 'start' | 'progress' | 'done' | 'error'; progress?: UploadProgress; error?: string }
  | { stage: 'cleanup';     status: 'ask' };  // 询问用户是否删除

export interface DownloadProgress { percent: number; speed: string; eta: string; }
export interface SubtitleInfo { isManual: boolean; cueCount: number; }
export interface TranslationProgress {
  phase: 'subtitle' | 'title' | 'description' | 'tags';
  batchIndex?: number;
  totalBatches?: number;
}
export interface UploadProgress { percent: number; }

// ===== 配置相关 =====
export interface AppConfig {
  workDir: string;
  defaultTid: number;
  appendSourceLink: boolean;
}
```

#### 3.2.2 url-parser — URL 解析

| 项目 | 说明 |
|------|------|
| 职责 | 校验 YouTube URL 合法性，提取 video ID |
| 输入 | 原始 URL 字符串 |
| 输出 | `{ videoId: string; isValid: boolean }` |
| 外部依赖 | **无**（纯函数） |
| 测试方式 | 提供合法/非法 URL 列表，断言输出 |

```typescript
// index.ts — public API
export function parseYoutubeUrl(rawUrl: string): ParseResult;
export function extractVideoId(rawUrl: string): string | null;

export interface ParseResult {
  valid: boolean;
  videoId: string | null;
  error?: string;  // "非YouTube链接" / "不支持的URL格式"
}
```

**覆盖率要求**：≥95%，因为纯函数无副作用。

#### 3.2.3 metadata — 元数据拉取

| 项目 | 说明 |
|------|------|
| 职责 | 通过 yt-dlp 拉取视频标题、时长、可用格式、字幕信息 |
| 输入 | `videoId: string` |
| 输出 | `VideoMetadata` |
| 外部依赖 | yt-dlp 子进程（通过 `execFile` 可 mock） |
| 测试方式 | mock `child_process.execFile`，提供固定 JSON 输出 |

```typescript
// index.ts — public API
export async function fetchMetadata(videoId: string, ytDlpPath: string): Promise<VideoMetadata>;
```

**设计要点**：
- yt-dlp 使用 `--dump-json` 输出单行 JSON，解析即可。
- 超时时间 30 秒。
- 不可下载（地区限制、私有）时抛出 `MetadataError`。

#### 3.2.4 downloader — 视频下载

| 项目 | 说明 |
|------|------|
| 职责 | 下载视频文件 + 字幕文件，通过 ffmpeg 转封装为 MP4 |
| 输入 | `videoId`, `outputDir`, `quality`, `ytDlpPath`, `ffmpegPath` |
| 输出 | `{ videoPath: string; subtitlePaths: string[] }` |
| 外部依赖 | yt-dlp + ffmpeg 子进程（mock） |
| 测试方式 | mock 子进程，验证参数传递正确；集成测试用真实 binary |

```typescript
// index.ts — public API
export interface DownloadOptions {
  videoId: string;
  outputDir: string;
  quality: QualityPreference;
  ytDlpPath: string;
  ffmpegPath: string;
  onProgress?: (progress: DownloadProgress) => void;
  signal?: AbortSignal;          // 取消
}

export async function downloadVideo(opts: DownloadOptions): Promise<DownloadResult>;
export async function downloadSubtitles(videoId: string, outputDir: string, ytDlpPath: string): Promise<SubtitleFile[]>;

export interface DownloadResult {
  videoPath: string;
  format: string;           // "mp4"
  resolution: string;
  filesizeBytes: number;
}

export interface SubtitleFile {
  filePath: string;
  language: string;
  format: 'srt' | 'vtt';
  isManual: boolean;
}
```

**设计要点**：
- 下载命令：`yt-dlp -f "bestvideo[height<=1080]+bestaudio/best[height<=1080]" --merge-output-format mp4`
- 字幕下载：`yt-dlp --write-subs --write-auto-subs --sub-format srt --skip-download`
- 若视频已为 MP4 H.264 则跳过转封装。
- 下载前后各检查一次磁盘空间。

#### 3.2.5 subtitle — 字幕解析与重建

| 项目 | 说明 |
|------|------|
| 职责 | 解析 SRT/VTT 文件 → 提取纯文本 → 用翻译结果重建 SRT |
| 输入 | 文件路径或文本内容 |
| 输出 | `SubtitleCue[]` / SRT 字符串 |
| 外部依赖 | **无**（纯函数） |
| 测试方式 | 提供示例 SRT/VTT 文件，断言解析结果 |

```typescript
// index.ts — public API
export function parseSubtitle(filePath: string): SubtitleCue[];
export function parseSubtitleString(content: string, format: 'srt' | 'vtt'): SubtitleCue[];
export function splitByBatch(cues: SubtitleCue[], batchSize: number): SubtitleCue[][];
export function reconstructSRT(cues: SubtitleCue[]): string;
```

**设计要点**：
- SRT 解析正则：`/(\d+)\n(\d{2}:\d{2}:\d{2}[.,]\d{3})\s*-->\s*(\d{2}:\d{2}:\d{2}[.,]\d{3})\s*\n([\s\S]*?)(?:\n\n|$)/g`
- VTT 解析：去掉 WEBVTT 头后复用类似逻辑
- `splitByBatch` 返回按 batchSize 分组的 cue 数组，每批 ≤ batchSize 条，供翻译模块并行处理
- SRT 重建保证 UTF-8 BOM 无，纯 UTF-8 编码

#### 3.2.6 translator — DeepSeek 翻译

| 项目 | 说明 |
|------|------|
| 职责 | 调用 DeepSeek API 翻译字幕/标题/描述/生成标签 |
| 输入 | 文本 + 翻译类型 |
| 输出 | 翻译后的文本 |
| 外部依赖 | DeepSeek API（HTTP fetch，可 mock） |
| 测试方式 | mock fetch，验证请求体与 prompt；断言响应解析 |

```typescript
// index.ts — public API
export class Translator {
  constructor(apiKey: string, baseUrl?: string);

  translateSubtitles(cues: SubtitleCue[], signal?: AbortSignal): Promise<SubtitleCue[]>;
  translateTitle(title: string, signal?: AbortSignal): Promise<string>;
  translateDescription(description: string, signal?: AbortSignal): Promise<string>;
  generateTags(input: TagInput, signal?: AbortSignal): Promise<string[]>;
}

export interface TagInput {
  title: string;
  description: string;
  subtitleSummary?: string;  // 字幕前 500 字，辅助理解内容
}
```

**设计要点**：
- API：`POST https://api.deepseek.com/v1/chat/completions`（OpenAI 兼容）
- Model：`deepseek-chat`
- 字幕翻译：每批 ≤ 80 条 cue，model context 足够
- 重试：单次调用失败（429/5xx/超时）最多重试 2 次，间隔 1s/3s 指数退避
- 温度：字幕翻译 0.1（要求准确），标题/描述 0.3，标签 0.5
- **翻译结果格式由 Prompt 严格约束**（见 `prompt-templates.ts`），返回结构化的 JSON 便于解析

```typescript
// prompt-templates.ts 片段示意
export const SUBTITLE_TRANSLATION_PROMPT = `
你是一个专业的视频字幕翻译。将以下 SRT 字幕条目从原文翻译为简体中文。

要求：
- 保留每个条目的编号和时间轴不变
- 专有名词保留英文并在首次出现时括号标注中文
- 输出格式为 JSON 数组：[{"index":1,"text":"翻译后文本"},...]

输入字幕：
{cues_json}
`;
```

#### 3.2.7 bilibili/auth — B站认证

| 项目 | 说明 |
|------|------|
| 职责 | 二维码登录 + Token 加密存储 + 登录状态验证 |
| 输入 | — |
| 输出 | — |
| 外部依赖 | B站 HTTP 接口 + safeStorage（加密） |
| 测试方式 | mock HTTP 响应，mock safeStorage |

```typescript
// index.ts — public API
export class BilibiliAuth {
  constructor(encryptionKey: string);  // 由 Electron safeStorage 提供

  generateQRCode(): Promise<{ url: string; qrcodeKey: string }>;
  pollLogin(qrcodeKey: string, timeoutMs?: number): Promise<LoginResult>;
  verifyLogin(token: AuthToken): Promise<boolean>;
  saveToken(token: AuthToken): Promise<void>;
  loadToken(): Promise<AuthToken | null>;
  clearToken(): Promise<void>;
}

export interface AuthToken {
  sessdata: string;
  biliJct: string;
  dedeUserId: string;
  nickname: string;
}

export interface LoginResult {
  status: 'success' | 'timeout' | 'expired' | 'error';
  token?: AuthToken;
  error?: string;
}
```

**设计要点**：
- 扫码流程：`GET https://passport.bilibili.com/x/passport-login/web/qrcode/generate` → 获取 `url` + `qrcode_key` → 轮询 `GET /x/passport-login/web/qrcode/poll?qrcode_key={key}`
- Token 使用 Electron `safeStorage.encryptString()` 加密后写入文件 `{userData}/auth.json`
- 上传前调用 `verifyLogin` 刷新登录态

#### 3.2.8 bilibili/uploader — B站上传

| 项目 | 说明 |
|------|------|
| 职责 | 上传视频文件、元数据、字幕到 B站草稿箱 |
| 输入 | 视频路径 + 翻译结果 + 分区等选项 + AuthToken |
| 输出 | `UploadResult` |
| 外部依赖 | B站 HTTP 接口 |
| 测试方式 | mock HTTP |

```typescript
// index.ts — public API
export class BilibiliUploader {
  uploadToDraft(params: UploadParams): Promise<UploadResult>;
  getCategories(): Promise<Category[]>;
  cancel(): void;
}

export interface UploadParams {
  token: AuthToken;
  videoPath: string;
  title: string;
  description: string;
  tags: string[];
  tid: number;
  copyright: 1 | 2;
  source?: string;
  subtitlePath?: string;     // 中文 SRT
  coverPath?: null;          // v1 不上传封面
  onProgress?: (progress: UploadProgress) => void;
}
```

**设计要点**：
- B站投稿接口为非官方接口，需抽象适配层便于后续替换
- 上传前校验：文件 ≤ 4GB、时长 < 5h、格式为 MP4
- 字幕若接口不支持则附带说明文案，UI 提示用户手动上传
- 上传支持 AbortController 取消

#### 3.2.9 file-manager — 文件管理

| 项目 | 说明 |
|------|------|
| 职责 | 管理工作目录创建、清理、磁盘空间检查 |
| 输入 | 操作类型 + 路径 |
| 输出 | — |
| 外部依赖 | Node.js `fs` |
| 测试方式 | 使用 `fs` mock 或 tmp 目录 |

```typescript
// index.ts — public API
export function createWorkDir(baseDir: string, videoId: string): string;
export function cleanupWorkDir(dir: string): void;
export function getFreeSpace(path: string): number;  // bytes
export function ensureMinFreeSpace(path: string, requiredBytes: number): void;  // throws
```

#### 3.2.10 config — 配置管理

| 项目 | 说明 |
|------|------|
| 职责 | 用户设置的持久化读写、环境变量读取 |
| 输入 | Key-Value |
| 输出 | — |
| 外部依赖 | `fs`（JSON 文件）、`process.env` |
| 测试方式 | mock fs、设置环境变量 |

```typescript
// index.ts — public API
export class ConfigStore {
  constructor(configPath: string);

  getDeepSeekApiKey(): string | null;    // 从 process.env.DEEPSEEK_API_KEY 读
  getConfig(): AppConfig;
  setConfig(partial: Partial<AppConfig>): void;
  getDefaultTid(): number;
  setDefaultTid(tid: number): void;
}
```

**设计要点**：
- 配置持久化为 `{userData}/config.json`
- `getDeepSeekApiKey` 仅读环境变量，不落盘
- 默认工作目录：`{userDocs}/youtube-to-bilibili`

#### 3.2.11 validators — B站约束校验

| 项目 | 说明 |
|------|------|
| 职责 | 校验视频文件是否满足 B站上传要求 |
| 输入 | 文件路径 |
| 输出 | 通过/不通过 + 原因 |
| 外部依赖 | `fs`（读取文件信息） |
| 测试方式 | mock fs.stat, 用临时文件 |

```typescript
// index.ts — public API
export interface ValidationResult {
  valid: boolean;
  errors: string[];    // 不通过时的原因列表
}

export function validateVideoFile(filePath: string): ValidationResult;
export function validateFileSize(filePath: string): ValidationResult;
export function validateDuration(seconds: number): ValidationResult;
```

**约束表**：

| 约束 | 值 | 校验方式 |
|------|-----|---------|
| 文件大小 | ≤ 4GB | `fs.statSync` |
| 时长 | < 5 小时 | 从 metadata 拿 |
| 容器格式 | MP4 | 检查扩展名 |

#### 3.2.12 pipeline — 流程编排

| 项目 | 说明 |
|------|------|
| 职责 | 串行编排下载→翻译→上传全流程，生成 PipelineEvent |
| 输入 | URL + PublishOptions |
| 输出 | `AsyncGenerator<PipelineEvent>` |
| 外部依赖 | 所有 core 模块（通过构造函数注入） |
| 测试方式 | 注入 mock 模块，验证事件顺序；集成测试用真实模块 |

```typescript
// index.ts — public API
export class Pipeline {
  constructor(deps: PipelineDependencies);

  run(url: string, publishOptions: PublishOptions): AsyncGenerator<PipelineEvent, void, void>;
  cancel(): void;
}

export interface PipelineDependencies {
  metadataFetcher: typeof fetchMetadata;
  downloader: typeof downloadVideo & typeof downloadSubtitles;
  subtitleParser: typeof parseSubtitle;
  subtitleWriter: typeof reconstructSRT;
  translator: Translator;
  bilibiliAuth: BilibiliAuth;
  bilibiliUploader: BilibiliUploader;
  fileManager: typeof createWorkDir & typeof cleanupWorkDir & typeof ensureMinFreeSpace;
  configStore: ConfigStore;
  validators: typeof validateVideoFile;
}
```

**编排步骤**：

```
 1. parseUrl(rawUrl)                    → URL 校验
 2. fetchMetadata(videoId)              → 获取元数据
 3. createWorkDir(baseDir, videoId)     → 创建工作目录
 4. ensureMinFreeSpace(workDir, 5GB)    → 磁盘检查
 5. downloadVideo(...)                  → 下载视频
 6. downloadSubtitles(...)              → 下载字幕（若有）
 7. validateVideoFile(videoPath)        → B站约束校验
 8. subtitle.parseSubtitle(filePath)     → 解析字幕（若有）
 9. translator.translateSubtitles(...)  → 翻译字幕（若有）
10. translator.translateTitle(...)      → 翻译标题
11. translator.translateDescription(...)→ 翻译描述
12. translator.generateTags(...)        → 生成标签
13. subtitle.reconstructSRT(...)        → 重建中文字幕
14. auth.verifyLogin(token)            → 验证登录态
15. uploader.uploadToDraft(...)        → 上传草稿
16. emit cleanup ask                    → 询问清理
```

每步执行时 yield PipelineEvent，失败时 yield error 状态并终止。

---

## 4. IPC 协议设计

### 4.1 通道定义

```typescript
// src/shared/ipc-channels.ts

export const IPC = {
  // Pipeline
  PIPELINE_RUN:        'pipeline:run',
  PIPELINE_CANCEL:     'pipeline:cancel',
  PIPELINE_EVENT:      'pipeline:event',      // Main → Renderer

  // Auth
  AUTH_GET_QR:         'auth:get-qr',
  AUTH_POLL_LOGIN:     'auth:poll-login',
  AUTH_GET_STATUS:     'auth:get-status',
  AUTH_LOGOUT:         'auth:logout',

  // Config
  CONFIG_GET:          'config:get',
  CONFIG_SET:          'config:set',
  CONFIG_GET_KEY_STATUS:'config:get-key-status',

  // File
  FILE_CLEANUP:        'file:cleanup',
  FILE_OPEN_DIR:       'file:open-dir',
  FILE_GET_SPACE:      'file:get-space',

  // Categories
  CATEGORIES_GET:      'categories:get',
} as const;
```

### 4.2 调用模式

```
Renderer                          Main
   │                                │
   │── ipcRenderer.invoke('X', arg)─→│  (请求-响应)
   │←──────── result ───────────────│
   │                                │
   │                                │
   │── ipcRenderer.send('X', arg)──→│  (单向触发)
   │                                │
   │                                │── webContents.send('Y', data)──→│ (推送)
   │←──────── event ───────────────│
```

- **invoke**（请求-响应）：配置读写、获取二维码、查询登录态
- **send**（单向触发）：开始搬运、取消搬运、清理文件
- **webContents.send**（主进程推送）：PipelineEvent 流式推送到 Renderer

### 4.3 Preload 桥接

```typescript
// src/main/preload.ts
import { contextBridge, ipcRenderer } from 'electron';

contextBridge.exposeInMainWorld('electronAPI', {
  // Pipeline
  runPipeline: (url: string, options: PublishOptions) =>
    ipcRenderer.send(IPC.PIPELINE_RUN, { url, options }),
  cancelPipeline: () =>
    ipcRenderer.send(IPC.PIPELINE_CANCEL),
  onPipelineEvent: (callback: (event: PipelineEvent) => void) => {
    ipcRenderer.on(IPC.PIPELINE_EVENT, (_, data) => callback(data));
  },

  // Auth
  getQRCode: () => ipcRenderer.invoke(IPC.AUTH_GET_QR),
  pollLogin: (key: string, timeout?: number) =>
    ipcRenderer.invoke(IPC.AUTH_POLL_LOGIN, { key, timeout }),
  getAuthStatus: () => ipcRenderer.invoke(IPC.AUTH_GET_STATUS),
  logout: () => ipcRenderer.invoke(IPC.AUTH_LOGOUT),

  // Config
  getConfig: () => ipcRenderer.invoke(IPC.CONFIG_GET),
  setConfig: (partial: Partial<AppConfig>) =>
    ipcRenderer.invoke(IPC.CONFIG_SET, partial),
  getKeyStatus: () => ipcRenderer.invoke(IPC.CONFIG_GET_KEY_STATUS),

  // File
  cleanupFile: (action: 'delete' | 'keep') =>
    ipcRenderer.send(IPC.FILE_CLEANUP, action),
  openWorkDir: () => ipcRenderer.invoke(IPC.FILE_OPEN_DIR),

  // Categories
  getCategories: () => ipcRenderer.invoke(IPC.CATEGORIES_GET),
});
```

---

## 5. 错误处理策略

### 5.1 错误类型层级

```
AppError (base)
├── UserFacingError        — 可展示给用户的错误
│   ├── UrlParseError      — URL 不合法
│   ├── DownloadError      — 下载失败（含 yt-dlp 输出摘要）
│   ├── SubtitleError      — 字幕下载/解析失败
│   ├── TranslationError   — DeepSeek 调用失败（含重试详情）
│   ├── AuthError          — 登录过期/失败
│   ├── UploadError        — 上传失败（含 B站错误码）
│   ├── ValidationError    — 文件不符合 B站要求
│   └── DiskSpaceError     — 磁盘空间不足
└── InternalError          — 不应展示详情的内部错误
```

### 5.2 模块级处理

每个模块：
- **只抛出本模块定义的错误类型**
- 内部 catch 第三方异常后 wrap 为模块错误
- 错误消息面向开发者，UI 层再做用户友好转换

---

## 6. 测试策略

### 6.1 测试分层

```
         ┌──────────────┐
         │  E2E (v2)    │  ← 待定，非 v1 必须
         ├──────────────┤
         │  集成测试     │  ← pipeline.integration.test.ts
         ├──────────────┤
         │  单元测试     │  ← 每个模块 *.test.ts
         └──────────────┘
```

### 6.2 各模块测试要点

| 模块 | 测试类型 | 关键测试用例 |
|------|---------|-------------|
| url-parser | 单元 | 合法URL→正确ID / 非法URL→error / youtu.be短链 / 带参数URL |
| metadata | 单元(mock yt-dlp) | 正常JSON解析 / 无字幕视频 / 地区限制 / yt-dlp超时 |
| downloader | 单元(mock子进程) | 命令行参数正确性 / 进度回调 / abort取消 / 下载失败 |
| subtitle | 单元 | SRT解析 / VTT解析 / 空文件 / 批量分组 / SRT重建一致性 |
| translator | 单元(mock fetch) | Prompt结构验证 / 成功解析 / 429重试 / 超时重试 / 格式错误 |
| bilibili/auth | 单元(mock HTTP) | 二维码获取 / 轮询成功/超时/过期 / Token存取 / 登录验证 |
| bilibili/uploader | 单元(mock HTTP) | 上传成功 / 文件过大 / 时长超限 / 上传失败 / 取消上传 |
| file-manager | 单元(mock fs) | 目录创建 / 清理 / 空间不足 |
| config | 单元(mock fs) | 读写配置 / 环境变量读取 / 默认值 |
| validators | 单元 | 文件大小超限 / 时长为0 / 正常通过 |
| pipeline | 集成 | 模拟全流程 / 中途取消 / 各阶段失败恢复 |
| pipeline | 单元(mock all) | 事件顺序 / 取消传播 / 错误传播 |

### 6.3 测试工具

- 运行器：Vitest
- Mock：vitest mock + `vi.fn()`
- 覆盖率目标：核心模块 ≥80%，纯函数模块 ≥95%

---

## 7. 构建与打包

### 7.1 构建流程

```
1. 下载 yt-dlp + ffmpeg binary（按 OS/架构）
2. tsc 编译 src/ → dist/
3. electron-builder 打包 dist/ + assets/ + binaries/
```

### 7.2 打包产物

| 平台 | 格式 |
|------|------|
| Windows | NSIS 安装包 (.exe) 或便携版 |
| macOS | DMG |

### 7.3 Binary 管理

- yt-dlp 和 ffmpeg 在 `scripts/download-binaries.ts` 中按平台下载
- 存放于 `bin/{platform}/{arch}/`
- 打包时通过 electron-builder `extraResources` 包含

---

## 8. 技术选型确认

| 选型项 | 决定 |
|--------|------|
| 桌面框架 | Electron |
| 构建工具 | Vite（electron-vite） |
| UI 组件库 | Ant Design |
| 前端框架 | React 18 + TypeScript |
| 下载引擎 | yt-dlp + ffmpeg (内嵌) |
| AI 翻译 | DeepSeek API |
| B站接口 | 方案 A：Web 登录态 + 社区投稿接口 |
| 包管理 | npm |
| 测试 | Vitest，单元测试 + 集成测试 |

## 9. 关键技术风险与在途决策

| # | 事项 | 状态 | 决定时机 |
|---|------|------|---------|
| 1 | B站投稿接口具体实现 | **待验证** | 开发前需验证 Web 登录态方案的草稿箱上传接口是否可用 |
| 2 | 字幕接口是否支持随稿上传 | **待定** | 与事项 1 绑定验证，不支持则走降级路径（§3.3） |
| 3 | macOS 代码签名证书 | **待定** | 发布前解决，开发阶段跳过 |
