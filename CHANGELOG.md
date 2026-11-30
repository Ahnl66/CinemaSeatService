# CinemaSeat Audio Decoder 0.1.8 — 2026-12-01

- Support TrueHD 5.1(side) playback in CinemaSeat Standard through the negotiated FLAC 7.1 output policy.
- Preserve all six input channels and fill the two rear channels with silence.

# CinemaSeat Audio Decoder 0.1.6 — 2026-11-05

- Added CinemaSeat Decoder 0.1.1 for macOS. Opening the app starts the decoder and puts a waveform icon in the menu bar. Its English panel shows the address, uptime, service version and four live decoding sessions. **Stop and Quit** shuts down the service.
- Added downloadable Docker build files and service source for Docker Compose and Dockge, including the two-file Synology Container Manager setup.

# 0.1.5 — 2026-11-04

All changes since 0.1.4 are consolidated into 0.1.5. Intermediate development labels 0.1.6 and 0.1.7 were provisional. The matching CinemaSeat app release is 0.2.24 / build 36.

## Bug fixes and playback support
- Preserve DTS 5.1(side) speakers in FLAC 7.1 with silent back-left/right channels; retain the source speakers and channel count for other supported native DTS layouts.
- Support DTS-HD MA FL/FR/LFE (2.1), including Earthquake, in a negotiated FLAC 7.1 carrier with exact silence in FC/BL/BR/SL/SR. Preserve every original speaker sample.
- Fix Spectre DTS-HD startup through explicit, bounded initial XLL priming. Consume at most one specifically identified initial refusal, then require complete 7.1/24-bit frames. Declare the missing first frame and preserve the exact sample clock; never output the lossy core as a successful fallback.
- Negotiate the verified full-HD format after priming rather than treating an initial six-channel core hint as the final source layout. Arbitrary corruption, repeated/later recovery, format changes and later timeline errors remain fatal.
- Validate echoed source/output/silence mappings and negotiated startup metadata. Retain legacy layout-policy behavior, sample precision/rate, strict timing tolerance, cancellation and bounded cleanup. TrueHD/MLP behavior is unchanged.

## Reusable verification support
- Add healthy DTS and source-gated carrier/priming checks, strict reference sample/hash comparisons, missing-prefix evidence, and corrupt/repeated-priming rejection cases. Keep packet and decoded media out of reports.
- Preserve previous runtime codec exclusions and standalone reproducible dependency/container builds; expose supported startup and carrier policies in capabilities.

Regression tests were not rerun for this commit at the user's explicit request. Earlier host, simulator-independent and source-gated checks remain separately recorded evidence, with their original observed version labels. No new deployment is performed by this version correction.

# 0.1.4 — 2026-11-02 (diagnostic service update)

- Bug fix: give a completed error frame a bounded 100 ms delivery window before
  initiating WebSocket close, so fast URLSession close callbacks do not overtake
  the failure details. Existing close deadline and immediate peer cleanup remain.
- Functional enhancement: timeline rejection can include bounded numeric context,
  the unchanged tolerance, decoded-frame count and most recent submitted packet
  metadata/hash. Reports contain no compressed or decoded media.
- Existing error codes, strict acceptance checks, channel policy and the
  configured teardown deadline remain unchanged. The approved ODROID update
  is verified; full hardware acceptance remains open.

# 0.1.3 — 2026-11-01 (host diagnostic snapshot)

- Bug fix: preserve source format hints and sanitized decoder-failure evidence
  when reference decoding fails before a service session starts.
- Add bounded, metadata-only DTS-HD inspection after rejected XLL recovery,
  explicitly retaining missing leading coverage and failed source acceptance.
- Record the authorized ODROID 0.1.2 deployment and the observed DTS-HD MA
  7.1/48 kHz/24-bit source startup limitation. Runtime codec policy is unchanged.

# 0.1.2 — development candidate, 2026-11-01

- Support explicit native side/back FLAC layouts, including DTS 5.1(side), while
  preserving channel identity and avoiding downmix or remapping.
- Add remote codec checks that compare returned FLAC against reference PCM,
  validate layout/rate/precision/absolute timing and reject bad CRC/data/metadata.
- Add bounded host-only extraction of selected DTS/TrueHD/MLP packets from an
  authorized local source, with no media payloads in evidence reports.
- Add real TrueHD format-change and source-timestamp discrepancy regressions.

No timestamp tolerance is relaxed. No CinemaSeat route or device deployment is
included. The authorized source still fails the strict source-clock requirement.

# 0.1.1 — development, 2026-11-01

- Added a root Compose file for Dockge with local image builds, read-only settings
  and explicit failure when the settings file is missing.
- Added ODROID-N2+/Armbian installation, health-check and update instructions.
- Converted all repository documentation to English.

No codec or playback behavior changes. Hardware acceptance remains open.

# 0.1.0 — development, 2026-11-01

- Added a standalone headless DTS/TrueHD/MLP-to-FLAC service with audio in RAM,
  bounded sessions/queues, protocol v1, independent byte credits and cancellation.
- Added strict settings, optional rotated metadata logging, health/capabilities,
  pinned dependency builds, codec registry checks and a server Docker recipe.
- Added real codec PCM roundtrips and WebSocket lifecycle tests. Hardware,
  DTS-HD MA, Apple TV integration and both native Linux images remain unaccepted.

Initial private source snapshot in Ahnl66/CinemaSeatService. No public release,
image publication, app version bump or production route activation.
