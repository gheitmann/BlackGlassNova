# Black Glass Nova for MediaPortal 1.39

## Original project

- Original repository: https://github.com/Tgxcorporation/blackglass
- Original author(s): Tgx
- Licence: No licence file in the upstream repository; all rights remain with the author.
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Unofficial port of the **Black Glass Nova** skin (upstream 1.5.0 by Tgx) to
MediaPortal 1.39, x86 and x64.

## Status

| Item | Value |
|---|---|
| Version | 1.5.0.999 (port) |
| Package | `BlackGlassNova-1.5.0.999-MP139.mpe1`, 60,917,975 bytes, 2,106 files |
| Resolution | Original 1280x720 skin layout (scaled by the MediaPortal 1.39 skin engine) |
| Static audit | 405 XML files, 0 parse errors, 0 missing includes |
| Client test | x64 and x86: `Main: Skin is Black Glass Nova using theme Skin default`; Basic Home renders the menu tiles, clock/date and weather |
| Package probe | MPE1 install/uninstall probe: all 2,106 files installed and removed, no leftover files |
| Extension GUID | `fb1f0096-910e-4af2-8d5f-10c5b6568fd1` (original) |

## Changes

- Restored the MediaPortal 1.39 kernel includes `common.time.xml`,
  `common.settings.xml`, `common.overlay.xml`, plus the shared plugin overlay
  stubs (`MP-MyTorrents.common.overlay.xml`, `TVSeries.Overlay.xml`) and
  missing shared media assets from the base Black Glass 1.39 port.
- Updated legacy window IDs to MediaPortal 1.39 IDs: `topbarhome` 3004 -> 3005,
  `MediaTipOverlay` 7979 -> 79800, `myEmulators` 2497 -> 50910,
  `ScreenControl` 7975 -> 3359, `VolumeControl` 7971 -> 3362 and the Trakt
  list/related windows (87270->87276, 87277->87263, 87278->87262).
- Mapped undefined `TitanLight*` and `fontB*` fonts to the existing
  `font8`/`font12`/`font14`/`font16`/`font20`/`font32` set.
- Complete original skin content is retained; no artwork or window layouts were
  removed.

## Known limits

- Runtime tests cover Basic Home; plugin windows whose plugins are not
  installed in the test client are retained as shipped.
- Source is the 1280x720 upstream tree; MediaPortal 1.39 scales it at runtime.
  An optional 1.5x upscale of the full art set is not part of this port.

## Origin

Upstream source: https://github.com/Tgxcorporation/blackglass (commit `d6f7a09`).
Licence and attribution: see `NOTICE.md`.

## Install

MediaPortal Configuration -> Extensions -> **File -> Install package** ->
`BlackGlassNova-1.5.0.999-MP139.mpe1`, then select Black Glass Nova in the
skin settings.

## MyFilms skin interface version header (1.5.1.0)

`MyFilms.xml` now carries the `<controls><settings><skininterfaceversion>` block (version 1.0) that the MyFilms plugin reads on every skin change. Without it the plugin shows the "Your MyFilms skin should be updated ... Required Version 'V1.0'" dialog.

Package 1.5.1.0 rebuilt with the replaced layout member; bytes otherwise identical to the previous package.
