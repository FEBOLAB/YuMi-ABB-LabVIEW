# YuMi-ABB-LabVIEW

**YuMi 24** · [FEBOLAB/YuMi-ABB-LabVIEW](https://github.com/FEBOLAB/YuMi-ABB-LabVIEW)

An offline 3D animation of a dual-arm workcell. Follow a tube and its cap through a four-station carousel from the main view, the overhead view and the two palm cameras.

**This download contains the VI source.** You can inspect the diagrams immediately in LabVIEW. To play the complete scene you also need **18 compatible VRML files** in a local `YUMI Robot WRL` folder. The robot model and two auxiliary objects are excluded. Start with the [model checklist](ROBOT-ASSETS.md) before pressing Run.

## What you will see

Four stations carry four marked tube and cap pairs each. During playback, the simulation checks the two marks, displays the pair status, animates tool handling and virtual dispensing, then returns the cap to its tube. A failed check holds the operation.

**All dispensing is virtual.** Volume, tip counts, camera distances and motion are display values in a simulated scene. The VI has no connection to a physical robot, camera or liquid handler. It provides no instrument control, validated measurements or laboratory protocol.

## Requirements

- Windows with a licensed **LabVIEW 2026 64-bit development environment**, Full or Professional. NI lists these editions for [Load VRML File](https://www.ni.com/docs/en-US/bundle/labview-api-ref/page/vi-lib/picture/3d-picture-control/file-loading/load-vrml-file-vi.html). The [Run-Time Engine alone](https://www.ni.com/docs/en-US/bundle/labview/page/separating-compiled-code-from-vis-and-other-file-types.html) cannot load the source-only SubVIs.
- The standard `vi.lib` components for 3D Picture Control, transformations, file paths, references, angle conversion and error handling. Install these with LabVIEW. This folder contains no NI toolkit, driver or runtime installer.
- Compatible local exports for the [ABB dual-arm YuMi IRB 14000](https://www.abb.com/global/en/areas/robotics/products/robots/collaborative-robots/dual-arm-yumi) and two additional scene objects. See [ROBOT-ASSETS.md](ROBOT-ASSETS.md) for every filename and the separate gripper drawing. ABB's STEP download requires conversion and does not supply this complete set of WRL files. Keep `YuMi Lab Tools 23.wrl`, the included workbench geometry, **beside** the main VI.

## Open and play

1. Extract the complete source folder to a local drive. Keep all 31 VI files together, including the numbered SubVIs. Their suffixes identify the versions still used by YuMi 24.
2. Put your authorized scene files in the folder shown below. Close other versions of this demo first so LabVIEW resolves each SubVI from the intended folder.
3. Open **[`LCC-05-ABB YuMi_24.vi`](LCC-05-ABB%20YuMi_24.vi)** directly in LabVIEW. This is the only entry point. Opening it inside an unrelated project can change the [application directory](https://www.ni.com/docs/en-US/bundle/labview-api-ref/page/vi-lib/utility/file-llb/application-directory-vi.html) used to resolve the models.
4. Select **Run** in LabVIEW. Wait until the workcell is visible and **Phase** shows **Ready** or **Manual**, then press **▶ Play** on the front panel. On a repeat Run, the previous **Stopped** message may remain visible while the models load. Moving **Timeline** during loading can lose the selected position. If a model is missing or misplaced, stop and check the model folder before continuing.

```text
YuMi-ABB-LabVIEW/
  LCC-05-ABB YuMi_24.vi
  M to mm (SubVI).vi
  YuMi *.vi              29 required SubVIs with this prefix
  YuMi Lab Tools 23.wrl
  YUMI Robot WRL/        18 local files supplied by the user
```

| Control | What it does |
| --- | --- |
| Play / Pause | Start, hold or continue the current sequence. |
| Timeline | Scrub to a position. Press Play to resume there. |
| Phase and % | Show the current operation and progress. |
| Speed | Select 0.5×, 1×, 2×, 3×, 4× or 5×. |
| Repeat | Begin another virtual set after completion. |
| Stop | Let the animation finish its return home. Use Run to start the VI again. |
| Orbit and Top View | Orbit the main view. Adjust the overhead camera separately in **Einstellungen**. |

## Package checks and notices

A local relocation test on the same Windows PC used a different drive and a folder name containing spaces. That test included all 31 VIs and all 19 WRL files. LabVIEW 2026 64-bit loaded all 31 project VIs from the test folder. Playback, both palm reads, pause, seeking, the 39% segment, the Repeat transition and a controlled stop were checked with the matching reference geometry.

This source folder excludes the 18 external files. A fresh installation, independent CAD conversions and an uninterrupted run of all 16 pairs were outside this check. Matching filenames alone do not validate a new export.

This independent visualization uses product names for identification. The respective owners retain the rights to their software, trademarks and models. No rights to redistribute third-party models are included. No open-source license has been attached to the project files.

NI software notice under the [NI Software License Agreement](https://www.ni.com/content/dam/web/pdfs/legal/software_license_agreement_2026_en.pdf#page=5)

Copyright © 2026 National Instruments Corporation. All Rights Reserved.
