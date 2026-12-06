# Hardware notes — this unit

This fork exists to work around a **hardware defect in one specific Voice PE unit**.
It is not a general fix and should not be flashed onto healthy hardware.

| | |
|---|---|
| Factory MAC (eFuse BLOCK1) | `d8:3b:da:73:f4:34` |
| Nabu Casa custom MAC (BLOCK3) | `20:f8:3b:09:ac:22` |
| Diagnosed | 2026-08-04, against upstream tag `26.6.0` |

`esptool` reports the factory MAC; ESPHome reports the custom one, because
`get_mac_address_raw()` prefers eFuse BLOCK3 when a custom MAC is burned. Same chip —
worth knowing before concluding you're looking at two different devices.

## Symptom

Constant, random kernel panics with no stable signature — typically within 30s to
10min of boot, worse under wake-word inference. Crashes landed in `mdns`, `kiss_fftr`,
lwIP socket receive, FreeRTOS `ulTaskGenericNotifyTake`, ESP-IDF `ringbuf`, Espressif's
closed-source WiFi PHY blob, and TFLite kernels — **never twice in the same place**,
across `IllegalInstruction`, `InstrFetchProhibited`, `LoadProhibited`, `StoreProhibited`,
watchdog and heap-assert faults. Several had program counters at unmapped garbage
addresses (e.g. `PC = 0xf0de1e1e`).

## Root cause

The in-package octal PSRAM is not reliable at the 80MHz the stock firmware configures.

The stock config sets `CONFIG_SPIRAM_RODATA` and `CONFIG_SPIRAM_FETCH_INSTRUCTIONS`,
which relocate executable code and read-only data into PSRAM to speed up microWakeWord.
That means a single marginal PSRAM read can corrupt *anything* — including the next
instruction the CPU fetches. Hence corruption appearing everywhere at once, and garbage
PCs, rather than a repeatable fault in one subsystem.

## Fix

One line, in `home-assistant-voice.yaml`:

```yaml
psram:
  mode: octal
  speed: 40MHz   # was 80MHz
```

Halving the clock roughly doubles timing margin. Wake-word latency is measurably
slower but subjectively fine.

The PSRAM die is co-packaged with the ESP32-S3, so there is no component-level repair
available — the underclock is the permanent fix.

## Evidence

Identical configuration, identical hardware, only the PSRAM clock changed:

| build | panics | reboots | window |
|---|---|---|---|
| official `26.6.0` factory image @ 80MHz | 17 | 24 | 26 min |
| same config @ 40MHz | 0 | 0 | 60 min capture, hours since |

Captured in `stock-burnin-26.6.0.log` and `burnin-psram40.log`. The stock run used the
checksum-verified official release binary (sha256 matched both the published `.sha256`
asset and `firmware.esphome.io`'s manifest) — no custom code involved, which is what
established this as hardware rather than a firmware regression.

### Upstream 26.11.0 @ 40MHz (2026-12-06)

Burn-in after merging upstream pre-release `26.11.0` (wake word audio, Sendspin), built
with ESPHome 2026.11.2. Captured in `burnin-26.11.0-psram40.log`. Reboots are
cross-checked against Home Assistant's availability history for the satellite entity,
which also covers the periods when the serial capture wasn't running.

| build | serial-logged | panics in log | unexplained reboots | notes |
|---|---|---|---|---|
| `27a6dbf` (2s verdict timeout) | 12:58–13:09 | 0 | **1, at ~13:13** | see below |
| `a0789eb` (5s verdict timeout) | 13:19–13:38 (18 min) | 0 | 0 | 8 wake words, all completed |

- **13:13:24 reconnect:** HA marked the device unavailable for 0.2s, which is what a
  restart looks like. It falls in a gap where the serial console was in use outside the
  capture, so no log covers it. It may have been the console program resetting the chip
  when opening the port (DTR/RTS), or a real panic. Not a flash: those were at 12:58
  and 13:19. Treat it as unexplained until a longer run shows no recurrence.
- The 2s→5s timeout change only affects whether the voice pipeline completes; it doesn't
  touch memory timing. Wake word audio does add PSRAM load (two 80KB ring buffers), so
  this is the first burn-in to exercise it.
- No `[E]` lines. The only warnings: an occasional `voice_assistant took a long time`
  (62–66ms), a `debug` warning flag that set and cleared within a second, and
  `Wake word detection is already running` when HA enabled wake word audio.

## ⚠️ Do not take stock OTA updates

`home-assistant-voice.factory.yaml` includes an `update:` platform pointed at
`firmware.esphome.io`. **Any official firmware sets `psram: speed: 80MHz` and returns
this unit to a crash loop.** It must run self-built firmware from this branch. Consider
disabling that update entity in Home Assistant.

## Ruled out — don't re-chase these

- **Thermal.** A blower on a cold boot changed nothing; the chip was never measurably warm.
- **External PSU.** Symptoms followed the device across multiple supplies.
- **Brownout.** Zero brownout-detector trips across 20+ panics; every reset reason was
  `RTC_SW_CPU_RST` (the panic handler), never a power reset.
- **`CONFIG_SPIRAM_MEMTEST`.** Already enabled and passing on every boot — but it is
  explicitly "rudimentary", runs once, cold and idle, and does not catch marginal timing
  under sustained load.
- **Build environment.** The official prebuilt binary fails identically.

## Debugging notes for next time

Two things cost time and are worth knowing:

- `CONFIG_FREERTOS_WATCHPOINT_END_OF_STACK` double-faults inside the panic handler: the
  watchpoint is still armed on the crashed task's stack when the coredump generator walks
  that same task, masking the real fault.
- Heap tracing's per-alloc backtrace capture overflows the `ipc1` task's 1280-byte default
  stack when an allocation lands there during cross-core dispatch. Raise
  `CONFIG_ESP_IPC_TASK_STACK_SIZE` if enabling it.
- Running `heap_caps_check_integrity_all()` on every mww inference cycle starves the audio
  ring buffer and manufactures I2S timeouts that look like real symptoms. Throttle it.

A heavily instrumented config from the investigation is kept locally at
`home-assistant-voice.yaml.diagnostics-backup` (gitignored).

## Other local patches

Neither of these is related to the PSRAM fault; both work around genuine upstream bugs.
Builds use `~/esphome-env/esphome-2026.11.2` (upstream `26.11.0` raised `min_version`
to 2026.9.0).

- **micro_wake_word failed-load fix — in the repo.** `esphome/components/micro_wake_word/`
  is vendored from esphome@`92723c9`, the commit upstream `26.11.0` pins for wake word audio
  (esphome/esphome#21885). It is loaded as a local `external_components` source, so the
  patch travels with the repo. The fix resets `interpreter_`, the tensor arena and the
  variable allocator on a failed `AllocateTensors()`/validation in `load_model_()`, so a
  retry is a clean attempt rather than silently marking a half-built interpreter as loaded
  (esphome/esphome#17750, closed upstream but this path is still unfixed). The vendoring
  commit is verbatim; the fix is the commit after it. When upstream drops the pinned
  `external_components` entry, re-check whether the override is still needed.
  (The same patch is also applied in the 2026.11.2 venv's `site-packages`, with the
  original saved as `.orig`, but the vendored copy takes precedence, so the venv
  copy has no effect.)
- **mDNS pin — no longer needed.** Under 2026.6.x, ESPHome's hardcoded
  `components/mdns/__init__.py` pin was patched in `site-packages` from `1.11.0` to `1.11.3`
  for an out-of-bounds read in A-record parsing. 2026.11.2 ships `1.15.0`. `esphome clean`
  does not show this pin, so check it again on future ESPHome versions.
