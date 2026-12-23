# Local geometry for YuMi 24

This guide lists the assets needed to reproduce the 3D scene. The source folder contains the workbench file `YuMi Lab Tools 23.wrl`. The 18 files below are external. None of their meshes is supplied here.

## If you have authorized matching exports

1. Create `YUMI Robot WRL` in the same directory as `LCC-05-ABB YuMi_24.vi`.
2. Put the 18 VRML 2.0 files **directly in that subfolder**. Preserve the names and spaces. Keep `YuMi Lab Tools 23.wrl` one level above them.
3. Compare the file sizes and SHA-256 digests below. A match identifies an exact copy of the reference export. It does not establish permission to share the file. A new export may have a different digest and needs a separate visual check.
4. Follow the [startup instructions](README.md#open-and-play). Check the base, both arms and the alignment of the two jaws in each gripper. Pause at the first marked pair and check both palm views. A missing part, shifted joint or clipped target indicates that the export needs attention.

## If you need the robot CAD

- Start at the [ABB dual-arm YuMi IRB 14000 page](https://www.abb.com/global/en/areas/robotics/products/robots/collaborative-robots/dual-arm-yumi) or [ABB Library](https://library.abb.com/). Look for the **IRB 14000** robot and **IRB 14000 GRIPPER** STEP drawings. The [ABB drawing list](https://new.abb.com/products/robotics/de/roboter/kollaborative-roboter/yumi/irb-14000) identifies a rev01 robot and a separate rev00 gripper. Check the license that accompanies the exact files you obtain.
- The reference scene uses **rev00** robot exports. Ask [ABB Robotics](https://www.abb.com/global/en/areas/robotics/contact-us) about that revision and the rights to convert the files for your use. The availability of the downloads does not establish permission for public redistribution. See [ABB terms of use](https://www.abb.com/global/en/company/provider-information).
- If your terms allow conversion, use an authorized CAD workflow to export VRML 2.0 UTF-8. Preserve the local reference frames, length scale, orientation, origins and part grouping. The VI expects one base, six link files per side, one gripper model and two jaw models. Both hands reuse the last three files. The seven joint numbers do not map one-to-one to seven link filenames.
- Obtain compatible, separately authorized versions of `Casing Back.wrl` and `X-Y-Z-Ausrichtung.wrl` as well. The VI loads both by name. There is no evidence that either is part of the ABB download.

LabVIEW reads [VRML files](https://www.ni.com/docs/en-US/bundle/labview-api-ref/page/vi-lib/picture/3d-picture-control/file-loading/load-vrml-file-vi.html) here. Renaming a STEP assembly to `.wrl` cannot convert it. There is no verified one-click conversion from the current ABB downloads to this exact set of files. If you lack the auxiliary assets or the right revision, you can still inspect the diagrams. A complete visual replay remains unverified in that configuration.

## Reference export checklist

All paths below are relative to `YUMI Robot WRL/`. The 18 reference files total **75,951,183 bytes**. The listing contains identifiers and checksums only.

| Filename | Bytes | SHA-256 |
| --- | ---: | --- |
| `IRB14000_rev00_BASE.wrl` | 11,104,192 | `da572de320237213a09a0313e2c0e881784721229aeebe52f24b935f50c199b5` |
| `IRB14000_rev00_Link1_L.wrl` | 3,391,452 | `ec9e2cd1c2c84721f3cdc7ad55b6e2131ac28b432999eb51535b237d732e1023` |
| `IRB14000_rev00_Link1_R.wrl` | 3,363,543 | `bd3ba750fcbaa3238b0ce1b6ec08c451e1f6164bc202b6883156b03d8d4795b5` |
| `IRB14000_rev00_Link2_L.wrl` | 5,025,338 | `8fc5b38e7df3db2492896270535dc5aa34b2d1ba2ecbef228efd990feb824672` |
| `IRB14000_rev00_Link2_R.wrl` | 5,029,816 | `441c0fb168b345eee9fb0afc82361a43f911ed4b72ed707e0f152abe58e60d53` |
| `IRB14000_rev00_Link3_L.wrl` | 3,323,210 | `1bd50db0b5270066a479a5c7f20b6427a7c6edc3c29844906f4e772d28295996` |
| `IRB14000_rev00_Link3_R.wrl` | 3,236,941 | `30c2d8f3c9b96cd9773fcd2146f2151a787cc331e2376139ee74d71b3a5886f4` |
| `IRB14000_rev00_Link4_L.wrl` | 5,162,911 | `29c16ba9b4b2f554a53d52c5035630aeb890476fc92eb250c878563a5971e5a9` |
| `IRB14000_rev00_Link4_R.wrl` | 5,173,990 | `9902ee61cd98b11fdc3ec4dad8e06b738fe6a9307c08d452ac7425b551d603b8` |
| `IRB14000_rev00_Link5_L.wrl` | 3,493,528 | `c6bdbb415f4a8c8f880a88f4932a0e7462b60f137ac0aaef46914afbcae80087` |
| `IRB14000_rev00_Link5_R.wrl` | 3,493,730 | `8c69344a9e9c5f6bce67ad712623201f928cf3d4cfb9a4a439d87250bb6778ad` |
| `IRB14000_rev00_Link6_L.wrl` | 3,727,188 | `c0d8664a77ce21c24ad3dec5b206140b4e19c7754a5d441b36ea37dd69aea00e` |
| `IRB14000_rev00_Link6_R.wrl` | 3,767,988 | `5a383dbc624256d493986f334b207344fb639554408c8ccf9a5573f665fdb6b4` |
| `IRB14000_rev00_GRIPPER.wrl` | 11,405,668 | `b09dac3fe793e9303ec8b5b3b5585566aff462a6140e857f897651f9e9e482ba` |
| `IRB14000_rev00_Finger1.wrl` | 1,912,794 | `196b18a425f849f657dd016efb5be9a1fceb1f5f7b216301c2416047a58a95b0` |
| `IRB14000_rev00_Finger2.wrl` | 1,892,012 | `dcd3f5245d050895b1ca9a9f00bea2d3172f71f1673c2f59186b8c72a67d35f3` |
| `Casing Back.wrl` | 1,441,331 | `c5204ba1e2d7e0e9fd209a5a22abe71d4a056f2b470f8311fd46aa3af526f92b` |
| `X-Y-Z-Ausrichtung.wrl` | 5,551 | `f6b77e0b5bc39c5c775377090dc7e2dfa7d68cae3bd0c2ca822fe335d9573e63` |

Keep the model directory local. The supplied ignore rules exclude it from normal Git additions.
