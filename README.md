# Canon Picture Styles & 3D LUTs (.pf2 & .pf3)

[![Canon](https://img.shields.io/badge/Canon-EOS%20M%20%7C%20EOS%20R%20%7C%20DSLR-red.svg)](https://canon.com)
[![Presets](https://img.shields.io/badge/Presets-528%20Profiles-blue.svg)](.)
[![Formats](https://img.shields.io/badge/Formats-.pf2%20%7C%20.pf3%20%7C%20.bin%20%7C%20Hald%20PNG-success.svg)](.)
[![Live Demo](https://img.shields.io/badge/Demo-Interactive%20Web%20Catalog-brightgreen.svg)](https://mercurydcd.github.io/canon-picture-styles-pf3-catalog/)
[![Technical Catalog](https://img.shields.io/badge/Docs-Sources%20%26%20History-purple.svg)](CATALOG_SOURCES_AND_HISTORY.md)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/dcorral)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub-EA4AAA?logo=github-sponsors&logoColor=white)](https://github.com/sponsors/MercuryDCD)
[![License](https://img.shields.io/badge/License-Community%20%2F%20Free-orange.svg)](LICENSE)

A collection of **528 Picture Styles (`.pf2` / `.pf3`) and 3D LUTs** for Canon EOS cameras, sorted into 7 categories. It pulls together community classics, discontinued Canon profiles, film simulations (**Fujifilm**, **Kodak**, **Ilford**, **Agfa**, **Polaroid**, **Rollei**), Log curves (**Technicolor CineStyle**, **Marvels Cine**, **Flaat**), and modern color looks (**Fujifilm X-Trans III**, **Pixelmator Pro**, **PictureFX**).

> **Important before installing:** Many presets in this repo are **`.png` Hald Level 12 3D LUTs**, not `.pf3` files. **Canon EOS Utility 3 cannot load them properly**—Canon's compiler (`EdsCFParse.dll`) strips third-party 3D LUT tables down to Neutral. To install any `.png` LUT onto your camera, **you need Canon Style Studio** (external Windows tool, not included in this repo). Native `.pf2`/`.pf3` profiles work with regular EOS Utility 3. See [Installing Styles on Your Camera](#installing-styles-on-your-camera) below.

---

## Live Web Catalog (`index.html`)

Browse, filter, compare, and download all 528 profiles in the browser—everything runs locally on your GPU with WebGL 2.0, no server needed.

**[Open the Web Catalog](https://mercurydcd.github.io/canon-picture-styles-pf3-catalog/)**

Press **`V`** (or use the top-left switch) to move between the two views:

- **Mosaico (grid view):** All 528 presets rendered live on your photo. Includes 11 built-in test scenes, drag-and-drop for **JPG, PNG, WebP**, or **Canon RAW (`.CR3` / `.CR2` / `.CRW`)** (extracts the embedded preview right in the browser), instant search by name/film/creator, category filters, and favorites. Click a card or press **`Enter`** for a full-screen A/B split slider with intensity control (0–100%) and direct file download.
- **Carrusel (1-by-1 triage):** Step through presets full-screen to pick favorites quickly. Saved and discarded styles are filtered out of the queue automatically. Toggle between a single photo and all 11 scenes with **`G`**. A side drawer lets you review picks, copy **User Defined 1–3** slot assignments, and export to JSON.

### Keyboard Shortcuts

| Key | Where | What it does |
| :--- | :--- | :--- |
| **`V`** | Global | Switch between Mosaico and Carrusel. |
| **`H`** | Global | Hide/show the top bar for full-screen viewing. |
| **`↑ / ↓ / ← / →`** | Mosaico | Move focus between preset cards. |
| **`Enter`** | Mosaico | Open the A/B inspection modal on the focused card. |
| **`Space`** | All | Hold in Mosaico to peek the original; toggle Before/After in Carrusel and Modal. |
| **`K` / `Enter`** | Carrusel | Save to favorites and advance. |
| **`D`** | Carrusel | Discard from queue and advance. |
| **`S`** | Carrusel | Skip to the end of the queue. |
| **`←`** | Carrusel | Go back to the previous preset. |
| **`M`** | Global | Toggle favorite (star). |
| **`G`** | Carrusel | Switch between 11-scene grid and single large photo. |
| **`F`** | Carrusel / Modal | Toggle **Fit** vs **Cover** framing. |
| **`R`** | Carrusel | Reset discarded/skipped presets (keeps favorites). |
| **`Esc`** | Modal / Drawer | Close the active overlay or drawer. |

### Running Offline

1. Double-click **`START_CATALOG.bat`** (or run `python -m http.server 8080` in the repo root).
2. Open `http://localhost:8080/index.html`.

---

## Repository Structure

Each category folder stores camera-ready files at its root (native `.pf2`/`.pf3` profiles or Hald Level 12 `.png` LUTs) plus precomputed binary LUTs for the web viewer under `luts_bin/`.

```text
├── 01_Fujifilm/              #  96 profiles: Provia, Velvia, Astia, Classic Chrome, Superia, Pro Neg, X-Trans III
├── 02_Kodak/                 #  55 profiles: Portra, Kodachrome, Ektachrome, Ektar, Royal Gold, Ultramax
├── 03_Black_and_White/       #  91 profiles: Ilford HP5/FP4/Delta, Fuji Acros, Kodak Tri-X/T-Max, Rollei IR
├── 04_Cinema_and_Log/        #  40 profiles: Technicolor CineStyle, Marvels Cine, Flaat 1-4, Panalog
├── 05_Vintage_and_Instant/   #  91 profiles: Polaroid PX/600/Time-Zero, Agfa Ultra/Vista, Lomography
├── 06_Portraits_and_Brands/  #  26 profiles: Leica, Nikon D2X, Olympus Blue, Canon Studio, 5D Classic
├── 07_Creative_and_Artistic/ # 129 profiles: Pixelmator Pro, PictureFX, Kevin Wang Anime, Infrared
├── Favorites/                #  29 curated picks and User 1–3 slot notes
├── samples/                  #  11 test scenes
├── CATALOG_SOURCES_AND_HISTORY.md # Background, emulsion notes, and creator provenance
├── build_catalog.py          # Regenerates presets_data.js
├── index.html                # WebGL 2.0 catalog and triage app
├── lut_engine.js             # 3D LUT shader engine and Canon RAW preview extractor
├── presets_data.js           # Pre-built JSON index of all 528 profiles
└── START_CATALOG.bat         # Local HTTP server launcher
```

| Category | Profiles | Formats | What's inside |
| :--- | :---: | :---: | :--- |
| [**`01_Fujifilm`**](./01_Fujifilm) | 96 | `.pf2`, `.pf3`, `.png`, `.bin` | Provia, Velvia (50, 100, 100F), Astia, Classic Chrome, Superia (100–1600), Pro Neg (Hi/Std), Reala, Pro 160S/160C/400H/800Z, Fortia, Sensia, Natura 1600, X-Trans III emulations. |
| [**`02_Kodak`**](./02_Kodak) | 55 | `.pf2`, `.pf3`, `.png`, `.bin` | Portra (160, 400, 800, NC, VC, UC), Kodachrome (25, 64, 200), Ektachrome (E100G, E100VS, E200, 64), Crowdak V3, Elite Chrome, Royal Gold, Ultramax, Gold 100/200/400. |
| [**`03_Black_and_White`**](./03_Black_and_White) | 91 | `.pf2`, `.pf3`, `.png`, `.bin` | Ilford (HP5 Plus, FP4, Delta 100/400/3200, Pan F Plus, XP2), Fuji Acros & Neopan, Kodak (Tri-X, T-Max, Plus-X, Panatomic-X, BW400CN), Rollei (IR 400, Ortho 25, Retro), Polaroid 665/667/672, Agfa APX, ZilverFX, Sepia. |
| [**`04_Cinema_and_Log`**](./04_Cinema_and_Log) | 40 | `.pf2`, `.pf3`, `.bin` | Technicolor CineStyle, Similaar Flaat (1–4), Kodak 2393, Marvels Cine (1.2, 2.1 Panalog, 3.3, 3.4), Panavision Genesis Panalog, Bleach Bypass, Teal & Orange, Futuristic Bleak, CandleLight. |
| [**`05_Vintage_and_Instant`**](./05_Vintage_and_Instant) | 91 | `.pf2`, `.pf3`, `.png`, `.bin` | Polaroid (PX-70, PX-680, Time-Zero, 600, 669, 690, Polachrome, Spectra), Agfa (Ultra 100, Vista, Optima, RSX II), Lomography (Redscale 100, Color Tiger, X-Pro, Toy Camera, Holga). |
| [**`06_Portraits_and_Brands`**](./06_Portraits_and_Brands) | 26 | `.pf2`, `.pf3`, `.bin` | Leica, Nikon D2X, Olympus Deep Blue, Canon Studio & Snapshot, 5D Classic, 1Ds Mark II, BeautyShot, Fair Skin, Bridal Hanayome, LightFace. |
| [**`07_Creative_and_Artistic`**](./07_Creative_and_Artistic) | 129 | `.pf2`, `.pf3`, `.png`, `.bin` | Pixelmator Pro suite, PictureFX (GoldFX, AnalogFX), Kevin Wang Japanese Pastel Anime, Infrared looks, Wagokoro, CreativePack. |
| [**`Favorites`**](./Favorites) | 29 | `.pf2`, `.pf3`, `.png` | Personal picks and slot layout notes. |

For film emulsion histories and original creator credits across all 528 profiles, see **[`CATALOG_SOURCES_AND_HISTORY.md`](CATALOG_SOURCES_AND_HISTORY.md)**.

---

## Camera Compatibility

- **EOS R series:** R, RP, R3, R5, R5 Mark II, R6, R6 Mark II, R7, R8, R10, R50, R100.
- **EOS M series:** M, M2, M3, M5, M6, M6 Mark II, M10, M50, M50 Mark II, M100, M200.
- **EOS DSLRs:** 1D, 5D (Classic–Mk IV), 6D, 7D, 80D, 90D, Rebel / xxxD / xxxxD series.
- **Cinema EOS:** C100, C200, C300 (models supporting standard Picture Style files).

> **JPEG vs. RAW:**
> - **JPEG (SOOC):** Once flashed to a camera slot, the camera's DIGIC processor bakes the look directly into your JPEGs and shows it in Live View.
> - **RAW & DPP 4:** Canon Digital Photo Professional ignores third-party 3D LUT tables, so RAW files shot with `.png` LUT profiles open as Neutral in DPP 4. Use `index.html` or apply the original LUT in Lightroom, Capture One, or Photoshop when editing RAW.

---

## Installing Styles on Your Camera

Canon EOS cameras give you 3 custom slots: **User Defined 1**, **2**, and **3**. Which tool you need depends on the file format:

| File format | What it is | Tool required | Why |
| :--- | :--- | :--- | :--- |
| **`.png` (Hald L12) / `.cube`** | Film simulation **3D LUT** | **Canon Style Studio** (required) | EOS Utility 3 flattens external 3D LUT tables to Neutral. You need Canon Style Studio (by LvClFER) to write these directly to the camera's DIGIC slot. |
| **`.pf3` / `.pf2`** | Native Canon Picture Style (PSE) | **Canon EOS Utility 3** | Uses Canon's native 1D curves and color matrices. Don't load these as the base in Canon Style Studio's independent installer—it can fail on `0x40001023`, `KeyError: 4148` (legacy 434,487-byte `.pf3` files), or unsupported envelopes. |

### Before Connecting via USB

1. Set the camera mode dial to **P, Tv, Av, or M** (Auto/SCN/Creative/Movie lock the Picture Style register).
2. Turn **Wi-Fi and Bluetooth off** in the wrench menu.
3. Close any other camera software—EOS Utility and Canon Style Studio cannot talk to the camera at the same time.

### Method 1: Installing `.png` LUTs (Canon Style Studio)

1. Download the `.png` file from the catalog (or grab it from its category folder).
2. Make sure **EOS Utility 3 is completely closed** (check the Windows system tray).
3. Connect the camera via USB and turn it on.
4. Open **Canon Style Studio** (`CanonStyleStudio.exe`).
5. Set **Base Picture Style** to **`Neutral`** (or `Standard`). Do **not** leave it on **`Imported PF3`** from a previous session.
6. Click **`Add LUT…`** and select the Hald Level 12 `.png` file.
7. Adjust opacity (0–100%) if you want. Keep the **6 Basic controls** (`Contrast`, `Saturation`, `Color Tone`, `Strength`, `Fineness`, `Threshold`) matched to the target camera slot.
8. Click **`SEND TO CAMERA`**, pick your camera and slot (**`User Def. 1–3`**), enter a name (max 31 chars), and click **`Install independently…`**.
9. Disconnect USB, select that User Defined style on the camera, and shoot.

### Method 2: Installing Native `.pf3` / `.pf2` Files (EOS Utility 3)

1. Connect the camera via USB and open **Canon EOS Utility 3**.
2. Go to **`Camera settings`** → **`Register Picture Style File`**.
3. Pick **User Defined 1, 2, or 3**, select the `.pf3` / `.pf2` file, and click **`OK`**.

### Common Hardware Errors

- **`Slot style envelope is disabled or inconsistent`:** The target slot is unformatted/reset in camera NVRAM. Close Canon Style Studio, register *any* valid `.pf3` into that slot using **EOS Utility 3** (this activates the slot), close EOS Utility, then retry in Canon Style Studio.
- **`Slot Basic controls differ` (`SlotControlMismatch`):** All 6 Basic controls (`Contrast`, `Saturation`, `Color Tone`, `Strength`, `Fineness`, `Threshold`) must match what is currently saved in the camera slot. Check `controlDifferences` in `app_data/logs/camera_install/<session>/INDEPENDENT_INSTALL_REPORT.json` and align `candidateValue` with `slotValue` (either in the app or on the camera).
- **`KeyError: 4148`:** Caused by loading a legacy 434,487-byte `.pf3` file (missing sharpness records `0x1034`/`0x1035`) as **`Imported PF3`**. Switch **Base Picture Style** back to **`Neutral`** if you're flashing a `.png` LUT, or install the legacy `.pf3` via **EOS Utility 3**. Affected files in this repo (10 unique, 11 files total):
  - `01_Fujifilm/`: `Fujifilm_Superia_100.pf3`
  - `02_Kodak/` (and copy in `Favorites/`): `Kodak_Portra_400_UC.pf3`
  - `03_Black_and_White/`: `Fujifilm_Acros_R.pf3`, `Ilford_HP_5.pf3`, `Kodak_T-Max_3200.pf3`
  - `04_Cinema_and_Log/`: `Kodak_2393.pf3`
  - `05_Vintage_and_Instant/`: `Polaroid_669_Cold.pf3`, `Polaroid_690_Warm.pf3`, `Polaroid_PX-100UV__Cold.pf3`, `Polaroid_Time_Zero.pf3`
- **`ValueError: Unsupported PF3 property size: 0x40001023` or `Unsupported PF3 envelope`:** Keep the base set to **`Neutral`** in Canon Style Studio, and install native `.pf3`/`.pf2` files with **EOS Utility 3** instead.
- **Reading logs:** If `app_data/logs/camera_install/<session>/` contains `INDEPENDENT_INSTALL_REPORT.json`, the error happened during camera validation or transfer. If the folder is empty, it failed locally before opening the camera (usually `KeyError: 4148`). Independent installs do not auto-rollback on an interrupted write, so check the slot on-camera after any failed transfer.

---

## Support

If this catalog saves you time, you can support it on [Ko-fi](https://ko-fi.com/dcorral) or [GitHub Sponsors](https://github.com/sponsors/MercuryDCD).

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Tip%20or%20Coffee-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/dcorral)
&nbsp;
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-EA4AAA?style=for-the-badge&logo=github-sponsors&logoColor=white)](https://github.com/sponsors/MercuryDCD)

---

## Credits

- **Thomas Fransson** — native `.pf3` film simulations (*Astia Pack*, *Portra EDR/STD*, *California Cowboy*, *T-Rex B&W*, *Crowdak*, *Filmic*).
- **Vision Wrangler (Cinescopophilia)** — the 158-style community archive.
- **Kevin Wang** — *Japanese Style* pastel and *LOMO* profiles.
- **Martin Beek (Marvels Film)** — *Marvels Cine* profiles.
- **Similaar** — *Flaat* Log series.
- **LvClFER** — *Canon Style Studio*.
- **Canon Inc.** — Picture Style format and DPP/PSE software.

---

## Disclaimer

*Canon*, *EOS*, and *Picture Style* are registered trademarks of Canon Inc. This is a non-commercial project for creative, educational, and archival use.
