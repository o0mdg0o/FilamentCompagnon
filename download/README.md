# Downloads

| File | Version | SHA-256 |
|---|---|---|
| [FilamentCompagnon_v2.1.3.zip](FilamentCompagnon_v2.1.3.zip?raw=1) | 2.1.3 (beta), Windows | `6ff99ccf5a77065a5b14f98cbb874698423f5cbc24947f7609acfeca1fcfc7a5` |
| [FilamentCompagnon_v2.1.3_macOS_AppleSilicon.zip](FilamentCompagnon_v2.1.3_macOS_AppleSilicon.zip?raw=1) | 2.1.3 (beta), macOS Apple Silicon (experimental) | `aec7c5145f4742a94d02a0aa6edf2820a4816555d28abcf6a36010165ae747fe` |
| [FilamentCompagnon_v2.1.3_macOS_Intel.zip](FilamentCompagnon_v2.1.3_macOS_Intel.zip?raw=1) | 2.1.3 (beta), macOS Intel (experimental) | `f3f244451415bbe630a05ab02a6b57b2ab457508def13addd9b8627014d3d22f` |
| [FilamentCompagnon_v2.1.3_Linux_x64.tar.gz](FilamentCompagnon_v2.1.3_Linux_x64.tar.gz?raw=1) | 2.1.3 (beta), Linux x64 (experimental) | `b03b0526ab2a12e06b586d925897544ed62c1745c31301981ed3256212f34c0f` |

Unzip and run `FilamentCompagnon.exe` (Windows 10/11 64-bit, .NET Desktop Runtime 8). VirusTotal report for `FilamentCompagnon.exe` 2.1.3 (SHA-256 `a8a6557d79e906f37e48e25be078c1e6f0c0183a885cd640394704c7cd4d8578`): [1/68](https://www.virustotal.com/gui/file/a8a6557d79e906f37e48e25be078c1e6f0c0183a885cd640394704c7cd4d8578). The macOS and Linux versions are experimental. See the main [README](../README.md).

## Changes

- **2.1.3** — Safety fixes: a profile is only shown on a printer of another model (sharing the same generic) if it stays within that printer's limits; recommended nozzle range set correctly on some PET-CF / PETG-CF profiles; Linux no longer crashes on a fresh account. **After updating, click Apply once.**
- **2.1.2** — 6 ZYYX filaments added to the brand pack (proPLA, proABS, Flex 60D, proNylon, proCarbon, proGlass), from the ZYYX datasheets — thanks to Anders (andnil84). No other change: every other profile is generated exactly as in 2.1.1.
- **2.1.1** — Review fixes: Flash Studio profiles that inherit from the shared Orca filament library are now complete, each Flashforge profile only shows up for its own nozzle size, Flash Studio folder excluded from MSIX virtualization, HF nozzles recognized, Linux launch shortcut fixed. **Flash Studio users of 2.1.0: update and click Apply again.**
- **2.1.0** — Flash Studio (Flashforge AD5X, Adventurer 5M, Guider…) support and Linux version, both experimental.
- **2.0.4** — Safety & reliability update: recommended temperature ranges aligned (Creality), no more max volumetric speed 0, disabled plates or "nil" values, no duplicate filaments in the menu, safer names and atomic file writes, warning for very large selections.
- **2.0.3** — First macOS version (experimental). Foaming / lightweight filaments (Aero, LW) keep their low flow ratio. AI-assistance notice in the disclaimer.
- **2.0.2** — Bambu Lab filaments (Bambu PLA Basic, PETG HF, PLA Matte…) available in Creality Print.
- **2.0.1** — First public beta: Bambu Studio and Creality Print, brands sorted in the slicer menu.
