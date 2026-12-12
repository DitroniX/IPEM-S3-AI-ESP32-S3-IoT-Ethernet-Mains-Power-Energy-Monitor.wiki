[Back to AC Current and Power Monitoring](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power-Monitoring)

### CT Clamps or Current Transformers

ADC's measure only voltage, so the electrical current, that is produced by the CT Clamp, or Current Transformer, needs to be 'converted' into a voltage through what is called a Burden resistor.

The IPEM, and EPEM, series all have Burden resistors on the boards, (and NOT in the CT Clamp), which means that the cable from the CT Clamp, or Current Transformer, carries only low level current.

#### Atmel reference design check

On S3-AI Eagle schematic **1.2609.102.140**, the standard CT path matches Atmel’s 3P4W current-input circuit. Two **2.4 Ω** resistors form a **4.8 Ω differential burden**. Each ADC input leg has a **1 kΩ** series resistor and an **18 nF** capacitor to ground.

A **100 A / 50 mA** clamp develops about **240 mV RMS** across the burden at rated current. This check applies to the reviewed schematic revision. The fitted values on production revision **1.2611.104** were unavailable for verification. [Atmel CT schematic, p. 4](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=4) · [CT bill of materials, p. 5](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=5)

#### Ratings

Due to the design nature of CT Clamps, they contain a ferrite core inside.  This ferrite core provides high accuracy for energy measurements from 0 to around 100A (although higher currents clamps are available).

It is important to use a correctly rated CT clamp. A 100A clamp can be used to measure very low currents, up to 100A.

A 20A CT clamp, for example, can measure very low currents, up to 20A.  Measuring higher current will cause saturation of the ferrite core and incorrect measurements.  For this reason, 100A CT clamps are ideal for most installations.

#### Lower-current CT clamps (5–60 A)

##### Choosing a current-output clamp

For a low-current branch circuit, size the clamp for the highest expected RMS current.

A current-output CT rated for **50 mA RMS** at that primary current uses the same nominal input span as the reference 100 A / 50 mA clamp.

For example, a **20 A / 50 mA** CT has a **400:1 current ratio** and a nominal **1:400 primary-to-secondary turns ratio** with one primary pass. At 5 A it delivers 12.5 mA, compared with 2.5 mA from the 100 A / 50 mA clamp. Choose a CT whose specified accuracy and permitted burden cover the application, then calibrate the channel.

##### Lower-current clamp examples

| Example clamp or rating | Nominal primary span | Rated output and ratio | Suitability on the S3-AI |
| --- | --- | --- | --- |
| 20 A / 50 mA current-output CT (target specification) | 0–20 A | 50 mA, 400:1 current ratio | Suitable in standard CT mode when the board burden and leads meet the CT specification. |
| YHDC SCT010T, 20 A / 20 mA version | 0–20 A | 20 mA, 1,000:1 current ratio | Candidate for standard CT mode. Check the specified 10 Ω sampling resistance against the board burden and leads, then verify calibration and low-current readings. |
| YHDC SCT010T, 50 A / 50 mA version | 0–50 A | 50 mA, 1,000:1 current ratio | Candidate for standard CT mode. Check the specified 10 Ω sampling resistance against the board burden and leads. |
| YHDC SCT-013-005, -010, -020, -030 or -050 | 0–5, 0–10, 0–20, 0–30 or 0–50 A, respectively | 1 V RMS at the rated current | Requires a compatible high-impedance voltage interface with suitable scaling. |
| OPCT10AL, 60 A / 1 V jack version | 0–60 A | 1 V RMS at 60 A | Requires the same voltage-interface checks. Confirm the output marked on the clamp. |
| OPCT10AL, 60 A wired version marked 1,000:1 | 0–60 A | 60 mA calculated at 60 A if it is the current-output version | Verify the exact variant and burden rating. It reaches the nominal 50 mA board design target at 50 A. Use the full 60 A span only if the board and gain setting are verified for it. |

[YHDC SCT010T specification](https://manuals.plus/m/daef96a17f94194b398eb4f0b6131104c3dc9f19e4ed6ca7939956e19e883c93) · [YHDC SCT-013 series datasheet](https://www.electronicoscaldas.com/datasheet/SCT-013-Series_YHDC.pdf#page=1)

##### Using a 100 A / 1 V clamp at lower currents

A **100 A / 1 V** clamp, such as the YHDC SCT-013-000V, gives nominally **10 mV per amp** at its specified load. It gives about **50 mV at 5 A**, **100 mV at 10 A** and **200 mV at 20 A**.

A **20 A / 1 V** clamp gives five times the signal at the same current. Both clamp types have an internal burden. Check the CT datasheet for the winding ratio.

##### Rogowski jumper and firmware settings

On the Eagle schematic **1.2609.102.140**, the CT1 jumpers **JP7, JP8, JP10 and JP11** in position **2–3** route both leads around **R83 and R87**. These two 2.4 Ω resistors provide the **4.8 Ω differential burden** in standard CT mode.

The Rogowski path adds a **1 kΩ / 18 nF** filter stage per leg and retains the ADC-side **1 kΩ / 18 nF** stage. This path bypasses the onboard burden so a voltage-output clamp can use its own internal burden. The jumper trace applies to the schematic revision checked. The production **1.2611.104** schematic was unavailable for verification.

Keep the IC integrator disabled for a voltage-output clamp. The ATM90E36A integrator enable is shared across channels. Its signal is proportional to current. Rogowski processing integrates a signal proportional to the rate of change of current. [ATM90E36A metering method](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=21)

##### Default PGA gain

The published S3-AI bring-up firmware for production revision **1.2611.104** writes **0x5555** to the ATM90E36A's **MMode1 register (0x34)**. This sets all four current channels to **2× analogue PGA** and **2× digital PGA**. The analogue gain determines the ADC input voltage limit. [Bring-up firmware setting](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/25e184abff24db21eecc64bf56d55f4e70b5af52/Code/PlatformIO/IPEM%20S3-AI%20ESP32-S3%20Bring%20Up%20Test/include/BoardConfig.h#L11-L21) · [Microchip gain register definition](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=22)

##### Estimated ADC clipping point

With the default **2× analogue PGA**, a **100 A / 1 V** clamp is expected to reach the ADC input limit at **about 36 A RMS**. The calculation divides the ADC limit of **360 mV RMS differential** by the clamp sensitivity of **10 mV/A**. It assumes a 50/60 Hz sine wave and approximately unity transfer through the traced analogue path at mains frequency.

| Analogue PGA gain | ADC differential limit | Estimated primary current at the ADC limit |
| --- | --- | --- |
| 1× | 720 mV RMS | 72 A RMS |
| **2× (bring-up firmware default)** | **360 mV RMS** | **36 A RMS** |
| 4× | 180 mV RMS | 18 A RMS |

A 20 A sine-wave load gives about **200 mV RMS** at the clamp and has headroom at 2× under these assumptions. Allow for clamp tolerance and waveform peaks. The clipping point is an estimate and has yet to be measured on the production board. [ATM90E36A electrical specifications](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=73)

##### Bench test on production revision 1.2611.104

1. **Set up one channel.** With the board powered off, select the Rogowski jumper position. Boot the standard bring-up firmware in CT processing mode and verify that **MMode1 (0x34)** reads **0x5555**. Use an isolated low-voltage bench setup.
2. **Sweep the input.** Disconnect the clamp from the channel. Apply a floating, zero-offset **50 or 60 Hz sine wave** from an isolated generator across the two CT terminals. Start at **100 mV RMS**, measured across the connected input. Increase in small steps, around **5–10 mV RMS** near **360 mV RMS**. Use an isolated differential probe or floating meter so neither input lead is grounded by the instrument.
3. **Record the limit.** Observe the raw ADC waveform if available. Record the highest terminal voltage with clean peaks and the first voltage where the peaks flatten. If only RMS readings are available, compare the reported current against the measured input voltage and record where it first departs from the low-level linear trend. Treat that result as an estimate, since a reporting limit can also cause flattening. Log the board revision, channel, frequency and gain readback.
4. **Convert the result to primary current.** Multiply the measured input limit in volts RMS by **100 A/V** for a 100 A / 1 V clamp or **60 A/V** for a 60 A / 1 V clamp. To verify the complete sensor chain, repeat with the clamp connected around a conductor driven by an isolated low-voltage AC current source. With multiple passes in the same direction, multiply the measured loop current by the number of passes to obtain the equivalent single-pass primary current.

| Voltage-output clamp | Nominal sensitivity | Output at 10 A RMS | Estimated limit if clipping starts at 360 mV RMS at the terminals |
| --- | --- | --- | --- |
| 100 A / 1 V | 10 mV/A | 100 mV RMS | 36 A RMS |
| 60 A / 1 V | 16.7 mV/A | 167 mV RMS | 21.6 A RMS |

The **60 A / 1 V** clamp gives about **67% more signal** at the same low current. It reaches the ADC limit at a lower primary current. Use the measured limit to set the range and leave headroom for peaks. [ATM90E36A ADC input limits](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=73)

##### Measuring up to 100 A

At 100 A the clamp delivers 1 V RMS. To measure its full range, use a verified high-impedance attenuator or voltage interface that keeps the signal at the ADC within the selected gain range, with headroom. Calibrate the assembled channel against a reference meter.

#### High-current CT clamps (100–500 A)

For the standard IPEM S3-AI CT input with its onboard burden, choose a **current-output CT rated for 50 mA RMS at its rated primary current**. The YHDC SCT-013-000 (100 A / 50 mA) is the reference example. For higher primary currents, use the same secondary rating and calibrate each channel for the fitted CT. [S3-AI CT input documentation](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor#ct-clamps-and-rogowski-current-transformer)

| Nominal primary span (A RMS) | CT rating (primary / secondary) | Current ratio (primary:secondary) | Turns ratio (primary:secondary) |
| --- | --- | --- | --- |
| 0–100 A | 100 A / 50 mA | 2,000:1 | 1:2,000 |
| 0–200 A | 200 A / 50 mA | 4,000:1 | 1:4,000 |
| 0–300 A | 300 A / 50 mA | 6,000:1 | 1:6,000 |
| 0–400 A | 400 A / 50 mA | 8,000:1 | 1:8,000 |
| 0–500 A | 500 A / 50 mA | 10,000:1 | 1:10,000 |

##### Current and turns ratios

The ratios assume one pass of the primary conductor through the CT. Each row maps its nominal primary span to **0–50 mA RMS** at the S3-AI input. For example, a 400 A / 50 mA CT delivers about 25 mA at 200 A. Use 50 mA as the design target for the maximum expected measurement current.

##### Accuracy and burden

Choose the lowest primary rating that covers the maximum expected current.

Check the CT datasheet for its specified accuracy range, frequency and permitted burden, including the board burden and lead resistance.

The spans in the table are nominal. The lowest usable current depends on the CT, meter and calibration, and a higher primary rating produces less signal at low loads. Allow for peaks and verify that the meter input stays within range for the expected waveform.

##### Using a 5 A secondary

A **400 A / 5 A** CT requires an interposing metering CT or a suitable 5 A interface. A **5 A / 50 mA** interposing CT gives an overall 400 A / 50 mA rating. Verify the burden seen by both CTs and calibrate the complete assembly.

Keep a 5 A secondary connected to its rated burden or shorted via a CT shorting block whenever primary current can flow. [CT secondary and shorting guidance](https://www.se.com/us/en/faqs/FA125574/)

#### Cables

CT Clamps cable is typically around 1M in length.

Current can travel over long cables, which means you can safely extend the CT Cable up to around 100 metres.

The ideal cable, if available, is twisted pairs, as you would find in standard networking CAT5e cable.  You can even use one pair for each CT clamp.  Thus a single CAT5e cable with it's four twisted pairs, allows you to connect four CT clamps.

If you are able to use CAT5e Screened, this would also help keep away any stray electrical  (electromagnetic), noise.  It also helps to stop the cables acting like long antennas.

### CT (Current Transformer) - Home and Office

This typically is by using a CT (Current Transformer), Current Clamp which can measure up to around 100A.   This normally is a split core, such as using the popular YHDC SCT-013 100A-50mA.

Clip on Current Transformers are non-invasive current sensing and are suitable for whole-house, multi-circuit, or solar monitoring.

![YHDC SCT-013 100A-50mA](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/YHDC%20SCT-013%20100A-50mA.JPG)

The YHDC CT Clamps are available in a number of current ranges. although the 100A-50mA works well in most installations.

Example Installation using YHDC SCT-013 100A-50mA.

[Datasheet](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/SCT013-000-100A-50mA.pdf)

![IPEM S3-AI with YHDC SCT-013 100A-50mA](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20S3-A%20Clamp%20connected%20to%20Consumer%20Unit%20Tails.jpg)

Other CT Clamps are available.  It is important to get the right range Current v Voltage output.

## ATM90E36A firmware example values

### 100 A / 50 mA CT calibration defaults

The production **1.2611.104** bring-up project uses the YHDC SCT-013-000 **100 A / 50 mA** current-output clamp as its CT calibration reference. These are the example values in `include/BoardConfig.h`.

| Setting | 100 A / 50 mA reference value |
| --- | --- |
| `LineFreq` → `MMode0` | `389` (`0x0185`), 50 Hz, with the integrator disabled |
| `PGAGain` → `MMode1` | `0x5555`, 2× analogue PGA for each ADC channel and 2× digital PGA for the current channels |
| `CurrentGainCT1`, `CurrentGainCT2`, `CurrentGainCT3`, `CurrentGainCTN` | `33500` each |
| `VoltageGain1`, `VoltageGain2`, `VoltageGain3` | `20200` each |
| Fixture options | `ATM_SINGLE_PHASE = true`, `ATM_SPLIT_PHASE = false` |

[Bring-up firmware example](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/25e184abff24db21eecc64bf56d55f4e70b5af52/Code/PlatformIO/IPEM%20S3-AI%20ESP32-S3%20Bring%20Up%20Test/include/BoardConfig.h#L11-L24)

Use the standard CT jumper position with the onboard burden for this clamp. The current calibration values scale the RMS readings. The analogue PGA controls ADC headroom.

### Comparing analogue PGA settings

These example `PGAGain` values change the analogue PGA on all four current channels. They keep the voltage-channel analogue gain and current digital gain at 2×. For a CT1-only test, use `0x5554` for 1× or `0x5556` for 4× and leave the other channels at 2×.

| `PGAGain` | Current analogue gain | ADC limit | 100 A / 1 V estimated ceiling | 60 A / 1 V estimated ceiling |
| --- | --- | --- | --- | --- |
| `0x5500` | 1× | 720 mV RMS | 72 A RMS | 43.2 A RMS |
| `0x5555` (as used) | 2× | 360 mV RMS | 36 A RMS | 21.6 A RMS |
| `0x55AA` | 4× | 180 mV RMS | 18 A RMS | 10.8 A RMS |

These are **analogue ADC ceilings**, assuming a sine wave and approximately unity transfer from the clamp terminals. Check the actual limit with the bench test and leave headroom. At 4×, a 60 A / 1 V clamp is already close to the estimated ceiling at 10 A. At 2×, it gives about 167 mV RMS at 10 A and has more headroom. Neither 1 V clamp can use its full nameplate range on a unity-transfer path at any of these gains.

For comparison, a **50 mA current-output CT** develops **240 mV RMS** at rated primary current across the **4.8 Ω burden** on the traced schematic. That fits within the 2× ADC limit. At 4× the estimated ADC ceiling is **37.5 mA secondary**, or **75% of rated primary current** for any of the 50 mA CTs. This estimate assumes the same burden is fitted and the CT remains linear. [Microchip gain register definition](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=22) · [ADC input limits](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=73)

### Adjusting the reported current

After choosing a PGA setting, calibrate the fitted clamp below clipping. Use `new CurrentGain = old CurrentGain × reference current / reported current`. For example, if a 10.0 A reference reads 12.0 A with the default `33500`, try **27917** for that channel and check again at several points.

For an ideal change from a 100 A / 1 V clamp to a 60 A / 1 V clamp at the same PGA, the signal increases by **100/60**. If `33500` was already calibrated for the 100 A clamp, **20100** is a starting estimate for the 60 A clamp. Use the measured reference to set the final value. [Microchip RMS gain calibration](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=24)

### Gain limits and register values

| Control | Supported values | S3-AI reference setting |
| --- | --- | --- |
| Analogue PGA per ADC channel | **1× minimum**, 2×, **4× maximum** (field codes 00, 01, 10) | 2× |
| Digital PGA for all four current channels | **1× minimum**, 2×, 4×, **8× maximum** (field codes 00, 01, 10, 11) | 2× |
| Current RMS calibration (`IgainA/B/C/N`) | Firmware fields are unsigned 16-bit, **0–65,535** (`0x0000–0xFFFF`) | 33,500 (`0x82DC`) per channel. IC power-on value is 30,000 (`0x7530`). |

At 1×, 2× and 4× analogue PGA, the ADC differential input ceilings are **720, 360 and 180 mV RMS**, respectively. Digital gain occurs after conversion. It cannot recover analogue headroom. The `Igain` range is the field's numeric capacity. Choose the working value by calibration within the linear range. [ATM90E36A datasheet, configuration and electrical specifications](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=59)

### Checking for saturation and reporting limits

If the reported current stops tracking the reference during a sweep, check for CT saturation, ADC clipping and the current register limit. A distorted clamp waveform can indicate saturation. A reading that flattens or wraps while the ADC waveform stays clean can indicate a reporting limit.

A **100 A / 50 mA** clamp produces about **240 mV RMS** at rated current across the traced **4.8 Ω** burden. For a sine wave, this is below the **360 mV RMS** differential ADC ceiling at 2× analogue gain. The default `MMode1 = 0x5555` also enables 2× digital gain. Confirm the fitted burden and check the waveform on the production board.

#### Check the meter register first

The bring-up driver reads the unsigned **16-bit `Irms`** word and divides by **1000**. The resulting unscaled reading can represent only **0–65.535 A**. During a current sweep, log the reference current and raw `Irms` word. A word that reaches **`0xFFFF`** or rolls over while the ADC waveform remains clean indicates a reporting-range issue. The physical current at that point depends on calibration and may differ from 65.535 A. [Bring-up current readout](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/25e184abff24db21eecc64bf56d55f4e70b5af52/Code/PlatformIO/IPEM%20S3-AI%20ESP32-S3%20Bring%20Up%20Test/src/ATM90E36A.cpp#L247-L269) · [ATM90E36A measurement range and scaling guidance](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=76)

#### Configure and verify a 0–100 A reporting range

1. **Scale the current register during calibration.** Calibrate the channel to report **half the reference current** internally. At 100 A the register should then read about **50.000 A** (`50000` counts). Multiply the register-derived current by **2** in the application. For a channel already calibrated to read correctly at a lower current, start with half its existing `CurrentGainCT*` value. For example, **33500 → 16750** is a starting value only if 33500 was correct for that channel and clamp.
2. **Check for a signal limit separately.** If the readings still depart from the reference before 100 A, compare **`0x5555`** with **`0x1555`**. The latter keeps the analogue PGA at 2× and reduces the shared current digital PGA to 1×. Recalibrate after changing gain. If the ADC waveform itself clips, check the signal at the ADC input and try **`0x1500`** for 1× current analogue and digital gain while retaining the 2× voltage analogue gain.
3. **Verify the full span.** Use the isolated current-loop method described above and compare readings at several points through **100 A equivalent primary current**. Check the raw register and waveform throughout the sweep, including at rated current. If the clamp signal distorts before the ADC clips, check the CT's burden, accuracy specification and fit around the conductor. Verify power and energy separately if the application uses them, since those registers have their own scaling and range.

#### Firmware example for 0–100 A on CT1

This example uses a **100 A / 50 mA current-output clamp on CT1** with the jumper in the **standard CT position** so the onboard burden is in circuit. It keeps the bring-up project's **`PGAGain = 0x5555`**. The ATM90E36A reports half the primary current internally, and the application converts that reading back to primary amperes.

##### 1. Set the CT1 gain and scale in BoardConfig.h

Replace the existing `CurrentGainCT1` declaration and add `CurrentScaleCT1` next to it. This example assumes the original `33500` was calibrated for this clamp and channel. If your calibrated value differs, start with half that value.

```cpp
constexpr uint16_t CurrentGainCT1 = 16750;  // Starting value: 33500 / 2
constexpr double CurrentScaleCT1 = 2.0;    // Convert the CT1 readout to primary amperes
```

The existing `meter.begin(...)` call already passes `CurrentGainCT1` to the driver. Keep the other channel gains as configured unless you apply and calibrate the same scaling on those channels.

##### 2. Apply the scale in both current readouts in main.cpp

In `testMeter()`, replace the CT1 assignment used for the serial readout.

```cpp
const double ct1 = meter.GetLineCurrentCT1() * CurrentScaleCT1;
```

In the display code, replace the `current[]` initializer. CT1 is the first entry.

```cpp
const double current[] = {
    meter.GetLineCurrentCT1() * CurrentScaleCT1,
    meter.GetLineCurrentCT2(),
    meter.GetLineCurrentCT3(),
};
```

Apply the factor once at any additional application readout that needs CT1 primary amperes. The driver getter still exposes the register-derived value for comparison during calibration. Use separate calibration for power and energy measurements.

##### 3. Calibrate and verify the range

With an isolated current-loop fixture and reference meter, apply a known current well inside the linear range. For example, at **20.0 A equivalent primary current**, the getter should read **10.0 A** and the scaled readout should read **20.0 A**.

If the scaled readout differs, use `new CurrentGainCT1 = old CurrentGainCT1 × reference amps / scaled displayed amps`, rounded to the nearest integer. Rebuild and verify the zero reading and several points through **100 A equivalent primary current**.

| Reference primary current | Target `Irms` register | Driver getter | Scaled readout |
| --- | --- | --- | --- |
| 20 A | 10,000 counts | 10.000 A | 20.000 A |
| 100 A | 50,000 counts | 50.000 A | 100.000 A |

At 100 A the expected register value is **50,000**, below the **65,535** count ceiling. This scaling addresses register range. If the clamp or ADC waveform clips first, resolve that signal limit before treating 100 A as usable. [Microchip measurement range and scaling guidance](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=76)

##### Build and bench-test in PlatformIO

1. Open **Code/PlatformIO/IPEM S3-AI ESP32-S3 Bring Up Test** in PlatformIO. Use the folder containing `platformio.ini`.
2. Apply the `include/BoardConfig.h` and `src/main.cpp` edits above. Start with **16750** on CT1 if using half of the **33500** fixture setting, then calibrate against the reference meter.
3. From the project directory in a PlatformIO terminal, build the **esp32s3** environment.

   ```sh
   pio run -e esp32s3
   ```

   PlatformIO writes the application image to `.pio/build/esp32s3/firmware.bin`.

4. Connect the intended S3-AI bench board over USB. When ready to flash it, run the upload target, then open the serial monitor at **115200 baud**.

   ```sh
   pio run -e esp32s3 -t upload
   pio device monitor -b 115200
   ```

5. With power off while configuring the input, select the **standard CT jumper position** and connect the **100 A / 50 mA** clamp to CT1. Use an isolated AC current-loop fixture and a reference meter. Compare CT1 at zero, a low calibration point, and several points up to 100 A equivalent primary current. For example, ten same-direction conductor passes carrying **10 A RMS** give **100 A equivalent**. Keep the return conductor outside the clamp.
6. Record the reference current and the scaled CT1 serial reading at each point. Bring Up Test prints the serial reading during startup, so restart the fixture at each steady test point to capture it. A calibrated **100 A** test should give about **100 A** on the readout and **50,000 counts** in `IrmsA`. If the reading stops tracking or the waveform flattens first, record that limit and use the checks above before accepting the range.

##### ATM90E36A register cross-reference

| Register | Address | Role in this example |
| --- | --- | --- |
| `MMode1` | `0x34` | Holds `PGAGain = 0x5555`, which selects the default 2× analogue and 2× current digital PGA. |
| `IgainA` | `0x62` | Receives `CurrentGainCT1` for CT1 on phase A. |
| `IrmsA` (`IRMSCT1` in the driver) | `0xDD` | The upper RMS word read by `GetLineCurrentCT1()`. The driver divides the word by 1000 before the application applies the 2× scale. |

The [ATM90E36A Registers wiki page](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-Registers) links to the full register spreadsheet and PDF.

For raw coils and their firmware configuration, see [AC Current and Power - Rogowski Coils](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils).
