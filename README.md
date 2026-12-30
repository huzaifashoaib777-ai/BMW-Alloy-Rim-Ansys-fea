# BMW Alloy Wheel Rim — ANSYS FEA (Static Structural, Fatigue & Modal)

Finite Element Analysis (FEA) of a 3D BMW alloy wheel rim in **ANSYS Workbench 2027 R1 (Student)**, covering **Static Structural**, **Stress-Life Fatigue**, and **Modal (Natural Frequency)** simulations.

- **3D CAD Source Repository:** [Bmw-Alloy-Rim-SolidWorks](https://github.com/huzaifashoaib777-ai/Bmw-Alloy-Rim-SolidWorks) (`BMW Rim.SLDPRT`)
- **Full Solved ANSYS Project (`.wbpz` with results):** Download from the [Releases](../../releases) page.

---

**Engineering Portfolio:** [https://huzaifashoaib777.netlify.app/](https://huzaifashoaib777.netlify.app/)


## 1. Static Structural Analysis

A fixed support was applied at the hub mounting region with an external load applied to evaluate structural deflection and stress distribution.

| Metric | Minimum | Maximum | Average |
| :--- | :---: | :---: | :---: |
| **Total Deformation (mm)** | `0.00000` | `0.75091` | `0.37204` |

[BMW%20Rim%20Ansys.jpg]

---

## 2. Stress-Life Fatigue Analysis

Evaluated using the ANSYS Mechanical **Fatigue Tool** on the Static Structural solution:

- **Loading Type:** Constant Amplitude, Fully Reversed
- **Analysis Type:** Stress Life (`Equivalent von-Mises`)
- **Mean Stress Theory:** None (`SN-None`)
- **Fatigue Strength Factor ($K_f$):** `1.0` | **Scale Factor:** `1.0`

| Metric | Minimum | Maximum | Average |
| :--- | :---: | :---: | :---: |
| **Fatigue Life (cycles)** | `39,644` | `1.00 × 10⁶` | `9.9911 × 10⁵` |

[BMW%20Rim%20Ansys%20fatigu.jpg]

[BMW%20Rim%20Ansys%20fatigu%202.jpg]

---

## 3. Modal Analysis (Natural Frequencies)

Undamped modal analysis (`Pre-Stress: None`, fixed hub support) extracting the first 6 structural vibration modes (`MAPDL` solve time: `20.507 s`, result file: `20 MB`).

| Mode | Natural Frequency (Hz) |
| :---: | :---: |
| **Mode 1** | `73.215` |
| **Mode 2** | `73.739` |
| **Mode 3** | `204.19` |
| **Mode 4** | `302.45` |
| **Mode 5** | `302.48` |
| **Mode 6** | `387.23` |

[BMW%20Rim%20Ansys%20frequency.jpg]

---

## How to Open & Reproduce

1. Download `BMW_Rim_Ansys_Full_With_Results.wbpz` from the **[Releases](../../releases)** tab (or use the lightweight setup `.wbpz` in this repo and click **Solve**).
2. Open **ANSYS Workbench** (2027 R1 or newer).
3. Go to **File → Restore Archive...** and select the downloaded `.wbpz` file.
4. Double-click **Results** in **Static Structural (A)** or **Modal (B)** to inspect all contour plots and animations.

## Author

**Huzaifa Shoaib** — Mechatronics Engineering, CEME, NUST  
GitHub: [@huzaifashoaib777-ai](https://github.com/huzaifashoaib777-ai)

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
