# YuMi 24 · Dual-arm simulation in LabVIEW

Watch two arms handle 16 marked tube and cap pairs on a four-station carousel. The palm cameras check the marks before the arms move on. Follow the same operation from above or orbit the entire workcell.

The only file you open is **[`YuMi_24.vi`](YuMi_24.vi)**. The source includes the workbench. To run the scene, supply [18 matching WRL files](ROBOT-ASSETS.md) locally.

## Open and play

1. Extract the entire download. Keep `SubVIs/` and `YuMi Lab Tools 23.wrl` beside `YuMi_24.vi`.
2. Add the [18 authorized models](ROBOT-ASSETS.md#reference-export-checklist) to `YUMI Robot WRL/` at the same level. Close any other copy of this demo in LabVIEW.
3. Open **`YuMi_24.vi`** directly in the **LabVIEW 2026 64-bit development environment**. Press **Run**, wait for the workcell to appear and **Phase** to show **Ready** or **Manual**, then press **▶ Play**. On a repeat Run, wait for the old **Stopped** message to clear before using **Timeline**.

All dispensing is virtual. The simulation displays volume and camera distance for demonstration. It has no connection to a robot, camera or liquid handler.

## Project layout

```text
YuMi-ABB-LabVIEW/
├── YuMi_24.vi             Start here
├── SubVIs/                30 required dependencies
├── YuMi Lab Tools 23.wrl  Workbench geometry
└── YUMI Robot WRL/        18 local models, excluded from Git
```

Names such as `YuMi Background Color 18.vi` identify components that YuMi 24 still calls. Keep the names and directory structure intact. An unrelated LabVIEW project can change the [application directory](https://www.ni.com/docs/en-US/bundle/labview-api-ref/page/vi-lib/utility/file-llb/application-directory-vi.html) used to find the models.

## Controls

| Control | What it does |
| --- | --- |
| Play / Pause | Start, hold or continue the current sequence. |
| Timeline | Scrub to a position. Press Play to resume there. |
| Phase and % | Show the current operation and progress. |
| Speed | Select 0.5×, 1×, 2×, 3×, 4× or 5×. |
| Repeat | Begin another virtual set after completion. |
| Stop | Let the animation finish its return home. Use Run to start the VI again. |
| Orbit and Top View | Orbit the main view. Adjust the overhead camera separately in **Einstellungen**. |

## Requirements

- Windows with a licensed **LabVIEW 2026 64-bit development environment**, Full or Professional. NI lists these editions for [Load VRML File](https://www.ni.com/docs/en-US/bundle/labview-api-ref/page/vi-lib/picture/3d-picture-control/file-loading/load-vrml-file-vi.html). The [Run-Time Engine alone](https://www.ni.com/docs/en-US/bundle/labview/page/separating-compiled-code-from-vis-and-other-file-types.html) cannot load the source-only SubVIs.
- The standard `vi.lib` components for 3D Picture Control, transformations, file paths, references, angle conversion and error handling. Install these with LabVIEW. This folder contains no NI toolkit, driver or runtime installer.
- Compatible local exports for the [ABB dual-arm YuMi IRB 14000](https://www.abb.com/global/en/areas/robotics/products/robots/collaborative-robots/dual-arm-yumi) and two additional scene objects. See [ROBOT-ASSETS.md](ROBOT-ASSETS.md) for every filename and the separate gripper drawing. ABB's STEP download requires conversion and does not supply this complete set of WRL files. Keep `YuMi Lab Tools 23.wrl`, the included workbench geometry, **beside** the main VI.

## Compatibility

LabVIEW 2026 on Windows loaded the entry point and all 30 SubVIs from a separate folder. The local test used matching reference geometry. A different PC or a new CAD conversion needs its own check. Matching filenames alone do not validate the geometry.

## Notices

This independent visualization uses product names for identification. The respective owners retain the rights to their software, trademarks and models. No rights to redistribute third-party models are included. No open-source license has been attached to the project files.

NI software notice under the [NI Software License Agreement](https://www.ni.com/content/dam/web/pdfs/legal/software_license_agreement_2026_en.pdf#page=5)

Copyright © 2026 National Instruments Corporation. All Rights Reserved.
