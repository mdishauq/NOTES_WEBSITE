# Resistors in Series vs. Parallel

A practical reference comparing how resistors behave in **series** and **parallel**, with current-flow schematics, formulas, worked examples and graphs.

<div style="display:flex; flex-wrap:wrap; gap:10px; margin:14px 0;">
<div style="flex:1; min-width:210px; background:#e4ede8; border-top:4px solid #3d6b52; border-radius:10px; padding:12px 16px;">
<div style="font-family:DM Sans,sans-serif; font-size:13px; color:#8a7f73;">🔗 SERIES</div>
<div style="font-size:17px; color:#2e2a24;"><strong>One path.</strong> Same current, voltage divides.</div>
</div>
</div>

<div style="display:flex; flex-wrap:wrap; gap:10px; margin:14px 0;">
<div style="flex:1; min-width:210px; background:#f6eadb; border-top:4px solid #b9772f; border-radius:10px; padding:12px 16px;">
<div style="font-family:DM Sans,sans-serif; font-size:13px; color:#8a7f73;">🔀 PARALLEL</div>
<div style="font-size:17px; color:#2e2a24;"><strong>Many paths.</strong> Same voltage, current divides.</div>
</div>
</div>

## Quick Comparison

| Property | 🔗 Series | 🔀 Parallel |
| :--- | :--- | :--- |
| **Connection** | End-to-end (single path) | Across the same two nodes |
| **Current** | Same everywhere | Splits across branches |
| **Voltage** | Divides across resistors | Same across every branch |
| **R<sub>eq</sub>** | R<sub>1</sub> + R<sub>2</sub> + … | 1 / (1/R<sub>1</sub> + 1/R<sub>2</sub> + …) |
| **Adding a resistor** | R<sub>eq</sub> increases (above the largest) | R<sub>eq</sub> decreases (below the smallest) |
| **One resistor opens** | Whole circuit stops | Other branches keep working |
| **Common use** | Voltage dividers, LED current limiting | Current dividers, load sharing, pull-up/down networks |

## 1. Resistors in Series

### How It Works

Components are chained end-to-end, so there is **only one path** for charge. Charge cannot pile up in the wire, so the **same current** flows through every resistor. Each resistor drops a share of the source voltage in proportion to its value (V<sub>k</sub> = I · R<sub>k</sub>).

### Schematic

> The moving dots show conventional current flowing from `+` to `−`.

<div style="background:#faf7f3; border:1px solid #ddd5c8; border-radius:14px; padding:12px; margin:16px 0;">
<svg viewBox="0 0 600 270" width="100%" role="img" aria-label="Series circuit: 12 volt source, 4 ohm and 8 ohm resistors, 1 amp everywhere">
<path d="M70 70 H530 V230 H70 Z" fill="none" stroke="#2e2a24" stroke-width="2.5"/>
<circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-0.00s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-1.31s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-2.62s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-3.94s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-5.25s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-6.56s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-7.87s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-9.19s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-10.50s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-11.81s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-13.12s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-14.43s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-15.75s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-17.06s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-18.37s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-19.68s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-20.99s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-22.31s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-23.62s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-24.93s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H530 V230 H70 Z" dur="27.56s" begin="-26.24s" repeatCount="indefinite"/></circle>
<circle cx="70" cy="150" r="28" fill="#faf7f3" stroke="#2e2a24" stroke-width="2.5"/><text x="70" y="142" fill="#2e2a24" font-size="18" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">+</text><text x="70" y="170" fill="#2e2a24" font-size="18" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">−</text><text x="106" y="155" fill="#2e2a24" font-size="15" font-weight="600" text-anchor="start" font-family="DM Sans, sans-serif">12 V</text>
<rect x="160" y="50" width="100" height="40" rx="8" fill="#faf7f3" stroke="#3d6b52" stroke-width="2.5"/>
<text x="210" y="76" fill="#3d6b52" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">R1 · 4 Ω</text>
<text x="210" y="115" fill="#3d6b52" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">V1 = 4 V</text>
<rect x="360" y="50" width="100" height="40" rx="8" fill="#faf7f3" stroke="#b9772f" stroke-width="2.5"/>
<text x="410" y="76" fill="#b9772f" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">R2 · 8 Ω</text>
<text x="410" y="115" fill="#b9772f" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">V2 = 8 V</text>
<text x="300" y="35" fill="#2e2a24" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">I = 1 A, the same everywhere →</text>
<text x="300" y="258" fill="#8a7f73" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">← one single path</text>
</svg>
</div>

### Formulas

<div style="display:flex; flex-wrap:wrap; gap:10px; margin:14px 0;">
<div style="flex:1; min-width:210px; background:#e4ede8; border-top:4px solid #3d6b52; border-radius:10px; padding:12px 16px;">
<div style="font-family:DM Sans,sans-serif; font-size:13px; color:#8a7f73;">EQUIVALENT RESISTANCE</div>
<div style="font-size:17px; color:#2e2a24;">R<sub>eq</sub> = R<sub>1</sub> + R<sub>2</sub> + … + R<sub>n</sub></div>
</div>
<div style="flex:1; min-width:210px; background:#e4ede8; border-top:4px solid #3d6b52; border-radius:10px; padding:12px 16px;">
<div style="font-family:DM Sans,sans-serif; font-size:13px; color:#8a7f73;">TOTAL CURRENT</div>
<div style="font-size:17px; color:#2e2a24;">I<sub>total</sub> = <span style="display:inline-block; vertical-align:middle; text-align:center;"><span style="display:block; border-bottom:1.5px solid #2e2a24; padding:0 6px;">V<sub>total</sub></span><span style="display:block; padding:0 6px;">R<sub>eq</sub></span></span></div>
</div>
<div style="flex:1; min-width:210px; background:#e4ede8; border-top:4px solid #3d6b52; border-radius:10px; padding:12px 16px;">
<div style="font-family:DM Sans,sans-serif; font-size:13px; color:#8a7f73;">VOLTAGE DIVIDER</div>
<div style="font-size:17px; color:#2e2a24;">V<sub>k</sub> = V<sub>total</sub> × <span style="display:inline-block; vertical-align:middle; text-align:center;"><span style="display:block; border-bottom:1.5px solid #2e2a24; padding:0 6px;">R<sub>k</sub></span><span style="display:block; padding:0 6px;">R<sub>eq</sub></span></span></div>
</div>
<div style="flex:1; min-width:210px; background:#e4ede8; border-top:4px solid #3d6b52; border-radius:10px; padding:12px 16px;">
<div style="font-family:DM Sans,sans-serif; font-size:13px; color:#8a7f73;">POWER</div>
<div style="font-size:17px; color:#2e2a24;">P<sub>k</sub> = I² R<sub>k</sub> = <span style="display:inline-block; vertical-align:middle; text-align:center;"><span style="display:block; border-bottom:1.5px solid #2e2a24; padding:0 6px;">V<sub>k</sub>²</span><span style="display:block; padding:0 6px;">R<sub>k</sub></span></span></div>
</div>
</div>

### Worked Example (12 V, R1 = 4 Ω, R2 = 8 Ω)

<ol>
<li style="margin-bottom:8px;">R<sub>eq</sub> = 4 + 8 = <strong>12 Ω</strong></li>
<li style="margin-bottom:8px;">I = 12 V ÷ 12 Ω = <strong>1 A</strong></li>
<li style="margin-bottom:8px;">V<sub>1</sub> = 1 A × 4 Ω = <strong>4 V</strong></li>
<li style="margin-bottom:8px;">V<sub>2</sub> = 1 A × 8 Ω = <strong>8 V</strong> ✅ check: 4 + 8 = 12 V</li>
</ol>

### Graphs

**Voltage along the loop**

<div style="background:#faf7f3; border:1px solid #ddd5c8; border-radius:14px; padding:12px; margin:16px 0;">
<svg viewBox="0 0 600 260" width="100%" role="img" aria-label="Series voltage falls from 12 volts to 8 volts after R1 and to 0 volts after R2">
<path d="M60 220.0 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="224.0" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">0</text>
<path d="M60 156.66666666666666 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="160.66666666666666" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">4</text>
<path d="M60 93.33333333333333 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="97.33333333333333" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">8</text>
<path d="M60 30.0 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="34.0" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">12</text>
<path d="M60 30 V220 H570" fill="none" stroke="#8a7f73" stroke-width="1.5"/>
<text x="12" y="18" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="start" font-family="DM Sans, sans-serif">Voltage (V)</text>
<path d="M60 30.0 H170 L290 93.33333333333333 H360 L480 220.0 H570" fill="none" stroke="#3d6b52" stroke-width="4"/>
<text x="115" y="52.0" fill="#3d6b52" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">12 V</text>
<text x="325" y="83.33333333333333" fill="#3d6b52" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">8 V</text>
<text x="525" y="210.0" fill="#3d6b52" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">0 V</text>
<text x="115" y="245" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">(+) start</text>
<text x="230" y="245" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">across R1 (−4 V)</text>
<text x="420" y="245" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">across R2 (−8 V)</text>
<text x="535" y="245" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">(−)</text>
</svg>
</div>

**Current along the loop**

<div style="background:#faf7f3; border:1px solid #ddd5c8; border-radius:14px; padding:12px; margin:16px 0;">
<svg viewBox="0 0 600 255" width="100%" role="img" aria-label="Series current stays at 1 amp everywhere">
<path d="M60 220.0 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="224.0" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">0</text>
<path d="M60 156.66666666666666 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="160.66666666666666" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">0.5</text>
<path d="M60 93.33333333333333 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="97.33333333333333" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">1.0</text>
<path d="M60 30.0 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="34.0" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">1.5</text>
<path d="M60 30 V220 H570" fill="none" stroke="#8a7f73" stroke-width="1.5"/>
<text x="12" y="18" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="start" font-family="DM Sans, sans-serif">Current (A)</text>
<path d="M60 93.33333333333333 H570" fill="none" stroke="#3b6a8f" stroke-width="4"/>
<text x="315" y="81.33333333333333" fill="#3b6a8f" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">constant 1 A</text>
<text x="90" y="242" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">(+) start</text>
<text x="230" y="242" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">R1</text>
<text x="400" y="242" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">R2</text>
<text x="550" y="242" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">(−)</text>
</svg>
</div>

## 2. Resistors in Parallel

### How It Works

Every resistor connects between the **same two nodes**, so every branch sees the **full source voltage**. Current splits at the junction, with **more current taking the lower-resistance path**. Each extra branch is another pathway, which lowers the equivalent resistance.

### Schematic

> The **3 A** total splits into **2 A** (6 Ω) and **1 A** (12 Ω), then recombines. More dots means more current.

<div style="background:#faf7f3; border:1px solid #ddd5c8; border-radius:14px; padding:12px; margin:16px 0;">
<svg viewBox="0 0 600 300" width="100%" role="img" aria-label="Parallel circuit: 3 amps splits into 2 amps through 6 ohm and 1 amp through 12 ohm">
<path d="M70 70 H310 V250 H70 Z" fill="none" stroke="#2e2a24" stroke-width="2.5"/>
<path d="M70 70 H490 V250 H70 Z" fill="none" stroke="#2e2a24" stroke-width="2.5"/>
<circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-0.00s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-0.67s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-1.33s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-2.00s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-2.67s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-3.33s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-4.00s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-4.67s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-5.33s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-6.00s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-6.67s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-7.33s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-8.00s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-8.67s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-9.33s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-10.00s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-10.67s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-11.33s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-12.00s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-12.67s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-13.33s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-14.00s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-14.67s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-15.33s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-16.00s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-16.67s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-17.33s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H310 V250 H70 Z" dur="18.67s" begin="-18.00s" repeatCount="indefinite"/></circle>
<circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-0.00s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-1.33s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-2.67s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-4.00s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-5.33s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-6.67s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-8.00s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-9.33s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-10.67s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-12.00s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-13.33s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-14.67s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-16.00s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-17.33s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-18.67s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-20.00s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-21.33s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-22.67s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-24.00s" repeatCount="indefinite"/></circle><circle r="4" fill="#e0a100"><animateMotion path="M70 70 H490 V250 H70 Z" dur="26.67s" begin="-25.33s" repeatCount="indefinite"/></circle>
<circle cx="70" cy="160" r="28" fill="#faf7f3" stroke="#2e2a24" stroke-width="2.5"/><text x="70" y="152" fill="#2e2a24" font-size="18" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">+</text><text x="70" y="180" fill="#2e2a24" font-size="18" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">−</text><text x="106" y="165" fill="#2e2a24" font-size="15" font-weight="600" text-anchor="start" font-family="DM Sans, sans-serif">12 V</text>
<rect x="270" y="125" width="80" height="70" rx="8" fill="#faf7f3" stroke="#3d6b52" stroke-width="2.5"/>
<text x="310" y="155" fill="#3d6b52" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">R1</text>
<text x="310" y="178" fill="#3d6b52" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">6 Ω</text>
<rect x="450" y="125" width="80" height="70" rx="8" fill="#faf7f3" stroke="#b9772f" stroke-width="2.5"/>
<text x="490" y="155" fill="#b9772f" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">R2</text>
<text x="490" y="178" fill="#b9772f" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">12 Ω</text>
<circle cx="310" cy="70" r="6" fill="#2e2a24"/><circle cx="310" cy="250" r="6" fill="#2e2a24"/>
<text x="180" y="45" fill="#2e2a24" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">I total = 3 A →</text>
<text x="300" y="110" fill="#3d6b52" font-size="15" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">↓ 2 A</text>
<text x="480" y="110" fill="#b9772f" font-size="15" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">↓ 1 A</text>
<text x="300" y="282" fill="#8a7f73" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">Both branches sit across the same 12 V</text>
</svg>
</div>

### Formulas

<div style="display:flex; flex-wrap:wrap; gap:10px; margin:14px 0;">
<div style="flex:1; min-width:210px; background:#f6eadb; border-top:4px solid #b9772f; border-radius:10px; padding:12px 16px;">
<div style="font-family:DM Sans,sans-serif; font-size:13px; color:#8a7f73;">GENERAL</div>
<div style="font-size:17px; color:#2e2a24;"><span style="display:inline-block; vertical-align:middle; text-align:center;"><span style="display:block; border-bottom:1.5px solid #2e2a24; padding:0 6px;">1</span><span style="display:block; padding:0 6px;">R<sub>eq</sub></span></span> = <span style="display:inline-block; vertical-align:middle; text-align:center;"><span style="display:block; border-bottom:1.5px solid #2e2a24; padding:0 6px;">1</span><span style="display:block; padding:0 6px;">R<sub>1</sub></span></span> + <span style="display:inline-block; vertical-align:middle; text-align:center;"><span style="display:block; border-bottom:1.5px solid #2e2a24; padding:0 6px;">1</span><span style="display:block; padding:0 6px;">R<sub>2</sub></span></span> + … + <span style="display:inline-block; vertical-align:middle; text-align:center;"><span style="display:block; border-bottom:1.5px solid #2e2a24; padding:0 6px;">1</span><span style="display:block; padding:0 6px;">R<sub>n</sub></span></span></div>
</div>
<div style="flex:1; min-width:210px; background:#f6eadb; border-top:4px solid #b9772f; border-radius:10px; padding:12px 16px;">
<div style="font-family:DM Sans,sans-serif; font-size:13px; color:#8a7f73;">TWO RESISTORS</div>
<div style="font-size:17px; color:#2e2a24;">R<sub>eq</sub> = <span style="display:inline-block; vertical-align:middle; text-align:center;"><span style="display:block; border-bottom:1.5px solid #2e2a24; padding:0 6px;">R<sub>1</sub> × R<sub>2</sub></span><span style="display:block; padding:0 6px;">R<sub>1</sub> + R<sub>2</sub></span></span></div>
</div>
<div style="flex:1; min-width:210px; background:#f6eadb; border-top:4px solid #b9772f; border-radius:10px; padding:12px 16px;">
<div style="font-family:DM Sans,sans-serif; font-size:13px; color:#8a7f73;">N EQUAL RESISTORS</div>
<div style="font-size:17px; color:#2e2a24;">R<sub>eq</sub> = <span style="display:inline-block; vertical-align:middle; text-align:center;"><span style="display:block; border-bottom:1.5px solid #2e2a24; padding:0 6px;">R</span><span style="display:block; padding:0 6px;">N</span></span></div>
</div>
<div style="flex:1; min-width:210px; background:#f6eadb; border-top:4px solid #b9772f; border-radius:10px; padding:12px 16px;">
<div style="font-family:DM Sans,sans-serif; font-size:13px; color:#8a7f73;">BRANCH CURRENT</div>
<div style="font-size:17px; color:#2e2a24;">I<sub>k</sub> = <span style="display:inline-block; vertical-align:middle; text-align:center;"><span style="display:block; border-bottom:1.5px solid #2e2a24; padding:0 6px;">V<sub>total</sub></span><span style="display:block; padding:0 6px;">R<sub>k</sub></span></span></div>
</div>
<div style="flex:1; min-width:210px; background:#f6eadb; border-top:4px solid #b9772f; border-radius:10px; padding:12px 16px;">
<div style="font-family:DM Sans,sans-serif; font-size:13px; color:#8a7f73;">CURRENT DIVIDER</div>
<div style="font-size:17px; color:#2e2a24;">I<sub>1</sub> = I<sub>total</sub> × <span style="display:inline-block; vertical-align:middle; text-align:center;"><span style="display:block; border-bottom:1.5px solid #2e2a24; padding:0 6px;">R<sub>2</sub></span><span style="display:block; padding:0 6px;">R<sub>1</sub> + R<sub>2</sub></span></span></div>
</div>
<div style="flex:1; min-width:210px; background:#f6eadb; border-top:4px solid #b9772f; border-radius:10px; padding:12px 16px;">
<div style="font-family:DM Sans,sans-serif; font-size:13px; color:#8a7f73;">CURRENT DIVIDER</div>
<div style="font-size:17px; color:#2e2a24;">I<sub>2</sub> = I<sub>total</sub> × <span style="display:inline-block; vertical-align:middle; text-align:center;"><span style="display:block; border-bottom:1.5px solid #2e2a24; padding:0 6px;">R<sub>1</sub></span><span style="display:block; padding:0 6px;">R<sub>1</sub> + R<sub>2</sub></span></span></div>
</div>
</div>

### Worked Example (12 V, R1 = 6 Ω, R2 = 12 Ω)

<ol>
<li style="margin-bottom:8px;">R<sub>eq</sub> = (6 × 12) ÷ (6 + 12) = 72 ÷ 18 = <strong>4 Ω</strong></li>
<li style="margin-bottom:8px;">I<sub>1</sub> = 12 V ÷ 6 Ω = <strong>2 A</strong></li>
<li style="margin-bottom:8px;">I<sub>2</sub> = 12 V ÷ 12 Ω = <strong>1 A</strong></li>
<li style="margin-bottom:8px;">I<sub>total</sub> = 2 + 1 = <strong>3 A</strong> ✅ check: 12 V ÷ 4 Ω = 3 A</li>
</ol>

### Graphs

**Voltage across each branch**

<div style="background:#faf7f3; border:1px solid #ddd5c8; border-radius:14px; padding:12px; margin:16px 0;">
<svg viewBox="0 0 600 255" width="100%" role="img" aria-label="Both parallel branches have 12 volts">
<path d="M60 220.0 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="224.0" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">0</text>
<path d="M60 165.71428571428572 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="169.71428571428572" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">4</text>
<path d="M60 111.42857142857143 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="115.42857142857143" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">8</text>
<path d="M60 57.14285714285714 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="61.14285714285714" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">12</text>
<path d="M60 30 V220 H570" fill="none" stroke="#8a7f73" stroke-width="1.5"/>
<text x="12" y="18" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="start" font-family="DM Sans, sans-serif">Voltage (V)</text>
<rect x="123.75" y="57.14285714285714" width="127.5" height="162.85714285714286" rx="6" fill="#3d6b52"/>
<text x="187.5" y="50.14285714285714" fill="#3d6b52" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">12 V</text>
<text x="187.5" y="242" fill="#8a7f73" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">R1 (6 Ω)</text>
<rect x="378.75" y="57.14285714285714" width="127.5" height="162.85714285714286" rx="6" fill="#b9772f"/>
<text x="442.5" y="50.14285714285714" fill="#b9772f" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">12 V</text>
<text x="442.5" y="242" fill="#8a7f73" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">R2 (12 Ω)</text>
</svg>
</div>

**Current in each branch**

<div style="background:#faf7f3; border:1px solid #ddd5c8; border-radius:14px; padding:12px; margin:16px 0;">
<svg viewBox="0 0 600 255" width="100%" role="img" aria-label="Branch currents 2 and 1 amps add to 3 amps">
<path d="M60 220.0 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="224.0" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">0</text>
<path d="M60 165.71428571428572 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="169.71428571428572" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">1</text>
<path d="M60 111.42857142857143 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="115.42857142857143" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">2</text>
<path d="M60 57.14285714285714 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="61.14285714285714" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">3</text>
<path d="M60 30 V220 H570" fill="none" stroke="#8a7f73" stroke-width="1.5"/>
<text x="12" y="18" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="start" font-family="DM Sans, sans-serif">Current (A)</text>
<rect x="102.5" y="111.42857142857143" width="85.0" height="108.57142857142857" rx="6" fill="#3d6b52"/>
<text x="145.0" y="104.42857142857143" fill="#3d6b52" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">2 A</text>
<text x="145.0" y="242" fill="#8a7f73" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">R1 (6 Ω)</text>
<rect x="272.5" y="165.71428571428572" width="85.0" height="54.28571428571428" rx="6" fill="#b9772f"/>
<text x="315.0" y="158.71428571428572" fill="#b9772f" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">1 A</text>
<text x="315.0" y="242" fill="#8a7f73" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">R2 (12 Ω)</text>
<rect x="442.5" y="57.14285714285714" width="85.0" height="162.85714285714286" rx="6" fill="#3b6a8f"/>
<text x="485.0" y="50.14285714285714" fill="#3b6a8f" font-size="15" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">3 A</text>
<text x="485.0" y="242" fill="#8a7f73" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">Total</text>
</svg>
</div>

## 3. Effect of Adding Equal Resistors (10 Ω each)

<div style="background:#faf7f3; border:1px solid #ddd5c8; border-radius:14px; padding:12px; margin:16px 0;">
<svg viewBox="0 0 600 300" width="100%" role="img" aria-label="Equivalent resistance rises in series and falls in parallel">
<path d="M60 250.0 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="254.0" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">0</text>
<path d="M60 206.0 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="210.0" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">10</text>
<path d="M60 162.0 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="166.0" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">20</text>
<path d="M60 118.0 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="122.0" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">30</text>
<path d="M60 74.0 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="78.0" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">40</text>
<path d="M60 30.0 H570" fill="none" stroke="#ddd5c8" stroke-width="1"/>
<text x="52" y="34.0" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="end" font-family="DM Sans, sans-serif">50</text>
<path d="M60 30 V250 H570" fill="none" stroke="#8a7f73" stroke-width="1.5"/>
<text x="12" y="18" fill="#8a7f73" font-size="12" font-weight="600" text-anchor="start" font-family="DM Sans, sans-serif">R eq (Ω)</text>
<path d="M110 206.0 L215 162.0 L320 118.0 L425 74.0 L530 30.0" fill="none" stroke="#3d6b52" stroke-width="3"/>
<circle cx="110" cy="206.0" r="5" fill="#3d6b52"/>
<text x="110" y="194.0" fill="#3d6b52" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">10</text>
<circle cx="215" cy="162.0" r="5" fill="#3d6b52"/>
<text x="215" y="150.0" fill="#3d6b52" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">20</text>
<circle cx="320" cy="118.0" r="5" fill="#3d6b52"/>
<text x="320" y="106.0" fill="#3d6b52" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">30</text>
<circle cx="425" cy="74.0" r="5" fill="#3d6b52"/>
<text x="425" y="62.0" fill="#3d6b52" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">40</text>
<circle cx="530" cy="30.0" r="5" fill="#3d6b52"/>
<text x="530" y="18.0" fill="#3d6b52" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">50</text>
<path d="M110 206.0 L215 228.0 L320 235.3 L425 239.0 L530 241.2" fill="none" stroke="#b9772f" stroke-width="3"/>
<circle cx="110" cy="206.0" r="5" fill="#b9772f"/>
<circle cx="215" cy="228.0" r="5" fill="#b9772f"/>
<text x="215" y="218.0" fill="#b9772f" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">5</text>
<circle cx="320" cy="235.3" r="5" fill="#b9772f"/>
<text x="320" y="225.3" fill="#b9772f" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">3.33</text>
<circle cx="425" cy="239.0" r="5" fill="#b9772f"/>
<text x="425" y="229.0" fill="#b9772f" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">2.5</text>
<circle cx="530" cy="241.2" r="5" fill="#b9772f"/>
<text x="530" y="231.2" fill="#b9772f" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">2</text>
<text x="110" y="270" fill="#8a7f73" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">1</text>
<text x="215" y="270" fill="#8a7f73" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">2</text>
<text x="320" y="270" fill="#8a7f73" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">3</text>
<text x="425" y="270" fill="#8a7f73" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">4</text>
<text x="530" y="270" fill="#8a7f73" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">5</text>
<text x="315" y="292" fill="#8a7f73" font-size="13" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">Number of 10 Ω resistors (N)</text>
<text x="120" y="45" fill="#3d6b52" font-size="13" font-weight="600" text-anchor="start" font-family="DM Sans, sans-serif">● Series: N × 10</text>
<text x="120" y="65" fill="#b9772f" font-size="13" font-weight="600" text-anchor="start" font-family="DM Sans, sans-serif">● Parallel: 10 / N</text>
</svg>
</div>

## 4. Current Flow Decision Diagram

<div style="background:#faf7f3; border:1px solid #ddd5c8; border-radius:14px; padding:12px; margin:16px 0;">
<svg viewBox="0 0 600 420" width="100%" role="img" aria-label="Decision diagram for series and parallel circuits">
<rect x="200.0" y="10" width="200" height="42" rx="8" fill="#faf7f3" stroke="#2e2a24" stroke-width="2.5"/><text x="300" y="36" fill="#2e2a24" font-size="14" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">Source voltage V</text>
<path d="M300 52 V74" fill="none" stroke="#8a7f73" stroke-width="2"/><polygon points="295,72 305,72 300,80" fill="#8a7f73"/>
<rect x="170.0" y="80" width="260" height="42" rx="8" fill="#faf7f3" stroke="#3b6a8f" stroke-width="2.5"/><text x="300" y="106" fill="#3b6a8f" font-size="14" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">How are the resistors connected?</text>
<path d="M170 101 H150" fill="none" stroke="#8a7f73" stroke-width="2"/>
<path d="M430 101 H450" fill="none" stroke="#8a7f73" stroke-width="2"/>
<path d="M150 101 V154" fill="none" stroke="#8a7f73" stroke-width="2"/><polygon points="145,152 155,152 150,160" fill="#8a7f73"/>
<path d="M450 101 V154" fill="none" stroke="#8a7f73" stroke-width="2"/><polygon points="445,152 455,152 450,160" fill="#8a7f73"/>
<rect x="20.0" y="160" width="260" height="42" rx="8" fill="#e4ede8" stroke="#3d6b52" stroke-width="2.5"/><text x="150" y="186" fill="#3d6b52" font-size="14" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">SERIES: one path</text>
<path d="M150 202 V224" fill="none" stroke="#8a7f73" stroke-width="2"/><polygon points="145,222 155,222 150,230" fill="#8a7f73"/>
<rect x="20.0" y="230" width="260" height="42" rx="8" fill="#e4ede8" stroke="#3d6b52" stroke-width="2.5"/><text x="150" y="256" fill="#3d6b52" font-size="14" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">Current is constant</text>
<path d="M150 272 V294" fill="none" stroke="#8a7f73" stroke-width="2"/><polygon points="145,292 155,292 150,300" fill="#8a7f73"/>
<rect x="20.0" y="300" width="260" height="42" rx="8" fill="#e4ede8" stroke="#3d6b52" stroke-width="2.5"/><text x="150" y="326" fill="#3d6b52" font-size="14" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">R eq = sum (increases)</text>
<path d="M150 342 V364" fill="none" stroke="#8a7f73" stroke-width="2"/><polygon points="145,362 155,362 150,370" fill="#8a7f73"/>
<rect x="20.0" y="370" width="260" height="42" rx="8" fill="#e4ede8" stroke="#3d6b52" stroke-width="2.5"/><text x="150" y="396" fill="#3d6b52" font-size="14" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">Voltage splits ∝ R</text>
<rect x="320.0" y="160" width="260" height="42" rx="8" fill="#f6eadb" stroke="#b9772f" stroke-width="2.5"/><text x="450" y="186" fill="#b9772f" font-size="14" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">PARALLEL: many paths</text>
<path d="M450 202 V224" fill="none" stroke="#8a7f73" stroke-width="2"/><polygon points="445,222 455,222 450,230" fill="#8a7f73"/>
<rect x="320.0" y="230" width="260" height="42" rx="8" fill="#f6eadb" stroke="#b9772f" stroke-width="2.5"/><text x="450" y="256" fill="#b9772f" font-size="14" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">Voltage is constant</text>
<path d="M450 272 V294" fill="none" stroke="#8a7f73" stroke-width="2"/><polygon points="445,292 455,292 450,300" fill="#8a7f73"/>
<rect x="320.0" y="300" width="260" height="42" rx="8" fill="#f6eadb" stroke="#b9772f" stroke-width="2.5"/><text x="450" y="326" fill="#b9772f" font-size="14" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">R eq: reciprocal sum (drops)</text>
<path d="M450 342 V364" fill="none" stroke="#8a7f73" stroke-width="2"/><polygon points="445,362 455,362 450,370" fill="#8a7f73"/>
<rect x="320.0" y="370" width="260" height="42" rx="8" fill="#f6eadb" stroke="#b9772f" stroke-width="2.5"/><text x="450" y="396" fill="#b9772f" font-size="14" font-weight="600" text-anchor="middle" font-family="DM Sans, sans-serif">Current splits ∝ 1/R</text>
</svg>
</div>

## 5. Practical Bench Notes

<div style="display:flex; flex-wrap:wrap; gap:10px; margin:14px 0;">
<div style="flex:1; min-width:210px; background:#e4ede8; border-top:4px solid #3d6b52; border-radius:10px; padding:12px 16px;">
<div style="font-family:DM Sans,sans-serif; font-size:13px; color:#8a7f73;">⚡ SOURCES DON’T FORCE CURRENT</div>
<div style="font-size:17px; color:#2e2a24;">A 5 V, 2 A supply fixes the voltage at 5 V. The load decides the current, up to 2 A.</div>
</div>
<div style="flex:1; min-width:210px; background:#e4ede8; border-top:4px solid #3d6b52; border-radius:10px; padding:12px 16px;">
<div style="font-family:DM Sans,sans-serif; font-size:13px; color:#8a7f73;">🔍 SANITY CHECK</div>
<div style="font-size:17px; color:#2e2a24;">Series: the largest resistor gets the most voltage. Parallel: the smallest pulls the most current.</div>
</div>
</div>

<div style="display:flex; flex-wrap:wrap; gap:10px; margin:14px 0;">
<div style="flex:1; min-width:210px; background:#f6e2de; border-top:4px solid #b94a3a; border-radius:10px; padding:12px 16px;">
<div style="font-family:DM Sans,sans-serif; font-size:13px; color:#8a7f73;">🔥 POWER RATING TRAP</div>
<div style="font-size:17px; color:#2e2a24;">Parallel resistors share power <strong>equally</strong> only if their values match.</div>
</div>
</div>
