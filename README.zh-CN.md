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
| Linux | Wayland（`libwayland-client.so.0` + `xdg-shell`）并自动优雅回退至 X11（`libX11.so.6` + `Xutf8LookupString`/剪贴板原子 + 可选 GLX） | **原生实现**（优先 Wayland，缺省自动回退 X11） |
| 非桌面目标（`wasm32` / `js` / `bare`） | Stub 回退 | `Window.Open` 返回 `.Err(.UnsupportedPlatform)`；`Window.OpenMock` 正常可用 |

## 环境要求

- **Lin**：`>= 0.22.0`
- **依赖**：`"lin-community/dynload" = ">=0.1.4"`

## 快速开始

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
window = { pkg = "lin-community/window", version = "0.1.1" }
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

## Performance Baselines（性能基线）

最新参考中位数（`aarch64-macos`）：`ConvertRgbaToBgra720p` `467.4 us`（`7.35 GB/s`）、`StridePad` `115.4 us`（`7.44 GB/s`）、`MockPresentRgba320p` `18.3 us`、`MockPollEvents128` `15.3 us`。

历史实测环境：`lin bench . --samples 5 --time 200ms`（`lin 0.21.3`，`aarch64-macos`，`warmup=50ms`，空闲机单队列串行采集）：

| Benchmark | Median | Variance | Throughput | Allocs/op | 备注 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `BenchConvertRgbaToBgra720p` | `2.6 ms` | ±0.8% | `1.34 GB/s` | `0 B / 0` | 稳态复用 `dst`（达到 `< 3 ms` 软目标） |
| `BenchConvertRgbaToBgraStridePad` | `640.1 µs` | ±0.5% | `1.34 GB/s` | `0 B / 0` | 行填充 stride `2600` B（达到 `< 1 ms` 软目标） |
| `BenchMockPresentRgba320p` | `8.3 µs` | ±0.6% | `34.67 GB/s` | `0 B / 0` | `320x240` mock 呈现（`core.mem.Copy` 快路径） |
| `BenchMockPollEvents128` | `67.4 µs` | ±0.6% | — | `4.1 KB / 3` | 单次 128 条混合事件（含注入与返回列表分配） |

## Known Limitations（已知限制）

1. **Windows Win32/WGL 与 Linux X11/GLX 当前标记为 `Experimental`**：这两个后端尚未完成对应桌面环境的真机冒烟验证，不能仅凭 `MockWindow` CI 绿灯视为三端 `Stable`。
2. **Linux Wayland 优先与 X11 回退**：Linux 后端优先尝试动态加载 `libwayland-client.so.0` + `xdg-shell`（支持 `WAYLAND_DISPLAY` / `LIN_WAYLAND_LIB`），在无 Wayland 会话时自动无感回退至 X11（`libX11.so.6` + `Xutf8LookupString`/剪贴板原子）。
3. **macOS OpenGL 限制**：Apple 已弃用 OpenGL（最高 4.1 Core），请求 `glMajor = 3, glMinor = 3` 时返回兼容的 Core Profile `NSOpenGLContext`。后续 Metal 渲染可直接消费 `NativeSurfaceHandle.layerHandle`。
4. **主线程约束**：Cocoa `AppKit` 与 Win32 `HWND` 消息泵应在创建窗口的 OS 线程（macOS 为主线程）调用 `PollEvents` 与 `PresentRgba`。
5. **软件呈现路径**：`PresentRgba` 为 CPU `RGBA8888` 到系统位图的呈现路径；高帧率 3D 渲染建议开启 `enableGlContext = true` 并搭配 `gfx-ffi`。
6. **非纯 Lin 包**：原生窗口依赖操作系统动态库，不支持 `wasm32` / `js` / `bare` 原生窗口（仅 `MockWindow` 可用）。

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
