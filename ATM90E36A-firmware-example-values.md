All IPEM and EPEM boards follow a common electrical build standard for their measurement interfaces. Boards fitted with the **ATM90E36A** use the same ATM90E36A register map, so the gain and calibration examples on this page apply across those models. For boards fitted with a different ATM metering IC, use that chip’s register map. [ATM90E36A Registers](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-Registers)

For sensor selection, jumper wiring, and the Atmel reference checks, see [AC Current and Power - CT Clamps](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) and [AC Current and Power - Rogowski Coils](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils).

## 100 A / 50 mA CT calibration defaults

The YHDC SCT-013-000 **100 A / 50 mA current-output clamp** is the **standard calibration reference for all IPEM and EPEM boards**. The table gives the ATM90E36A reference settings as implemented in `include/BoardConfig.h` for the IPEM S3-AI production **1.2611.104** bring-up fixture. Use these values as the starting point for that reference setup and verify the final gain against a known current on each fitted channel.

| Setting | ATM90E36A standard 100 A / 50 mA reference |
| --- | --- |
| `LineFreq` → `MMode0` | `389` (`0x0185`), 50 Hz, with the integrator disabled |
| `PGAGain` → `MMode1` | `0x5555`, 2× analogue PGA for each ADC channel and 2× digital PGA for the current channels |
| `CurrentGainCT1`, `CurrentGainCT2`, `CurrentGainCT3`, `CurrentGainCTN` | `33500` each |
| `VoltageGain1`, `VoltageGain2`, `VoltageGain3` | `20200` each |
| Fixture options | `ATM_SINGLE_PHASE = true`, `ATM_SPLIT_PHASE = false` |

[Bring-up firmware example](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/25e184abff24db21eecc64bf56d55f4e70b5af52/Code/PlatformIO/IPEM%20S3-AI%20ESP32-S3%20Bring%20Up%20Test/include/BoardConfig.h#L11-L24)

Use the standard CT jumper position with the onboard burden for this clamp. The current calibration values scale the RMS readings. The analogue PGA controls ADC headroom.

## Comparing analogue PGA settings

These example `PGAGain` values change the analogue PGA on all four current channels. They keep the voltage-channel analogue gain and current digital gain at 2×. For a CT1-only test, use `0x5554` for 1× or `0x5556` for 4× and leave the other channels at 2×.

| `PGAGain` | Current analogue gain | ADC limit | 100 A / 1 V estimated ceiling | 60 A / 1 V estimated ceiling |
| --- | --- | --- | --- | --- |
| `0x5500` | 1× | 720 mV RMS | 72 A RMS | 43.2 A RMS |
| `0x5555` (as used) | 2× | 360 mV RMS | 36 A RMS | 21.6 A RMS |
| `0x55AA` | 4× | 180 mV RMS | 18 A RMS | 10.8 A RMS |

These are **analogue ADC ceilings**, assuming a sine wave and approximately unity transfer from the clamp terminals. Check the actual limit with the [voltage-output clamp bench test](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps#bench-test-on-production-revision-12611104) and leave headroom. At 4×, a 60 A / 1 V clamp is already close to the estimated ceiling at 10 A. At 2×, it gives about 167 mV RMS at 10 A and has more headroom. Neither 1 V clamp can use its full nameplate range on a unity-transfer path at any of these gains.

For comparison, a **50 mA current-output CT** develops **240 mV RMS** at rated primary current across the **4.8 Ω burden** on the traced schematic. That fits within the 2× ADC limit. At 4× the estimated ADC ceiling is **37.5 mA secondary**, or **75% of rated primary current** for any of the 50 mA CTs. This estimate assumes the same burden is fitted and the CT remains linear. [Microchip gain register definition](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=22) · [ADC input limits](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=73)

## Adjusting the reported current

After choosing a PGA setting, calibrate the fitted clamp below clipping. Use `new CurrentGain = old CurrentGain × reference current / reported current`. For example, if a 10.0 A reference reads 12.0 A with the default `33500`, try **27917** for that channel and check again at several points.

For an ideal change from a 100 A / 1 V clamp to a 60 A / 1 V clamp at the same PGA, the signal increases by **100/60**. If `33500` was already calibrated for the 100 A clamp, **20100** is a starting estimate for the 60 A clamp. Use the measured reference to set the final value. [Microchip RMS gain calibration](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=24)

## Gain limits and register values

| Control | Supported values | S3-AI reference setting |
| --- | --- | --- |
| Analogue PGA per ADC channel | **1× minimum**, 2×, **4× maximum** (field codes 00, 01, 10) | 2× |
| Digital PGA for all four current channels | **1× minimum**, 2×, 4×, **8× maximum** (field codes 00, 01, 10, 11) | 2× |
| Current RMS calibration (`IgainA/B/C/N`) | Firmware fields are unsigned 16-bit, **0–65,535** (`0x0000–0xFFFF`) | 33,500 (`0x82DC`) per channel. IC power-on value is 30,000 (`0x7530`). |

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
constexpr uint16_t CurrentGainCT1 = 16750;  // Starting value: 33500 / 2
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

| Reference primary current | Target `Irms` register | Driver getter | Scaled readout |
| --- | --- | --- | --- |
| 20 A | 10,000 counts | 10.000 A | 20.000 A |
| 100 A | 50,000 counts | 50.000 A | 100.000 A |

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

| Register | Address | Role in this example |
| --- | --- | --- |
| `MMode1` | `0x34` | Holds `PGAGain = 0x5555`, which selects the default 2× analogue and 2× current digital PGA. |
| `IgainA` | `0x62` | Receives `CurrentGainCT1` for CT1 on phase A. |
| `IrmsA` (`IRMSCT1` in the driver) | `0xDD` | The upper RMS word read by `GetLineCurrentCT1()`. The driver divides the word by 1000 before the application applies the 2× scale. |

The [ATM90E36A Registers wiki page](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-Registers) links to the full register spreadsheet and PDF.
