[Back to AC Current and Power Monitoring](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power-Monitoring)

## Quick start with a Rogowski coil

A Rogowski coil is a good option for a large conductor or busbar. A flexible coil can open and wrap around the conductor. Check the coil's datasheet for its output type before connecting it.

1. **Identify the output.** A raw coil produces a signal proportional to the rate of change of current. A coil with an integrator produces a signal proportional to current. Check the voltage output range and any supply requirements.
2. **Set up the input.** For a raw coil, power off the board, select the **Rogowski jumper position** on a supported channel, and connect the coil to that input. In the firmware, enable the ATM90E36A integrator for a raw coil. A coil with an external integrator needs a suitable voltage-input path and the IC integrator disabled.
3. **Check against a known load.** With the circuit de-energized, fit the coil around **one insulated conductor** and close the loop fully. Follow the polarity marking and use the matching voltage phase for power measurement. Once the circuit is energized, compare the reading with a reference meter and check the import/export direction.

**On this page** · [Choose a coil](#choose-a-rogowski-coil) · [Wiring and input design](#wiring-and-input-design) · [Firmware and calibration](#firmware-settings) · [Bench checks](#bench-checks-and-troubleshooting)

## Choose a Rogowski coil

A **rigid through-hole coil** works where a conductor can pass through its aperture. A **flexible coil** is easier to fit around large conductors or awkward busbar layouts. Choose an aperture that fits without forcing the coil, and check its voltage rating for the installation.

For a **raw coil**, use the sensitivity at the actual mains frequency. For a **coil with an integrator**, check the specified output at rated primary current, including whether it is an RMS voltage. When comparing coils, use the lowest current you need to measure as well as the highest. A lower sensitivity gives more ADC headroom and less signal at light load.

### Ratings

An air-core coil avoids magnetic-core saturation. Its output still depends on current waveform and frequency, and the interface or ADC can reach its voltage limit. Check the coil's specified current range and insulation rating. At low currents, interference from nearby conductors can be significant relative to the coil signal.

### Through-hole Rogowski coil (PA3202NL)

The Pulse PA3202NL is the rigid coil used in the Atmel reference. The conductor passes through its fixed aperture. The raw output is proportional to the rate of change of current.

[PA3202NL Datasheet](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Documents/Datasheets/PA320xNL_Series_DS.pdf)

![PA3202NL](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Images/PA3202NL%20Transformer%20Pulse%20Electronics.jpg)

#### PA3202NL output examples

The PA3202NL is specified at about **416 µV/A at 50 Hz** and **500 µV/A at 60 Hz**. These are nominal raw-coil outputs for sinusoidal current. [Pulse Sidewinder reference specifications](https://www.tti.com/content/dam/ttiinc/manufacturers/pulse/Resources/G043.pdf#page=6)

<details open>
<summary><strong>PA3202NL output at 50 and 60 Hz</strong></summary>

<table width="100%">
  <thead><tr><th width="300">Primary current (RMS)</th><th width="350">Coil output at 50 Hz</th><th width="350">Coil output at 60 Hz</th></tr></thead>
  <tbody>
    <tr><td>20 A</td><td>8.3 mV RMS</td><td>10 mV RMS</td></tr>
    <tr><td>100 A</td><td>41.6 mV RMS</td><td>50 mV RMS</td></tr>
    <tr><td>200 A</td><td>83.2 mV RMS</td><td>100 mV RMS</td></tr>
  </tbody>
</table>

</details>

At **2× analogue PGA**, the ATM90E36A differential input ceiling is **360 mV RMS** for a sine wave. The example signals fit within that ceiling if the input path transfers them at approximately unity gain. The coil's specified range, conductor rating, and waveform still govern the usable installation range. Switch-mode and pulsed loads can produce larger coil peaks than a sine wave at the same RMS current. [ATM90E36A input specifications](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=73)

### Flexible Rogowski coil

These flexible current transformers are generally used for high current measuring and are not that ideal for typical domestic or offices etc. due to the size.

Rogowski Current Transformers are non-invasive current sensing and are suitable for whole-building, industrial, multi-circuit, or solar monitoring.

![Meatrol MRC-36, MRC-24 and MRC-16 flexible Rogowski coils, left to right](https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Images/Meatrol-MRC-coils-cropped.svg)

*Meatrol flexible Rogowski coils, left to right: MRC-36, MRC-24, and MRC-16.*

## Rogowski coil range examples

These are raw coil examples for the Rogowski input. The range is the desired display full scale. Check the manufacturer's conductor dimensions and the coil's output at your mains frequency before choosing a model.

<table width="100%">
<thead><tr><th width="90" align="center">Full&nbsp;scale</th><th>Example coil</th><th align="center">Nominal coil output at full scale, 50 Hz</th><th align="center">Nominal coil output at full scale, 60 Hz</th></tr></thead>
<tbody>
<tr><td align="center">100&nbsp;A</td><td>Meatrol MRC-16, flexible</td><td align="center">5 mV RMS</td><td align="center">6 mV RMS</td></tr>
<tr><td align="center">150&nbsp;A</td><td>Meatrol MRC-24, flexible</td><td align="center">7.5 mV RMS</td><td align="center">9 mV RMS</td></tr>
<tr><td align="center">200&nbsp;A</td><td>Pulse PA3202NL, through-hole</td><td align="center">83.2 mV RMS</td><td align="center">100 mV RMS</td></tr>
<tr><td align="center">200&nbsp;A</td><td>Meatrol MRC-24, flexible</td><td align="center">10 mV RMS</td><td align="center">12 mV RMS</td></tr>
<tr><td align="center">300&nbsp;A</td><td>Meatrol MRC-24, flexible</td><td align="center">15 mV RMS</td><td align="center">18 mV RMS</td></tr>
<tr><td align="center">400&nbsp;A</td><td>Pulse PA3209NL, through-hole</td><td align="center">185.2 mV RMS</td><td align="center">222.4 mV RMS</td></tr>
<tr><td align="center">600&nbsp;A</td><td>Pulse PA3209NL, through-hole</td><td align="center">277.8 mV RMS</td><td align="center">333.6 mV RMS</td></tr>
<tr><td align="center">600&nbsp;A</td><td>MFC140, flexible, 600 A version with raw output</td><td align="center">60 mV RMS</td><td align="center">About 72 mV RMS (calculated)</td></tr>
<tr><td align="center">600&nbsp;A</td><td>Meatrol MRC-36, flexible</td><td align="center">30 mV RMS</td><td align="center">36 mV RMS</td></tr>
<tr><td align="center">1,000&nbsp;A</td><td>Pulse PA3209NL, through-hole</td><td align="center">463 mV RMS</td><td align="center">556 mV RMS</td></tr>
</tbody>
</table>

The PA3209NL reaches 333.6 mV RMS at 600 A and 60 Hz, close to the metering IC's nominal 360 mV RMS input limit at 2× PGA for a sine wave. The example uses 1× PGA for additional headroom. Check peak waveform headroom at your installation.

At 1,000 A, the PA3209NL calls for 1× PGA. Its 556 mV RMS nominal output at 60 Hz leaves 164 mV RMS below the 720 mV RMS differential input limit for a sine wave. Check peak headroom on the board, confirm the busbar is rated for the current, and calibrate with the coil installed. [Pulse PA3209NL datasheet](https://media.digikey.com/pdf/Data%20Sheets/Pulse%20PDFs/PA3209NL_DS.pdf#page=1) · [Microchip analogue input guidance](https://support.microchip.com/s/article/Current-Transformer-CT--Selection-Criteria-for-ATM90E36A-ATM90E32AS)

[Pulse Sidewinder product guide](https://www.tti.com/content/dam/ttiinc/manufacturers/pulse/Resources/G043.pdf#page=6) · [MFC140 Rogowski coil catalogue](https://scienter.gr/web/docs/2023_Rogowski-Catalogue_EN.pdf#page=8)

AMPX lists the Meatrol MRC-16, MRC-24, and MRC-36 with 16, 24, and 36 mm openings and reference currents of 100, 300, and 600 A respectively. Use the opening that fits the conductor. The 150 A and 200 A MRC-24 rows are example calibration ranges. These rows assume the raw 50 mV/kA variant at 50 Hz, equivalent to 60 mV/kA at 60 Hz. Check the exact sensitivity of the coil supplied. [AMPX MRC range](https://ampx.co/product/mrc24-mini-flexible-rogowski-coil/) · [Meatrol MRC datasheet](https://ampx.co/wp-content/uploads/2024/02/MRC-Datasheet.pdf)

### Worked register values

**Bench test current** is the known current applied during calibration. The example uses one-tenth of the selected range. For the MRC-16, apply **10 A** to calibrate a **100 A full-scale** range. The target is 5,000 register counts at 10 A and 50,000 counts at 100 A.

> **Examples only.** These register values and readout settings have not been bench-tested with the listed coils. The register counts below are hypothetical. Measure your own coil on the target board and calculate its calibration gain before using the readings.

Select the Rogowski input position where applicable. For a raw coil, set bit 10 of `MMode0` (register `0x33`) to enable integration while preserving the other bits. For example, `0x0185` becomes `0x0585`. The integrator setting applies to all current channels on that IC.

Set the CT1 analogue PGA in `MMode1` (register `0x34`). The full register words shown use the reference configuration for the other channels. Preserve those channels' settings if your configuration differs.

<table width="100%">
<thead><tr><th width="90" align="center">Full&nbsp;scale</th><th>Coil</th><th align="center">CT1 PGA and example <code>MMode1</code></th><th align="center">Bench test current</th><th align="center">Hypothetical <code>IrmsA</code> count with test gain</th><th align="center">Calculated <code>IgainA</code></th><th align="center">Current readout multiplier</th></tr></thead>
<tbody>
<tr><td align="center">100&nbsp;A</td><td>MRC-16</td><td align="center">2× · <code>0x5555</code></td><td align="center">10 A</td><td align="center">2,000</td><td align="center">60,000 (<code>0xEA60</code>)</td><td align="center">2×</td></tr>
<tr><td align="center">150&nbsp;A</td><td>MRC-24</td><td align="center">2× · <code>0x5555</code></td><td align="center">15 A</td><td align="center">3,000</td><td align="center">40,000 (<code>0x9C40</code>)</td><td align="center">3×</td></tr>
<tr><td align="center">200&nbsp;A</td><td>PA3202NL</td><td align="center">2× · <code>0x5555</code></td><td align="center">20 A</td><td align="center">6,000</td><td align="center">20,000 (<code>0x4E20</code>)</td><td align="center">4×</td></tr>
<tr><td align="center">200&nbsp;A</td><td>MRC-24</td><td align="center">2× · <code>0x5555</code></td><td align="center">20 A</td><td align="center">4,000</td><td align="center">30,000 (<code>0x7530</code>)</td><td align="center">4×</td></tr>
<tr><td align="center">300&nbsp;A</td><td>MRC-24</td><td align="center">2× · <code>0x5555</code></td><td align="center">30 A</td><td align="center">6,000</td><td align="center">20,000 (<code>0x4E20</code>)</td><td align="center">6×</td></tr>
<tr><td align="center">400&nbsp;A</td><td>PA3209NL</td><td align="center">2× · <code>0x5555</code></td><td align="center">40 A</td><td align="center">9,600</td><td align="center">12,500 (<code>0x30D4</code>)</td><td align="center">8×</td></tr>
<tr><td align="center">600&nbsp;A</td><td>PA3209NL</td><td align="center">1× · <code>0x5554</code></td><td align="center">60 A</td><td align="center">7,500</td><td align="center">16,000 (<code>0x3E80</code>)</td><td align="center">12×</td></tr>
<tr><td align="center">600&nbsp;A</td><td>MFC140</td><td align="center">2× · <code>0x5555</code></td><td align="center">60 A</td><td align="center">3,000</td><td align="center">40,000 (<code>0x9C40</code>)</td><td align="center">12×</td></tr>
<tr><td align="center">600&nbsp;A</td><td>MRC-36</td><td align="center">2× · <code>0x5555</code></td><td align="center">60 A</td><td align="center">12,000</td><td align="center">10,000 (<code>0x2710</code>)</td><td align="center">12×</td></tr>
<tr><td align="center">1,000&nbsp;A</td><td>PA3209NL</td><td align="center">1× · <code>0x5554</code></td><td align="center">100 A</td><td align="center">12,500</td><td align="center">9,600 (<code>0x2580</code>)</td><td align="center">20×</td></tr>
</tbody>
</table>

These examples start with `IgainA = 24000 (0x5DC0)` and target 5,000 counts at one-tenth of full scale. Calculate `IgainA = round(24000 × 5000 / measured IrmsA counts)` using your own bench reading and the PGA selected for the range. After writing the gain, verify the reading at multiple currents and check for clipping near the target full scale. The expected full-scale count is 50,000.

For firmware that divides the raw RMS current word by 1,000, multiply the result by the listed current readout multiplier. For example, 50,000 counts gives 50.000 A before multiplication and 200.0 A with the 4× multiplier. This multiplier affects current readout only. Calibrate power and energy separately.

## Wiring and input design

### Atmel reference design check

The IPEM S3-AI and other IPEM/EPEM boards with raw Rogowski support use the Atmel reference approach. On S3-AI production revision **1.2611.104**, the Rogowski jumper path bypasses the CT burden and matches Atmel’s two-stage current-input filter for a raw Rogowski coil. Each ADC input leg has **two stages**, each with a **1 kΩ** series resistor and an **18 nF** capacitor to ground.

Atmel lists the **Pulse PA3202NL** as its reference coil. The production BOM lists the same values for these components. [Atmel Rogowski schematic, p. 6](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=6) · [Circuit description, p. 7](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=7)

### Cables

Use the cable and termination recommended by the coil manufacturer. Keep the signal pair twisted and route it away from power wiring and switching sources where possible. If an extension is necessary, follow the manufacturer's shielding and length guidance, then repeat the zero and low-current checks with the extension fitted.

## Firmware settings

See [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values) for the CT calibration reference, gain limits, and the [raw Rogowski coil example](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values#raw-rogowski-coil-example).

### Set gain and calibrate

For a raw coil, set the integrator enable (`MMode0.didtEn`) as shown in the [firmware example](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values#raw-rogowski-coil-example). That setting is shared across channels on the ATM90E36A. If the same IC also measures conventional CTs, check that the chosen sensor and integrator arrangement can produce a current-proportional signal on every channel.

Start with enough analogue headroom for the largest expected signal. After selecting the gain and frequency, calibrate the coil at a known current in the linear region. For example, if a **20 A** reference reads **18 A** with an `Igain` of **24,000**, try **26,667** (24,000 × 20 ÷ 18) and recheck. These are illustrative values. The **100 A / 50 mA CT** fixture gain is the standard CT reference. Each coil needs its own calibration. [ATM90E36A RMS calibration](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=24)

## Bench checks and troubleshooting

<details open>
<summary><strong>Bench procedure and troubleshooting checks</strong></summary>

1. Use an **isolated low-voltage AC current loop** and a reference meter. Pass the conductor through the coil once or make multiple passes in the same direction, with the return conductor outside the coil. Five passes carrying **10 A RMS** give **50 A equivalent**.
2. Check the zero-current reading, then compare at a low point, a calibration point, and near your intended maximum. Record the frequency, coil model, jumper position, PGA setting, and reference current.
3. If readings depart from the reference at the top of the range, check the waveform at the input for clipping. A coil with an air core avoids magnetic-core saturation, but the coil interface or ADC can still clip. Check the RMS register or application scaling if the waveform stays clean.
4. If current looks right but power direction or power factor is unexpected, check coil polarity, voltage phase, and whether the signal is being integrated in the right place. For unstable low-current readings, check loop closure, connector and cable routing, and interference from nearby conductors.

</details>

For currents above the firmware's unscaled RMS reporting range, use the [register and display scaling guidance](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values#1-vs-2-display-scaling) after calibrating the actual coil.

For the jumper trace and voltage-output clamp bench test, see [AC Current and Power - CT Clamps](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps#rogowski-jumper-and-firmware-settings).


## Configuration graphics

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-CT-and-Rogowski-Selection.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-CT-and-Rogowski-Selection.png" alt="IPEM S3-AI CT and Rogowski Selection" width="2000" /></a>
