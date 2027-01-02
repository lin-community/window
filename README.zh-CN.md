# window

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin)（`>= 0.22.0`）的跨平台原生窗口、输入事件队列、`RGBA8888` 软件呈现与原生渲染表面句柄绑定库。所有系统库均通过 [`dynload`](https://github.com/lin-community/dynload) 动态加载，**零第三方 C DLL**（不依赖 GLFW / SDL3 / Raylib）。

> **说明：** 本包为 `(ffi)` 绑定层，`lin.toml` 不手写 `pure` 字段，由官方索引器自动识别为非纯 Lin。内置确定性内存后端 `MockWindow` 用于无头测试与 CI。

## 平台支持状态

| 平台 | 后端实现 | 状态 |
| :--- | :--- | :--- |
| 无头环境 / CI / 全目标 | `MockWindow` | **Stable**（已通过功能、对拍、对抗、压测与 `--race` 测试） |
| macOS (`aarch64-macos` / `x86_64-macos`) | Cocoa（`AppKit` + `CoreGraphics` + `QuartzCore` + 可选 `NSOpenGLContext`） | **原生实现**（需本机 GUI 会话进行真窗冒烟） |
| Windows | Win32 + GDI `StretchDIBits` + 可选 WGL 3.3 Core | **Experimental（实验性）**（待真机 Windows 桌面冒烟验证） |
| Linux | Wayland（`libwayland-client.so.0` 连接与事件分发探测；软件 RGBA 呈现、剪贴板与 IME 显式返回 `.UnsupportedPlatform` 避免静默无操作）并自动回退至 X11（`libX11.so.6` + 可选 GLX） | **Experimental（实验性）**（软件 RGBA 呈现建议使用 X11 回退；Wayland 显式 fail-closed） |
| 非桌面目标（`wasm32` / `js` / `bare`） | Stub 回退 | `Window.Open` 返回 `.Err(.UnsupportedPlatform)`；`Window.OpenMock` 正常可用 |

## 环境要求

- **Lin**：`>= 0.22.0`
- **依赖**：`"lin-community/dynload" = ">=0.1.7"`

## 快速开始

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/window" = "0.1.8"
```

示例：

```lin
import window

fun RunFrame() -> Unit ! window.WindowError {
	var cfg = window.WindowConfig.Default()
	cfg.title = "Hello Lin Window"
	cfg.width = 640 as I32
	cfg.height = 360 as I32

	var win = try window.Window.OpenMock(cfg) // 原生窗口请改用 Window.Open(cfg)
	defer {
		win.Close()
	}

	let events = try win.PollEvents()
	_ = events

	let pixels: List[U32] = List[U32].WithCapacity(640 * 360)
	// ... 按 0xRRGGBBAA（非预乘 straight alpha）填充像素 ...
	if pixels.Len() == 640 * 360 {
		try win.PresentRgbaU32(pixels.AsSlice(), 640 as I32, 360 as I32)
	}
	.Ok(.())
}
```

## 公开 API 概览

- 错误类型：`WindowErrorKind`、`WindowError`
- 配置与表面句柄：`WindowConfig`、`NativeSurfaceBackend`、`NativeSurfaceHandle`
- 输入与事件：`KeyCode`、`MouseButton`、`ImeCursorRect`、`WindowEvent`（含 `ImePreedit`、`ImeCommit`、`FileDrop`、`ScaleFactorChanged`）
- 窗口控制：`Window.Open`、`Window.OpenMock`、`Window.PollEvents`、`Window.PresentRgba`、`Window.PresentRgbaU32`、`Window.GetClipboardText`、`Window.SetClipboardText`、`Window.SetImeCursorRect`、`Window.ImeCursorRect`、`Window.NativeHandle`、`Window.ScaleFactor`、`Window.Close`、`Window.IsClosed`、`Window.Size`
- Mock 测试辅助：`Window.InjectMockEvent`、`Window.InjectMockImePreedit`、`Window.InjectMockImeCommit`、`Window.InjectMockFileDrop`、`Window.InjectMockScaleFactorChanged`、`Window.SetMockScaleFactor`、`Window.SetMockFailNext`、`Window.MockPresentCount`
- Wayland 客户端加载器：`LoadWaylandClientApi`、`ResolveWaylandLibraryCandidates`、`WaylandClientApi`
- 像素工具：`ValidateRgbaBounds`、`ConvertRgbaToBgraInto`、`UnpackRgbaU32Into`

所有系统动态库均经 `dynload.SafeRegistry` 加载并保留至进程退出（严禁提前 `dlclose`）。

## Performance Baselines & 验证（性能基线与质量门禁）

已在 `lin 0.22.0`（`aarch64-macos`）完成 `native`、`x86_64-linux`、`x86_64-windows` 与 `wasm32-wasi` 四目标检查，并在默认、`--opt speed`、`--race` 与 `--ubsan` 四模式下通过 `18` 项测试（含 macOS 原生 Cocoa ABI 隐藏窗口实测、256 组 RGBA 步幅与越界模糊测试、200 轮有界事件队列洪峰压测及 8 协程并发 `MockWindow` 竞态验证；仅 1 项需显式开启的交互式真窗冒烟默认跳过）：

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --deny-warnings --target x86_64-linux .
lin check --deny-warnings --target x86_64-windows .
lin check --deny-warnings --target wasm32-wasi .
lin test --no-cache .
lin test --no-cache --opt speed .
lin test --no-cache --race .
lin test --no-cache --ubsan .
lin bench --opt speed --time 100ms --samples 3 .
```

使用 `lin 0.22.0`（`lin bench --opt speed --time 100ms --samples 3 .`，`aarch64-macos`，`v0.1.8`）实测：

| Benchmark | Median | Throughput | Allocs/op | 备注 |
| :--- | :---: | :---: | :---: | :--- |
| `BenchConvertRgbaToBgra720p` | `1.4 ms` | `2.42 GB/s` | `0 B / 0` | 稳态复用 `dst` |
| `BenchConvertRgbaToBgraStridePad` | `332.1 us` | `2.58 GB/s` | `0 B / 0` | 行填充 stride `2600` B |
| `BenchMockPresentRgba320p` | `7.1 us` | `40.44 GB/s` | `0 B / 0` | `320x240` mock 呈现（`core.mem.Copy` 快路径） |
| `BenchMockPollEvents128` | `17.5 us` | — | `5.1 KB / 3` | 单次 128 条混合事件 |

## Known Limitations（已知限制）

1. **Windows Win32/WGL 与 Linux X11/GLX 当前标记为 `Experimental`**：这两个后端尚未完成对应桌面环境的真机冒烟验证，不能仅凭 `MockWindow` CI 绿灯视为三端 `Stable`。
2. **Linux Wayland 与 X11 如实说明**：设置 `WAYLAND_DISPLAY` / `LIN_WAYLAND_LIB` 时优先探测 `libwayland-client.so.0` 连接与事件分发；但在 Wayland 协议桩（`wl_shm_pool`/`wl_buffer`/`wl_surface_attach`/`wl_surface_commit`、`wl_data_device`、`zwp_text_input_v3`）补齐前，软件 RGBA 呈现、剪贴板与 IME 均显式返回 `.Err(.UnsupportedPlatform)` 拒绝静默成功。如需 Linux 软件 `XPutImage` 呈现请取消 `WAYLAND_DISPLAY` 以走 X11 回退；此外 X11 剪贴板当前仅声明 `CLIPBOARD` 所有权并保存在进程内，X11 `SetImeCursorRect` 仅记录局部坐标（完整 XIM/`SelectionRequest` 协议尚未实现）。
3. **macOS OpenGL 限制**：Apple 已弃用 OpenGL（最高 4.1 Core），请求 `glMajor = 3, glMinor = 3` 时返回兼容的 Core Profile `NSOpenGLContext`。后续 Metal 渲染可直接消费 `NativeSurfaceHandle.layerHandle`。
4. **主线程约束**：Cocoa `AppKit` 与 Win32 `HWND` 消息泵应在创建窗口的 OS 线程（macOS 为主线程）调用 `PollEvents` 与 `PresentRgba`。
5. **软件呈现路径**：`PresentRgba` 为 CPU `RGBA8888` 到系统位图的呈现路径；高帧率 3D 渲染建议开启 `enableGlContext = true` 并搭配 `gfx-ffi`。
6. **非纯 Lin 包**：原生窗口依赖操作系统动态库，不支持 `wasm32` / `js` / `bare` 原生窗口（仅 `MockWindow` 可用）。

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
