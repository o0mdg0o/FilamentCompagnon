# How FilamentCompagnon works

In one sentence: the app starts from **the slicer's own generic profile** for the right filament type and the right printer, applies the **brand's values** on top, then checks that everything stays within **the slicer maker's own limits**.

## 1. The brand pack (built in advance, embedded in the app)

The filament values are not downloaded while you use the app. They come from a "pack" built once and embedded in the executable: 3,153 filaments from 230 brands, taken from five public sources and the ZYYX datasheets.

| Source | Content | Priority |
|---|---|---|
| OrcaSlicer | complete slicer profiles, tuned per brand and sometimes per printer | 1 |
| PrusaSlicer | complete profiles (converted from Prusa's INI format) | 2 |
| Open Filament Database | datasheets: temperatures, bed, density, max flow | 3 |
| SpoolmanDB | datasheets: temperatures, density | 4 |
| Bambu Studio | Bambu Lab filaments, for Creality Print and Flash Studio only | — |
| ZYYX datasheets | ZYYX filaments only: density (and temperatures for proCarbon) | — |

These sources often overlap. Each filament is therefore kept from **a single source**, the one with the highest priority, so that no value ever overwrites another. Duplicates are detected even when the spelling differs ("eSUN 3D" = "eSUN", "HT-PLA Pro Matte" = "PLA HT-PLA PRO Matte").

For each filament, the pack keeps:
- the brand, name, type (PLA, PETG…) and diameter;
- one or more **variants**: "general", or tuned for a specific printer (e.g. "eSUN PLA+ @BBL X1C");
- only the values **set by the brand**: temperatures, flow, cooling, density… The settings shared by every PLA are not stored: they come from the slicer.

For datasheets that give a range ("190–230 °C"), the app takes 60 % of the range for the nozzle, rounded to 5 °C, and the middle of the range for the bed.

The complete pack is published in [`data/`](data/) with the licenses of its sources.

## 2. What the app reads on your computer

At startup, it looks for the installed slicers:
- **Where they are**: Windows registry or the Applications folder on Mac, and their data folders (`%APPDATA%\BambuStudio`, `%APPDATA%\Creality\Creality Print\7.0`, `%APPDATA%\Orca-Flashforge` for Flash Studio, `~/Library/Application Support/…` on Mac, `~/.config/…` or the Flatpak folder on Linux).
- **Their system profiles**, i.e. the maker's own: every filament, every generic profile and every printer of your version. This is the reference for everything else.
- **Your printers**: the one selected in the slicer and those of your user presets. They are ticked by default.

## 3. How a profile is built

For each ticked filament and each ticked printer:

1. **Source variant.**
   - **Bambu Studio**: the variant tuned for your model (e.g. H3C) if there is one, otherwise the one for a similar Bambu machine, otherwise the general variant.
   - **Creality Print and Flash Studio**: the brand's general variant, or failing that a Bambu variant with the same nozzle diameter.
2. **Base profile**: the slicer's generic profile of the same type for this printer, e.g. "Generic PETG @BBL H3C".
   - If the type does not exist, the closest one is used: PET-CF → PETG-CF, PLA+ → PLA. The status is then "adapted".
   - In Creality Print, Creality publishes almost no generic profile for 0.6 and 0.8 nozzles: the app then starts from Creality's own profile tuned for that nozzle (Hyper PLA, CR-PETG…). Flash Studio has no visible generic profile at all: the app starts from Flashforge's own profile of the same type (PLA Basic, HS PETG, ABS Basic…).
3. **Merge**: the complete base (speeds, cooling, G-code…) receives the brand's values on top.
   - Only settings the slicer knows are kept.
   - A few names are translated between Orca and Bambu (e.g. `chamber_temperature` ↔ `chamber_temperatures`).
4. **Identity of the profile**:
   - a name in the slicer's format: "eSUN PLA+ @BBL H3C", "eSUN PLA+ @Creality K1C 0.4 nozzle" or "eSUN PLA+ @Flashforge AD5X 0.4 nozzle";
   - the brand, which creates the submenu;
   - the compatible printers;
   - a **stable ID per filament**: this is what lets the AMS *Synchronize filaments* find the right profile again.

## 4. Safety rules

For each profile, the app works out what **the slicer's maker** (Bambu, Creality or Flashforge) itself uses for the **same filament type** on the **same printer**: it reads all its official profiles and takes the minimum and maximum values. Then:
- **Nozzle**: never above the maker's maximum, never more than 10 °C below its minimum.
- **Build plates and chamber**: never above the maximum.
- **Max volumetric speed, retraction, z-hop**: never above the maximum.
- **Out-of-range values** (flow ratio, density, fans): replaced with the base profile's value. Exception: foaming filaments (Aero, LW), which must keep a low flow ratio.
- **Abrasive filaments** (CF, GF, glow…): a hardened steel nozzle is required.
- **Pressure advance**: never imposed, it depends on your machine.

Every correction is recorded: you see it in orange in the preview and in the report.

## 5. Installing into the slicer

- **System presets** (default, the only choice for Creality Print and Flash Studio): the profiles are written to the slicer's system folder, under `filament/FilamentCompagnon/<Brand>/`.
- **User presets** (Bambu Studio only): the profiles are written to your user folder (`user/<your id>/filament/`), like the filaments you create with Bambu Studio's wizard, and Bambu Studio syncs them to your account at its next start.
- They are declared in the slicer's vendor file (`BBL.json`, `Creality.json` or `Flashforge.json`) and made visible in its configuration file (`.conf`). That is why they appear under **System presets**, with one submenu per brand.
- Before writing, the app runs the same checks as the slicer's loader: a single invalid file would make the slicer reject **its whole list** of profiles.
- It also makes a backup and keeps a manifest of what it added. This is how it can **remove everything** cleanly, or **put everything back** after a slicer update.
- Filaments the slicer already has (Bambu PLA in Bambu Studio, Hyper PLA in Creality Print) are skipped.

## 6. After a slicer update or reinstall

Updating or **reinstalling** your slicer rewrites its system profiles and **removes the FilamentCompagnon profiles**. Your selection is not lost: it is stored by FilamentCompagnon, outside the slicer.

To get them back:
1. Start the slicer once (so it recreates its own profiles), then **quit it**.
2. **Start FilamentCompagnon again**: a yellow banner says that profiles were removed. Click **Restore them**.
   - If there is no banner (for example after a full reinstall that also wiped the slicer's data), just tick your brands again and click **Apply**.
3. Open the slicer: the brands are back.

Tip: use the shortcut `FilamentCompagnon.exe launch bambu` (or `launch creality`) to start the slicer: it restores the profiles automatically if needed. On Mac: `/Applications/FilamentCompagnon.app/Contents/MacOS/FilamentCompagnon launch bambu`.

## 7. After a FilamentCompagnon update

The brands already installed were built by the previous version. The app writes the version that built them in the slicer's data folder (`installed_with.txt`). When it is older, the **Apply** button shows **"update to v…"**: one click regenerates the installed brands with the fixes of the new version, for the same printers.

## 8. AMS slots (Bambu Studio)

The printer only stores a filament ID per AMS slot (`tray_info_idx`). Bambu Studio sends the ID of the profile you pick, but the printer only keeps the IDs it knows: Bambu's own filaments and the user presets synced to your Bambu account.

- **User presets** ("Custom" menu): synced to your account, so the printer keeps their ID. Set the slot from Bambu Studio's **Device** tab (not from the printer's screen), and every *Synchronize filaments* brings the right profile back.
- **System presets**: they stay on your computer, so the printer drops their ID and the slot falls back to the generic type (e.g. "PLA").

For the brands you load in the AMS, choose **User presets**.

---

Parts of FilamentCompagnon (source code, conversion and safety rules, documentation) were created with the help of an AI (Claude, by Anthropic), under the author's direction. AI-created content may contain errors: always check the settings before printing.

© 2026 by mdg
