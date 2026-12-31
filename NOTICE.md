# NOTICE

`x11rb_wire` (`Blood-Libs/x11rb-wire`) is an independent, clean-room pure Blood implementation of
the X11 Core Wire Protocol (X Window System v11) and `.Xauthority` binary codec, featuring
zero-allocation streaming views, `@derive(Copy)` iterators, and canonical 4-byte aligned request
writers.

## Upstream Reference Studied

- **Project:** `psychon/x11rb` (crate `x11rb-protocol` `0.14.0`)
  - **Repository:** <https://github.com/psychon/x11rb>
  - **Published crate VCS commit SHA studied (`x11rb-protocol 0.14.0`):** `6dedac4772d32174f8f1aa4ba751c7236dd76639`
  - **Repository HEAD studied:** `c5bd6a6a3ab8a2bca126190be834a3ffc85a4244`
  - **Original Authors:** Uli Schlachter, Eduardo Sánchez Muñoz, notgull, and x11rb Contributors
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **X Window System Protocol, Version 11 (Release 7.7 / xcb-proto `xproto.xml`):**
  - Connection handshake (`SetupRequest`, `SetupResponse`: `Setup`, `SetupFailed`,
    `SetupAuthenticate`, `Format`, `Screen`, `Depth`, `VisualType`) in both LSB-first (`'l'`,
    `0x6C`) and MSB-first (`'B'`, `0x42`) wire byte orders.
  - X11 Error packets (`response_type == 0`, 32 bytes, core error codes `1..=17`).
  - All 33 fixed 32-byte core X11 Events (`2..=34`, including the `0x80` `SendEvent` flag and the
    8/16/32-bit `ClientMessage` union) plus variable-length `GeGenericEvent` (`35`).
  - Core X11 Replies (`response_type == 1`, `32 + 4 * length` bytes): `ReplyHeaderView`,
    `GetWindowAttributesReply`, `GetGeometryReply`, `QueryTreeReply`, `GetPropertyReply`,
    `InternAtomReply`, `GetAtomNameReply`, `QueryPointerReply`, `ListExtensionsReply` (`STR8`),
    `QueryExtensionReply`, and `GetKeyboardMappingReply`.
  - Core X11 Request headers (standard + BigRequests), typed request views, and canonical 4-byte
    aligned request serializers (`X11Writer` and zero-allocation `SliceX11Writer`).
- **X11 Authorization File Format (`.Xauthority` / `libXau`):**
  - Big-endian sequential auth entry records (`family`, `address`, `number`, `name`, `data`) with
    standard `WILD` family and empty display-number wildcard matching.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
