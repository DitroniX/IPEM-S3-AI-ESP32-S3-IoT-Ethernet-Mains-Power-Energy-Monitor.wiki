All IPEM and EPEM boards follow a common electrical build standard for their measurement interfaces. Boards fitted with the **ATM90E36A** use the same ATM90E36A register map, so the gain and calibration examples on this page apply across those models. For boards fitted with a different ATM metering IC, use that chip’s register map. [ATM90E36A Registers](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-Registers)

For sensor selection, jumper wiring, and the Atmel reference checks, see [AC Current and Power - CT Clamps](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) and [AC Current and Power - Rogowski Coils](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils).

## 100 A / 50 mA CT calibration defaults

The YHDC SCT-013-000 **100 A / 50 mA current-output clamp** is the **standard calibration reference for all IPEM and EPEM boards**. The table gives the ATM90E36A reference settings as implemented in `include/BoardConfig.h` for the IPEM S3-AI production **1.2611.104** bring-up fixture. Use these values as the starting point for that reference setup and verify the final gain against a known current on each fitted channel.

<table width="100%">
  <thead>
    <tr>
      <th width="430">Setting</th>
      <th width="570">ATM90E36A standard 100 A / 50 mA reference</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>LineFreq</code> → <code>MMode0</code></td>
      <td><code>389</code> (<code>0x0185</code>), 50 Hz, with the integrator disabled</td>
    </tr>
    <tr>
      <td><code>PGAGain</code> → <code>MMode1</code></td>
      <td><code>0x5555</code>, 2&#215; analogue PGA for each ADC channel and 2&#215; digital PGA for the current channels</td>
    </tr>
    <tr>
      <td><code>CurrentGainCT1</code>, <code>CurrentGainCT2</code>, <code>CurrentGainCT3</code>, <code>CurrentGainCTN</code></td>
      <td>33,500 (<code>0x82DC</code>) each</td>
    </tr>
    <tr>
      <td><code>VoltageGain1</code>, <code>VoltageGain2</code>, <code>VoltageGain3</code></td>
      <td><code>20200</code> each</td>
    </tr>
    <tr>
      <td>Fixture options</td>
      <td><code>ATM_SINGLE_PHASE = true</code>, <code>ATM_SPLIT_PHASE = false</code></td>
    </tr>
  </tbody>
</table>

[Bring-up firmware example](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/25e184abff24db21eecc64bf56d55f4e70b5af52/Code/PlatformIO/IPEM%20S3-AI%20ESP32-S3%20Bring%20Up%20Test/include/BoardConfig.h#L11-L24)

Use the standard CT jumper position with the onboard burden for this clamp. The current calibration values scale the RMS readings. The analogue PGA controls ADC headroom.

### 100 A / 50 mA reference and full-range readout

Use the same **YHDC SCT-013-000 (100 A / 50 mA)** on CT1 in standard CT mode. The first row is the published Bring Up Test fixture default. Choose one of the range-specific rows for bench testing.

<table width="100%">
  <thead>
    <tr>
      <th width="255">CT1 range or setup</th>
      <th width="165"><code>PGAGain</code></th>
      <th width="200"><code>CurrentGainCT1</code></th>
      <th width="180"><code>CurrentScaleCT1</code></th>
      <th width="200">Target <code>IrmsA</code> at range top</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Bring Up Test default</td><td><code>0x5555</code></td><td>33,500 (<code>0x82DC</code>)</td><td>1.0</td><td>Reportable limit: 65,535 counts (65.535 A)</td>
    </tr>
    <tr>
      <td>0–100 A</td><td><code>0x5555</code></td><td>16,750 (<code>0x416E</code>)</td><td>2.0</td><td>50,000 counts at 100 A</td>
    </tr>
    <tr>
      <td>0–50 A</td><td><code>0x5556</code></td><td>16,750 (<code>0x416E</code>)</td><td>1.0</td><td>50,000 counts at 50 A</td>
    </tr>
    <tr>
      <td>0–20 A</td><td><code>0x5556</code></td><td>41,875 (<code>0xA393</code>)</td><td>0.4</td><td>50,000 counts at 20 A</td>
    </tr>
  </tbody>
</table>

The range-specific gains are starting values. For the exact edits and bench targets, see [0–100 A on CT1](#firmware-example-for-0100-a-on-ct1) and [50 A and 20 A on CT1](#boardconfigh-and-readout-changes-for-50-a-and-20-a).

### Why use a 2× display multiplier?

With **1× display scaling** and calibration to actual primary amps, 100 A would require **100,000 counts** at the bring-up driver's scale of **1,000 counts per amp**. The unsigned 16-bit RMS word can hold only **65,535 counts**, so the unscaled readout tops out at **65.535 A**.

Halving the calibrated `Igain` maps 100 A to **50,000 counts**. The application doubles the driver's **50.000 A** reading to display **100.000 A**. A 2× multiplier is a convenient choice that leaves **15,535 counts of register headroom** at 100 A. The readout step becomes **2 mA per count** of the upper RMS word. The clamp, burden, and analogue PGA still determine the actual signal range and need bench verification. [ATM90E36A measurement range and scaling guidance](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=76)

Use **16,750** as the starting value if **33,500** was calibrated for the fitted clamp. If your calibrated value differs, start with half of that value and verify the readout against a reference meter. See [the CT1 implementation and bench test](#firmware-example-for-0100-a-on-ct1).

### 1× vs 2× display scaling

Both examples keep **`MMode1 = 0x5555`**, so the **analogue PGA stays at 2×** and the current digital PGA stays at 2×. Only the current RMS calibration value and application multiplier change.

<table width="100%">
  <thead>
    <tr>
      <th width="155">Display multiplier</th>
      <th width="245"><code>Igain</code> for the reference clamp</th>
      <th width="155">Analogue PGA</th>
      <th width="245">Maximum reportable current</th>
      <th width="200">Readout resolution</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1×</td>
      <td>33,500 (<code>0x82DC</code>) fixture default</td>
      <td>2×</td>
      <td>65.535 A</td>
      <td>1 mA/count</td>
    </tr>
    <tr>
      <td>2×</td>
      <td>16,750 (<code>0x416E</code>) starting value</td>
      <td>2×</td>
      <td>131.070 A</td>
      <td>2 mA/count</td>
    </tr>
  </tbody>
</table>

The maximum reportable current is the largest value the application can display from the **65,535-count upper RMS word**. The **131.070 A** figure is a register limit. The reference clamp is rated for **100 A**, and the bench test verifies that the clamp and ADC remain linear through that range. Readout resolution is the display step per register count. Measurement accuracy depends on the fitted clamp and calibration.

## Comparing analogue PGA settings

These example `PGAGain` values change the analogue PGA on all four current channels. They keep the voltage-channel analogue gain and current digital gain at 2×. For a CT1-only test, use `0x5554` for 1× or `0x5556` for 4× and leave the other channels at 2×.

<table width="100%">
  <thead>
    <tr>
      <th width="160"><code>PGAGain</code></th>
      <th width="210">Current analogue gain</th>
      <th width="150">ADC limit</th>
      <th width="240">100 A / 1 V estimated ceiling</th>
      <th width="240">60 A / 1 V estimated ceiling</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>0x5500</code></td>
      <td>1&#215;</td>
      <td>720 mV RMS</td>
      <td>72 A RMS</td>
      <td>43.2 A RMS</td>
    </tr>
    <tr>
      <td><code>0x5555</code> (as used)</td>
      <td>2&#215;</td>
      <td>360 mV RMS</td>
      <td>36 A RMS</td>
      <td>21.6 A RMS</td>
    </tr>
    <tr>
      <td><code>0x55AA</code></td>
      <td>4&#215;</td>
      <td>180 mV RMS</td>
      <td>18 A RMS</td>
      <td>10.8 A RMS</td>
    </tr>
  </tbody>
</table>

These are **analogue ADC ceilings**, assuming a sine wave and approximately unity transfer from the clamp terminals. Check the actual limit with the [voltage-output clamp bench test](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps#bench-test-on-production-revision-12611104) and leave headroom. At 4×, a 60 A / 1 V clamp is already close to the estimated ceiling at 10 A. At 2×, it gives about 167 mV RMS at 10 A and has more headroom. Neither 1 V clamp can use its full nameplate range on a unity-transfer path at any of these gains.

For comparison, a **50 mA current-output CT** develops **240 mV RMS** at rated primary current across the **4.8 Ω burden** on the traced schematic. That fits within the 2× ADC limit. At 4× the estimated ADC ceiling is **37.5 mA secondary**, or **75% of rated primary current** for any of the 50 mA CTs. This estimate assumes the same burden is fitted and the CT remains linear. [Microchip gain register definition](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=22) · [ADC input limits](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=73)

## High-current CT clamps (100–500 A)

Use a **50 mA current-output CT** rated for the expected primary current. Each row below uses a different CT primary rating with the same 50 mA secondary rating. In standard CT mode, **50 mA RMS** produces about **240 mV RMS** across the **4.8 Ω burden** on the reviewed input circuit.

Use **2× analogue PGA** and calibrate first with the standard reference CT. The estimates below assume **33,500 (0x82DC)** was calibrated with the **100 A / 50 mA** reference on the same channel, with the same burden and gain settings. The ATM90E36A example uses `MMode1 = 0x5555` for 2× analogue gain and 2× current digital gain.

<table width="100%">
  <thead><tr><th width="130">Primary range</th><th width="155">CT rating</th><th width="160">Current ratio</th><th width="195">Starting <code>IgainA</code></th><th width="160">Display multiplier</th><th width="200">Target <code>IrmsA</code> at rated current</th></tr></thead>
  <tbody>
    <tr><td>0–100 A</td><td>100 A / 50 mA</td><td>2,000:1</td><td>16,750 (<code>0x416E</code>)</td><td>2×</td><td>50,000</td></tr>
    <tr><td>0–200 A</td><td>200 A / 50 mA</td><td>4,000:1</td><td>16,750 (<code>0x416E</code>)</td><td>4×</td><td>50,000</td></tr>
    <tr><td>0–300 A</td><td>300 A / 50 mA</td><td>6,000:1</td><td>16,750 (<code>0x416E</code>)</td><td>6×</td><td>50,000</td></tr>
    <tr><td>0–400 A</td><td>400 A / 50 mA</td><td>8,000:1</td><td>16,750 (<code>0x416E</code>)</td><td>8×</td><td>50,000</td></tr>
    <tr><td>0–500 A</td><td>500 A / 50 mA</td><td>10,000:1</td><td>16,750 (<code>0x416E</code>)</td><td>10×</td><td>50,000</td></tr>
  </tbody>
</table>

The table targets **50,000 counts** (50.000 A in the register-derived driver reading) at the top of each range. Apply the multiplier once in the current readout. For example, a **400 A / 50 mA** CT at **200 A** supplies **25 mA**, targets **25,000 counts**, and displays **200 A** after multiplying **25.000 by 8**.

If your calibrated 100 A / 50 mA reference coefficient differs, start with **half that coefficient** for these 50 mA examples. Verify several points against a reference meter. The display scaling provides register headroom. Verify CT and ADC linearity separately, and calibrate power and energy for the sensor and range in use. [High-current clamp selection](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps#high-current-ct-clamps-100500-a)

## Measuring low currents with the 100 A / 50 mA clamp

### Choose a primary current range

The first row is the **published Bring Up Test default** from `BoardConfig.h`. The **0–100 A** row is a separate configuration for full-range readout.

Use the same **YHDC SCT-013-000 (100 A / 50 mA)** on CT1 with one primary pass and the standard CT jumper position. The three range-specific examples target **50,000 counts** in `IrmsA` (`0xDD`) at the top of the selected range. This leaves headroom below the **65,535-count** register limit. Each `IgainA` value is a starting estimate based on **33,500 (`0x82DC`)** already being calibrated at the default 2× analogue PGA.

<table width="100%">
  <thead>
    <tr>
      <th width="135">Primary range</th>
      <th width="180">CT output at range top</th>
      <th width="190"><code>MMode1</code> (<code>0x34</code>)</th>
      <th width="175">Starting <code>IgainA</code> (<code>0x62</code>)</th>
      <th width="140">Display multiplier</th>
      <th width="180">Display at 50,000 counts</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Bring Up Test default</strong><br>Fixture reference</td>
      <td>50 mA RMS at the clamp rating<br>240 mV RMS across burden</td>
      <td><code>0x5555</code><br>CT1 PGA 2×</td>
      <td>33,500<br><code>0x82DC</code></td>
      <td>1×</td>
      <td>50.000 A<br>Reportable limit: 65.535 A</td>
    </tr>
    <tr>
      <td><strong>0–100 A</strong></td>
      <td>50 mA RMS<br>240 mV RMS across burden</td>
      <td><code>0x5555</code><br>CT1 PGA 2×</td>
      <td>16,750<br><code>0x416E</code></td>
      <td>2×</td>
      <td>100.000 A</td>
    </tr>
    <tr>
      <td><strong>0–50 A</strong></td>
      <td>25 mA RMS<br>120 mV RMS across burden</td>
      <td><code>0x5556</code><br>CT1 PGA 4×</td>
      <td>16,750<br><code>0x416E</code></td>
      <td>1×</td>
      <td>50.000 A</td>
    </tr>
    <tr>
      <td><strong>0–20 A</strong></td>
      <td>10 mA RMS<br>48 mV RMS across burden</td>
      <td><code>0x5556</code><br>CT1 PGA 4×</td>
      <td>41,875<br><code>0xA393</code></td>
      <td>0.4×</td>
      <td>20.000 A</td>
    </tr>
  </tbody>
</table>

### What full scale means here

The driver divides the register count by 1,000. The application then multiplies that reading by the selected factor. For the **0–20 A** setting, **50,000 counts → 50.000 A from the driver × 0.4 → 20.000 A displayed**. The same upper register word reaches its reporting limit at **26.214 A displayed**. Choose this setting only if it covers the expected loads with headroom.

**Register span and ADC span are different.** The **0–100 A** example uses **240 of 360 mV RMS** at 2× analogue gain. The **0–50 A** example uses **120 of 180 mV RMS** at 4×. Both use about **67%** of the ADC input span. The **0–20 A** example uses **48 of 180 mV RMS**, about **27%**, even though the register still reaches 50,000 counts. Changing `IgainA` or the display multiplier cannot increase the clamp signal or improve its low-current accuracy by itself.

For a simpler **0–20 A or 0–50 A** setup, keep **`MMode1 = 0x5555`**, start with **33,500 (`0x82DC`)**, and use **1× display scaling**. Choose the range-specific examples when you want to use more of the register span, then verify zero, low-current accuracy and headroom at the largest expected load. The 4× examples change only CT1's analogue PGA. The shared digital PGA stays at **2×**. [ATM90E36A gain fields](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=59) · [ADC input limits](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=73)

### Example for a 0–20 A circuit

With one primary pass and the **4.8 Ω** S3-AI burden, the clamp supplies **0.5 mA secondary per primary amp**, or **2.4 mV RMS per amp** across the burden. The `IrmsA` targets below are for the simpler default setup with 1× display scaling. They show the expected counts at each current after calibration in primary amps.

<table width="100%">
  <thead><tr><th width="230">Primary current</th><th width="235">CT secondary</th><th width="260">Voltage across burden</th><th width="275">Target <code>IrmsA</code> (<code>0xDD</code>)</th></tr></thead>
  <tbody>
    <tr><td>1 A</td><td>0.5 mA RMS</td><td>2.4 mV RMS</td><td>1,000 counts</td></tr>
    <tr><td>5 A</td><td>2.5 mA RMS</td><td>12 mV RMS</td><td>5,000 counts</td></tr>
    <tr><td>10 A</td><td>5 mA RMS</td><td>24 mV RMS</td><td>10,000 counts</td></tr>
    <tr><td>20 A</td><td>10 mA RMS</td><td>48 mV RMS</td><td>20,000 counts</td></tr>
  </tbody>
</table>

You can set **20 A as full scale on a display or chart**. Electrically, 20 A produces about **48 mV RMS**, around **27%** of the 180 mV RMS ADC input limit at the highest analogue PGA setting. Raising the PGA from 2× to 4× uses twice as much of the ADC range at the same current. Changing `Igain` or the display scale alone does not increase the signal at the ADC.

If you need a larger signal at low loads, a **20 A / 50 mA CT** produces five times the signal at the same primary current. With the existing clamp on an **isolated bench loop**, five same-direction passes carrying 4 A produce 20 A equivalent primary current. With multiple passes, account for the effective turns ratio during calibration and leave headroom for peaks. Verify accuracy at the lowest current you need. A register count alone does not establish the smallest current the clamp and board can measure accurately. [ATM90E36A ADC input limits](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=73)

### BoardConfig.h and readout changes for 50 A and 20 A

Use the **same 100 A / 50 mA clamp on CT1**, one primary pass for normal use, and the standard CT jumper position. Apply **one** of the following configurations in the PlatformIO **Bring Up Test** project. These starting gains assume the original **33,500 (`0x82DC`)** at `0x5555` was calibrated for the fitted clamp.

#### 0–50 A configuration

In `include/BoardConfig.h`, replace the existing `PGAGain` and `CurrentGainCT1` declarations. Add `CurrentScaleCT1` next to the CT1 gain, or replace its value if you already added it for the 100 A example.

```cpp
constexpr uint16_t PGAGain = 0x5556;        // CT1 analogue PGA 4×
constexpr uint16_t CurrentGainCT1 = 0x416E; // 16,750 starting gain
constexpr double CurrentScaleCT1 = 1.0;
```

#### 0–20 A configuration

Make the same replacements with the 20 A values.

```cpp
constexpr uint16_t PGAGain = 0x5556;        // CT1 analogue PGA 4×
constexpr uint16_t CurrentGainCT1 = 0xA393; // 41,875 starting gain
constexpr double CurrentScaleCT1 = 0.4;
```

In both configurations, `0x5556` changes only the CT1 analogue PGA from 2× to 4× relative to `0x5555`. The shared current digital PGA stays at 2×. Keep the other channel gains as configured. The existing `meter.begin(...)` call passes the gain settings to the driver.

#### Apply the selected multiplier to both readouts

In `src/main.cpp`, replace the CT1 assignment in `testMeter()` and the `current[]` initializer in the display code with the following. If you already applied these changes for the 100 A example, only the constants in `BoardConfig.h` need changing.

```cpp
// In testMeter(), for the serial output:
const double ct1 = meter.GetLineCurrentCT1() * CurrentScaleCT1;

// In the display code:
const double current[] = {
    meter.GetLineCurrentCT1() * CurrentScaleCT1,
    meter.GetLineCurrentCT2(),
    meter.GetLineCurrentCT3(),
};
```

`GetLineCurrentCT1()` divides the `IrmsA` register count by 1,000. Apply `CurrentScaleCT1` once to that result. On the 20 A configuration, **50,000 counts → 50.000 from the driver → 20.000 A displayed**.

#### Bench test and expected readings

Build and upload each configuration separately using the [PlatformIO build and bench steps](#build-and-bench-test-in-platformio). With an isolated low-voltage AC current loop and a reference meter, check zero, **10 A equivalent**, and the selected range endpoint. With five same-direction passes through the clamp, **2 A RMS** in the loop gives **10 A equivalent**. Use **10 A RMS** for the 50 A endpoint or **4 A RMS** for the 20 A endpoint. Keep the return conductor outside the clamp.

<table width="100%">
  <thead><tr><th width="190">Configuration</th><th width="230">Reference primary current</th><th width="175">Target IrmsA</th><th width="195">Driver reading</th><th width="210">Displayed current</th></tr></thead>
  <tbody>
    <tr><td>0–50 A</td><td>10 A</td><td>10,000 counts</td><td>10.000</td><td>10.000 A</td></tr>
    <tr><td>0–50 A</td><td>50 A</td><td>50,000 counts</td><td>50.000</td><td>50.000 A</td></tr>
    <tr><td>0–20 A</td><td>10 A</td><td>25,000 counts</td><td>25.000</td><td>10.000 A</td></tr>
    <tr><td>0–20 A</td><td>20 A</td><td>50,000 counts</td><td>50.000</td><td>20.000 A</td></tr>
  </tbody>
</table>

If a stable reading differs from the reference below clipping, start with `new CurrentGainCT1 = old CurrentGainCT1 × reference amps / displayed amps`, rounded to the nearest integer. Rebuild and recheck the selected endpoint. The table gives expected results after calibration. Confirm linearity on the bench before treating either range as verified.

## Adjusting the reported current

After choosing a PGA setting, calibrate the fitted clamp below clipping. Use `new CurrentGain = old CurrentGain × reference current / reported current`. For example, if a 10.0 A reference reads 12.0 A with the default `33500`, try **27917** for that channel and check again at several points.

For an ideal change from a 100 A / 1 V clamp to a 60 A / 1 V clamp at the same PGA, the signal increases by **100/60**. If `33500` was already calibrated for the 100 A clamp, **20100** is a starting estimate for the 60 A clamp. Use the measured reference to set the final value. [Microchip RMS gain calibration](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=24)

## Gain limits and register values

<table width="100%">
  <thead>
    <tr>
      <th width="240">Control</th>
      <th width="400">Supported values</th>
      <th width="360">S3-AI reference setting</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Analogue PGA per ADC channel</td>
      <td><strong>1&#215; minimum</strong>, 2&#215;, <strong>4&#215; maximum</strong> (field codes 00, 01, 10)</td>
      <td>2&#215;</td>
    </tr>
    <tr>
      <td>Digital PGA for all four current channels</td>
      <td><strong>1&#215; minimum</strong>, 2&#215;, 4&#215;, <strong>8&#215; maximum</strong> (field codes 00, 01, 10, 11)</td>
      <td>2&#215;</td>
    </tr>
    <tr>
      <td>Current RMS calibration (<code>IgainA/B/C/N</code>)</td>
      <td>Firmware fields are unsigned 16-bit, <strong>0–65,535</strong> (<code>0x0000–0xFFFF</code>)</td>
      <td>33,500 (<code>0x82DC</code>) per channel. IC power-on value is 30,000 (<code>0x7530</code>).</td>
    </tr>
  </tbody>
</table>

At 1×, 2× and 4× analogue PGA, the ADC differential input ceilings are **720, 360 and 180 mV RMS**, respectively. Digital gain occurs after conversion. It cannot recover analogue headroom. The `Igain` range is the field's numeric capacity. Choose the working value by calibration within the linear range. [ATM90E36A datasheet, configuration and electrical specifications](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=59)

## Raw Rogowski coil example

Use the Rogowski jumper position to select the path without the CT burden. For a raw coil, enable the IC integrator using `MMode0.didtEn` (bit 10). Starting with the 50 Hz reference word, setting only that bit changes **`0x0185` to `0x0585`**. This is a register example. Set the other fields to match the wiring and frequency in use.

The ATM90E36A integrator enable is a shared setting. A conventional CT or a coil with an external integrator already delivers a signal proportional to current. Leave the IC integrator off for those signals. Check the signal processing before mixing raw coils and conventional CTs on the same IC.

Start the gain selection from the coil's output sensitivity and the largest expected current, including waveform peaks. Choose the analogue gain with enough headroom, then calibrate the coil against a known current. The CT fixture's `33500` values are a reference for the 100 A / 50 mA test. A Rogowski coil needs its own calibrated values. [ATM90E36A metering method and gain fields](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=58)

## Configure and verify a 0–100 A reporting range

1. **Scale the current register during calibration.** Calibrate the channel to report **half the reference current** internally. At 100 A the register should then read about **50.000 A** (`50000` counts). Multiply the register-derived current by **2** in the application. For a channel already calibrated to read correctly at a lower current, start with half its existing `CurrentGainCT*` value. For example, **33500 → 16750** is a starting value only if 33500 was correct for that channel and clamp.
2. **Check for a signal limit separately.** If the readings still depart from the reference before 100 A, compare **`0x5555`** with **`0x1555`**. The latter keeps the analogue PGA at 2× and reduces the shared current digital PGA to 1×. Recalibrate after changing gain. If the ADC waveform itself clips, check the signal at the ADC input and try **`0x1500`** for 1× current analogue and digital gain while retaining the 2× voltage analogue gain.
3. **Verify the full span.** Use the isolated current-loop method in [Build and bench-test in PlatformIO](#build-and-bench-test-in-platformio) and compare readings at several points through **100 A equivalent primary current**. Check the raw register and waveform throughout the sweep, including at rated current. If the clamp signal distorts before the ADC clips, check the CT's burden, accuracy specification and fit around the conductor. Verify power and energy separately if the application uses them, since those registers have their own scaling and range.

## Firmware example for 0–100 A on CT1

This example uses a **100 A / 50 mA current-output clamp on CT1** with the jumper in the **standard CT position** so the onboard burden is in circuit. It keeps the bring-up project's **`PGAGain = 0x5555`**. The ATM90E36A reports half the primary current internally, and the application converts that reading back to primary amperes.

### 1. Set the CT1 gain and scale in BoardConfig.h

Replace the existing `CurrentGainCT1` declaration and add `CurrentScaleCT1` next to it. This example assumes the original `33500` was calibrated for this clamp and channel. If your calibrated value differs, start with half that value.

```cpp
constexpr uint16_t CurrentGainCT1 = 16750;  // Starting value: 33500 / 2 (0x416E)
constexpr double CurrentScaleCT1 = 2.0;    // Convert the CT1 readout to primary amperes
```

The existing `meter.begin(...)` call already passes `CurrentGainCT1` to the driver. Keep the other channel gains as configured unless you apply and calibrate the same scaling on those channels.

### 2. Apply the scale in both current readouts in main.cpp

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

### 3. Calibrate and verify the range

With an isolated current-loop fixture and reference meter, apply a known current well inside the linear range. For example, at **20.0 A equivalent primary current**, the getter should read **10.0 A** and the scaled readout should read **20.0 A**.

If the scaled readout differs, use `new CurrentGainCT1 = old CurrentGainCT1 × reference amps / scaled displayed amps`, rounded to the nearest integer. Rebuild and verify the zero reading and several points through **100 A equivalent primary current**.

<table width="100%">
  <thead>
    <tr>
      <th width="260">Reference primary current</th>
      <th width="260">Target <code>Irms</code> register</th>
      <th width="240">Driver getter</th>
      <th width="240">Scaled readout</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>20 A</td>
      <td>10,000 counts</td>
      <td>10.000 A</td>
      <td>20.000 A</td>
    </tr>
    <tr>
      <td>100 A</td>
      <td>50,000 counts</td>
      <td>50.000 A</td>
      <td>100.000 A</td>
    </tr>
  </tbody>
</table>

At 100 A the expected register value is **50,000**, below the **65,535** count ceiling. This scaling addresses register range. If the clamp or ADC waveform clips first, resolve that signal limit before treating 100 A as usable. [Microchip measurement range and scaling guidance](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=76)

### Build and bench-test in PlatformIO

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

### ATM90E36A register cross-reference

<table width="100%">
  <thead>
    <tr>
      <th width="220">Register</th>
      <th width="150">Address</th>
      <th width="630">Role in this example</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>MMode1</code></td>
      <td><code>0x34</code></td>
      <td>Holds <code>PGAGain = 0x5555</code>, which selects the default 2&#215; analogue and 2&#215; current digital PGA.</td>
    </tr>
    <tr>
      <td><code>IgainA</code></td>
      <td><code>0x62</code></td>
      <td>Receives <code>CurrentGainCT1</code> for CT1 on phase A.</td>
    </tr>
    <tr>
      <td><code>IrmsA</code> (<code>IRMSCT1</code> in the driver)</td>
      <td><code>0xDD</code></td>
      <td>The upper RMS word read by <code>GetLineCurrentCT1()</code>. The driver divides the word by 1000 before the application applies the 2&#215; scale.</td>
    </tr>
  </tbody>
</table>

The [ATM90E36A Registers wiki page](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-Registers) links to the full register spreadsheet and PDF.

## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) explains the fitted devices, their purpose, interfaces, and relevant firmware drivers.
