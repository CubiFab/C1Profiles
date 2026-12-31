# CubiFab C1 Profile Package for Autodesk Fusion (Fusion 360)

This folder provides the complete CubiFab C1 CAM package for Autodesk Fusion, covering **3-axis milling**, **4-axis indexing (3+1)**, **4-axis simultaneous milling (A-axis around X)**, machine configurations, and standard metric tool libraries.

## Package Contents

| Component | Files | Description |
| :--- | :--- | :--- |
| Post Processor | [`CubifabC1.cps`](CubifabC1.cps) | Unified 3-axis & 4-axis Fanuc-compatible post processor (`.nc`, `G21` mm / `G20` inch, 14-slot ATC `Txx M6` + `M101`, `G43 Hxx`/`G49`, `G04 X4.0`, `M7` air / `M8` flood, `G81–G89`/`G73` canned cycles, `G93` inverse time feed). |
| Machine Config (3-Axis) | [`CubifabC1_3Axis.mch`](CubifabC1_3Axis.mch) | 300 × 200 × 150 mm gantry machine definition (X/Z head, Y table, 5000 mm/min, 18000 RPM, 14 ATC tools). |
| Machine Config (4-Axis) | [`CubifabC1_4Axis.mch`](CubifabC1_4Axis.mch) | Same + table rotary **A-axis around X** (`0–360°` cyclic rollover for breakpoint resume, `G93` inverse time feed). |
| Tool Libraries | [`Tool Files/`](Tool%20Files/) | Official CubiFab C1 `.tools` libraries (**710 tools**: All Tools + 7 categories: Flat, Ball, Corner Radius, Taper Flat, Taper Ball, Chamfer, Thread Mills) and `csv/CubifabC1_Tools_Summary.csv`. |

> **Units (`G21` recommended / `G20` supported):** Metric (**`G21`**, mm) is **recommended** for CubiFab C1. Imperial (`G20`, inch) is also supported by the controller and post processor. Per the controller manual (Alarm 4465), `G21` or `G20` is output on its own standalone line before any other G-codes.

---

## 1. Install the Post Processor

1. Open Autodesk Fusion and switch to the **Manufacture** workspace.
2. Go to **Manage > Post Library**.
3. Select **My posts > Local**, click **Import**, and select `CubifabC1.cps`.
4. Confirm **Cubifab C1 (3-Axis / 4-Axis)** appears in your Local library.

## 2. Install Machine Configurations

1. Go to **Manage > Machine Library**.
2. Select **My machines > Local**, click **Import**, and import:
   - `CubifabC1_3Axis.mch` (for 3-axis jobs)
   - `CubifabC1_4Axis.mch` (for 4-axis A-axis jobs)
3. *(Optional 3D Machine Simulation)*: To attach the full 3D machine model (`V2-2608241750.STEP`) for collision simulation inside Fusion, open the imported machine in **Machine Library > Edit > Machine Model > Open Machine Builder**, select your uploaded STEP assembly, assign fixed base / X-gantry / Z-spindle / Y-table / A-rotary components, and save.

## 3. Install Tool Libraries

1. Go to **Manage > Tool Library**.
2. Right-click **Local**, select **New folder**, and name it `CubiFab C1`.
3. Right-click the new folder, click **Import libraries**, and select the `.tools` files in `Tool Files/` (import `CubifabC1_All_Tools.tools` for all 710 official tools, or import individual category libraries).

---

## 4. Key Post Properties

| Group | Property | Default | Notes |
| :--- | :--- | :--- | :--- |
| Preferences | `Output tool number` (`useToolCall`) | `true` | Outputs `Txx` (warns if `T > 14`). |
| Preferences | `Output M6` (`useM06`) | `true` | Outputs `M6` tool change. |
| Preferences | `Output M101 after tool change` (`useM101`) | `true` | Outputs `M101` auto tool length probe immediately after `M6`. |
| Preferences | `Spindle ramp-up dwell (sec)` (`spindleDwell`) | `4.0` | Outputs `G04 X4.0` after `M3`/`M4` (`X` in seconds per controller manual). |
| Preferences | `Use canned drilling cycles` (`useCycles`) | `true` | Native `G81/G82/G83/G73/G84/G74/G85/G86/G89` + `G98`/`G80`. |
| Multi-Axis | `Rotary A-axis (when no Machine Config)` (`hasAAxis`) | `none` | Used only when no `.mch` is selected in Setup. Choose `wrap360` (0–360° rollover, breakpoint-resume friendly) or `continuous`. |
| Multi-Axis | `4-Axis simultaneous feed mode` (`multiAxisFeedMode`) | `inverseTime` | **`G93` Inverse Time (`1/min`)** outputs per-block `F` and safely switches back to `G94` with re-issued `F`. Also supports `G94 Combined` and `G94 DPM`. |
| Multi-Axis | `Max A-axis angular velocity` (`maxAAxisFeed`) | `3600 deg/min` | Clamps rotary feedrate calculations. |
| Home | `Safe Retracts` | `G28` | Supports `G28`, `G53`, or `Clearance Height`. |

---

## 5. Verification Before Cutting

1. Confirm the unit code (`G21` recommended for mm; `G20` for inch) is on its own standalone line at the top of the `.nc` file (required by Controller Alarm 4465 — do not merge with other G-codes).
2. Confirm every tool change has `Txx M6` → `M101` → `Sxxxx M3` → `G04 X4.0` → `G43 Z... Hxx`.
3. For 4-axis simultaneous paths in `G93` mode, verify `G93` is active with `F` on every `G1` line and `G94` + `F` is restored on exit.
4. Perform a dry run / single-block check before cutting stock.

[Back to C1Profiles](../../README.md)
