# 8051 Digital Room Thermometer

Academic team project, Microcontroller Lab, Manipal Institute of Technology (2025). An LM35 analog temperature sensor is interfaced to an AT89C51 through an ADC0808, with readings displayed on a 16x2 LCD. The recovered application is written in Keil Embedded C.

## Architecture

```mermaid
flowchart LR
 S[LM35] --> A[ADC0808]
 A -->|8-bit data| M[AT89C51]
 M -->|Clock and control| A
 M --> L[16x2 LCD]
```

![Original circuit diagram](images/circuit_diagram.png)

## Interface mapping

| Signal | MCU pins |
|---|---|
| ADC data | P1 |
| EOC, START, CLK, ALE, OE | P2.0 through P2.4 respectively |
| LCD RS, RW, EN | P2.5 through P2.7 respectively |
| LCD data | P3 |
| ADC address A, B, C | P0.5, P0.6, P0.7 |

## Firmware workflow

1. Initialize the LCD and ADC control pins.
2. Configure Timer 0 in mode 2 and toggle the ADC clock in its interrupt service routine.
3. Select ADC channel zero, pulse ALE and START, and poll EOC for conversion completion.
4. Enable ADC output and read Port 1.
5. Format and display the raw ADC count; repeat.

The LM35 sensitivity is 10 mV/degree C. With a 2.56 V ADC reference and ideal 256-step quantization, one count corresponds nominally to 1 degree C. The original report also mentions 2.5 V and 5 V references; the actual reference must be checked before interpreting the count as temperature. The decimal display does not imply 0.1 degree measurement resolution.

## Reproduce the project

- Install Keil uVision with C51 tools and Proteus with the required device models.
- Open `tempsensor.uvproj`. Its target is AT89C51, with a configured 24 MHz clock.
- Restore `STARTUP.A51` from your licensed Keil C51 installation into the project directory (or add the standard startup file using Keil). It is not redistributed here.
- Build the target with HEX generation enabled. The project is configured to generate `Objects/tempsensor.hex`.
- Open `Temp_sensor(1).pdsprj`. In the AT89C51 properties, select the generated HEX file if the stored relative path does not resolve. Check the MCU clock and ADC reference settings.
- Run the simulation, vary the LM35 temperature, and compare the LCD reading against the input.

## Status and limitations

The original report describes continuous acquisition and LCD updates. This archived source has not been freshly compiled or simulated for this repository. No compiled HEX or calibrated measurement data were supplied. The original C file is preserved unchanged and differs slightly from the report listing. Its EOC polling has no timeout, and the ADC clock depends on oscillator frequency and interrupt execution. The 24 MHz Keil setting with TH0=0xC2 gives an ideal toggle frequency of about 16.13 kHz for a classic 12-clock 8051, not a measured 15 kHz. Verify LCD character formatting, timing and reference scaling. No alarm is implemented in the recovered application.

## Contributors

| Contributor | Reported contribution |
|---|---|
| Sharan Dhnavanthry Sharma | Research, hardware selection, Proteus simulation and interfacing |
| Vaishnavi Manoj Kulkarni | Hardware selection and logic |
| Unnat Sukhdeve | Source code and hardware interfacing |
| Prachi Sharma | Research and source code |

## Future work

Calibrate ADC conversion, add EOC timeout, improve numeric formatting, and explore UART logging, threshold control and multichannel sensing.

The original academic report and machine-specific IDE settings are omitted. Publish shared project materials only with contributor permission.
