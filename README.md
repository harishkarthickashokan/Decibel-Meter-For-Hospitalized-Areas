# ESP8266 Decibel Meter

Real-time sound level monitoring system with LED indicator.

## Hardware Required

- ESP8266 NodeMCU
- Microphone Module (MAX4466/MAX9814/KY-038)
- LED
- 220Ω Resistor
- Jumper Wires

## Wiring

**Microphone Module:**
- VCC → 3.3V
- GND → GND
- OUT → A0

**LED:**
- Anode (+) → D1 (GPIO5) via 220Ω resistor
- Cathode (-) → GND

## Installation

1. Install Arduino IDE
2. Add ESP8266 board support
3. Clone this repo
4. Open `decibel_meter.ino`
5. Select board: NodeMCU 1.0
6. Upload code

## Usage

1. Connect ESP8266 via USB
2. Open Serial Monitor (115200 baud)
3. View real-time dB readings

## LED Indicators

- **OFF:** < 40 dB (Quiet)
- **BLINKING:** 40-60 dB (Medium)
- **ON:** > 60 dB (Loud)

## Configuration

Adjust thresholds in code:
```cpp
const int QUIET_THRESHOLD = 40;
const int LOUD_THRESHOLD = 60;
```

## License

MIT License
