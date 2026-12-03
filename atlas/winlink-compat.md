# Winlink-compatible feed

Status: **draft v0** (2026-11-25). Implementation:
`openRMS-Atlas/src/compat/winlink-status.ts`.

`GET|POST /gateway/status.json` returns the shape of
`https://api.winlink.org/gateway/status.json`, so software that reads Winlink's
list reads ours unchanged.

## Format rules (each one breaks a real client if wrong)

- PascalCase keys: `Gateways[]` → `Timestamp, Callsign, BaseCallsign, Latitude,
  Longitude, HoursSinceStatus, LastStatus, Comments, RequestedMode,
  GatewayChannels[]` → `Timestamp, SupportedModes, Mode, Gridsquare, Frequency,
  OperatingHours, Baud, RadioRange, Antenna, ServiceCode`; then `ResponseStatus: {}`.
- `Frequency` is an integer in **Hz**, the centre frequency. Pat subtracts
  1500 Hz for the dial on ARDOP/VARA/PACTOR HF.
- `LastStatus` is Go's `time.RFC1123` layout with zone `UTC`:
  `Sun, 01 Nov 2026 07:53:00 UTC`. Pat refuses the **whole list** on one bad value.
- `Timestamp` is `"\/Date(ms)\/"`.
- `SupportedModes` is never empty (Pat indexes its first word).
- `Latitude`/`Longitude` are always present; EmComm Tools places gateways by them.
- `Baud` and `RadioRange` are strings.

## Parameters

Same as Winlink: `Mode` (AnyAll, Packet, Pactor, RobustPacket, AllHf),
`HistoryHours` (default 48), `ServiceCodes` (repeat or comma-separated; default
`PUBLIC`), `key` (accepted, ignored). openRMS extensions: `source=openrms|winlink`,
`extensions=1` (adds `OpenRMS` objects, below). On `POST`, `extensions=1` may be in the query
string or the form body, so a client with only a configurable URL can ask for it.

## `OpenRMS` extension (`extensions=1`)

| On | Fields |
|---|---|
| gateway | `id`, `source` (`openrms` or `winlink`), `status`, `ownerVerified`, `url` (API record; absent if the server has no public URL) |
| channel | `modem` (id from `modes.md`), `variant` (string or null), `modemVersion` (string or null) |

`SupportedModes` says how to dial a channel; `OpenRMS.modem` and `variant` say what it really
is. A client that reads them should prefer them. For modems dialed as VARA HF, the variant
maps to the host command like this:

| modem | variant | command |
|---|---|---|
| `mercury`, `xara`, `vara-hf` | 500, 2300, 2750 | `BW500`, `BW2300`, `BW2750` |
| `data2g` | 500 | `BW500` |
| `data2g` | 1200 | `BW1200` (Data2G only; the feed shows plain `VARA`) |
| `data2g` | 2400 | `BW2300` (no cap) |

A null variant means unstated: go by `SupportedModes`. XARA's `FM NARROW` and `FM WIDE` have no
`BW` command. Send `BW1200` only to a Data2G modem, and don't connect if the modem refuses a
bandwidth: it would keep its previous one, which may be wider.

## What reads this today (checked 2026-11-25)

| Client | How it gets the list | Works with openRMS by |
|---|---|---|
| Pat v1.0.1 | POSTs to a hard-coded `api.winlink.org`; caches as `$XDG_DATA_HOME/pat/rmslist[-CODES].json` and reads the cache when present | writing our feed to that cache file (`pat-rmslist-sync.sh`); later an upstream option for the list URL |
| EmComm Tools Community | `et-winlink-data` runs jq over Pat's `rmslist.json` (`Callsign, BaseCallsign, Latitude, Longitude, SupportedModes, Mode, Frequency`; keeps Mode 0, 41, 43, 50–54). It ships a prebuilt `rmslist.csv`, so `et-winlink-data` must be re-run after the cache changes | the same cache file (verified: ETC's own jq filter reads our feed); or point its script at `/gateway/status.json` |
| 73 Linux (PatMenu3) | `getardoplist` runs `pat rmslist … --force-download` and parses the text | **not yet**: `--force-download` skips the cache and re-fetches from Winlink, overwriting our file. Needs a PatMenu change (drop `--force-download` after a sync, or call our feed) or the upstream Pat option |

Test: `openRMS-Atlas/test/compat.test.ts` re-serializes a 2,125-gateway
Winlink sample and checks that the real `pat rmslist` prints byte-identical
output for ours and for Winlink's.
