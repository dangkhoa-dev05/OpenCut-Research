# Nghiên Cứu Toàn Diện: Dự Án OpenCut

> **Ngày nghiên cứu:** 28/05/2026  
> **Phạm vi:** Toàn bộ codebase — Web App, Desktop App, Rust Core, WASM Layer  

---

## Mục Lục

1. [Tổng Quan Dự Án](#1-tổng-quan-dự-án)
2. [Kiến Trúc Tổng Thể](#2-kiến-trúc-tổng-thể)
3. [Cấu Trúc Monorepo](#3-cấu-trúc-monorepo)
4. [Toolchain & DevOps](#4-toolchain--devops)
5. [apps/web — Ứng Dụng Web (Next.js)](#5-appsweb--ứng-dụng-web-nextjs)
6. [EditorCore — Bộ Não Trung Tâm](#6-editorcore--bộ-não-trung-tâm)
7. [Data Model — Mô Hình Dữ Liệu](#7-data-model--mô-hình-dữ-liệu)
8. [Hệ Thống Params & Animation](#8-hệ-thống-params--animation)
9. [Rendering Pipeline — Luồng Render](#9-rendering-pipeline--luồng-render)
10. [Rust Core & WASM Layer](#10-rust-core--wasm-layer)
11. [Hệ Thống Audio](#11-hệ-thống-audio)
12. [Effects & Masks](#12-effects--masks)
13. [Timeline System](#13-timeline-system)
14. [Media Management](#14-media-management)
15. [Transcription (AI Subtitles)](#15-transcription-ai-subtitles)
16. [Database & Authentication](#16-database--authentication)
17. [Desktop App (GPUI/Rust)](#17-desktop-app-gpuirust)
18. [Deployment & Infrastructure](#18-deployment--infrastructure)
19. [Luồng Dữ Liệu End-to-End](#19-luồng-dữ-liệu-end-to-end)
20. [Các Design Pattern Chủ Đạo](#20-các-design-pattern-chủ-đạo)

---

## 1. Tổng Quan Dự Án

### OpenCut là gì?

OpenCut là một **video editor mã nguồn mở**, miễn phí, chạy trên web, desktop và mobile — tương tự CapCut nhưng hoàn toàn open source. Hiện tại dự án đang trong giai đoạn **viết lại hoàn toàn từ đầu** (rewrite) với kiến trúc mới hoàn toàn khác so với phiên bản cũ (`opencut-classic`).

### Mục tiêu kiến trúc mới

| Tính năng mục tiêu | Giải thích |
|---|---|
| **Editor API** | Các plugin bên thứ ba có thể dùng API để mở rộng editor |
| **Plugin-first architecture** | Toàn bộ hệ thống được thiết kế để hỗ trợ plugin từ đầu |
| **Cross-platform từ 1 codebase** | Web, Desktop, Mobile dùng chung Rust core |
| **MCP Server** | AI agents có thể điều khiển editor qua Model Context Protocol |
| **Headless mode** | Render video tự động không cần UI (batch processing) |
| **Scripting tab** | Người dùng có thể viết script trực tiếp trong editor |

### Trạng thái hiện tại

- `opencut-classic` → phiên bản cũ, vẫn đang chạy tại `opencut.app`
- Rewrite mới → đang phát triển, sẽ deploy tại `new.opencut.app`
- Chưa nhận external contributions trong khi kiến trúc đang được thiết kế

---

## 2. Kiến Trúc Tổng Thể

```
┌─────────────────────────────────────────────────────────────────┐
│                        OpenCut Platform                         │
├─────────────────┬──────────────────────┬────────────────────────┤
│   apps/web      │    apps/desktop      │   apps/mobile (TBD)    │
│   (Next.js)     │    (GPUI/Rust)       │                        │
├─────────────────┴──────────────────────┴────────────────────────┤
│                    TypeScript Editor Layer                       │
│  EditorCore | Timeline | Rendering | Audio | Commands | State   │
├─────────────────────────────────────────────────────────────────┤
│                    rust/wasm (opencut-wasm)                      │
│        Compositor | Effects | GPU | Masks | Time Utils           │
├─────────────────────────────────────────────────────────────────┤
│                    rust/crates (Pure Rust)                       │
│   bridge | compositor | effects | gpu | masks | time            │
└─────────────────────────────────────────────────────────────────┘
```

**Triết lý kiến trúc:**
- **Business logic** sống trong Rust → dùng được trên mọi platform
- **UI layer** trong TypeScript/React (web) hoặc GPUI (desktop) → có thể thay thế
- **WASM bridge** kết nối Rust core với browser JavaScript

---

## 3. Cấu Trúc Monorepo

```
OpenCut-Research/
├── apps/
│   ├── web/          # Ứng dụng web chính (Next.js 16)
│   └── desktop/      # Desktop app (Rust + GPUI)
├── rust/
│   ├── crates/       # Thư viện Rust thuần (không có WASM binding)
│   │   ├── bridge/   # Kiểu dữ liệu dùng chung giữa TS và Rust
│   │   ├── compositor/ # Logic composite frame
│   │   ├── effects/  # Shader effects
│   │   ├── gpu/      # WebGPU pipeline
│   │   ├── masks/    # Alpha masking
│   │   └── time/     # Tính toán thời gian / timecode
│   └── wasm/         # WASM bindings → publish thành npm package "opencut-wasm"
├── docs/             # Tài liệu kỹ thuật nội bộ
├── notes/            # Ghi chú của dev team
├── eslint/           # ESLint shared config
├── package.json      # Root workspace (Bun)
├── turbo.json        # Task pipeline config
├── Cargo.toml        # Rust workspace root
├── biome.json        # JS/TS linter
└── docker-compose.yml # Local dev database
```

### Tại sao là Monorepo?

Monorepo cho phép:
- Chia sẻ types giữa web và desktop
- Chạy build/lint/test song song với Turborepo
- Đảm bảo `opencut-wasm` (Rust) được build trước khi `apps/web` build
- Một `bun.lock` duy nhất tránh version conflicts

---

## 4. Toolchain & DevOps

### Package Manager: **Bun**

```json
"packageManager": "bun@1.2.18"
```

Bun thay thế Node.js + npm/yarn. Nhanh hơn đáng kể trong install và script execution.

### Build Orchestration: **Turborepo**

`turbo.json` định nghĩa dependency graph giữa các tasks:

```json
{
  "tasks": {
    "build": {
      "dependsOn": ["^build"],      // Build dependencies trước
      "outputs": [".next/**"],      // Cache output
      "env": ["DATABASE_URL", ...]  // Env vars ảnh hưởng cache
    },
    "dev": {
      "persistent": true,           // Process chạy liên tục
      "cache": false                // Không cache dev mode
    }
  }
}
```

**Lệnh chính:**
```bash
bun run dev:web      # Chạy web app ở chế độ dev
bun run build:wasm   # Compile Rust → WASM (cần chạy khi thay đổi Rust)
bun run dev:wasm     # Watch Rust files, auto rebuild WASM
bun run build:web    # Build production web app
bun run deploy:web   # Deploy lên Cloudflare
```

### Linting & Formatting

| Tool | Mục đích |
|---|---|
| **Biome** | Fast JS/TS linter (thay thế ESLint cho phần lớn) |
| **ESLint** | Vẫn dùng cho Next.js specific rules |
| **Prettier** | Code formatting |
| **TypeScript 6** | Type checking |

### CI/CD: GitHub Actions (`.github/`)

Chạy type check, lint, build trên mỗi PR.

---

## 5. apps/web — Ứng Dụng Web (Next.js)

### Cấu trúc thư mục

```
apps/web/
├── src/
│   ├── app/              # Next.js App Router routes
│   ├── components/       # Shared UI components
│   ├── core/             # EditorCore singleton + managers
│   ├── timeline/         # Timeline logic, store, components
│   ├── editor/           # Editor-level state (panels, menus)
│   ├── rendering/        # Shared rendering types
│   ├── services/         # Services (renderer, compositor)
│   ├── project/          # Project types, managers
│   ├── media/            # Media handling (upload, decode, waveform)
│   ├── audio/            # Audio playback utilities
│   ├── effects/          # Effect definitions + registry
│   ├── masks/            # Mask definitions + registry
│   ├── animation/        # Keyframe animation system
│   ├── params/           # Param value system
│   ├── commands/         # Command pattern base + namespaces
│   ├── selection/        # Selection state management
│   ├── transcription/    # AI-powered subtitle generation
│   ├── export/           # Export types + download utilities
│   ├── sounds/           # Freesound library integration
│   ├── stickers/         # Sticker library system
│   ├── subtitles/        # SRT/ASS parser + timeline insertion
│   ├── gradients/        # Gradient parsing + rendering
│   ├── background/       # Background blur presets
│   ├── text/             # Text rendering utilities
│   ├── fonts/            # Font atlas system
│   ├── graphics/         # Vector graphic definitions
│   ├── ripple/           # Ripple edit (cascade delete)
│   ├── fps/              # Frame rate utilities
│   ├── diagnostics/      # Performance diagnostics
│   ├── auth/             # Auth client
│   ├── db/               # Database schema + Drizzle ORM
│   ├── wasm/             # WASM module bridge
│   └── utils/            # General utilities
├── public/               # Static assets
│   ├── flags/            # 200+ quốc kỳ SVG
│   ├── fonts/            # Font atlas AVIF chunks
│   ├── icons/            # PWA icons
│   └── effects/          # Effect preview images
├── migrations/           # Drizzle SQL migration files
└── scripts/              # Build scripts (generate font sprites, ...)
```

### Routes (`src/app/`)

```
app/
├── page.tsx            → / (Landing page)
├── layout.tsx          → Root layout với providers
├── globals.css         → Global CSS + Tailwind base
├── metadata.ts         → SEO metadata
├── editor/
│   └── [project_id]/   → /editor/abc123 (Editor chính)
├── projects/           → /projects (Danh sách project)
├── blog/               → /blog (Bài viết)
├── changelog/          → /changelog
├── roadmap/            → /roadmap
├── brand/              → /brand (Branding assets)
├── sponsors/           → /sponsors
├── privacy/            → /privacy
├── terms/              → /terms
├── contributors/       → /contributors
└── api/
    ├── auth/[...all]/  → Better-auth API (login, oauth, sessions)
    ├── feedback/       → User feedback submission
    ├── health/         → Health check endpoint
    └── sounds/         → Freesound proxy API
```

### Deployment Config

| File | Mục đích |
|---|---|
| `open-next.config.ts` | Cấu hình deploy Next.js lên Cloudflare Workers |
| `wrangler.jsonc` | Cloudflare Workers config |
| `Dockerfile` | Containerized deployment option (VPS) |

### Environment Variables

```bash
# Public (exposed to browser)
NEXT_PUBLIC_SITE_URL=https://new.opencut.app
NEXT_PUBLIC_MARBLE_API_URL=https://marble-api.example.com  # CMS API

# Server-only
DATABASE_URL=postgresql://...
BETTER_AUTH_SECRET=random-secret-key
UPSTASH_REDIS_REST_URL=https://...     # Redis cho caching
UPSTASH_REDIS_REST_TOKEN=...
MARBLE_WORKSPACE_KEY=...               # CMS workspace
FREESOUND_CLIENT_ID=...                # Sound effects library
FREESOUND_API_KEY=...
```

---

## 6. EditorCore — Bộ Não Trung Tâm

File: `src/core/index.ts`

`EditorCore` là **Singleton** — tồn tại một instance duy nhất trong suốt một editor session. Nó gắn kết tất cả các manager lại với nhau.

```typescript
export class EditorCore {
  private static instance: EditorCore | null = null;

  // Tất cả các subsystem
  public readonly timeline:    TimelineManager;
  public readonly command:     CommandManager;
  public readonly playback:    PlaybackManager;
  public readonly scenes:      ScenesManager;
  public readonly project:     ProjectManager;
  public readonly media:       MediaManager;
  public readonly renderer:    RendererManager;
  public readonly save:        SaveManager;
  public readonly audio:       AudioManager;
  public readonly selection:   SelectionManager;
  public readonly clipboard:   ClipboardManager;
  public readonly diagnostics: DiagnosticsManager;
}
```

### Thứ tự khởi tạo (quan trọng!)

```
1. registerDefaultEffects()     ← Đăng ký tất cả shader effects
2. registerDefaultMasks()       ← Đăng ký tất cả mask types
3. CommandManager               ← Phải đầu tiên (các manager khác dùng nó)
4. TimelineManager
5. PlaybackManager
6. ScenesManager
7. ProjectManager
8. MediaManager
9. RendererManager
10. SaveManager
11. AudioManager
12. SelectionManager
13. ClipboardManager
14. DiagnosticsManager
15. registerTranscriptionDiagnostics()
16. playback.bindTimelineScope() ← Kết nối playback với timeline
17. command.registerReactor()    ← Tự động dọn track trống
18. save.start()                 ← Bắt đầu auto-save
```

### Reactor Pattern

Ngay sau khi khởi tạo, `EditorCore` đăng ký một "reactor" — một callback chạy sau mỗi command execution:

```typescript
this.command.registerReactor(() => {
  // Tự động xóa overlay/audio tracks trống
  const prunedTracks = {
    ...tracks,
    overlay: tracks.overlay.filter((t) => t.elements.length > 0),
    audio:   tracks.audio.filter((t)   => t.elements.length > 0),
  };
  if (prunedTracks.overlay.length !== tracks.overlay.length || ...) {
    this.timeline.updateTracks(prunedTracks);
  }
});
```

**Tại sao cần reactor?** Khi user xóa element cuối cùng trên một track, track đó trở nên trống. Reactor tự động dọn dẹp — không cần mỗi lệnh xóa tự lo việc này.

### Các Manager — Tóm Tắt

#### CommandManager (`commands.ts`)

Quản lý undo/redo. Mỗi action của user là một `Command` object:

```typescript
interface CommandHistoryEntry {
  command: Command;               // Chứa execute() và undo()
  previousSelection: Snapshot;   // Selection trước khi chạy
  selectionOverride?: Snapshot;  // Selection sau khi chạy (nếu cần)
}
```

- `execute({ command })` → chạy command, push vào history, clear redo stack
- `undo()` → pop từ history, chạy `command.undo()`
- `redo()` → pop từ redo stack, chạy `command.execute()` lại
- **Ripple mode**: Nếu `isRippleEnabled = true`, sau mỗi delete/trim sẽ tự dịch chuyển tất cả elements phía sau

#### PlaybackManager (`playback-manager.ts`)

Điều khiển playback như một media player:

```typescript
// State nội bộ
isPlaying: boolean
currentTime: number       // MediaTime (giây, float)
volume: number            // 0.0 → 1.0
muted: boolean
isScrubbing: boolean      // User đang kéo playhead

// 3 loại listener
listeners:       Set<()  => void>  // State thay đổi chung
updateListeners: Set<()  => void>  // Mỗi frame (60fps)
seekListeners:   Set<(t) => void>  // Khi seek
```

Dùng `requestAnimationFrame` để tính thời gian playback chính xác, tự động dừng khi đến cuối timeline.

**Latency compensation**: Khi bắt đầu play, ghi lại `playbackStartWallTime` (đồng hồ thực) và `playbackStartContextTime` (AudioContext time) để sync audio/video.

#### SaveManager (`save-manager.ts`)

Auto-save thông minh với debounce:

```
User thay đổi timeline
       ↓
markDirty() → đặt timer 800ms
       ↓ (nếu có thay đổi mới trong 800ms, reset timer)
       ↓ (sau 800ms yên tĩnh)
triggerSave() → serialize project → lưu vào storage
```

- `pause()` / `resume()`: Tắt auto-save tạm thời (dùng khi import hàng loạt file)
- `flush()`: Force save ngay lập tức (dùng trước khi đóng tab)
- `getIsDirty()`: `true` nếu có pending save

#### AudioManager (`audio-manager.ts`)

Hệ thống phức tạp nhất. Xem chi tiết tại [Mục 11](#11-hệ-thống-audio).

#### SelectionManager (`selection-manager.ts`)

Quản lý selection state với 3 loại mutually exclusive:

```typescript
type EditorSelectionKind = "elements" | "keyframes" | "mask-points"
```

Khi chọn elements thì clear keyframes. Khi chọn keyframes thì clear elements. Hỗ trợ shift-click range select cho keyframes qua `keyframeSelectionAnchor`.

---

## 7. Data Model — Mô Hình Dữ Liệu

Toàn bộ project được biểu diễn bằng một cây object thuần TypeScript, **serializable** (có thể JSON stringify/parse):

```
TProject
├── metadata: TProjectMetadata
│   ├── id: string
│   ├── name: string
│   ├── thumbnail?: string (URL)
│   ├── duration: MediaTime
│   ├── createdAt: Date
│   └── updatedAt: Date
├── settings: TProjectSettings
│   ├── fps: FrameRate              (từ opencut-wasm)
│   ├── canvasSize: { width, height }
│   ├── canvasSizeMode: "preset" | "custom"
│   └── background: TBackground     ("color" | "blur")
├── scenes: TScene[]
├── currentSceneId: string
├── version: number                 (migration versioning)
└── timelineViewState?: { zoomLevel, scrollLeft, playheadTime }
```

### Scene → Tracks → Elements

```
TScene
├── id, name, isMain
├── bookmarks: Bookmark[]    (điểm đánh dấu trên timeline)
└── tracks: SceneTracks
    ├── main: VideoTrack         (track video chính — luôn tồn tại)
    ├── overlay: OverlayTrack[]  (video/text/graphic/effect overlay)
    └── audio: AudioTrack[]      (nhạc nền, SFX)
```

### Các loại Track

```typescript
VideoTrack   → elements: (VideoElement | ImageElement)[]
TextTrack    → elements: TextElement[]
AudioTrack   → elements: AudioElement[]
GraphicTrack → elements: (StickerElement | GraphicElement)[]
EffectTrack  → elements: EffectElement[]
```

### Các loại Element

Mọi element đều kế thừa `BaseTimelineElement`:

```typescript
interface BaseTimelineElement {
  id: string
  name: string
  duration: MediaTime       // Thời lượng hiển thị trên timeline
  startTime: MediaTime      // Vị trí bắt đầu trên timeline
  trimStart: MediaTime      // Cắt bao nhiêu giây ở đầu source
  trimEnd: MediaTime        // Cắt bao nhiêu giây ở cuối source
  sourceDuration?: MediaTime
  animations?: ElementAnimations  // Keyframe data
  params: ParamValues             // Tất cả properties (vị trí, màu, opacity, ...)
}
```

| Element Type | Thêm fields | Dùng cho |
|---|---|---|
| `VideoElement` | `mediaId`, `retime`, `effects[]`, `masks[]` | Video clip |
| `ImageElement` | `mediaId`, `effects[]`, `masks[]` | Ảnh tĩnh |
| `TextElement` | `effects[]` | Text overlay |
| `AudioElement` | `sourceType: "upload" | "library"`, `retime` | Âm thanh |
| `StickerElement` | `stickerId`, `intrinsicWidth/Height` | Animated sticker |
| `GraphicElement` | `definitionId`, `effects[]`, `masks[]` | Vector graphic |
| `EffectElement` | `effectType: string` | Effect toàn frame |

### RetimeConfig — Tua nhanh/chậm

```typescript
interface RetimeConfig {
  rate: number         // 0.5 = chậm 2x, 2.0 = nhanh 2x
  maintainPitch?: boolean  // Có giữ pitch âm thanh khi retime không
}
```

---

## 8. Hệ Thống Params & Animation

### Params — Kho Lưu Trữ Properties

`ParamValues = Record<string, number | string | boolean>`

Mọi property có thể keyframe được đều lưu trong `params`. Keys dùng dot notation:

```typescript
// Transform
"transform.positionX"  → number
"transform.positionY"  → number
"transform.scaleX"     → number
"transform.scaleY"     → number
"transform.rotate"     → number (degrees)

// Hiển thị
"opacity"              → number (0–1)
"blendMode"            → string
"volume"               → number (0–1)

// Text
"color"                → string (hex)
"fontSize"             → number
"fontFamily"           → string
...
```

### Tại sao dùng flat key-value thay vì nested object?

1. **Dễ keyframe**: Mỗi key là một "channel" độc lập có thể animate
2. **Dễ merge**: Khi update một property, chỉ cần override key đó
3. **Dễ serialize**: Flat object → JSON trivially
4. **Generic**: Effect params cũng dùng cùng format (`effects.blur.params.amount`)

### Animation System

File: `src/animation/types.ts`

**13 animatable property paths** được định nghĩa sẵn:

```typescript
const ANIMATION_PROPERTY_PATHS = [
  "transform.positionX", "transform.positionY",
  "transform.scaleX",    "transform.scaleY",
  "transform.rotate",
  "opacity", "volume", "color",
  "background.color",
  // + background position, size, blur, ...
] as const
```

Ngoài ra còn có dynamic paths:
- `GraphicParamPath`: `"params.rotation"` — param của graphic definition
- `EffectParamPath`: `"effects.blur.params.amount"` — param của một effect cụ thể

### Keyframe Types

```typescript
// Cho số (position, scale, opacity, volume, ...)
interface ScalarAnimationKey {
  time: MediaTime
  value: number
  tangentMode: "auto" | "aligned" | "broken" | "flat"
  segmentType: "step" | "linear" | "bezier"
  extrapolation: "hold" | "linear"
  handleIn:  CurveHandle  // { dt, dv } — Bezier handle
  handleOut: CurveHandle
}

// Cho string/boolean (color, blendMode, ...)
interface DiscreteAnimationKey {
  time: MediaTime
  value: string | boolean
  // Không có Bezier handles — chỉ hold interpolation
}
```

### Channel Layout — Cách Interpolate

Mỗi param có một `ChannelLayout` định nghĩa cách decompose và interpolate:

```typescript
// LeafChannel: 1 component (số, boolean, string)
{ kind: "leaf", component: { key: "value", valueKind: "scalar" }, easingMode: "independent" }

// CompositeChannel: nhiều components (color = r, g, b, a)
{ kind: "composite", components: ["r", "g", "b", "a"], easingMode: "shared" | "independent" }
```

Màu sắc được decompose thành RGBA linear để interpolate đúng (tránh banding khi blend màu trong gamma sRGB).

---

## 9. Rendering Pipeline — Luồng Render

### Tổng quan

```
Timeline Data (TProject)
        ↓
   Scene Builder          → Xây dựng "render tree" từ tracks
        ↓
   Render Tree (Nodes)    → Cây node mô tả những gì cần vẽ
        ↓
  Canvas Renderer (TS)    → Orchestrate frame rendering
        ↓
 Frame Descriptor (TS)    → Mô tả 1 frame: textures + layers
        ↓
 WASM Compositor (Rust)   → GPU-accelerated compositing
        ↓
    WebGPU Canvas          → Output hiển thị trên màn hình
```

### Scene Builder (`services/renderer/scene-builder.ts`)

Chuyển đổi timeline data → render tree nodes:

```typescript
buildTrackNodes({
  tracks,           // SceneTracks từ active scene
  mediaAssets,      // Tất cả media đã upload
  canvasSize,       // { width, height }
  background,       // "color" | "blur"
  currentTime,      // Thời điểm hiện tại để filter elements
})
→ RootNode
```

Với mỗi element trên timeline (đang active tại `currentTime`):
1. Tính vị trí trong source media (`trimStart + (currentTime - startTime) * retime.rate`)
2. Đọc transform params từ `params` / keyframes
3. Tạo node tương ứng (`VideoNode`, `TextNode`, ...)
4. Gắn effects và masks vào node

### Render Tree Nodes

```
RootNode
├── BlurBackgroundNode | ColorNode   (background)
├── VideoNode                        (main track)
├── ImageNode                        (image overlay)
├── TextNode                         (text overlay)
├── StickerNode                      (sticker)
├── GraphicNode                      (vector graphic)
└── EffectLayerNode                  (full-frame effect)
```

Mỗi `VisualNode` có:
- `transform`: position, scale, rotation
- `opacity`, `blendMode`
- `effects[]`: danh sách effect passes
- `mask?`: mask descriptor

### Canvas Renderer (`services/renderer/canvas-renderer.ts`)

Dùng `OffscreenCanvas` để render off-screen:

```typescript
class CanvasRenderer {
  canvas: OffscreenCanvas
  context: OffscreenCanvasRenderingContext2D

  async render({ node, time }) {
    // 1. Resolve render tree (đọc video frames, decode images, ...)
    await resolveRenderTree({ node, renderer: this, time })

    // 2. Build frame descriptor
    const { frame, textures } = await buildFrameDescriptor({ node, renderer: this })

    // 3. Sync textures lên GPU
    wasmCompositor.syncTextures({ textures })

    // 4. Submit frame tới WASM compositor
    wasmCompositor.render({ frame })
  }
}
```

### Frame Descriptor

```typescript
interface FrameDescriptor {
  width: number
  height: number
  clearColor: [r, g, b, a]
  items: FrameItemDescriptor[]    // Danh sách layers
}

type FrameItemDescriptor =
  | { kind: "layer";
      textureId: string;
      transform: QuadTransformDescriptor;   // center, size, rotation, flip
      opacity: number;
      blendMode: BlendMode;
      effectPasses: EffectPass[];
      mask?: LayerMaskDescriptor;
    }
  | { kind: "sceneEffect";
      effectPasses: EffectPass[];           // Effect áp lên toàn frame
    }
```

### WASM Compositor (`services/renderer/compositor/wasm-compositor.ts`)

Singleton, lazy-init:

```typescript
class WasmCompositor {
  syncTextures({ textures }) {
    // Upload textures lên GPU nếu chưa có trong cache
    // External textures (video frame, image): cache by object reference
    // Rendered textures (text, shape): cache by contentHash
  }

  render({ frame }) {
    // Submit FrameDescriptor tới Rust WASM
    // Rust xử lý compositing với WebGPU
  }
}
```

**Caching textures:**
- Video frames: Cache by object reference — nếu `VideoFrame` object giống nhau thì skip upload
- Text/shapes: Cache by `contentHash` — nếu text content + style không đổi thì skip re-render

### GPU Renderer (`services/renderer/gpu-renderer.ts`)

Alternative renderer dùng WebGL trực tiếp (fallback khi WASM compositor không available hoặc cho degraded mode).

### Export Pipeline (`RendererManager.exportProject`)

```
1. createTimelineAudioBuffer()     → Mix tất cả audio tracks thành 1 AudioBuffer
2. buildScene()                    → Tạo render tree
3. SceneExporter                   → Render từng frame
4.   └── Mỗi frame: CanvasRenderer.renderToCanvas()
5. Encode frames → MP4/WebM (MediaRecorder hoặc WebCodecs)
6. Return ArrayBuffer
```

---

## 10. Rust Core & WASM Layer

### Tổng quan Rust workspace

```
Cargo.toml (workspace)
├── rust/crates/bridge       # Shared types
├── rust/crates/compositor   # Frame compositing
├── rust/crates/effects      # Shader effects  
├── rust/crates/gpu          # WebGPU context
├── rust/crates/masks        # Masking operations
├── rust/crates/time         # Timecode math
└── rust/wasm                # WASM bindings (→ opencut-wasm)
```

### rust/crates/gpu

**Crate thấp nhất trong stack** — quản lý WebGPU device:

```rust
pub struct GpuContext { /* wgpu Device, Queue, Adapter */ }
pub const GPU_TEXTURE_FORMAT: TextureFormat = TextureFormat::Bgra8Unorm;

pub enum GpuError {
  AdapterUnavailable,
  RequestDevice(wgpu::RequestDeviceError),
  CreateSurface(wgpu::CreateSurfaceError),
  UnsupportedSurfaceFormat,
}
```

### rust/crates/compositor

**Trung tâm render** — quản lý tất cả GPU resources và render passes:

```rust
pub struct Compositor {
  texture_store:         TextureStore,       // GPU texture resources
  texture_pool:          TexturePool,        // Reusable texture allocations
  effect_pipeline:       EffectPipeline,     // Shader effect processing
  mask_feather_pipeline: MaskFeatherPipeline, // Mask feathering ops
  // + 3 render pipelines:
  layer_pipeline:  Pipeline,   // Transform quad lên canvas
  blend_pipeline:  Pipeline,   // Composite hai textures với blend mode
  mask_pipeline:   Pipeline,   // Apply mask lên texture
}
```

**Uniform Buffers** (16-byte aligned, C repr để compatible với WGSL):
```rust
#[repr(C)]
struct LayerUniformBuffer {
  resolution:      [f32; 2],  // Canvas size
  center:          [f32; 2],  // Layer center position
  size:            [f32; 2],  // Layer size
  rotation:        f32,       // Rotation in radians
  opacity:         f32,       // Alpha value
  flip_x:          u32,       // Boolean flags
  flip_y:          u32,
}
```

**Shaders**: `layer.wgsl`, `blend.wgsl`, `mask.wgsl`, `fullscreen.wgsl` (được embed vào binary lúc compile).

### rust/crates/effects

Định nghĩa các shader-based post-processing effects.

### rust/crates/masks

Logic tạo và apply mask — hỗ trợ cả vector paths và pixel-based feathering.

### rust/crates/time

**Không có WASM gate** → compile trên mọi target (wasm32, native).

Cung cấp:
- `FrameRate` type (fps như 24, 30, 60, ...)
- `MediaTime` (giây, `f64` precision)
- `formatTimecode({ time, rate })` → `"00:01:23:15"` (HH:MM:SS:FF format)
- Frame → time và time → frame conversion

### rust/wasm — WASM Bindings

File: `rust/wasm/src/wasm.rs`

```rust
#[cfg(target_arch = "wasm32")]
pub use compositor::*;   // Compositor WASM bindings
#[cfg(target_arch = "wasm32")]
pub use effects::*;      // Effects WASM bindings
#[cfg(target_arch = "wasm32")]
pub use gpu::*;          // GPU WASM bindings
#[cfg(target_arch = "wasm32")]
pub use masks::*;        // Masks WASM bindings
#[cfg(target_arch = "wasm32")]
pub use perf::*;         // Performance monitoring

pub use time::*;         // Luôn available (kể cả SSR trên Node.js)
```

**Cách dùng từ TypeScript:**
```typescript
import { formatTimecode, FrameRate } from "opencut-wasm"
// hoặc
import { wasmCompositor } from "@/services/renderer/compositor/wasm-compositor"
```

**Quy trình build:**
```bash
wasm-pack build rust/wasm --target bundler --out-dir pkg
# → rust/wasm/pkg/ (JS wrapper + .wasm binary)
# → Được bundle vào Next.js app
```

---

## 11. Hệ Thống Audio

File: `src/core/managers/audio-manager.ts`

Đây là một trong những phần phức tạp nhất trong codebase.

### Kiến trúc Web Audio

```
AudioContext
    ↓
MasterGainNode ← volume/mute control
    ↓
MasteringChain ← compressor, EQ, ...
    ↓
AudioContext.destination (speakers)
```

### 2 Rendering Paths

**Path 1 — Prepared Buffer** (cho clips phức tạp):

Dùng khi clip có: retime (speed change), animated volume keyframes, hoặc pitch preservation.

```
Decode full source → AudioBuffer
Apply retime (resample) → trimmed AudioBuffer
Build gain automation curve → GainNode schedule
Schedule on AudioBufferSourceNode at exact time
```

**Path 2 — Streaming Iterator** (cho clips đơn giản):

```
Async iterator nhận decoded chunks
Mỗi chunk: schedule trực tiếp lên AudioContext
Retime: điều chỉnh playback rate per-chunk
```

### Caching Strategy

```typescript
// Cache 1: Decoded raw buffers (per source file)
decodedBuffers: Map<sourceKey, AudioBuffer>
// sourceKey = mediaId hoặc URL

// Cache 2: Prepared clip buffers (per clip configuration)
preparedClipBuffers: Map<cacheKey, AudioBuffer>
// cacheKey = hash(mediaId + trimStart + trimEnd + retime + duration)
```

### Lookahead Scheduling

AudioManager không schedule tất cả clips ngay khi play. Nó dùng **lookahead**:

```
Mỗi 500ms:
  scheduleUpcomingClips({
    currentTime,
    lookahead: 2.0    // Schedule 2 giây phía trước
  })
```

Tại sao? Browser audio scheduling không perfect — nếu schedule tất cả ngay, sẽ có latency khi seek.

### Latency Compensation

```typescript
// Theo dõi nếu buffers liên tục đến muộn
if (bufferArrivalDelay > threshold) {
  resync();
  playbackLatencyCompensationSeconds += delta;
}
```

### Playback Session IDs

```typescript
private playbackSessionId: number = 0

startPlayback() {
  const sessionId = ++this.playbackSessionId;
  
  scheduleClip({ ..., onComplete: () => {
    if (this.playbackSessionId !== sessionId) return; // Stale, bỏ qua
    // ...
  }})
}
```

Khi user seek, `playbackSessionId` tăng lên → tất cả callbacks của session cũ tự invalidate.

---

## 12. Effects & Masks

### Effects System

**Effect Definition** (`src/effects/types.ts`):

```typescript
interface EffectDefinition {
  type: string           // "blur", "brightness", "lut", ...
  name: string           // Tên hiển thị
  keywords: string[]     // Tìm kiếm
  params: ParamDefinition[]    // Các params có thể chỉnh

  renderer: {
    passes: EffectPassTemplate[]      // Static passes
    buildPasses?: (ctx) => EffectPass[] // Dynamic passes
  }
}

interface EffectPassTemplate {
  shader: string          // GLSL/WGSL shader source code
  uniforms: (ctx) => Record<string, number | number[]>
}
```

**Runtime Effect Instance:**
```typescript
interface Effect {
  id: string
  type: string          // Reference tới EffectDefinition
  params: ParamValues   // Current values (có thể keyframe)
  enabled: boolean
}
```

**Registry**: `effectsRegistry` là một `Map<string, EffectDefinition>`. `registerDefaultEffects()` đăng ký tất cả built-in effects khi khởi tạo `EditorCore`.

### Masks System

Hỗ trợ 9 loại mask:

| Loại | Dùng cho |
|---|---|
| `rectangle` | Hình chữ nhật |
| `ellipse` | Hình ellipse/circle |
| `split` | Chia đôi frame |
| `cinematic-bars` | Bars trên/dưới kiểu phim |
| `heart` | Hình tim |
| `diamond` | Hình kim cương |
| `star` | Ngôi sao |
| `text` | Mask theo hình chữ |
| `freeform` | Vẽ tự do (bezier path) |

Mỗi mask definition có:
- **renderer**: Vẽ mask ra canvas (fill + optional stroke)
- **interaction**: Xử lý user drag để chỉnh sửa mask (handles: position, rotation, scale, feather, corner, segment, anchor)
- **snapping**: Gợi ý snap khi kéo handle
- **overlays**: Visual guides (lines, rects, shapes) hiển thị khi đang edit

**Base Mask Params** (mọi loại đều có):
```typescript
{
  feather: number          // Blur edge (pixels)
  inverted: boolean        // Đảo ngược mask
  strokeColor: string      // Màu viền
  strokeWidth: number      // Độ rộng viền
  strokeAlign: "inside" | "outside" | "center"
}
```

---

## 13. Timeline System

File: `src/timeline/`

### Timeline Store (`timeline-store.ts`)

Zustand store lưu UI state của timeline (không phải data — data nằm trong `EditorCore`):

```typescript
{
  zoomLevel: number          // 1.0 = default zoom
  scrollLeft: number         // Pixels cuộn ngang
  pixelsPerSecond: number    // Scale: pixels/giây
}
```

### Timeline Manager (`src/core/managers/timeline-manager.ts`)

Mọi mutation timeline đều đi qua đây:

**Track operations:**
- `addTrack()`, `removeTrack()`
- `toggleTrackMute()`, `toggleTrackVisibility()`

**Element operations:**
- `insertElement()`, `deleteElement()`, `duplicateElement()`
- `moveElement()`, `splitElement()`
- `updateElementTrim()`, `updateElementRetime()`

**Preview system** (cho drag & drop):
```typescript
// Khi user đang kéo, dùng preview thay vì commit
previewElements({ elements, tracks })   // Hiển thị preview
commitPreview()                         // Tạo 1 command duy nhất cho tất cả thay đổi
discardPreview()                        // Rollback không tạo history
```

**Animation/Keyframe operations:**
- `upsertKeyframe()`, `removeKeyframe()`
- `updateAnimationCurves()`
- `retimeKeyframes()`

**Effect operations:**
- `addEffect()`, `removeEffect()`
- `updateEffectParams()`, `reorderEffects()`
- `toggleEffectEnabled()`

**Mask operations:**
- `removeMask()`, `insertFreeformPoint()`
- `deleteFreeformPoints()`, `toggleMaskInverted()`

### Drag System

`TimelineDragSource` exposed từ `TimelineManager.dragSource`:

Xử lý drag với các states:
- `idle` → `dragging` → `dropped` | `cancelled`
- Tính toán `DropTarget` dựa trên mouse position
- Hỗ trợ drag từ media panel vào timeline (external drop)

### Snapping System (`src/timeline/snapping/`)

Khi kéo element, snap tới:
- Playhead position
- Start/end của các elements khác
- Bookmarks

### Ripple Edit (`src/ripple/`)

Khi `rippleEnabled = true`, sau khi xóa hoặc trim một element, tất cả elements phía sau tự động dịch chuyển để lấp đầy khoảng trống:

```
Before: [A][B][   gap   ][C][D]
After delete B: [A][C][D]  ← C và D dịch về trước
```

### Scale & Zoom (`pixel-utils.ts`, `zoom-utils.ts`)

```typescript
pixelsPerSecond = BASE_PIXELS_PER_SECOND * zoomLevel
// Pixel position của element = startTime * pixelsPerSecond - scrollLeft
```

---

## 14. Media Management

### Upload Flow (`src/media/`)

```
User drop file
    ↓
use-file-upload.ts        → Đọc file, extract metadata
    ↓
mediabunny.ts             → readVideoFile() → VideoFileData
(duration, dimensions, fps, hasAudio, codec, thumbnailUrl)
    ↓
MediaManager.addAsset()   → Store trong memory
    ↓
processing.ts             → Generate waveform summary (nếu là audio/video)
    ↓
upload-toast.ts           → Show progress toast
```

### MediaBunny Library

Thư viện decode media cho browser — giống ffmpeg nhưng chạy trong JS/WASM. Hỗ trợ:
- Extract video metadata (duration, fps, codec, dimensions)
- Decode video frames (cho thumbnail và playback)
- Decode audio (cho waveform và playback)
- Streaming decode (chunks, không cần load toàn bộ file)

### Waveform Generation

`waveform-summary.ts`: Đọc toàn bộ audio track, tính peak amplitude theo từng pixel để vẽ waveform trên timeline.

### Thumbnail Generation

Decode frame đầu tiên của video → Canvas → `toBlob("image/png")` → `objectURL`.

### Audio Separation (`audio-separation/`)

Tách audio track từ video:
1. Decode video + audio
2. Tạo `AudioElement` riêng từ audio của video
3. Đặt vào audio track tương ứng
4. Có thể tắt audio gốc trong `VideoElement.isSourceAudioEnabled = false`

### Paste Media (`use-paste-media.ts`)

Xử lý Ctrl+V để paste video/image từ clipboard vào timeline.

---

## 15. Transcription (AI Subtitles)

File: `src/transcription/`

### Whisper Models

```typescript
type TranscriptionModelId =
  | "whisper-tiny"
  | "whisper-small"
  | "whisper-medium"
  | "whisper-large-v3-turbo"  // Khuyên dùng — nhanh nhất & tốt nhất
```

Chạy **in-browser** — không cần server. Dùng `@huggingface/transformers` để load và run Whisper model.

### Chunked Processing

```typescript
DEFAULT_CHUNK_LENGTH_SECONDS = 30   // Xử lý 30 giây mỗi chunk
DEFAULT_STRIDE_SECONDS = 5          // Overlap 5 giây giữa các chunks (tránh cắt giữa từ)
DEFAULT_TRANSCRIPTION_SAMPLE_RATE = 16000  // 16kHz (Whisper yêu cầu)
```

### Output Format

```typescript
interface TranscriptionResult {
  text: string                      // Toàn bộ text
  segments: TranscriptionSegment[]  // [{ text, start, end }]
  language: string                  // Ngôn ngữ được detect
}

interface CaptionChunk {
  text: string
  startTime: number    // seconds
  duration: number     // seconds
}
```

### Pipeline: Transcription → Timeline

```
TranscriptionResult.segments
    ↓
build-subtitle-text-element.ts  → Tạo TextElement cho mỗi segment
    ↓
insert.ts                       → insertElement() vào TextTrack
```

---

## 16. Database & Authentication

### Database Schema (`src/db/schema.ts`)

Dùng **Drizzle ORM** với PostgreSQL, **Row-Level Security (RLS)** bật trên tất cả auth tables:

```typescript
users       → id, name, email, emailVerified, image, timestamps
sessions    → id, token, expiresAt, userId (FK), ipAddress, userAgent
accounts    → id, userId (FK), providerId (OAuth provider), tokens
verifications → id, identifier, value, expiresAt (email verification)
feedback    → id, message, createdAt  ← KHÔNG có RLS (anonymous)
```

**Lưu ý**: Projects **không** lưu trong DB hiện tại → lưu trong `localStorage` (hoặc IndexedDB). DB chỉ dùng cho auth.

### Better-Auth (`src/auth/`)

Framework auth tích hợp sẵn:
- `/api/auth/[...all]` → route handler tự động
- Hỗ trợ: email/password, OAuth (Google, GitHub, ...)
- Sessions lưu trong DB với RLS
- `rate-limit.ts` dùng Upstash Redis để rate limit auth endpoints

### Drizzle Config (`drizzle.config.ts`)

```typescript
{
  schema: "./src/db/schema.ts",
  out: "./migrations",
  dialect: "postgresql",
  dbCredentials: { url: env.DATABASE_URL }
}
```

### Migrations

`migrations/0000_brainy_saracen.sql` — migration đầu tiên tạo tất cả auth tables.

---

## 17. Desktop App (GPUI/Rust)

File: `apps/desktop/src/main.rs`

### GPUI — Zed's UI Framework

GPUI là framework UI viết bằng Rust, được tạo ra bởi team Zed editor. Nó:
- Render bằng GPU (Metal/Vulkan/Direct3D)
- Reactive (giống React nhưng trong Rust)
- Cross-platform (macOS, Windows, Linux)

### Trạng thái hiện tại

```rust
fn main() {
  App::new().run(|cx: &mut AppContext| {
    cx.open_window(options, |cx| {
      cx.new_view(|_cx| AppWindow { title: "OpenCut".into() })
    });
  });
}
```

Hiện tại chỉ là placeholder — một cửa sổ 1280×720 với background tối và text "OpenCut".

### Tương lai

Khi Rust core (`rust/crates/`) đủ hoàn thiện:
- Desktop app sẽ dùng trực tiếp `compositor`, `timeline`, `media` crates
- Không cần WASM binding — compile native
- UI render bằng GPUI thay vì React/DOM

### Script setup

`apps/desktop/script/setup` và `setup.ps1` — script cài đặt dependencies (Rust toolchain, GPUI dependencies) cho macOS/Linux và Windows.

---

## 18. Deployment & Infrastructure

### Web Deployment

**Option 1: Cloudflare Workers (Primary)**

```
Next.js app
    ↓
open-next adapter    → Wrap Next.js cho Cloudflare Workers
    ↓
wrangler deploy      → Upload lên Cloudflare CDN
```

`wrangler.jsonc` config:
- KV storage cho static assets
- R2 bucket cho media uploads
- Cloudflare D1 (SQLite) hoặc Hyperdrive (PostgreSQL proxy)

**Option 2: Docker**

```dockerfile
FROM node:alpine
COPY apps/web .
RUN bun install && bun run build
CMD ["bun", "start"]
```

### Local Development

`docker-compose.yml` chạy:
- PostgreSQL database (port 5432)
- Có thể thêm Redis (Upstash emulator)

### Content (Blog/Changelog)

`content-collections.ts` dùng `@content-collections/mdx`:
- Đọc `.mdx` files trong `src/app/blog/` và `src/app/changelog/`
- Generate typed collections
- Render với Next.js MDX renderer

---

## 19. Luồng Dữ Liệu End-to-End

### Kịch bản: User kéo video file vào timeline

```
1. User drag file vào browser
        ↓
2. use-file-upload.ts nhận drop event
        ↓
3. readVideoFile() (mediabunny) → extract metadata
   { duration: 10.5, width: 1920, height: 1080, fps: 30, hasAudio: true }
        ↓
4. MediaManager.addAsset({ id, file, metadata })
        ↓
5. Waveform generation (background, async)
        ↓
6. TimelineManager.insertElement({
     type: "video",
     mediaId: asset.id,
     startTime: playheadTime,
     duration: asset.metadata.duration,
     trimStart: 0, trimEnd: 0,
     params: defaultVideoParams()
   })
        ↓
7. CommandManager.execute({ command: InsertElementCommand })
   ├── command.execute() → cập nhật SceneTracks
   ├── applyRippleIfEnabled() (nếu ripple bật)
   ├── runReactors() → dọn empty tracks
   └── history.push(command)
        ↓
8. SaveManager.markDirty() → debounce 800ms → auto-save
        ↓
9. React re-render timeline
   ├── Timeline UI hiển thị clip mới
   └── RendererManager rebuild render tree
        ↓
10. CanvasRenderer render frame hiện tại
    ├── Scene builder tạo VideoNode
    ├── Build FrameDescriptor
    ├── WASM compositor composite frame
    └── Hiển thị trên preview canvas
```

### Kịch bản: User nhấn Export

```
1. User chọn format (MP4), quality (High), click Export
        ↓
2. RendererManager.exportProject({ options })
        ↓
3. createTimelineAudioBuffer() → Mix tất cả audio tracks
   ├── Decode từng audio element
   ├── Apply volume/retime
   └── Mix thành 1 AudioBuffer
        ↓
4. buildScene() → Tạo RootNode
        ↓
5. SceneExporter khởi tạo MediaRecorder / WebCodecs encoder
        ↓
6. Loop qua từng frame (30fps × duration):
   ├── CanvasRenderer.renderToCanvas({ time: frameTime })
   ├── WASM compositor composite frame
   ├── Capture canvas frame
   └── Encode vào video stream
        ↓
7. Stop encoder → collect Blob
        ↓
8. downloadBlob({ blob, filename: "project-00:01:23.mp4" })
```

---

## 20. Các Design Pattern Chủ Đạo

### 1. Command Pattern (Undo/Redo)

**Mọi mutation** đều là `Command`:

```typescript
abstract class Command {
  abstract execute(): CommandResult | undefined
  undo(): void { throw new Error("Not undoable") }
  redo(): void { this.execute() }
}

class InsertElementCommand extends Command {
  constructor(private editor: EditorCore, private element: CreateTimelineElement) {}

  execute() {
    // Thêm element vào track
    this.editor.timeline._insertElementDirect(this.element)
    return createElementSelectionResult({ elementId: this.element.id })
  }

  undo() {
    // Xóa element
    this.editor.timeline._removeElementDirect(this.element.id)
  }
}
```

**Lợi ích**: Undo/redo free, testable, composable (BatchCommand).

### 2. Singleton Managers

`EditorCore.getInstance()` đảm bảo chỉ có 1 instance. `EditorCore.reset()` dùng khi đóng editor (cleanup + garbage collection).

### 3. Pub/Sub với typed listeners

Mỗi manager có `subscribe()` riêng, tách biệt loại update:

```typescript
// PlaybackManager có 3 loại listener tách biệt
playback.subscribe(onStateChange)        // Khi play/pause/volume thay đổi
playback.subscribeUpdate(onTimeUpdate)   // Mỗi frame (60fps) — cho preview
playback.subscribeSeek(onSeek)           // Chỉ khi seek
```

Tách biệt listener tránh re-render không cần thiết.

### 4. Preview Pattern (Non-destructive edits)

```typescript
// Trong khi drag:
timeline.previewElements({ elements })  // Chỉ update UI, không commit

// Khi thả:
timeline.commitPreview()               // 1 command duy nhất → 1 undo step

// Khi cancel (Escape):
timeline.discardPreview()              // Rollback, không tạo history
```

### 5. Descriptor-Based Rendering

Tách biệt "mô tả cần render gì" (FrameDescriptor) với "thực sự render" (WASM compositor). Lợi ích:
- TypeScript side dễ test (chỉ check descriptor)
- Rust side có thể optimize mà không ảnh hưởng logic TS
- Caching dễ hơn (so sánh descriptors)

### 6. Content Hash Caching

```typescript
// Thay vì: "re-render text nếu nó thay đổi"
// Dùng: "re-render text nếu hash của content + style thay đổi"
const hash = computeHash({ text, fontFamily, fontSize, color, ... })
if (cache.has(hash)) return cache.get(hash)  // Cache hit, skip GPU upload
```

### 7. Session ID Pattern

Bất kỳ async operation nào cần cancel-safe đều dùng session ID:

```typescript
const sessionId = ++this.sessionId

doAsyncWork().then(result => {
  if (this.sessionId !== sessionId) return  // Stale, skip
  handleResult(result)
})
```

### 8. Registry Pattern cho extensibility

Effects, masks, stickers đều dùng registry:

```typescript
const effectsRegistry = new Map<string, EffectDefinition>()

// Built-in effects
registerDefaultEffects()  // Đăng ký blur, brightness, LUT, ...

// Third-party plugin (tương lai)
effectsRegistry.set("my-plugin.vignette", myVignetteEffect)
```

### 9. Flat Params + Channel Layout

Thay vì scattered properties:
```typescript
// BAD: mỗi feature thêm fields riêng
interface Element { positionX: number; positionY: number; opacity: number; color: string; ... }

// GOOD: flat params + channel layout định nghĩa semantics
interface Element { params: ParamValues }
// params = { "transform.positionX": 0, "opacity": 1.0, "color": "#ffffff" }
```

Lợi ích: thêm property mới không cần thay đổi interface, animation system tự động hỗ trợ mọi param.

---

## 21. Hệ Thống Animation — Chi Tiết Kỹ Thuật

### MediaTime — Đơn Vị Thời Gian

File: `rust/crates/time/src/media_time.rs`

```rust
const TICKS_PER_SECOND: i64 = 120_000;  // 120kHz tick resolution

// MediaTime là một opaque tick count (không phải giây)
struct MediaTime(i64);
```

**Tại sao 120.000 ticks/giây?** Con số này chia hết cho tất cả frame rates phổ biến:
- 24fps: 5000 ticks/frame
- 30fps: 4000 ticks/frame
- 60fps: 2000 ticks/frame
- 120fps: 1000 ticks/frame
- 29.97fps: 4004 ticks/frame (xấp xỉ)

### FrameRate Constants

```rust
pub const FPS_23_976: FrameRate = FrameRate { numerator: 24000, denominator: 1001 };
pub const FPS_24:     FrameRate = FrameRate { numerator: 24,    denominator: 1 };
pub const FPS_25:     FrameRate = FrameRate { numerator: 25,    denominator: 1 };
pub const FPS_29_97:  FrameRate = FrameRate { numerator: 30000, denominator: 1001 };
pub const FPS_30:     FrameRate = FrameRate { numerator: 30,    denominator: 1 };
pub const FPS_60:     FrameRate = FrameRate { numerator: 60,    denominator: 1 };
pub const FPS_120:    FrameRate = FrameRate { numerator: 120,   denominator: 1 };
```

Dùng phân số thay vì float để tránh floating point errors khi tính frame boundaries.

### Bezier Interpolation

File: `src/animation/bezier.ts`

```typescript
// Cubic Bézier evaluation (De Casteljau's algorithm)
getBezierPoint(p0, p1, p2, p3, t):
  → 3*mt²*t*p1 + 3*mt*t²*p2 + t³*p3   (where mt = 1-t)

// Để tính time → progress: binary search 20 iterations
solveBezierProgressForTime(targetTime, p1, p2, startTime, endTime):
  → search t ∈ [0,1] sao cho getBezierPoint(time, ...) ≈ targetTime
```

### Rust Bridge — Code Generation

File: `rust/crates/bridge/src/bridge.rs`

Proc macro `#[export]` tự động:
- Chuyển `snake_case` Rust → `camelCase` JavaScript
- Wrap với `wasm_bindgen` attributes
- Constants → getter functions (JS không có constants từ WASM)
- Enforce: mỗi function chỉ 1 parameter (options struct)

---

## 22. Timeline UI Components Chi Tiết

### Timeline Hooks (`src/timeline/hooks/`)

| Hook | Mục đích |
|---|---|
| `use-edge-auto-scroll.ts` | Auto scroll khi kéo element tới edge |
| `use-scroll-position.ts` | Sync scroll position với store |
| `use-scroll-sync.ts` | Đồng bộ horizontal scroll giữa ruler và tracks |
| `use-timeline-drag-drop.ts` | Drag & drop handler (internal + external) |
| `use-timeline-resize.ts` | Trim elements bằng cách kéo edge |
| `use-timeline-seek.ts` | Click ruler để seek |
| `use-timeline-playhead.ts` | Render + update playhead position |
| `use-timeline-zoom.ts` | Scroll wheel zoom |
| `use-snap-indicator-position.ts` | Hiển thị snap guide line |
| `use-element-preview.ts` | Preview element khi hover |
| `use-initial-scroll-bottom.ts` | Scroll tới main track khi mở editor |

### Timeline Components (`src/timeline/components/`)

| Component | Size | Mục đích |
|---|---|---|
| `index.tsx` | 27KB | Root timeline component |
| `timeline-element.tsx` | 33KB | Individual clip rendering + interactions |
| `audio-waveform.tsx` | - | Waveform visualization |
| `audio-volume-line.tsx` | - | Volume keyframe line |
| `timeline-ruler.tsx` | - | Time ruler với markers |
| `timeline-tick.tsx` | - | Individual ruler tick |
| `timeline-playhead.tsx` | - | Red playhead line |
| `snap-indicator.tsx` | - | Blue snap guide |
| `timeline-toolbar.tsx` | - | Snapping, ripple, zoom controls |
| `selection-hit-testing.ts` | - | Box select hit detection |
| `drop-target.ts` | - | Drop zone computation |
| `expanded-layout.ts` | - | Expanded track height |
| `track-layout.ts` | - | Track positioning math |

---

## 23. Diagnostics & Performance Monitoring

File: `src/diagnostics/render-perf.ts`

### Activation

```typescript
// Bật trong browser console:
window.__renderPerf = true
```

### Metrics Types

**Spans** — timing samples:
```typescript
{ count, mean, p50, p95, max }  // milliseconds
```

Các spans được đo:
- `"resolve"` — resolveRenderTree (decode video frames, load images)
- `"buildFrame"` — buildFrameDescriptor
- `"syncTextures"` — GPU texture upload
- `"render"` — WASM compositor render

**Counters** — aggregated totals:
```typescript
{ total, perFrame }  // tổng cộng và trung bình mỗi frame
```

Các counters:
- `textureCacheHit` — số texture reuse (không cần upload)
- `textureUpload` — số texture upload mới
- `textureUploadPixels` — tổng pixels được upload

### Output

Cứ 60 frames, flush statistics ra `console.table()`:
```
Span Stats (ms):
  resolve: count=60, mean=2.3, p50=2.1, p95=4.2, max=8.1
  render:  count=60, mean=1.8, p50=1.7, p95=3.1, max=5.2

Counter Stats:
  textureCacheHit: total=3420, perFrame=57.0
  textureUpload:   total=180,  perFrame=3.0
```

**Zero overhead** khi disabled — tất cả timing calls bị no-op.

---

## 24. Graphics System

File: `src/graphics/index.ts`

### Built-in Graphic Definitions

- **ellipse** — Ellipse/circle với stroke
- **polygon** — N-sided polygon
- **rectangle** — Rounded/sharp rectangle
- **star** — N-pointed star

Mỗi definition có:
- `params[]` — ParamDefinition array (size, color, strokeWidth, cornerRadius, ...)
- `render({ ctx, params, width, height })` — Canvas render function
- `buildDefault()` — Default param values

### LRU Preview Cache

```typescript
// Cache SVG preview URLs để tránh re-render
buildGraphicPreviewUrl({ definitionId, params, size }):
  key = JSON.stringify({ definitionId, params, size })
  if (lruCache.has(key)) return lruCache.get(key)  // Cache hit
  // Render to canvas → toDataURL
  // Store in LRU (evict oldest if full)
```

---

## 25. Typography & Font System

### Font Atlas (`public/fonts/`)

```
font-atlas.json     ← Map: character → chunk index + UV coordinates
font-chunk-0.avif   ← Sprite sheet chứa ~200 glyphs
font-chunk-1.avif
...
font-chunk-14.avif
```

**Tại sao dùng AVIF?** AVIF có compression tốt hơn PNG, quan trọng khi load nhiều font chunks.

### Font Loading (`src/fonts/google-fonts.ts`)

```typescript
loadFontAtlas()   → Tải atlas JSON + preload tất cả chunk images
loadFullFont(family) → Inject Google Fonts CSS + document.fonts.load()
loadFonts(families)  → Load nhiều fonts song song
```

**Fallback**: Nếu OffscreenCanvas không available (SSR), dùng DOM canvas.

### Text Measurement (`src/text/measure-element.ts`)

Singleton `getTextMeasurementContext()` → một OffscreenCanvas duy nhất cho tất cả measurements (tránh allocate).

```typescript
measureTextElement(element: TextElement):
  → parse TextElement params (font, size, weight, ...)
  → measureText() với font atlas hoặc native canvas
  → compute visual rect (bounding box including padding, shadow, stroke)
  → return MeasuredTextElement
```

### Text Rendering to Canvas

`renderTextToContext({ ctx, node, renderer })`:
1. `ctx.save()`
2. Apply canvas transform: `translate(cx, cy) → rotate → scale → translate(-cx, -cy)`
3. `drawMeasuredTextLayout()` — render actual text với all styling
4. `ctx.restore()`

---

## 26. Selection UI Architecture

File: `src/selection/`

### Pure State Functions

`state.ts` là stateless — mọi hàm nhận state cũ và trả về state mới:

```typescript
replaceSelection(state, ids, anchor?)  → SelectionState
clearSelection(state)                  → SelectionState
toggleSelection(state, id)             → SelectionState
selectRange(state, items, targetId)    → SelectionState  // Shift+click
applyBoxSelection(state, change)       → SelectionState  // Box select drag
```

### Box Selection Flow

```
1. User bắt đầu drag trên empty area
2. selection-box.tsx vẽ dashed rect
3. hit-testing.ts tính intersecting elements
4. applyBoxSelection({ additive: Shift held, intersectedIds })
5. EditorCore.selection.setSelectedElements()
```

### Scope Pattern

`scope.ts`: SelectionScope context để nested selectables biết "selection group" của chúng (dùng cho group selection trong timeline).

---

## Kết Luận

OpenCut là một dự án kỹ thuật cao với kiến trúc được thiết kế kỹ lưỡng cho tương lai:

| Điểm mạnh | Lý do |
|---|---|
| **Cross-platform** | Rust core chạy native (desktop) và WASM (browser) |
| **Extensible** | Plugin-first, registry pattern cho effects/masks/stickers |
| **Performant** | GPU compositing via WebGPU, texture caching, audio lookahead |
| **Maintainable** | Command pattern cho undo/redo, descriptor-based rendering |
| **AI-ready** | MCP server planned, transcription in-browser (Whisper) |

**Độ phức tạp theo thứ tự giảm dần:**
1. **AudioManager** — latency compensation, lookahead scheduling, dual rendering paths
2. **WASM Compositor** — WebGPU pipelines, shader management, texture cache
3. **Animation System** — channel layouts, bezier interpolation, composite channels
4. **Timeline Manager** — preview system, ripple edit, drag system
5. **Mask System** — 9 loại mask, vector paths, interactive handles
6. **EditorCore** — orchestration, singleton lifecycle, reactor pattern

---

*Nghiên cứu được thực hiện bởi Claude Code — dựa trên phân tích trực tiếp source code.*
