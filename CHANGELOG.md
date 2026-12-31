# Changelog

All notable changes to `x11rb_wire` (`Blood-Libs/x11rb-wire`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy, Byte Order & Wire Primitives (`error.blood`):**
  - `ByteOrder` (`LsbFirst = 0x6C`, `MsbFirst = 0x42`), `ErrorKind` (all 17 core codes + extension
    codes), `@derive(Copy, Eq, Show)` `WireError`, checked `u64` arithmetic, 4-byte padding helpers,
    endian-aware `load_*`/`store_*`, zero-alloc `U16Iter`/`U32Iter`, and complete X11 core event,
    error, request, and bitmask constants (`CW_*`, `CONFIG_WINDOW_*`, `GC_*`, `EVENT_MASK_*`).
- **Connection Setup Codec (`setup.blood`):**
  - Zero-allocation `SetupRequestView`, `SetupResponse` (`SetupView`, `SetupFailedView`,
    `SetupAuthenticateView`), `Format`, `ScreenView`, `DepthView`, `VisualType`, and `@derive(Copy)`
    iterators (`FormatIter`, `ScreenIter`, `DepthIter`, `VisualTypeIter`) plus `setup_response_wire_len`.
- **Events & Errors (`events.blood`):**
  - `ErrorView` (32B, `response_type == 0`), all 33 core 32-byte X11 events (`2..=34` with `0x80`
    `send_event` support, 31-byte `KeymapNotifyEvent`, and `ClientMessageEvent` 8/16/32-bit
    `ClientMessageData`/`ClientMessagePayload` union), variable-length `GeGenericEvent` (`35`),
    `ServerPacket`, and `packet_wire_len`.
- **Replies (`replies.blood`):**
  - `ReplyHeaderView`, `GetWindowAttributesReply`, `GetGeometryReply`, `QueryTreeReply` (`U32Iter`),
    `GetPropertyReply` (formats `0`/`8`/`16`/`32` with zero-copy slice + `value8`/`value16`/`value32`),
    `InternAtomReply`, `GetAtomNameReply`, `QueryPointerReply`, `ListExtensionsReply` (`Str8Iter`),
    `QueryExtensionReply`, and `GetKeyboardMappingReply` (`U32Iter`).
- **Requests & Canonical Writers (`requests.blood`, `writer.blood`):**
  - `RequestHeaderView` (standard + BigRequests), `Rectangle` + `RectangleIter`, zero-alloc
    `RequestView` parsers for 16 core requests + `GenericRequestView`, plus `X11Writer`
    (`std.bytes.Bytes`) and zero-allocation `SliceX11Writer` (`mut [u8]`) with automatic 4-byte
    alignment, zero padding, and value-mask popcount validation.
- **`.Xauthority` Codec (`xauth.blood`):**
  - Zero-allocation `AuthEntryView`, `AuthEntryIter`, `find_auth_entry` (with `AUTH_FAMILY_WILD`
    and empty display-number wildcard rules), and `write_auth_entry`.
- **Verification Suite (`setup_events_tests.blood`, `replies_writer_xauth_tests.blood`, `property_tests.blood`):**
  - 21 tests (including 4 `std.Tape` property/fuzz tests) covering LSB & MSB round-trips, upstream
    `x11rb-protocol 0.14.0` test vectors, `@budget(max_heap_allocs: 0)` proofs across Setup,
    Events/Errors, Replies, `SliceX11Writer`, Requests, and `.Xauthority`, and 0-trap fuzzing.
