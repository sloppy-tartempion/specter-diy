# M5Stack Tab5 port notes

Port of M5Stack Tab5 support onto `esp32-p4-port` (base `a669504`):
41 commits, delivered as a 13-item stacked review (`stack/01`…`stack/13`)
plus a post-review fix wave — 45 commits total. Adds Tab5 board support
(720x1280 MIPI-DSI, touch, battery gauge, SC202CS camera) plus the
standalone port's audit-hardened app fixes, and grows the unix test suite
to 151 with a GUI-capable headless runner.

On 2026-12-09 all 41 commits were rewritten to the final author identity
(author + committer; dates and trees preserved). All hashes cited in this
document and in test comments are post-rewrite values; commit messages
citing hashes reference the final post-rewrite hashes. The Tab5 firmware was
built pre-rewrite, so its embedded `git_info.COMMIT` still shows the
pre-rewrite tip — tree content is identical.

Companion artifacts: `docs/upstream-patches/` (validated f469-disco patches
+ README), `test/headless_gui_check.py` (standalone GUI geometry check).

## 1. Phase log

### Phase 1 — uhashlib hardening (TDD)
- `db6ae6a` test: uhashlib argument-validation test (on-device script
  `ports/esp32p4/test_uhashlib.py`; host repro: `dklen=-1` segfaulted the
  unix build of the exact target code pre-fix)
- `29bd06f` fix: validate `pbkdf2_hmac` args + length-aware hash-name
  compare in `ports/esp32p4/components/uhashlib`

### Phase 2 — Tab5 board bring-up (hardware-verified)
- `2caf13b` board definition (`ports/esp32p4/boards/M5STACK_TAB5/`)
- `746d07e` `tab5board` BSP: ST7121 MIPI-DSI, two-FB scanout, LEDC backlight,
  PI4IOE expander init (LCD_RST sequencing; CAM_RST bit released HIGH),
  TDDI touch, I2C0 register-pointer bus, rev-3 fix
- `99519fa` `lvgl_tab5` display component (LVGL 9.3, `udisplay.size()`)
- `f739d61` build wiring: `MP_BOARD` selection; mutually-exclusive display
  components keyed on `MICROPY_BOARD`
- `90a0aa4` platform/GUI seams: `HOR_RES`/`VER_RES`, board identity =
  presence of the `tab5board` module
- `a7dc937` partition-table path fix in `build.sh flash`

### Phase 3a — storage seams
- `d5c1dfa` storage root `/fs` on Tab5 · `ee4a7f0` first-boot mkdir ·
  `e283ff7` SD mount at `fpath("/sd")`

### Phase 3-F — audit fixes (ported from the standalone port's Nov-2026 review)
- `858d81d` PIN compared before decrementing the attempt counter (unbrick)
- `2849643` PIN-gated key stretch (20000× PBKDF2-HMAC-SHA512) + legacy
  AEAD-MAC fallback + MIN_PIN_LENGTH 6 + wipe-failure reporting
  (`keystore/flash.py` now byte-identical to SOURCE)
- `eae9abb` re-enable all hosts on unlock
- `ddb7ac7` line-wrapped-base64-tolerant `a2b_base64_stream`
- `35e7034` re-init apps after backup restore; corrupt-wallet isolation
- `0266255` bucket-A robustness lows
- `5df39d0` QR stream parser hardening (token window, O(1) progress,
  scan-start cleanup)

### Phase 3b/3c — power & platform
- `e186e3d` bcur2 claimed-payload cap (`MAX_BCUR2_PAYLOAD` = 8 MiB)
- `826a0f9` Tab5 battery gauge (INA226, 2S window), PI4IOE2 init,
  boot-time radio cut

### Phase 3d — board-aware GUI
- `816df35` board-aware layout at 14 sites (invariant: 480x800 evaluates to
  the original literals; `test_layout_seam.py` pins it)
- `63e4bff` numeric battery label on the shared widget

### Phase 3e — camera (SC202CS)
- `b173fc8` camera into the Tab5 build: board-conditional `p4camera`
  (SC202CS probe at 0x36 — same address as OV5647, resolved by board),
  `tab5board_i2c_bus()` lending, SCCB 400 kHz (the borrowed-handle freq
  retimes per target), `env.sh`/`micropython.cmake`/sdkconfig wiring,
  SC202CS Kconfig (managed esp_cam_sensor 2.4.x-era uppercase symbols).
  XCLK proven inert for MIPI-CSI (sensor clocked by the board crystal X5;
  the clock-router config only feeds the SPI path); CAM_RST already
  de-asserted by expander init. Device-verified: `camera.init()` →
  `"SC202CS"`, RGB565 1280x720, capture/scan/deinit clean.
- `40ea303` preview transpose (rotate-90-CW + mirror — SOURCE's
  hardware-verified mapping for the sensor mounting); decode path stays
  raw on purpose (quirc tolerates the untransformed frame — user-verified
  with a seed QR)

### Device-debug session (user-reported, device-verified)
- `a6448ad` battery polling survives invalid samples (widget no longer
  freezes at the last drawn value)
- `cf0d755` battery widget width 84→96: measured "100%" content needs 91px
  at the theme-default montserrat_22; the leading "1" was clipped ("00%")
- `ff8d4df` `align_to` for 8 base-form `align()` calls in transaction.py
  (LVGL9 migration miss — TypeError on any transaction screen with
  sequence-carrying inputs)
- `b8478e7` `CryptoPSBTEncoder` tempfile opened binary (`FILE_MODE` seam;
  `qrencoder.py` now byte-identical to SOURCE; text-mode read raised bare
  `UnicodeError` at `microur/encoder.py:36`)
- `7426ff5` prefix-routing fixes (`app.py` + `manager.py` now byte-identical
  to SOURCE: binary PSBTs with a 0x20 byte in the first-20 window (~3%)
  parsed as text commands; unknown printable prefixes fall through to raw
  detection) + SOURCE's 13 regression tests
- `79b7184` transaction page2 explicit geometry (LVGL9 `get_*` read-back
  returns pre-layout values — page2 stranded at Prompt-era geometry)
- `59d6bc8` OUTPUTS header `align_to` cascade (the `set_y(obj.get_y()+...)`
  read-back stranded it at y=55, on top of the INPUTS section — the
  user-reported details overlap)
- `c87ede0` `update_layout()` before read-backs in Prompt's warning path
  (label centered on its own left edge, off-panel; icon stuck at (0,0))

### Phase 4 — test-suite port (SOURCE `tab5/tests` triaged: 45 files)
- `53583cc` GUI-capable runner: `display.init()` before tests import +
  `SDL_VIDEODRIVER=dummy` in the Makefile test target — retires the
  "LVGL blocks headless" deferrals (verified at 480x800)
- `3c00eea` back/QR button-wrapper retention (SOURCE `6281517e4`; TDD
  RED→GREEN; binding caveat documented)
- `682e864` deferred GUI-behavior tests: PIN min-length ×4, mnemonic
  import stripping ×2, backup re-init ×2
- `0f92770` widget-layout geometry tests ×8 (+6 blocked → fixed by
  `27faf7b`)
- `f92cd48` TestBatteryWidget ×3 headless
- `2639109` cheap regression gates: no-PRNG-import scan, UR large-payload
  round-trip (FileURDecoder), lvqr module pins
- `27faf7b` five variable-height title/note overlap fixes (SOURCE
  `b747e3bb9`: MnemonicPrompt table, MnemonicScreen/NewMnemonicScreen note,
  Menu wrapped-title push, ConfirmWalletScreen + WalletScreen policy
  anchoring) + the 6 blocked tests — RED evidence captured per test
- `5501b5a` validated f469-disco upstream patches (see `docs/upstream-patches/README.md`)

### Fix wave (independent verification of items 05/06/11/12 — 2026-12-14)
- `d4fc04d` bcur2 seq_len cap (`MAX_BCUR2_SEQ_LEN` = 10000): HRP-peek
  pre-check + post-check parity in `process_bcur2`, debug `print(prefix)`
  dropped — closes §4 finding 5's seq_len gap. The vendored microur lacks
  SOURCE's `max_seq_len` kwarg, so the cap is enforced host-side (the DoS
  vector is inside `read_part`).
- `a3dba4a` Tab5-only battery-widget gating: numeric label + 96px width
  only under `platform._tab5`; the Waveshare path is byte-faithful to the
  base widget — closes §4 finding 8. Source-scan gating test.
- `ced3381` adapt the ported battery-widget tests to the gating seam
  (`platform._tab5` patched in setUp/tearDown + base-variant
  no-numeric-readout pin).
- `0b7393e` exact anchor gaps restoring the base one-line layout:
  MnemonicScreen 10→7, MnemonicPrompt 10→27, wallet policy 4→5, wallet
  note 5→7, confirm policy 24→25 (NewMnemonicScreen's 27 was already
  exact — kept as control). RED measured 83 vs 80 at the first pin.

The 05..13 chain was re-pointed onto the fix wave; all cited hashes were
refreshed by subject pairing (the four fix-wave commits are new — they
have no pre-fix counterparts).

Suite: **151 tests OK** (138 at the pre-fix-wave tip + 13 fix-wave tests)
+ `headless_gui_check.py` PASS. Build gates: Tab5 and Waveshare both green
through the original port; Waveshare re-gated at the final tip, Tab5
reflash pending (§6).

## 2. Key architecture decisions

- **Board seam**: presence of the `tab5board` Python module
  (`src/platform.py`) — no board-name API needed; display components are
  mutually exclusive per board via `MICROPY_BOARD` in
  `components/micropython.cmake`.
- **Camera**: extended upstream's synchronous `p4camera` stack
  (`camera.scan()` + the `pyb.CameraUART` shim) instead of porting SOURCE's
  async `ucamera`/`qrdecode`/`CameraTransport` architecture — the app side
  needed zero changes (the `import camera` seam enables QRHost +
  `CameraScanProgress` automatically), and SOURCE's stack would have
  collided with the audit-hardened `qr.py`.
- **LVGL**: target's LVGL 9.3 (upstream's migration), not SOURCE's LVGL 6 —
  every GUI port translates idioms (`align_to`, style setters,
  `FLAG.HIDDEN`, deferred-layout awareness).
- **Tests**: upstream's unix harness (f469-disco) + the Phase 4 GUI-capable
  runner; SOURCE-only architecture tests (async camera, stats UI,
  passphrase screen, SD hotplug, wlan, decorators) classified N-A.

## 3. Verification summary

- **Device (Tab5 rev v1.3)**: battery probes (100%, bus ~8.33 V, radio-cut
  register-level); camera init/stage/format/size/capture/scan; multipart QR
  signing end-to-end (user-verified); transaction screen + details toggle
  after the overlap fixes (user-verified); menus/settings visual check
  (user-verified).
- **Host**: unix suite 151 OK (138 at the pre-fix-wave tip);
  `headless_gui_check.py` PASS; both board builds green through the
  original port, Waveshare re-gated at the final tip (Tab5 reflash
  pending — §6); patch validation with pre-fix crash evidence (segfault /
  hang) and post-fix green runs, main suite 138 OK (the then-current
  count) with patches applied and restored to 138 OK after revert
  (reverted binary re-crashes on the probe, proving no stale-binary false
  greens).

## 4. Findings for the maintainer

1. **f469-disco upstream patches** (`docs/upstream-patches/`): uhashlib
   pbkdf2 validation (pre-fix segfault + hang), secp256k1 pedersen arg
   validation (3 pre-fix segfaults; call-site-safe), bcur short-payload
   decode (byte-identical to SOURCE post-patch). The tweak **copy-semantics**
   change validated at C level but breaks `test_pset` when applied without
   its 4 call-site updates (`liquid/manager.py:466`, `liquid/wallet.py:71`,
   `securechannel.py:126,153`) — documented as a follow-up in the README,
   not shipped as an applicable patch.
2. **LVGL binding hardening gaps** (generated `lv_mpy.c` — fixes belong in
   the binding generator, f469-disco): G1 `mp_to_lv` accepts wrong types as
   NULL (NULL-deref instead of TypeError); G2 `C_Pointer.ptr_val` no buffer
   size check; G3 narrow-integer fields truncate silently; G4 fixed-dim
   array converters unvalidated + temps never freed (heap OOB + leak);
   G5 `font_t.dsc`/`user_data` writable (pointer-injection vector);
   G6 raw-memory exposure (`__dereference__` on structs, widget buffer slot
   exposing the raw `lv_obj` pointer word, `mp_to_ptr` dict fallback);
   G7 event trampoline has no NLR guard — **proven on the target binary**:
   a callback raising escapes `send_event` (in indev dispatch that unwinds
   through LVGL's C stack) — and callback dicts are unrooted; G14
   `lv.indev_create` misbound (0-arg wrapper), blocking tap-injection
   tests. ~24 SOURCE binding tests are portable once the generator is
   fixed (triage list available on request).
3. **LVGL9 migration bug classes** (fixed in this branch): base-form
   `align(target, ...)` calls (8 in transaction.py — runtime TypeError);
   deferred-layout `get_*` read-backs (OUTPUTS header, page2 geometry copy,
   Prompt warning path — fixed with `align_to` / `update_layout()`).
   Latent site: `transaction.py:32-33` (`lbl.get_y()` — empirically stable
   on device, flagged). Guards added: `test_gui_align_form.py` source scan.
4. **Liquid + secp256k1**: the tweak path C-OOB is reachable via the
   bundled Liquid wallet — maintainer decision (remove Liquid vs fix the
   C); overlaps finding 1's tweak-copy follow-up.
5. **QR host caps (defense-in-depth)**: the bcur2 seq_len cap shipped in
   the fix wave (`d4fc04d` — `MAX_BCUR2_SEQ_LEN` = 10000, host-side HRP
   pre-check + post-check parity); SOURCE's animated-budget cap remains
   absent — the file-based decoder + payload cap remove the primary
   RAM-exhaustion vectors, so the budget cap stays optional hardening.
6. **Optional feature**: `rng.self_test()` boot-time TRNG liveness gate
   (SOURCE `rng.py:111` + boot call) absent; per-call `_looks_dead`
   protection is identical.
7. **Build-infra note**: adding a qstr-sharing C module to an existing
   build dir can collide on stale `frozen_content.c` qstr pools
   (`makemanifest.py` freshness check ignores `qstrdefs.preprocessed.h`);
   fix = `rm build-<BOARD>/frozen_content.c`. Worth an upstream
   MicroPython bug report. Also: the lost `dependencies.lock` let
   `esp_video: ^2` re-resolve to 2.6.0/2.7.0 — verified against the
   resolved tree + Kconfig menus; consider committing a lockfile.
8. **Shared battery widget**: the numeric label + 96px width are gated to
    Tab5 (`a3dba4a`); the Waveshare path is byte-faithful to the base
    widget (30x20, no numeric readout).
9. **NFC warning-path fix** (`c87ede0`) is headless-verified only here:
   NFC is Waveshare-only (no Tab5 hardware path).
10. **GUI-capable runner**: `make test` now requires `SDL_VIDEODRIVER=dummy`
    (set by the Makefile). SOURCE's runner already uses this pattern —
    candidate for upstreaming.

## 5. PR description draft (paste-ready)

> ### M5Stack Tab5 support for the ESP32-P4 port
>
> 45 commits on top of `esp32-p4-port` (`a669504`). Adds full Tab5 board
> support (720x1280 MIPI-DSI panel, TDDI touch, battery gauge, SC202CS
> camera), ports the standalone port's audit-hardened app fixes, and grows
> the unix suite to 151 tests with a GUI-capable headless runner.
>
> **Board bring-up** — `M5STACK_TAB5` board definition, `tab5board` BSP
> (ST7121 DSI, two-FB scanout, PI4IOE expanders, I2C0), `lvgl_tab5`
> (LVGL 9.3), build-tool selection, platform/GUI seams. Display components
> are mutually exclusive per board (`MICROPY_BOARD`); Waveshare stays the
> default and is regression-gated on every change.
>
> **Camera** — SC202CS wired into the existing `p4camera` stack
> (board-conditional probe/bus; zero app-side changes — the `import camera`
> seam enables the QR flow). Preview transposed for the sensor mounting;
> decode path raw (quirc-tolerant). Device-verified end-to-end: multipart
> QR signing from scan to signed-PSBT UR display.
>
> **App fixes** — PIN KDF stretch + min length + attempt-order unbrick,
> host re-enable, wrapped-base64 tolerance, wallet isolation + backup
> re-init, QR-stream hardening, bcur2 payload cap; plus device-debug fixes
> from Tab5 bring-up: battery polling/width, four LVGL9 migration
> read-back/align misses (transaction screen, Prompt warning), UR-encoder
> binary mode and prefix-routing fixes (both files now byte-identical to
> the standalone port), five variable-height-title overlap fixes, then a
> post-review fix wave: bcur2 seq_len cap, Tab5-only battery-widget
> gating, and exact anchor gaps restoring the base one-line layouts.
>
> **Tests** — 151 OK on the unix harness (GUI-capable runner: display init
> before imports, SDL dummy), standalone `headless_gui_check.py`,
> camera-wiring pins, source-scan guards (align form, layout seams, panel
> literals, no-PRNG import).
>
> **`docs/upstream-patches/`** — three validated f469-disco patches
> (uhashlib pbkdf2 validation — segfault pre-fix; secp256k1 pedersen
> validation — 3 segfaults pre-fix; bcur short-payload decode) with
> pre/post-fix evidence, plus a documented tweak-copy follow-up requiring
> 4 call-site updates.
>
> **Maintainer findings** — `docs/tab5-port-notes.md` §4: LVGL binding
> hardening gaps (G1–G7, G14 in the generated `lv_mpy.c`), latent
> read-back sites, QR-host caps, Liquid/secp decision, build-infra notes.
>
> **How to test** — `make test` (SDL dummy is set by the Makefile);
> `MP_BOARD=M5STACK_TAB5 ports/esp32p4/tools/build.sh build|flash` for the
> Tab5; plain `build.sh build` for the Waveshare regression gate.

## 6. Device firmware state

The Tab5 was flashed from the pre-fix-wave port build and verified
end-to-end (boot, details toggle, long-title layouts, mnemonic screens,
back-button taps, multipart QR signing). **Reflash pending**: three
fix-wave commits are firmware-affecting and not yet on the device —
`d4fc04d` (QR seq_len cap; no visual change), `a3dba4a` (battery-widget
gating — Tab5 is the gating target, so the Tab5 appearance is unchanged;
only the Waveshare path reverts to the base widget), `0b7393e` (anchor
gaps — mnemonic/wallet screens shift a few px: MnemonicScreen table
83→80, MnemonicPrompt table 83→100, WalletScreen policy 54→55 / note
77→80, ConfirmWalletScreen policy 74→75). The on-device embedded
`git_info.COMMIT` string predates the author-identity rewrite (see the
header note).