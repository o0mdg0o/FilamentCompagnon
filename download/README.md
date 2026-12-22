# Downloads

| File | Version | SHA-256 |
|---|---|---|
| [FilamentCompagnon_v2.1.4.zip](FilamentCompagnon_v2.1.4.zip?raw=1) | 2.1.4 (beta), Windows | `b971be56530c281ac95e3d6e2aa5138161b11607736fb81c47841ed95b93113e` |
| [FilamentCompagnon_v2.1.4_macOS_AppleSilicon.zip](FilamentCompagnon_v2.1.4_macOS_AppleSilicon.zip?raw=1) | 2.1.4 (beta), macOS Apple Silicon (experimental) | `b7779b0238e39862f44fc3529d4242a006110af44a949cc33e5843d82ee979a1` |
| [FilamentCompagnon_v2.1.4_macOS_Intel.zip](FilamentCompagnon_v2.1.4_macOS_Intel.zip?raw=1) | 2.1.4 (beta), macOS Intel (experimental) | `f22c149146a3ec4eea113a0c5f25800b4dd8c28a863897eb5a635989f70f2d7e` |
| [FilamentCompagnon_v2.1.4_Linux_x64.tar.gz](FilamentCompagnon_v2.1.4_Linux_x64.tar.gz?raw=1) | 2.1.4 (beta), Linux x64 (experimental) | `7810efabc69b97348570563cf7ccb9a24ab8c1d1e4efb2787f44799213cc310c` |

Unzip and run `FilamentCompagnon.exe` (Windows 10/11 64-bit, .NET Desktop Runtime 8). VirusTotal report for `FilamentCompagnon.exe` 2.1.4 (SHA-256 `34db628e73c6ba2eb8bbc5e89dc36db41fb7d847c58d72fc61b7d5d24c754a95`): [1/68, 22 December 2026](https://www.virustotal.com/gui/file/34db628e73c6ba2eb8bbc5e89dc36db41fb7d847c58d72fc61b7d5d24c754a95). The macOS and Linux versions are experimental. See the main [README](../README.md).

## Changes

- **2.1.4** — Code review fixes: nozzle-variant list now always taken from the Bambu generic (it was corrupted on H2S, H3C, P2S, P3C, X2D, H2D Pro); X1 Carbon, A1 mini, H2D Pro and X2D now get the brand settings made for them; effect / customized plate temperatures kept within the maker's limits; one-click update of the installed brands after updating the app. **After updating, click Apply ("update to v2.1.4").**
- **2.1.3** — Safety fixes: a profile is only shown on a printer of another model (sharing the same generic) if it stays within that printer's limits; recommended nozzle range set correctly on some PET-CF / PETG-CF profiles; Linux no longer crashes on a fresh account. **After updating, click Apply once.**
- **2.1.2** — 6 ZYYX filaments added to the brand pack (proPLA, proABS, Flex 60D, proNylon, proCarbon, proGlass), from the ZYYX datasheets — thanks to Anders (andnil84). No other change: every other profile is generated exactly as in 2.1.1.
- **2.1.1** — Review fixes: Flash Studio profiles that inherit from the shared Orca filament library are now complete, each Flashforge profile only shows up for its own nozzle size, Flash Studio folder excluded from MSIX virtualization, HF nozzles recognized, Linux launch shortcut fixed. **Flash Studio users of 2.1.0: update and click Apply again.**
- **2.1.0** — Flash Studio (Flashforge AD5X, Adventurer 5M, Guider…) support and Linux version, both experimental.
- **2.0.4** — Safety & reliability update: recommended temperature ranges aligned (Creality), no more max volumetric speed 0, disabled plates or "nil" values, no duplicate filaments in the menu, safer names and atomic file writes, warning for very large selections.
- **2.0.3** — First macOS version (experimental). Foaming / lightweight filaments (Aero, LW) keep their low flow ratio. AI-assistance notice in the disclaimer.
- **2.0.2** — Bambu Lab filaments (Bambu PLA Basic, PETG HF, PLA Matte…) available in Creality Print.
- **2.0.1** — First public beta: Bambu Studio and Creality Print, brands sorted in the slicer menu.
