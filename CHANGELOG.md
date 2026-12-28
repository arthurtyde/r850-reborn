# Changelog — R850 Reborn

## v1.0 — 2026-12-27

First packaged release. Single self-contained installer (`r850-reborn.sh`) with all six web/OLED
assets embedded as base64.

### Device changes applied
- **Connection fix:** `wan lte/plmn_search_param/search_mode` → `0` (Auto). Root cause of the
  AT&T attach failure — units shipped in manual PLMN selection on the dead Sprint `310-830`.
- **OMA-DM disabled:** `oma ENABLE`, `oma auto_update/ENABLE`, `oma conn_retry_enable` → `0`.
- **Web UI:** de-brand (force `brandName='device'`), hotspot-photo logo, "R850 Reborn" label,
  live Carrier row, Signal & Performance panel, numeric battery %, in-page M-Lab speed test,
  dead Boost nav links nulled.
- **OLED:** `customer_logo.bmp` → AT&T.

### Installer hardening (over the earlier `r850-attfy.sh` prototype)
1. **Firmware gate** — validated `R850.SP.31.*` family; others refused without `--force`.
2. **Full config backup** (`ucfg_config.prereborn.bak`) in addition to the three rootfs files;
   `--revert` restores all of them.
3. **Mutually-exclusive flag guards** — `--dry-run`+`--revert` and `--logo`+`--revert` rejected.
4. **Checked `ucfg` writes** — each set is read back and confirmed (`CFGOK`/`CFGWARN`).
5. **Interruption-safe rootfs writes** — `trap … EXIT INT TERM` forces the rootfs back to
   read-only even on error or Ctrl-C.
6. **Staged + installed md5 verification** — hashes computed from the actual staged files
   (so `--logo` is covered too) and checked on-device before and after the write.
7. **Reconnect confirmation** — after reboot the script polls SSH for ~5 min and fails loudly
   if the device does not return (no silent success).
8. **APN/band documentation** — README records that the installer's only radio change is the
   PLMN fix, and that the APN `auth_flag` and band-scan list are deliberately untouched.
9. **Speed-test error handling** — the WebSocket `onerror` now rejects (previously empty, which
   hung the test forever), a hard timeout and a 15 s server-lookup timeout were added, and
   failures surface a clear message instead of a stuck "Running…".
10. **Package** — this `README.md`, `CHANGELOG.md`, and `SHA256SUMS`.
11. **Identity preservation** — no NV/cal/SIM partition writes; IMEI read before/after and
    asserted unchanged.

### Open
12. **Fresh-unit test** — apply + `--revert` on a second R850 pending availability of a spare.
