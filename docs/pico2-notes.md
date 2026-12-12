# Using the ADC breakout with a Raspberry Pi Pico 2

These notes come from bring-up tests with a Pico 2 (RP2350 at 150 MHz) at 48, 96 and 192 kHz. A Teensy 4.1 with its hardware audio port (SAI) served as a reference receiver. Line-level tones went into CH1 and CH2.

## Wiring

| Breakout pin | Pico 2                    |
|--------------|---------------------------|
| J1-1 +5V     | VBUS, physical pin 40     |
| J1-2 +3V3    | 3V3 OUT, physical pin 36  |
| J1-3 GND     | GND, physical pin 38      |
| J1-4 SDA     | GPIO 16, physical pin 21  |
| J1-5 SCL     | GPIO 17, physical pin 22  |
| J1-6 SHDNZ   | GPIO 18, physical pin 24  |
| J1-7 GND     | GND, physical pin 23      |
| J2-1 FSYNC   | GPIO 4, physical pin 6    |
| J2-2 GND     | GND, physical pin 3       |
| J2-3 BCLK    | GPIO 3, physical pin 5    |
| J2-4 GND     | GND, physical pin 8       |
| J2-5 SDOUT   | GPIO 2, physical pin 4    |

- The board has 4.7 kΩ I2C pull-ups to 3.3 V and 33 Ω series resistors on FSYNC, BCLK and SDOUT. Add nothing in between. Turn off the Pico's internal pull-ups on SDA and SCL.
- Use a short cable for J2, with at least 2 ground wires.
- The default I2C address is 0x4C.
- If the ADC does not ACK, check the wiring first. In the first test, the SDA jumper was not seated.

## ADC setup

The register values below are the ones that passed. Write them in this order.

1. Hold SHDNZ low while the supplies settle. Release it and wait at least 1 ms.
2. Software reset (SW_RESET = 0x01), then wait 10 ms. This makes every bring-up start from the same state.
3. Wake the device: SLEEP_CFG = 0x91. Wait at least 1 ms before the next write.
   - It selects the on-chip AREG regulator, because AVDD is 3.3 V.
   - It sets a 50 ms VREF quick-charge. The board's VREF cap is 10 µF. The 3.5 ms default suits 1 µF.
4. Audio port: ASI_CFG0 sets TDM, the slot length and BCLK_POL = 1. Use 0x34 for 32-bit slots or 0x24 for 24-bit slots.
5. TX_OFFSET (ASI_CFG1) = 0. Higher values did not widen the read window.
6. MST_CFG1 sets the sample rate and 128 BCLK per frame (4 slots of 32 bits), or 96 for 24-bit slots.
7. SHDN_CFG = 0x25. It sets a 25 ms input quick-charge for the 4.7 µF coupling caps.
8. MST_CFG0 = 0x87. The ADC is the bus master, with auto clock configuration and the PLL. The oscillator is 24.576 MHz, in the 48 kHz family.
9. GPIO_CFG0 = 0xA2. The oscillator drives ADC GPIO1, so GPIO1 must be the MCLK input. Without this the ADC has no clock.
10. CH1 to CH4 CFG0 = 0x84: line input, differential, AC-coupled, 10 kΩ. With the 4.7 µF caps, the high-pass corner is 3.4 Hz.
11. Channel enables last: IN_CH_EN = 0xF0 and ASI_OUT_CH_EN = 0xF0.
12. Power up: PWR_CFG = 0x60. This turns on the ADC and PLL. MICBIAS stays off.
13. Wait about 100 ms. That covers both quick-charge times.

Read every register back after writing it. Then check the status:

- DEV_STS0 = 0xF0 and DEV_STS1 = 0xE0 mean all 4 channels are recording.
- INT_LTCH0 reads 0xC0 once after each bring-up or rate change. The ADC latches a clock error and a PLL lock event while its clocks start. It reads 0x00 after that, so this is not a fault.

## Capturing TDM with PIO

The ADC is the bus master. The Pico receives FSYNC, BCLK and SDOUT with a PIO program.

- **Polarity.** With BCLK_POL = 1, the ADC changes FSYNC and SDOUT on the falling edge of BCLK. Sample them on the rising edge. BCLK_POL = 0 failed at every rate.
- **Input synchronizers.** Give DATA, BCLK and FSYNC the same setting: all bypassed or all on. A mixed setting delays FSYNC relative to BCLK. At 192 kHz the receiver then misses frame bit 0, and every sample reads exactly 6 dB high.
- **Frame alignment.** Find frame bit 0 once, by reading FSYNC at each BCLK rising edge, at the same point where you read DATA. Then read one bit per rising edge with no further FSYNC checks. A receiver that checks FSYNC with a separate instruction every frame loses about 2 read steps of margin.
- **Read point.** Read as soon as possible after the BCLK rising edge. Each extra PIO delay cycle moves the read 6.67 ns later at 150 MHz.
- **Bit errors look like gain errors.** A read one bit late doubles every sample but keeps the tone frequency. Check the level of a known tone, not just its frequency.

## Timing margin

| Rate    | BCLK, 32-bit slots | Result on the Pico 2                                                     |
|---------|--------------------|--------------------------------------------------------------------------|
| 48 kHz  | 6.144 MHz          | Wide margin. 10 or more read steps pass                                  |
| 96 kHz  | 12.288 MHz         | Good margin. 4 to 8 read steps pass, depending on the receiver           |
| 192 kHz | 24.576 MHz         | The read window is about 13 ns of a 40.7 ns bit. Only 2 to 3 steps pass  |

At 192 kHz:

- 32-bit slots work only with matching synchronizer settings, the continuous receiver and the earliest read points.
- 24-bit slots (18.432 MHz BCLK) widen the window to at least 27 ns of 54.3 ns.
- For a design that must run at 192 kHz, reclock SDOUT and FSYNC. Use a flip-flop clocked on the falling edge of BCLK, the edge the ADC sends on. It leaves the Pico most of a bit period.
- A hardware audio port avoids the problem. The Teensy 4.1 SAI passed every rate and slot length on either BCLK edge. It ran 30 minutes at 192 kHz with no sync errors, with input hysteresis on.

## Measured results

- Tones on CH1 and CH2 read the right frequency and level (−28.1 dBFS RMS) at 48, 96 and 192 kHz.
- Noise floor with CH3 and CH4 open: −112.8 dBFS RMS at 48 kHz, −109.1 at 96 kHz, −104.5 at 192 kHz.
