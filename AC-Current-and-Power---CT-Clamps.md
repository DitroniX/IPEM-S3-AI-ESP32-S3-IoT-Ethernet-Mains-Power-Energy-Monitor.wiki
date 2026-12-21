[Back to AC Current and Power Monitoring](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power-Monitoring)

## Quick start with a 100 A / 50 mA clamp

Use a **YHDC SCT-013-000 (100 A / 50 mA, current output)** or an equivalent clamp. This is the standard IPEM/EPEM calibration reference.

1. With the board powered off, select the **standard CT jumper position** on the channel you want to use. Connect the clamp to that channel's CT input. The board supplies the burden for a current-output clamp.
2. With the circuit de-energized, close the clamp around **one insulated conductor**. Use the matching voltage phase for power measurement. Follow the clamp's polarity marking.
3. Run the bring-up firmware in **CT mode** and switch on a known load. Check that the current rises with the load and the power direction matches import or export. For accurate readings, calibrate against a reference meter.

The standard settings are enough for a first reading. If you need to report the full **0–100 A** range, use the [full-range firmware example](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values#firmware-example-for-0100-a-on-ct1).

**On this page** · [Choose a CT](#choose-a-ct) · [Voltage-output clamps](#voltage-output-clamps) · [Wiring and input design](#wiring-and-input-design) · [Bench test](#bench-test-on-production-revision-12611104) · [Firmware and troubleshooting](#firmware-settings)

**Measuring a lower-current circuit?** Keep the standard 100 A / 50 mA clamp and start with the default gain and a 1× display multiplier. The [low-current firmware example](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values#measuring-low-currents-with-the-100-a--50-ma-clamp) shows the CT1 register values, a 0–20 A example, and when a lower-rated clamp gives a larger signal.

## Choose a CT

For the standard CT input, choose a **current-output clamp**. Its secondary current flows through the onboard burden resistor, which converts that current to the voltage read by the ADC.

### Ratings

Choose the primary rating for the highest expected current and check the specified accuracy at the low end of your range. A higher-rated CT gives less signal at light loads for the same secondary rating. Peaks or a load beyond the rated range can saturate the core and distort readings.

### Lower-current CT clamps (5–60 A)

#### Choosing a current-output clamp

For a low-current branch circuit, size the clamp for the highest expected RMS current.

A current-output CT rated for **50 mA RMS** at that primary current uses the same nominal input span as the reference 100 A / 50 mA clamp.

For example, a **20 A / 50 mA** CT has a **400:1 current ratio** and a nominal **1:400 primary-to-secondary turns ratio** with one primary pass. At 5 A it delivers 12.5 mA, compared with 2.5 mA from the 100 A / 50 mA clamp. Choose a CT whose specified accuracy and permitted burden cover the application, then calibrate the channel.

#### Lower-current clamp examples

The lower-current rows use **1× display scaling**. The **100 A / 50 mA reference row** uses **2×** for full-range readout. **1× means no extra scaling in the application.** The driver divides the raw `Irms` count by 1,000, and the application displays that value in amps. For example, **20,000 counts → 20.000 A**. In the high-current table, a separate multiplier converts the driver reading to primary amps. For example, **25,000 counts → 25.000 A × 8 → 200 A**. See [Using the register guide values](#using-the-register-guide-values) for the calibration assumptions.

<details open>
<summary><strong>Lower-current clamp comparison</strong></summary>

<table width="100%">
  <thead>
    <tr>
      <th width="190">Example clamp or rating</th>
      <th width="105">Nominal primary span</th>
      <th width="125">Rated output and ratio</th>
      <th width="270">Suitability on the S3-AI</th>
      <th width="120">Starting <code>Igain</code><br>Decimal / hex</th>
      <th width="190">Target <code>Irms</code><br>Counts at rated current</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>20 A / 50 mA current-output CT (target specification)</td>
      <td>0–20 A</td>
      <td>50 mA, 400:1 current ratio</td>
      <td>Suitable in standard CT mode when the board burden and leads meet the CT specification.</td>
      <td>6,700<br><code>0x1A2C</code></td>
      <td>20,000</td>
    </tr>
    <tr>
      <td>YHDC SCT010T, 20 A / 20 mA version</td>
      <td>0–20 A</td>
      <td>20 mA, 1,000:1 current ratio</td>
      <td>Candidate for standard CT mode. Check the specified 10 Ω sampling resistance against the board burden and leads, then verify calibration and low-current readings.</td>
      <td>16,750<br><code>0x416E</code></td>
      <td>20,000</td>
    </tr>
    <tr>
      <td>YHDC SCT010T, 50 A / 50 mA version</td>
      <td>0–50 A</td>
      <td>50 mA, 1,000:1 current ratio</td>
      <td>Candidate for standard CT mode. Check the specified 10 Ω sampling resistance against the board burden and leads.</td>
      <td>16,750<br><code>0x416E</code></td>
      <td>50,000</td>
    </tr>
    <tr>
      <td>YHDC SCT-013-005, -010, -020, -030 or -050</td>
      <td>0–5, 0–10, 0–20, 0–30 or 0–50 A, respectively</td>
      <td>1 V RMS at the rated current</td>
      <td>Requires a compatible high-impedance voltage interface with suitable scaling.</td>
      <td>Calibrate with fitted voltage interface</td>
      <td>1,000 counts per primary amp at 1&#215; display scaling, within the verified input range</td>
    </tr>
    <tr>
      <td>OPCT10AL, 60 A / 1 V jack version</td>
      <td>0–60 A</td>
      <td>1 V RMS at 60 A</td>
      <td>Requires the same voltage-interface checks. Confirm the output marked on the clamp.</td>
      <td>Calibrate with fitted voltage interface</td>
      <td>1,000 counts per primary amp at 1&#215; display scaling, within the verified input range</td>
    </tr>
    <tr>
      <td>OPCT10AL, 60 A wired version marked 1,000:1</td>
      <td>0–60 A</td>
      <td>60 mA calculated at 60 A if it is the current-output version</td>
      <td>Verify the exact variant and burden rating. It reaches the nominal 50 mA board design target at 50 A. Use the full 60 A span only if the board and gain setting are verified for it.</td>
      <td>16,750<br><code>0x416E</code><br>If current-output</td>
      <td>60,000 if the full 60 A span is verified</td>
    </tr>
    <tr>
      <td><strong>YHDC SCT-013-000, 100 A / 50 mA</strong><br>Standard IPEM/EPEM reference</td>
      <td>0–100 A</td>
      <td>50 mA, 2,000:1 current ratio</td>
      <td>Use standard CT mode with the onboard burden. For full-range readout, use the recommended starting gain and a 2× application multiplier.</td>
      <td><strong>16,750</strong><br><code>0x416E</code></td>
      <td>50,000 at 100 A with 2× display scaling</td>
    </tr>
  </tbody>
</table>

</details>

The fixture reference gain is **33,500** (`0x82DC`). If that value is calibrated for the fitted clamp, halve it to **16,750** (`0x416E`) as the recommended starting point for 0–100 A readout. Confirm both the gain and the 2× readout against a reference current.

[YHDC SCT010T specification](https://manuals.plus/m/daef96a17f94194b398eb4f0b6131104c3dc9f19e4ed6ca7939956e19e883c93) · [YHDC SCT-013 series datasheet](https://www.electronicoscaldas.com/datasheet/SCT-013-Series_YHDC.pdf#page=1)

### High-current CT clamps (100–500 A)

For the standard IPEM S3-AI CT input with its onboard burden, choose a **current-output CT rated for 50 mA RMS at its rated primary current**. The YHDC SCT-013-000 (100 A / 50 mA) is the reference example. For higher primary currents, use the same secondary rating and calibrate each channel for the fitted CT. [S3-AI CT input documentation](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor#ct-clamps-and-rogowski-current-transformer)

<details open>
<summary><strong>High-current clamp comparison</strong></summary>

<table width="100%">
  <thead>
    <tr>
      <th width="145">Nominal primary span (A RMS)</th>
      <th width="165">CT rating (primary / secondary)</th>
      <th width="145">Current ratio (primary:secondary)</th>
      <th width="145">Turns ratio (primary:secondary)</th>
      <th width="110">Starting <code>Igain</code><br>Decimal / hex</th>
      <th width="125">Display multiplier</th>
      <th width="165">Target <code>Irms</code><br>Counts at rated current</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>0–100 A</td>
      <td>100 A / 50 mA</td>
      <td>2,000:1</td>
      <td>1:2,000</td>
      <td>16,750<br><code>0x416E</code></td>
      <td>2&#215;</td>
      <td>50,000</td>
    </tr>
    <tr>
      <td>0–200 A</td>
      <td>200 A / 50 mA</td>
      <td>4,000:1</td>
      <td>1:4,000</td>
      <td>16,750<br><code>0x416E</code></td>
      <td>4&#215;</td>
      <td>50,000</td>
    </tr>
    <tr>
      <td>0–300 A</td>
      <td>300 A / 50 mA</td>
      <td>6,000:1</td>
      <td>1:6,000</td>
      <td>16,750<br><code>0x416E</code></td>
      <td>6&#215;</td>
      <td>50,000</td>
    </tr>
    <tr>
      <td>0–400 A</td>
      <td>400 A / 50 mA</td>
      <td>8,000:1</td>
      <td>1:8,000</td>
      <td>16,750<br><code>0x416E</code></td>
      <td>8&#215;</td>
      <td>50,000</td>
    </tr>
    <tr>
      <td>0–500 A</td>
      <td>500 A / 50 mA</td>
      <td>10,000:1</td>
      <td>1:10,000</td>
      <td>16,750<br><code>0x416E</code></td>
      <td>10&#215;</td>
      <td>50,000</td>
    </tr>
  </tbody>
</table>

</details>

#### Using the register guide values

The tables use the standard **100 A / 50 mA** calibration reference with `Igain = 33500` (`0x82DC`), the same onboard burden, and the same PGA settings (`MMode1 = 0x5555`). The estimates assume a linear CT and that the reference gain is already calibrated. For a current-output CT on the same input path:

`Starting Igain ≈ 33500 × (50 mA / rated secondary mA) × (rated primary A / 100 A) ÷ display multiplier`

Use `IgainA` (`0x62`) for phase A / CT1. The phase B, phase C and neutral gain registers are `IgainB` (`0x66`), `IgainC` (`0x6A`) and `IgainN` (`0x6D`). The bring-up firmware reads the unsigned upper RMS word, `IrmsA` (`0xDD`) for CT1. Its target is **primary amps × 1000 ÷ display multiplier**, with a maximum of **65,535 counts**. Multiply the driver's reading in amps by the display multiplier once.

For voltage-output clamps, measure and calibrate with the actual voltage interface and gain in place. At **20 A** on a 60 A / 1 V clamp, for example, the nominal clamp output is **333 mV RMS**. With a 1× display multiplier, the register target is **20,000 counts** if the signal path has enough headroom. Verify headroom at the maximum expected current before calibrating the range. [ATM90E36A Registers](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-Registers) · [Firmware calibration examples](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values)

The high-current table targets **50,000 counts** at rated current so the raw `Irms` word has headroom. For example, a 400 A / 50 mA CT starts with `Igain = 16750` (`0x416E`) and an **8×** display multiplier. At 200 A it delivers 25 mA, targeting **25,000 counts** and a displayed **200 A**.

#### Current and turns ratios

The ratios assume one pass of the primary conductor through the CT. Each row maps its nominal primary span to **0–50 mA RMS** at the S3-AI input. For example, a 400 A / 50 mA CT delivers about 25 mA at 200 A. Use 50 mA as the design target for the maximum expected measurement current.

#### Accuracy and burden

Choose the lowest primary rating that covers the maximum expected current.

Check the CT datasheet for its specified accuracy range, frequency and permitted burden, including the board burden and lead resistance.

The spans in the table are nominal. The lowest usable current depends on the CT, meter and calibration, and a higher primary rating produces less signal at low loads. Allow for peaks and verify that the meter input stays within range for the expected waveform.

#### Using a 5 A secondary

A **400 A / 5 A** CT requires an interposing metering CT or a suitable 5 A interface. A **5 A / 50 mA** interposing CT gives an overall 400 A / 50 mA rating. Verify the burden seen by both CTs and calibrate the complete assembly.

Keep a 5 A secondary connected to its rated burden or shorted via a CT shorting block whenever primary current can flow. [CT secondary and shorting guidance](https://www.se.com/us/en/faqs/FA125574/)

## Voltage-output clamps

### Using a 100 A / 1 V clamp at lower currents

A **100 A / 1 V** clamp, such as the YHDC SCT-013-000V, gives nominally **10 mV per amp** at its specified load. It gives about **50 mV at 5 A**, **100 mV at 10 A** and **200 mV at 20 A**.

A **20 A / 1 V** clamp gives five times the signal at the same current. Both clamp types have an internal burden. Check the CT datasheet for the winding ratio.

### Rogowski jumper and firmware settings

On the S3-AI schematic **1.2611.104**, the CT1 jumpers **JP7, JP8, JP10 and JP11** in position **2–3** route both leads around **R88 and R92**. These two 2.4 Ω resistors provide the **4.8 Ω differential burden** in standard CT mode.

The Rogowski path adds a **1 kΩ / 18 nF** filter stage per leg and retains the ADC-side **1 kΩ / 18 nF** stage. This path bypasses the onboard burden so a voltage-output clamp can use its own internal burden.

Keep the IC integrator disabled for a voltage-output clamp. The ATM90E36A integrator enable is shared across channels. Its signal is proportional to current. Rogowski processing integrates a signal proportional to the rate of change of current. [ATM90E36A metering method](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=21)

### Default PGA gain

The published S3-AI bring-up firmware for production revision **1.2611.104** writes **0x5555** to the ATM90E36A's **MMode1 register (0x34)**. This sets all four current channels to **2× analogue PGA** and **2× digital PGA**. The analogue gain determines the ADC input voltage limit. [Bring-up firmware setting](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/25e184abff24db21eecc64bf56d55f4e70b5af52/Code/PlatformIO/IPEM%20S3-AI%20ESP32-S3%20Bring%20Up%20Test/include/BoardConfig.h#L11-L21) · [Microchip gain register definition](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=22)

### Estimated ADC clipping point

With the default **2× analogue PGA**, a **100 A / 1 V** clamp is expected to reach the ADC input limit at **about 36 A RMS**. The calculation divides the ADC limit of **360 mV RMS differential** by the clamp sensitivity of **10 mV/A**. It assumes a 50/60 Hz sine wave and approximately unity transfer through the traced analogue path at mains frequency.

<details open>
<summary><strong>PGA and clipping limits</strong></summary>

<table width="100%">
  <thead>
    <tr>
      <th width="310">Analogue PGA gain</th>
      <th width="310">ADC differential limit</th>
      <th width="380">Estimated primary current at the ADC limit</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1&#215;</td>
      <td>720 mV RMS</td>
      <td>72 A RMS</td>
    </tr>
    <tr>
      <td><strong>2&#215; (bring-up firmware default)</strong></td>
      <td><strong>360 mV RMS</strong></td>
      <td><strong>36 A RMS</strong></td>
    </tr>
    <tr>
      <td>4&#215;</td>
      <td>180 mV RMS</td>
      <td>18 A RMS</td>
    </tr>
  </tbody>
</table>

</details>

A 20 A sine-wave load gives about **200 mV RMS** at the clamp and has headroom at 2× under these assumptions. Allow for clamp tolerance and waveform peaks. The clipping point is an estimate and has yet to be measured on the production board. [ATM90E36A electrical specifications](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=73)

### Bench test on production revision 1.2611.104

<details open>
<summary><strong>Bench procedure and expected limits</strong></summary>

1. **Set up one channel.** With the board powered off, select the Rogowski jumper position. Boot the standard bring-up firmware in CT processing mode and verify that **MMode1 (0x34)** reads **0x5555**. Use an isolated low-voltage bench setup.
2. **Sweep the input.** Disconnect the clamp from the channel. Apply a floating, zero-offset **50 or 60 Hz sine wave** from an isolated generator across the two CT terminals. Start at **100 mV RMS**, measured across the connected input. Increase in small steps, around **5–10 mV RMS** near **360 mV RMS**. Use an isolated differential probe or floating meter so neither input lead is grounded by the instrument.
3. **Record the limit.** Observe the raw ADC waveform if available. Record the highest terminal voltage with clean peaks and the first voltage where the peaks flatten. If only RMS readings are available, compare the reported current against the measured input voltage and record where it first departs from the low-level linear trend. Treat that result as an estimate, since a reporting limit can also cause flattening. Log the board revision, channel, frequency and gain readback.
4. **Convert the result to primary current.** Multiply the measured input limit in volts RMS by **100 A/V** for a 100 A / 1 V clamp or **60 A/V** for a 60 A / 1 V clamp. To verify the complete sensor chain, repeat with the clamp connected around a conductor driven by an isolated low-voltage AC current source. With multiple passes in the same direction, multiply the measured loop current by the number of passes to obtain the equivalent single-pass primary current.

<table width="100%">
  <thead>
    <tr>
      <th width="240">Voltage-output clamp</th>
      <th width="210">Nominal sensitivity</th>
      <th width="200">Output at 10 A RMS</th>
      <th width="350">Estimated limit if clipping starts at 360 mV RMS at the terminals</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>100 A / 1 V</td>
      <td>10 mV/A</td>
      <td>100 mV RMS</td>
      <td>36 A RMS</td>
    </tr>
    <tr>
      <td>60 A / 1 V</td>
      <td>16.7 mV/A</td>
      <td>167 mV RMS</td>
      <td>21.6 A RMS</td>
    </tr>
  </tbody>
</table>

The **60 A / 1 V** clamp gives about **67% more signal** at the same low current. It reaches the ADC limit at a lower primary current. Use the measured limit to set the range and leave headroom for peaks. [ATM90E36A ADC input limits](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=73)

</details>

### Measuring up to 100 A

At 100 A the clamp delivers 1 V RMS. To measure its full range, use a verified high-impedance attenuator or voltage interface that keeps the signal at the ADC within the selected gain range, with headroom. Calibrate the assembled channel against a reference meter.

## Wiring and input design

### Atmel reference design check

The IPEM S3-AI and other IPEM/EPEM boards with current-output CT inputs use the Atmel reference approach. On the S3-AI, the standard CT path matches Atmel’s 3P4W current-input circuit. Two **2.4 Ω** resistors form a **4.8 Ω differential burden**. Each ADC input leg has a **1 kΩ** series resistor and an **18 nF** capacitor to ground.

A **100 A / 50 mA** clamp develops about **240 mV RMS** across the burden at rated current. The production BOM lists the same values for these components. [Atmel CT schematic, p. 4](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=4) · [CT bill of materials, p. 5](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=5)

### Cables

CT Clamps cable is typically around 1M in length.

Current can travel over long cables, which means you can safely extend the CT Cable up to around 100 metres.

The ideal cable, if available, is twisted pairs, as you would find in standard networking CAT5e cable.  You can even use one pair for each CT clamp.  Thus a single CAT5e cable with it's four twisted pairs, allows you to connect four CT clamps.

If you are able to use CAT5e Screened, this would also help keep away any stray electrical  (electromagnetic), noise.  It also helps to stop the cables acting like long antennas.

## Firmware settings

See [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values) for the 100 A / 50 mA calibration defaults, PGA settings, and the [0–100 A CT1 firmware example](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values#firmware-example-for-0100-a-on-ct1).

### Checking for saturation and reporting limits

If the reported current stops tracking the reference during a sweep, check for CT saturation, ADC clipping and the current register limit. A distorted clamp waveform can indicate saturation. A reading that flattens or wraps while the ADC waveform stays clean can indicate a reporting limit.

A **100 A / 50 mA** clamp produces about **240 mV RMS** at rated current across the traced **4.8 Ω** burden. For a sine wave, this is below the **360 mV RMS** differential ADC ceiling at 2× analogue gain. The default `MMode1 = 0x5555` also enables 2× digital gain. Confirm the fitted burden and check the waveform on the production board.

#### Check the meter register first

The bring-up driver reads the unsigned **16-bit `Irms`** word and divides by **1000**. The resulting unscaled reading can represent only **0–65.535 A**. During a current sweep, log the reference current and raw `Irms` word. A word that reaches **`0xFFFF`** or rolls over while the ADC waveform remains clean indicates a reporting-range issue. The physical current at that point depends on calibration and may differ from 65.535 A. [Bring-up current readout](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/25e184abff24db21eecc64bf56d55f4e70b5af52/Code/PlatformIO/IPEM%20S3-AI%20ESP32-S3%20Bring%20Up%20Test/src/ATM90E36A.cpp#L247-L269) · [ATM90E36A measurement range and scaling guidance](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=76)

For calibration and the step-by-step build, see [Configure and verify a 0–100 A reporting range](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values#configure-and-verify-a-0100-a-reporting-range).

## Installation example

### CT (Current Transformer) - Home and Office

This typically is by using a CT (Current Transformer), Current Clamp which can measure up to around 100A.   This normally is a split core, such as using the popular YHDC SCT-013 100A-50mA.

Clip on Current Transformers are non-invasive current sensing and are suitable for whole-house, multi-circuit, or solar monitoring.

![YHDC SCT-013 100A-50mA](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/YHDC%20SCT-013%20100A-50mA.JPG)

The YHDC CT Clamps are available in a number of current ranges. although the 100A-50mA works well in most installations.

Example Installation using YHDC SCT-013 100A-50mA.

[Datasheet](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/SCT013-000-100A-50mA.pdf)

![IPEM S3-AI with YHDC SCT-013 100A-50mA](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20S3-A%20Clamp%20connected%20to%20Consumer%20Unit%20Tails.jpg)

Other CT Clamps are available.  It is important to get the right range Current v Voltage output.

For raw coils and their firmware configuration, see [AC Current and Power - Rogowski Coils](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils).


## Configuration graphics

<a href="https://raw.githubusercontent.com/wiki/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/IPEM-S3AI-CT-and-Rogowski-Selection.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/wiki/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/IPEM-S3AI-CT-and-Rogowski-Selection.png" alt="IPEM S3-AI CT and Rogowski Selection" width="2000" /></a>
