# AetherSDR — SunSDR2 build by K0KOZ (unofficial): source archives

This repository holds the complete source for three **unofficial, modified**
Windows builds of [AetherSDR](https://github.com/aethersdr/AetherSDR) that K0KOZ
made in September–October 2026 and gave to a tester.

| Build | Source commit | Date | Download |
|---|---|---|---|
| v26.9.3.29 | `c4fb8d94` | 2026-09-30 | [Release v26.9.3.29](../../releases/tag/v26.9.3.29) |
| v26.9.3.30 | `d84f4250` | 2026-10-14 | [Release v26.9.3.30](../../releases/tag/v26.9.3.30) |
| v26.9.3.31 | `61999680` | 2026-10-14 | [Release v26.9.3.31](../../releases/tag/v26.9.3.31) |

Each release has the source zip and its SHA-256. Inside each zip,
`README-SOURCE.md` describes the changes, `BUILD.md` explains how to build it,
and `STRIPPED-BINARIES.md` lists the third-party binaries left out and the
setup scripts that recreate them.

## Status

- These builds are **discontinued**. Their installers are no longer distributed.
- They are **modified** from upstream AetherSDR commit `586223de` (2026-08-26).
  The changes add native SunSDR2 DX and ANAN radio support, plus related DSP,
  audio, VST-hosting and UI changes.
- **The AetherSDR project did not make these builds and cannot support them.**
  Please don't ask them for help with these builds.

## Support

Questions about these builds go to K0KOZ: [open an issue here](../../issues).

## Licence

GNU General Public License v3 (see [LICENSE](LICENSE)), the same as upstream
AetherSDR. Third-party components inside each archive keep their own licences.
