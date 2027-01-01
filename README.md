# `x11rb_wire` — Pure Blood Zero-Alloc X11 Core Wire Protocol Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/x11rb-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/x11rb-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/x11rb-wire@v0.1.0 --name x11rb_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/x11rb-wire/](https://blood-libs.github.io/x11rb-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.108 ms | 0.133 ms | **Blood 1.23× faster** |
| WASM32 `Oz` gz | 9.2 KiB | 34.2 KiB | -73% |
| Native ELF / RSS | 171.0 KiB / 1900 KiB | 374.3 KiB / 2156 KiB | -54% ELF |
| LLVM Tests | 21/21 passed (0.92s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation wire codec for the **X Window System Core Protocol v11 (X11)** and
**`.Xauthority`** in pure **Blood `v0.0.26`**, inspired by `psychon/x11rb` (`x11rb-protocol 0.14.0`).

Supported wire layers:

- **Connection Setup (`setup.blood`):**
  - `ByteOrder` (`LsbFirst = 0x6C`, `MsbFirst = 0x42`) supported across every parser and writer.
  - `SetupRequestView`, `SetupResponse` (`SetupView`, `SetupFailedView`, `SetupAuthenticateView`),
    `Format`, `ScreenView`, `DepthView`, `VisualType`, and `@derive(Copy)` streaming iterators
    (`FormatIter`, `ScreenIter`, `DepthIter`, `VisualTypeIter`) plus `setup_response_wire_len`.
- **X11 Events & Errors (`events.blood`):**
  - `ErrorView` (`response_type == 0`, 32 bytes, all 17 core `ErrorKind` codes + extension codes).
  - All **33 core 32-byte events** (`opcodes 2..=34`) with `0x80` `send_event` flag preservation:
    `KeyPress`, `KeyRelease`, `ButtonPress`, `ButtonRelease`, `MotionNotify`, `EnterNotify`,
    `LeaveNotify`, `FocusIn`, `FocusOut`, `KeymapNotify` (31-byte keymap), `Expose`,
    `GraphicsExposure`, `NoExposure`, `VisibilityNotify`, `CreateNotify`, `DestroyNotify`,
    `UnmapNotify`, `MapNotify`, `MapRequest`, `ReparentNotify`, `ConfigureNotify`,
    `ConfigureRequest`, `GravityNotify`, `ResizeRequest`, `CirculateNotify`, `CirculateRequest`,
    `PropertyNotify`, `SelectionClear`, `SelectionRequest`, `SelectionNotify`, `ColormapNotify`,
    `ClientMessage` (8/16/32-bit `ClientMessageData` / `ClientMessagePayload` union), and
    `MappingNotify`.
  - Variable-length `GeGenericEvent` (`opcode 35`, `32 + 4 * length_words` bytes), unified
    `ServerPacket`, and `packet_wire_len`.
- **X11 Replies (`replies.blood`):**
  - `ReplyHeaderView`, `GetWindowAttributesReply`, `GetGeometryReply`, `QueryTreeReply`
    (`U32Iter` over child windows), `GetPropertyReply` (formats `0`/`8`/`16`/`32`, zero-copy
    slice + `value8`/`value16`/`value32`), `InternAtomReply`, `GetAtomNameReply`,
    `QueryPointerReply`, `ListExtensionsReply` (`Str8Iter`), `QueryExtensionReply`, and
    `GetKeyboardMappingReply` (`U32Iter`).
- **X11 Requests & Canonical Writers (`requests.blood`, `writer.blood`):**
  - Zero-alloc `RequestHeaderView` (standard + BigRequests `length == 0`), `Rectangle` +
    `RectangleIter`, and typed `RequestView` decoders.
  - `X11Writer` (`std.bytes.Bytes`) and zero-allocation `SliceX11Writer` (writing directly into
    caller `mut [u8]`) emitting canonical 4-byte aligned, zero-padded wire frames for
    `SetupRequest`, `CreateWindow`, `ChangeWindowAttributes`, `MapWindow`, `UnmapWindow`,
    `ConfigureWindow`, `InternAtom`, `ChangeProperty`, `GetProperty`, `QueryTree`, `GetGeometry`,
    `SendEvent`, `PutImage`, `PolyFillRectangle`, `CreateGC`, `FreeGC`, `QueryExtension`, and
    `GenericRequest`.
- **`.Xauthority` Codec (`xauth.blood`):**
  - Zero-allocation `AuthEntryView`, `AuthEntryIter`, `find_auth_entry` (with `AUTH_FAMILY_WILD`
    and empty display-number wildcards), and `write_auth_entry`.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies,
  zero socket/filesystem I/O — works identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot path:** Parsing `Setup`, streaming Events/Errors/Replies/Requests,
  `.Xauthority` scanning, and encoding via `SliceX11Writer` all execute with **0 heap allocations**
  — proven by `@budget(max_heap_allocs: 0)` tests in the Blood BIR VM.
- **Overflow-safe & fuzz-hardened:** All length words, variable lists, value masks, and alignments
  use checked `u64` arithmetic with 0 traps across arbitrary mutated inputs.

## Installation

Add `x11rb_wire` to your `package.blood`:

```blood
Package {
    name: "my_x11_client"
    src: "."
    deps: [
        Dep { name: "x11rb_wire", git: "https://github.com/Blood-Libs/x11rb-wire", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Setup & Event Parsing

```blood
let resp: x11rb_wire.SetupResponse = x11rb_wire.SetupResponse.parse(setup_bytes, .LsbFirst)?
if resp is .Success(setup) {
    let sit: x11rb_wire.ScreenIter = setup.roots()
    loop {
        let .Some(scr) = sit.next() else { break }
        let _ = (scr.root, scr.width_in_pixels, scr.height_in_pixels)
    }
}

let ev: x11rb_wire.EventView = x11rb_wire.EventView.parse(pkt_bytes, .LsbFirst)?
match ev {
    .KeyPress(kp) => { let _ = (kp.detail, kp.event, kp.send_event) },
    .ClientMessage(cm) => {
        if cm.payload()? is .Data32(words) {
            let _ = words[0u64]
        }
    },
    .GeGeneric(ge) => { let _ = (ge.extension, ge.event_type, ge.extra_data.len()) },
    _ => (),
}
```

### Zero-Alloc Request Encoding (`SliceX11Writer`)

```blood
let buf: [u8; 256] = [0u8; 256]
let sw: x11rb_wire.SliceX11Writer = x11rb_wire.SliceX11Writer.new(.LsbFirst)
let _ = sw.write_create_window(
    mut buf, 24u8, 0x0400_0001u32, root_win, 0i16, 0i16, 800u16, 600u16, 0u16,
    x11rb_wire.WINDOW_CLASS_INPUT_OUTPUT, root_visual,
    x11rb_wire.CW_BACK_PIXEL | x11rb_wire.CW_EVENT_MASK,
    [0x001E_1E2Eu32, x11rb_wire.EVENT_MASK_EXPOSURE | x11rb_wire.EVENT_MASK_KEY_PRESS],
)?
let _ = sw.write_map_window(mut buf, 0x0400_0001u32)?
let wire_bytes: [u8] = buf[0u64..sw.len()]
```

### Zero-Alloc `.Xauthority` Lookup

```blood
if x11rb_wire.find_auth_entry(
    xauth_bytes,
    x11rb_wire.AUTH_FAMILY_LOCAL,
    "myhost",
    "0",
    "MIT-MAGIC-COOKIE-1",
)? is .Some(entry) {
    let _ = entry.data
}
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | `ByteOrder`, `ErrorKind`, `WireError`, core X11 constants & bitmasks, endian load/store, checked math, `U16Iter`, `U32Iter`, `core_request_name` |
| `setup.blood` | `SetupRequestView`, `SetupResponse`, `SetupView`, `SetupFailedView`, `SetupAuthenticateView`, `Format`/`FormatIter`, `ScreenView`/`ScreenIter`, `DepthView`/`DepthIter`, `VisualType`/`VisualTypeIter` |
| `events.blood` | `ErrorView`, all 33 core 32-byte events (`2..=34`), `ClientMessageData`/`ClientMessagePayload`, `GeGenericEvent` (`35`), `EventView`, `ServerPacket`, `packet_wire_len` |
| `replies.blood` | `ReplyHeaderView`, `Str8Iter`, and 10 core reply views (`GetWindowAttributes`, `GetGeometry`, `QueryTree`, `GetProperty`, `InternAtom`, `GetAtomName`, `QueryPointer`, `ListExtensions`, `QueryExtension`, `GetKeyboardMapping`) |
| `requests.blood` | `RequestHeaderView` (standard + BigRequests), `Rectangle`/`RectangleIter`, and 16 core `RequestView` parsers + `GenericRequestView` |
| `writer.blood` | Zero-alloc `SliceX11Writer` (`mut [u8]`) and owning `X11Writer` (`std.bytes.Bytes`) for `SetupRequest` + 17 request encoders |
| `xauth.blood` | Zero-alloc `.Xauthority` `AuthEntryView`, `AuthEntryIter`, `find_auth_entry`, and `write_auth_entry` |
| `setup_events_tests.blood` | Unit tests for Setup (LSB/MSB, multi-screen), Errors (upstream vector + 17 codes), and all 34 Events + `send_event` + framing |
| `replies_writer_xauth_tests.blood` | Unit tests for all 10 Replies, `X11Writer`/`SliceX11Writer` parity across all 17 requests, BigRequests, validation errors, and `.Xauthority` |
| `property_tests.blood` | `@budget(max_heap_allocs: 0)` proofs across every subsystem, `std.Tape` round-trip properties, and 0-trap fuzzing |

## Feature Parity vs Upstream (`x11rb-protocol 0.14.0`)

| Feature | Status | Notes |
|---|---|---|
| Connection Handshake (`SetupRequest`, `Setup`, `SetupFailed`, `SetupAuthenticate`) | Full | Zero-alloc `@derive(Copy)` views & iterators; supports both `LsbFirst` and `MsbFirst` (upstream uses host-native byte order only) |
| Core X11 Errors (`response_type == 0`, codes `1..=17`) | Full | Zero-alloc `ErrorView` + `ErrorKind` + `core_request_name` |
| Core 32B Events (`2..=34`) + `0x80` `send_event` + `ClientMessage` 8/16/32 | Full | All 33 core events + `GeGenericEvent` (`35`) with zero heap allocations |
| Core X11 Replies (`GetWindowAttributes`, `GetGeometry`, `QueryTree`, `GetProperty`, `InternAtom`, `GetAtomName`, `QueryPointer`, `ListExtensions`, `QueryExtension`, `GetKeyboardMapping`) | Full | Zero-alloc views & `U32Iter`/`U16Iter`/`Str8Iter` (upstream allocates `Vec` per list) |
| Core Request Writers (`X11Writer` + zero-alloc `SliceX11Writer`) & Request Views | Core subset (16 + Generic) | Covers the 16 primary core window/GC/property/atom/image/extension requests + arbitrary `GenericRequest` + BigRequests headers |
| `.Xauthority` Parser & Wildcard Matching | Full | Zero-alloc `AuthEntryView`/`AuthEntryIter` (no filesystem I/O; operates over `[u8]`) |
| Optional Extensions (`randr`, `render`, `xinput`, `xkb`, `glx`, `xfixes`, etc.) | Phase 2 | Core protocol + `GeGenericEvent` + `GenericRequest` framing are implemented; extension-specific structs are deferred to phase 2 |
| Stateful Connection / Socket Transport / `$DISPLAY` Env / XRM | Out of scope | Pure wire library (`caps: []`, zero I/O) |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `x11rb-protocol` 0.14.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`1947562842190830182`), ABBA interleaving, and `5×` liveness gates. Full harness and all 172 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 165-x11rb-wire Benchmark Workload (X11 Core Wire Protocol v11)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.108 ms/call | 0.133 ms/call | **Blood 1.23× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1900 KiB | 2156 KiB | -12% |
| **Native ELF binary** (stripped release) | 171.0 KiB | 374.3 KiB | -54% |
| **Release build time** (cold) | 2.5s | 6.7s | 2.7× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.113 ms/call | 0.154 ms/call | **Blood 1.37× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 31.9 KiB / **9.5 KiB** | 106.5 KiB / 31.9 KiB | -70% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 25.0 KiB / **9.2 KiB** | 120.9 KiB / 34.2 KiB | -73% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=21 executed=21 passed=21 failed=0 skipped=0 refused=0` (0.92s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.23× faster natively** (`0.108 ms` vs `0.133 ms`) and **Blood is 1.37× faster in WASM32** (-73% `Oz` gz), with `0 unsafe`, `caps: []`, -54% native ELF, and -12% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the MIT License (`LICENSE`). See `NOTICE.md` for upstream attributions.
