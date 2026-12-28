# R850 Reborn v1.0

Turn a **Franklin R850** mobile hotspot (Boost/Sprint SKU, FCC ID XHG-R850) into a
clean, carrier-neutral AT&T hotspot with a modernised web UI — with a single script,
**no reflash**, fully reversible.

![R850 Reborn web UI](docs/screenshot.png)

*The reworked home page: live carrier (AT&T) and connection status, a Signal & Performance
panel (RSRP/RSRQ/SINR gauges plus band, EARFCN, PCI, RSSI, TX power and IP), numeric battery %,
and an in-page speed test. Wi-Fi names shown are placeholders.*

## What it does

| Area | Change |
|------|--------|
| **Connection** | Sets PLMN search to **Auto** (`wan lte/plmn_search_param/search_mode = 0`). This is the root-cause fix: these units ship stuck in **manual** PLMN selection on `310-830` (a dead Sprint network), so they never attach to AT&T. They are **not** SIM-locked. |
| **OMA-DM** | Disabled — stops the device polling dead Sprint provisioning servers every 12 h. |
| **Web UI** | Full de-brand (no Boost/Sprint/Franklin), hotspot-photo logo, **"R850 Reborn"** label under the logo, live **Carrier** row (reads the attached PLMN), **Signal & Performance** panel (RSRP/RSRQ/SINR gauges + band/EARFCN/PCI/RSSI/TX-power/RRC/IP), numeric **battery %** in the status bar, and an in-page **Speed Test** button (M-Lab NDT7 — the engine behind Google's speed test — 5 s each way, manual, never auto-runs). |
| **OLED** | Carrier logo on the device screen swapped from the Sprint-era mark to **AT&T**. |

## Supported LTE bands

The R850's modem scans and attaches on the bands below (its full supported band-scan set). The
connection fix doesn't add bands — it just lets the modem pick the right one automatically instead
of being pinned to the dead Sprint network. On AT&T this unit normally camps on **B2 / B4 / B12**.

| Channel (band) | Frequency | US carriers |
|----------------|-----------|-------------|
| **Band 2**  | 1900 MHz (PCS)              | AT&T · T-Mobile · Verizon |
| **Band 4**  | 1700/2100 MHz (AWS-1)       | AT&T · T-Mobile · Verizon · U.S. Cellular |
| **Band 5**  | 850 MHz (CLR)               | AT&T · Verizon · U.S. Cellular |
| **Band 12** | 700 MHz (lower a/b/c)       | AT&T · T-Mobile · U.S. Cellular |
| **Band 25** | 1900 MHz (PCS, extended)    | T-Mobile (ex-Sprint) |
| **Band 26** | 850 MHz (extended)          | T-Mobile (ex-Sprint) · U.S. Cellular |
| **Band 41** | 2500 MHz (TDD, BRS/EBS)     | T-Mobile (ex-Sprint) |

> It does **not** support Verizon's primary **B13** (700 c) or the newer **B66/B71**, so Verizon and
> T-Mobile coverage is partial — AT&T is the best-covered network for this hardware.

## Requirements (operator machine)

`bash`, `sshpass`, `ssh`, `base64`, `md5sum` (or `md5`). For `--logo` only: `python3` + `Pillow`.
Run from a machine joined to the R850's Wi-Fi or plugged into its USB (device at `192.168.8.1`,
factory SSH password `frk900`).

## Usage

```
./r850-reborn.sh                 # apply to 192.168.8.1, then reboot
./r850-reborn.sh --no-reboot     # apply, skip the reboot
./r850-reborn.sh --dry-run       # preview + hash report, change nothing
./r850-reborn.sh --revert        # restore on-device backups (web + OLED + full config)
./r850-reborn.sh --logo pic.png  # use your own hotspot photo for the logo
./r850-reborn.sh --force         # proceed on an untested firmware build
./r850-reborn.sh --host H --pass P
```

## Safety & reversibility

- **No reflash.** Changes are limited to the read-only rootfs (`/home/www`, `/resource`) and
  the `ucfg` config. The rootfs is remounted read-write only for the copy and **forced back to
  read-only even if the script is interrupted** (trap on EXIT/INT/TERM).
- **Per-device identity & RF calibration are never touched.** The script writes no NV/cal/SIM
  partitions; it reads the **IMEI before and after** and asserts it is unchanged.
- **Backups.** Originals (`index.html`, `common.js`, OLED logo) **and the complete `ucfg`
  config** are backed up on the device under `/mnt/update/*.bak` before any write. `--revert`
  restores all of them.
- **Verified writes.** Every asset is md5-checked **staged** (after transfer) and **installed**
  (after the rootfs write); a mismatch aborts without a half-written state. Every `ucfg` write is
  **read back and confirmed**.
- **Firmware gate.** Validated against the `R850.SP.31.*` family; any other build is refused
  unless you pass `--force`.

## Firmware compatibility

Developed and run against **R850.SP.31.1514** (web app) / **.1404** (config). Other `R850.SP.31.*`
builds are accepted; anything else needs `--force`.

## APN & band notes (what this installer does **not** touch)

The installer's **only** radio change is `plmn_search_param/search_mode = 0`. During the
investigation two other areas were explored manually and are **deliberately excluded** here:

- **APN `auth_flag`** — examined while chasing the attach failure; it was **not** the cause
  (the AT&T APN `NXTGENPHONE` authenticates fine) and is left at its stock value.
- **Band-scan list (modem NV item 49)** — the DM-level band-lock mechanism was proven and
  reverted; it is unscriptable/unverifiable in the field and is **not** altered. The radio scans
  its full supported band set (2/4/5/12/25/26/41) and picks AT&T B2/B4/B12 automatically.

## What it does NOT do

- It does **not** unlock a genuinely carrier-SIM-locked unit — that needs the carrier's unlock
  code. (This unit was never SIM-locked; it was a config problem.)
- It does **not** change IMEI, calibration, or any per-device identity.

## Validation status

- ✅ Bash syntax, embedded-asset decode (md5-exact), live `--dry-run`, firmware gate, IMEI
  integrity check, mutual-exclusion guards — all pass.
- ✅ Every change verified in-browser on the reference unit (serial-matched to this build).
- ⏳ **Open gate:** a clean end-to-end **apply + revert on a second, fresh R850** has not yet been
  run (no spare unit on hand). This is the one remaining validation before calling the installer
  battle-tested on hardware other than the reference device.

See `CHANGELOG.md` for version history and `SHA256SUMS` to verify this package.
