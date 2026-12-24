# YuMi 24 · Dual-arm simulation in LabVIEW

Follow ABB YuMi through four stations and 16 tube and cap pairs. Two palm cameras check the markings before the arms handle a virtual dispensing tool and return each cap to its tube.

[![LabVIEW front panel showing ABB YuMi, the carousel, two palm cameras and the fixed overhead view](screenshots/workcell.png)](screenshots/workcell.png)

[![Eight seconds of the offline ABB YuMi dual-arm simulation in LabVIEW](screenshots/demo.gif)](screenshots/demo.gif)

**[Watch the full ABB YuMi Digital Twin in LabVIEW video (German, 9:35)](https://youtu.be/WMEaRNbzWBk)**

[Watch the ABB YuMi YouTube Short](https://youtube.com/shorts/rr3j0_UHaVc?feature=share)

**One entry point** · [`YuMi_24.vi`](YuMi_24.vi) · LabVIEW 2026, Windows 64-bit

The workbench is included. Add [18 matching WRL files](ROBOT-ASSETS.md) locally to run the scene.

## Open and play

1. Extract the complete `YuMi-ABB-LabVIEW` download. Keep `SubVIs/` and `YuMi Lab Tools 23.wrl` beside `YuMi_24.vi`.
2. Place your [authorized model files](ROBOT-ASSETS.md#reference-export-checklist) in `YUMI Robot WRL/`. Close any other copy of the demo in LabVIEW.
3. Open **`YuMi_24.vi`**, press **Run** and wait for the workcell to appear. When **Phase** shows **Ready** or **Manual**, press **▶ Play**.

## Follow a pair

The right palm checks the cap. The left palm checks the tube body. **Match OK** means the two IDs belong together. A failed check holds the operation. Pause the scene or drag **Timeline** to inspect a pose.

[![YuMi checks a tube in the left palm view. The two simulated camera readings identify a matching pair.](screenshots/pair-check.png)](screenshots/pair-check.png)

**Offline simulation only.** The virtual tool, volumes and camera distances illustrate the sequence. The VI does not connect to physical equipment.

<details>
<summary>Controls and project layout</summary>

| Control | What it does |
| --- | --- |
| Play / Pause | Start, hold or continue the current sequence. |
| Timeline | Scrub to a position. Press Play to resume there. |
| Phase and % | Show the current operation and progress. |
| Speed | Select 0.5×, 1×, 2×, 3×, 4× or 5×. |
| Repeat | Begin another virtual set after completion. |
| Stop | Let the animation finish its return home. Use Run to start the VI again. |
| Orbit and Top View | Orbit the main view. Adjust the overhead camera separately in **Einstellungen**. |

After **Stop**, press **Run** again. Wait for the previous **Stopped** message to clear before using **Timeline**.

```text
YuMi-ABB-LabVIEW/
├── YuMi_24.vi             Start here
├── SubVIs/                30 required dependencies
├── YuMi Lab Tools 23.wrl  Workbench geometry
├── screenshots/           README images
└── YUMI Robot WRL/        18 local models, excluded from Git
```

Names such as `YuMi Background Color 18.vi` identify components that YuMi 24 still calls. Keep the names and directory structure intact. An unrelated LabVIEW project can change the [application directory](https://www.ni.com/docs/en-US/bundle/labview-api-ref/page/vi-lib/utility/file-llb/application-directory-vi.html) used to find the models.

</details>

<details>
<summary>LabVIEW requirements and model compatibility</summary>

- Windows with a licensed **LabVIEW 2026 64-bit development environment**, Full or Professional. NI lists these editions for [Load VRML File](https://www.ni.com/docs/en-US/bundle/labview-api-ref/page/vi-lib/picture/3d-picture-control/file-loading/load-vrml-file-vi.html). The [Run-Time Engine alone](https://www.ni.com/docs/en-US/bundle/labview/page/separating-compiled-code-from-vis-and-other-file-types.html) cannot load the source-only SubVIs.
- The standard `vi.lib` components for 3D Picture Control, transformations, file paths, references, angle conversion and error handling. Install these with LabVIEW. This folder contains no NI toolkit, driver or runtime installer.
- Compatible local exports for the [ABB dual-arm YuMi IRB 14000](https://www.abb.com/global/en/areas/robotics/products/robots/collaborative-robots/dual-arm-yumi) and two additional scene objects. See [ROBOT-ASSETS.md](ROBOT-ASSETS.md) for every filename and the separate gripper drawing. ABB's STEP download requires conversion and does not supply this complete set of WRL files. Keep `YuMi Lab Tools 23.wrl`, the included workbench geometry, **beside** the main VI.

In a separate local checkout with matching models, LabVIEW 2026 loaded all 31 VIs. Both cameras reported matching IDs for all 16 pairs at opening and closing. Repeat started the next cycle from the first station. A new computer or newly converted geometry needs a separate check.

</details>

## Notices

This independent visualization uses product names for identification. The respective owners retain the rights to their software, trademarks and models. No rights to redistribute third-party models are included. No open-source license has been attached to the project files.

NI software notice under the [NI Software License Agreement](https://www.ni.com/content/dam/web/pdfs/legal/software_license_agreement_2026_en.pdf#page=5)

Copyright © 2026 National Instruments Corporation. All Rights Reserved.
