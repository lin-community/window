# window

English | [简体中文](README.zh-CN.md)

Cross-platform native window, input event queue, `RGBA8888` software presentation, and native surface handle bindings for [Lin](https://github.com/linlang-dev/lin) (`>= 0.22.0`) — loaded dynamically via [`dynload`](https://github.com/lin-community/dynload) with **zero third-party C DLLs** (no GLFW / SDL3 / Raylib).

> **Note:** This is an `(ffi)` package. `lin.toml` intentionally omits `pure` so the package index classifies it accurately. A deterministic in-memory `MockWindow` backend is included for headless tests and CI.

## Platform Support Status

| Platform | Backend | Status |
| :--- | :--- | :--- |
| Headless / CI / Any target | `MockWindow` | **Stable** (verified by unit, differential, adversarial, stress & `--race` tests) |
| macOS (`aarch64-macos` / `x86_64-macos`) | Cocoa (`AppKit` + `CoreGraphics` + `QuartzCore` + optional `NSOpenGLContext`) | **Native implementation** (requires local GUI session for interactive desktop smoke) |
| Windows | Win32 + GDI `StretchDIBits` + optional WGL 3.3 Core | **Experimental** (pending real Windows desktop smoke verification) |
| Linux | Wayland (`libwayland-client.so.0` connection/dispatch probe; software RGBA presentation, clipboard, and IME fail closed with `.UnsupportedPlatform` pending protocol stubs) with graceful X11 (`libX11.so.6` + optional GLX) fallback | **Experimental** (X11 fallback recommended for software RGBA presentation; Wayland fails closed honestly) |
| Non-desktop (`wasm32` / `js` / `bare`) | Stub fallback | `Window.Open` returns `.Err(.UnsupportedPlatform)`; `Window.OpenMock` works |

## Requirements

- **Lin**: `>= 0.22.0`
- **Dependency**: `"lin-community/dynload" = ">=0.1.7"`

## Quick Start

Add to `lin.toml`:

```toml
[dependencies]
"lin-community/window" = "0.1.8"
```

Example:

```lin
import window

fun RunFrame() -> Unit ! window.WindowError {
	var cfg = window.WindowConfig.Default()
	cfg.title = "Hello Lin Window"
	cfg.width = 640 as I32
	cfg.height = 360 as I32

	var win = try window.Window.OpenMock(cfg) // use Window.Open(cfg) for a native OS window
	defer {
		win.Close()
	}

	let events = try win.PollEvents()
	_ = events

	let pixels: List[U32] = List[U32].WithCapacity(640 * 360)
	// ... fill pixels with packed 0xRRGGBBAA (straight alpha) ...
	if pixels.Len() == 640 * 360 {
		try win.PresentRgbaU32(pixels.AsSlice(), 640 as I32, 360 as I32)
	}
	.Ok(.())
}
```

## Public API Summary

- Errors: `WindowErrorKind`, `WindowError`
- Config & Surface: `WindowConfig`, `NativeSurfaceBackend`, `NativeSurfaceHandle`
- Input & Events: `KeyCode`, `MouseButton`, `ImeCursorRect`, `WindowEvent` (including `ImePreedit`, `ImeCommit`, `FileDrop`, `ScaleFactorChanged`)
- Window handle: `Window.Open`, `Window.OpenMock`, `Window.PollEvents`, `Window.PresentRgba`, `Window.PresentRgbaU32`, `Window.GetClipboardText`, `Window.SetClipboardText`, `Window.SetImeCursorRect`, `Window.ImeCursorRect`, `Window.NativeHandle`, `Window.ScaleFactor`, `Window.Close`, `Window.IsClosed`, `Window.Size`
- Mock helpers: `Window.InjectMockEvent`, `Window.InjectMockImePreedit`, `Window.InjectMockImeCommit`, `Window.InjectMockFileDrop`, `Window.InjectMockScaleFactorChanged`, `Window.SetMockScaleFactor`, `Window.SetMockFailNext`, `Window.MockPresentCount`
- Wayland client loader: `LoadWaylandClientApi`, `ResolveWaylandLibraryCandidates`, `WaylandClientApi`
- Pixel utilities: `ValidateRgbaBounds`, `ConvertRgbaToBgraInto`, `UnpackRgbaU32Into`

All system dynamic libraries are loaded via `dynload.SafeRegistry` and retained for process lifetime (never prematurely `dlclose`d).

## Performance Baselines & Verification

Verified on `lin 0.22.0` (`aarch64-macos`) across `native`, `x86_64-linux`, `x86_64-windows`, and `wasm32-wasi` targets, with `18` tests passing (`1` opt-in interactive window smoke skipped by default) across default, `--opt speed`, `--race`, and `--ubsan` (including real macOS Cocoa ABI hidden-window tests, 256-case RGBA stride/bounds fuzzing, 200-wave bounded event-queue chaos, and 8-worker concurrent `MockWindow` race stress):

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

Recorded with `lin 0.22.0` (`lin bench --opt speed --time 100ms --samples 3 .`, `aarch64-macos`, `v0.1.8`):

| Benchmark | Median | Throughput | Allocs/op | Notes |
| :--- | :---: | :---: | :---: | :--- |
| `BenchConvertRgbaToBgra720p` | `1.4 ms` | `2.42 GB/s` | `0 B / 0` | Steady-state `dst` reuse |
| `BenchConvertRgbaToBgraStridePad` | `332.1 us` | `2.58 GB/s` | `0 B / 0` | Padded row stride `2600` B |
| `BenchMockPresentRgba320p` | `7.1 us` | `40.44 GB/s` | `0 B / 0` | `320x240` mock present (`core.mem.Copy` fast path) |
| `BenchMockPollEvents128` | `17.5 us` | — | `5.1 KB / 3` | 128 mixed events per poll |

## Known Limitations

1. **Windows Win32/WGL & Linux X11/GLX are `Experimental`:** Both backends are compile-structured for headless CI and have not yet passed interactive desktop smoke tests on real Windows/Linux desktops. Do not treat `MockWindow` CI passes as proof of native desktop stability.
2. **Linux Wayland & X11 honesty:** On Linux, `libwayland-client.so.0` connection and event dispatch are probed when `WAYLAND_DISPLAY` / `LIN_WAYLAND_LIB` is set, while software RGBA presentation (`wl_shm_pool`/`wl_buffer`/`wl_surface_attach`/`wl_surface_commit`), Wayland clipboard (`wl_data_device`), and Wayland IME (`zwp_text_input_v3`) return `.Err(.UnsupportedPlatform)` fail-closed until Wayland protocol stubs land. Unset `WAYLAND_DISPLAY` to use X11 software `XPutImage` presentation; note X11 clipboard currently claims `CLIPBOARD` ownership for in-process text and X11 `SetImeCursorRect` stores coordinates locally (full XIM/SelectionRequest IPC is not yet implemented).
3. **macOS OpenGL Core Profile:** Apple deprecated OpenGL (max 4.1 Core). Requesting `glMajor = 3, glMinor = 3` creates a compatible Core Profile `NSOpenGLContext`. Native Metal consumers can inspect `NativeSurfaceHandle.layerHandle`.
4. **Main-thread affinity:** Cocoa `AppKit` and Win32 `HWND` message pumps should be polled and presented on the OS thread that created the window (main thread on macOS).
5. **Software presentation path:** `PresentRgba` uploads CPU `RGBA8888` buffers to the OS window layer/DC/XImage. High-frame-rate 3D rendering should pass `enableGlContext = true` and render via `gfx-ffi`.
6. **Non-pure FFI boundary:** Native windowing requires OS dynamic libraries and is unavailable on `wasm32`, `js`, and `bare` targets (`MockWindow` remains usable).

## License

Apache-2.0 — see [LICENSE](LICENSE).
