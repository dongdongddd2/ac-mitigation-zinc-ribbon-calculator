# ASTM B418 Type II & AMPP SP0177 Pipeline AC Mitigation, Earth Grounding & Tank Bottom Diamond Zinc Ribbon Sizing Calculator

[![Live Engineering Calculator](https://img.shields.io/badge/Live_Calculator-ASTM_B418_Type_II_%26_AMPP_SP0177-0284c7)](https://dongdongddd2.github.io/ac-mitigation-zinc-ribbon-calculator/)
[![Static App Mirror](https://img.shields.io/badge/Mirror-Hugging_Face_Space-0f172a)](https://cathpro-ac-mitigation-zinc-ribbon.hf.space/)
[![Unlocked Excel Workbook](https://img.shields.io/badge/Workbook-Unlocked_.XLSX_Formulas-1e293b)](./CathPro_ASTM_B418_TypeII_AC_Mitigation_Zinc_Ribbon_Sizing_2026.xlsx)
[![Direct Foundry RFQ](https://img.shields.io/badge/WhatsApp_Foundry_Desk-%2B86_159_7878_1890-15803d)](https://wa.me/8615978781890?text=Hello%20CathPro%2C%20please%20quote%20ASTM%20B418%20Type%20II%20Diamond%20Zinc%20Ribbon%20for%20pipeline%20AC%20mitigation.)

Zero-dependency, browser-native corrosion engineering solver and open specification dataset for **110-500 kV HVAC parallel pipeline AC mitigation corridors, substation & valve yard safety grounding mats, electrified railroad AC/DC interference corridors, and aboveground storage tank (AST) bottom galvanic ribbon grids**.

- **Live Web Calculator (GitHub Pages)**: <https://dongdongddd2.github.io/ac-mitigation-zinc-ribbon-calculator/>
- **Static App Mirror (Hugging Face Space)**: <https://cathpro-ac-mitigation-zinc-ribbon.hf.space/>
- **Open Machine-Readable Dataset**: [`./astm_b418_zinc_ribbon_specs.json`](./astm_b418_zinc_ribbon_specs.json)
- **Unlocked Engineering Excel Workbook**: [`./CathPro_ASTM_B418_TypeII_AC_Mitigation_Zinc_Ribbon_Sizing_2026.xlsx`](./CathPro_ASTM_B418_TypeII_AC_Mitigation_Zinc_Ribbon_Sizing_2026.xlsx)
- **Direct Foundry Specifications**: <https://www.cathprocp.com/zinc-ribbon-anode-manufacturer-china.html>

---

## 1. Why ASTM B418 Type II (`UNS Z13000`) Is Mandatory in Underground Soil & AC Mitigation Trenches

Unlike marine **ASTM B418 Type I** (which alloys `0.10-0.50% Al` and `0.025-0.07% Cd` for seawater depassivation), buried onshore pipelines and gypsum-bentonite trenches require **ASTM B418 Type II (`UNS Z13000`)** co-extruded from **`99.995%` Special High Grade (SHG) zinc** with **`Fe <= 0.0014%`**, **`Cd <= 0.003%`**, and **`Pb <= 0.003%`**. Keeping iron below `14 ppm` prevents intergranular corrosion crusting and carbonate/bicarbonate passivation in soil, maintaining an active closed-circuit potential of `-1.10 V vs Cu/CuSO4` and stable low-impedance AC fault/steady-state drainage over a 25-30 year design life.

---

## 2. Governing Engineering Equations

### 2.1 Horizontal Buried Ribbon Resistance to Remote Earth (H.B. Dwight, 1936)

For a continuous horizontal steel-core diamond zinc ribbon of trench length $L$ ($\text{m}$), centerline burial depth $h$ ($\text{m}$), and perimeter-equivalent cylinder diameter $d_{\text{eq}}$ ($\text{m}$) buried in soil of resistivity $\rho_{\text{soil}}$ ($\Omega\cdot\text{m}$):

$$R_{h,1} = \frac{\rho_{\text{soil}}}{2 \pi L} \left[ \ln\!\left(\frac{4L}{d_{\text{eq}}}\right) + \ln\!\left(\frac{L}{h}\right) - 2 + \frac{2h}{L} \right]$$

When installed inside a cylindrical low-resistivity **75% Gypsum / 20% Bentonite / 5% $\text{Na}_2\text{SO}_4$** backfill envelope of diameter $d_{\text{bf}}$ ($\text{m}$) and resistivity $\rho_{\text{bf}}$ ($\Omega\cdot\text{m}$, typically $1.5\;\Omega\cdot\text{m}$):

$$R_{h,1} = \frac{\rho_{\text{bf}}}{2 \pi L} \ln\!\left(\frac{d_{\text{bf}}}{d_{\text{eq}}}\right) + \frac{\rho_{\text{soil}}}{2 \pi L} \left[ \ln\!\left(\frac{4L}{d_{\text{bf}}}\right) + \ln\!\left(\frac{L}{h}\right) - 2 + \frac{2h}{L} \right]$$

For **dual symmetric parallel trenches** flanking both sides of the pipeline at horizontal separation $S$ ($\text{m}$), mutual soil potential coupling $R_{12}$ (Sunde / IEEE Std 80) yields:

$$R_{12} = \frac{\rho_{\text{soil}}}{2 \pi L} \left[ \ln\!\left(\frac{2L}{S}\right) + \ln\!\left(\frac{2L}{\sqrt{S^2 + 4h^2}}\right) - 2 + \frac{S + \sqrt{S^2 + 4h^2}}{2L} \right], \qquad R_{h,\text{dual}} = \frac{R_{h,1} + R_{12}}{2}$$

### 2.2 AMPP SP0177 Steady-State Touch Voltage & ISO 18086 / EN 15280 Holiday AC Current Density

1. **AMPP SP0177 Steady-State Touch-Safety Limit**: Mitigated steady-state pipe-to-soil AC voltage at exposed valve stations, test posts, and casings must be reduced to:
   $$V_{\text{ac,mit}} \le 15.0\;\text{V}_{\text{rms}}$$
2. **ISO 18086 / EN 15280 Coating Holiday AC Current Density ($1\;\text{cm}^2$ Circular Defect)**:
   Even below $15\;\text{V}_{\text{rms}}$, AC-induced corrosion can perforate high-impedance 3LPE/FBE coated pipelines in low-resistivity soils. At a reference $1\;\text{cm}^2$ circular holiday ($d_{\text{holiday}} = \sqrt{4 \times 10^{-4}/\pi} = 0.011284\;\text{m}$):
   $$i_{\text{ac}} = \frac{8 \cdot V_{\text{ac}}}{\rho_m \cdot \pi \cdot d_{\text{holiday}}} \quad (\text{A/m}^2)$$
   - **$i_{\text{ac}} \le 30\;\text{A/m}^2$**: Low AC corrosion likelihood (compliant per ISO 18086 / EN 15280).
   - **$30 < i_{\text{ac}} \le 100\;\text{A/m}^2$**: Moderate AC corrosion risk (Amber Warning: control DC instant-off potential and verify continuously with `1 cm²` IR-free AC/DC polarization coupons `CP-COUPON-POL`).
   - **$i_{\text{ac}} > 100\;\text{A/m}^2$**: Severe AC corrosion risk (Red Alert: lower $V_{\text{ac}}$ further via dual symmetric ribbon trenches, gypsum-bentonite backfill, and tighter decoupler bonding intervals).

---

## 3. ASTM B418 Type II Diamond Steel-Core Zinc Ribbon Specification Matrix

All public CathPro diamond zinc ribbon profiles are co-extruded around a centralized galvanized steel wire core (`99.995%` SHG Zn feedstock, `Fe <= 0.0014%`) and reported strictly by finished **Gross Linear Mass (`kg/m`)** and **Coil / Reel Gross Weight (`kg`)**:

| Profile Code | Diamond Section ($\text{mm}$ / $\text{in}$) | Steel Core ($\text{mm}$) | Gross Linear Mass ($\text{kg/m}$) | Nominal Linear Cap. ($\text{Ah/m}$) | Std Coil Length / Gross ($\text{m}$ / $\text{kg}$) | Heavy Reel Length / Gross ($\text{m}$ / $\text{kg}$) | $0.5\;\text{s}$ Fault Rating (1-End / 2-Way) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`ZR-SUP-II`** (Super) | $25.40 \times 31.75$ ($1 \times 1\frac{1}{4}"$) | $4.70$ | **$3.570$** | $2,640$ | $30.5\;\text{m}$ / $108.9\;\text{kg}$ | $76.2\;\text{m}$ / $272.0\;\text{kg}$ | $30.7$ / $61.4\;\text{kA}$ |
| **`ZR-PLS-II`** (Plus) | $15.88 \times 22.23$ ($\frac{5}{8} \times \frac{7}{8}"$) | $3.43$ | **$1.785$** | $1,320$ | $61.0\;\text{m}$ / $108.9\;\text{kg}$ | $152.4\;\text{m}$ / $272.0\;\text{kg}$ | $15.4$ / $30.7\;\text{kA}$ |
| **`ZR-STD-II`** (Standard) | $12.70 \times 14.28$ ($\frac{1}{2} \times \frac{9}{16}"$) | $3.30$ | **$0.893$** | $660$ | $152.4\;\text{m}$ / $136.1\;\text{kg}$ | $304.8\;\text{m}$ / $272.2\;\text{kg}$ | $7.7$ / $15.4\;\text{kA}$ |
| **`ZR-JNR-II`** (Junior) | $8.73 \times 10.32$ ($\frac{11}{32} \times \frac{13}{32}"$) | $2.92$ | **$0.372$** | $280$ | $304.8\;\text{m}$ / $113.4\;\text{kg}$ | $304.8\;\text{m}$ / $113.4\;\text{kg}$ | $3.2$ / $6.3\;\text{kA}$ |

---

## 4. Field Installation & Foundry Supply Scope Notes

1. **Core Splicing & Anode Bonding Cable Termination**: Strip $50\text{–}75\;\text{mm}$ of zinc jacket to expose the galvanized steel wire core, join core-to-core or core-to-copper anode bonding cable (`16–35 mm²` XLPE/HMWPE), seal with heat-shrink mastic sleeve, or terminate inside weatherproof **IP66 SS316L/GRP Shunt Bonding Boxes (`CP-JB-SHUNT-316L`)**.
2. **Explicit Equipment Boundary**: **Field hydraulic crimping tools and solid-state DC decouplers are specified by EPC contractor (hydraulic crimp tools Not Supplied by foundry).**
3. **Export Crating Limit**: Standard coils and wooden reels are shipped in Fumigation-free plywood fumigation-free enclosed plywood crates limited to **$\le 1,500\;\text{kg}$ maximum gross weight per crate** for safe port and ROW forklift offloading.

---

## 5. Direct Foundry Technical Submittals & RFQ Desk

- **Direct Foundry WhatsApp**: [+86 159 7878 1890](https://wa.me/8615978781890?text=Hello%20CathPro%2C%20please%20quote%20ASTM%20B418%20Type%20II%20Diamond%20Zinc%20Ribbon%20for%20pipeline%20AC%20mitigation.)
- **Engineering RFQ Email**: [sales@cathprocp.com](mailto:sales@cathprocp.com)
- **Zinc Ribbon Anode Manufacturer Portal**: <https://www.cathprocp.com/zinc-ribbon-anode-manufacturer-china.html>
- **Zinc Ribbon Anode Overview**: <https://www.cathprocp.com/zinc_ribbon_anodes/zinc.html>
- **Plus `15.88 x 22.23 mm` (`ZR-PLS-II`) Model Specification**: <https://www.cathprocp.com/models/zinc-ribbon-16x22-plus-astm-b418.html>
- **Standard `12.70 x 14.28 mm` (`ZR-STD-II`) Model Specification**: <https://www.cathprocp.com/models/zinc-ribbon-12x14-standard-astm-b418.html>
- **IR-Free AC/DC Polarization Coupons (`CP-COUPON-POL`)**: <https://www.cathprocp.com/polarization-coupons-probes.html>
- **CP Anode Junction & Bonding Boxes (`CP-JB-SHUNT-316L`)**: <https://www.cathprocp.com/junction-bonding-boxes.html>
