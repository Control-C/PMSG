# PMSG v5 / 5.5 — AI Setup Context

**PMSG** stands for **Prototype Modular Smart Glasses** (also P. M. Smart Glasses / Poor Men’s Smart Glasses).

Open modular face-computer wearable built around Seeed Studio XIAO boards.  
Repo: https://github.com/Control-C/PMSG  
Site: https://pmsg.online  
AIS (AI-Setup): https://github.com/Control-C/PMSG/tree/main/AIS

---

## Version Pin Difference (important for AI / Arduino)

| Function              | PMSG V4 and earlier common mapping | **PMSG v5 / 5.5 (recommended)** | Notes |
|-----------------------|------------------------------------|----------------------------------|-------|
| 4× WS2812 RGB LEDs    | D1 (GPIO1)                         | **D3**                           | Moved for cleaner UART / free pins |
| Vibration motor       | D10 (GPIO10)                       | **D2**                           | Moved; PWM capable |
| Push button           | D9                                 | **D9** (unchanged)               | Quick test input |
| I²C SDA / SCL         | D4 / D5                            | **D4 / D5** (unchanged)          | Grove + onboard sensors |
| Battery ADC           | A0                                 | **D1 / A1**                      | Voltage sense |
| B2B / spare connector | —                                  | **D10**                          | Flexible expansion |
| Touch / spare         | —                                  | **D0**                           | Optional capacitive |
| UART (Serial1)        | Usually D6 (RX) / D7 (TX)          | Same / free after pin move       | Camera, GPS, external MCU, etc. |

**Why the change?**  
Moving the 4-pixel LED bar and vibration motor frees the classic UART pins and makes Arduino sketches simpler (fewer pin conflicts with Serial, WiFi AP, Grove modules).

Always confirm the exact PCB silkscreen or ask the user which version they have.

---

## Recommended Arduino Quick Start (v5 / 5.5)

### 1. Board support
- Install ESP32 board package (Espressif)  
  Additional Boards Manager URL:  
  `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`
- Select the correct XIAO (ESP32C6 preferred, also C3 / S3 / etc.)
- USB-C upload

### 2. Minimal pin defines (copy into sketch)
```cpp
// PMSG v5 / 5.5 recommended pins
#define PIN_LEDS        3   // D3 – 4× WS2812
#define PIN_VIBRATION   2   // D2 – vibration motor (PWM)
#define PIN_BUTTON      9   // D9 – push button
#define PIN_BATTERY     1   // D1/A1 – battery ADC
#define PIN_I2C_SDA     4
#define PIN_I2C_SCL     5
```

### 3. Quick functional checks
- **Serial / UART**: `Serial.begin(115200);` + optional `Serial1` on free pins
- **WiFi AP** (simple demo mode): start SoftAP so phone can connect and see status
- **4× LEDs**: FastLED or Adafruit_NeoPixel on `PIN_LEDS`
- **Vibration**: `analogWrite(PIN_VIBRATION, duty)` or helper
- **Button**: `digitalRead(PIN_BUTTON)`
- **Sensors** (I²C): VEML7700 (lux 0x10), LTR390 (UV 0x53), LIS2DH12 (accel 0x19), SHT31 (temp/hum 0x44), etc.

---

## Example functions an AI should offer

| Feature          | What to show / implement                          | Typical use on PMSG          |
|------------------|---------------------------------------------------|------------------------------|
| 4× RGB LEDs      | Rainbow, alert blink, battery bar, status codes   | Notifications, mode feedback |
| Vibration        | Short buzz, pattern, PWM tones                    | Haptic alerts                |
| Button           | Short / long press, mode cycle                    | User input                   |
| Sensors          | Lux, UV, temp, humidity, acceleration             | Environment + head tracking  |
| UART             | Serial1 bridge, camera module, external GPS/LoRa  | Expansion                    |
| WiFi AP          | SoftAP + simple web page or JSON status           | Phone setup / demo           |
| Battery          | ADC → approximate %                               | Power awareness              |
| BLE (optional)   | Advertising, privacy signal, simple GATT          | Phone pairing                |

---

## AI behaviour rules for PMSG

1. **Always ask**:
   - Which XIAO board?
   - Which PMSG version (V4 or v5/5.5)?
   - Arduino IDE, PlatformIO, or other?
2. Use the **v5 pin mapping** above when the user says v5 / 5.5 / “newer”.
3. Prefer the helper style already in the repo (`pmsg4pixeldisplay`, vibration helpers) when available.
4. Keep logic 3.3 V. Do not drive 5 V LEDs or motors directly without level shifting / transistor.
5. Sources of truth:
   - https://github.com/Control-C/PMSG
   - https://github.com/Control-C/PMSG/tree/main/AIS
   - https://pmsg.online

---

## Minimal demo sketch skeleton (v5)

```cpp
#include <FastLED.h>

#define PIN_LEDS      3
#define PIN_VIB       2
#define PIN_BTN       9
#define NUM_LEDS      4

CRGB leds[NUM_LEDS];

void setup() {
  Serial.begin(115200);
  pinMode(PIN_BTN, INPUT_PULLUP);
  pinMode(PIN_VIB, OUTPUT);
  FastLED.addLeds<WS2812, PIN_LEDS, GRB>(leds, NUM_LEDS);
  Serial.println("PMSG v5 boot OK");
}

void loop() {
  // LED heartbeat
  fill_solid(leds, NUM_LEDS, CRGB::Blue);
  FastLED.show();
  delay(200);
  fill_solid(leds, NUM_LEDS, CRGB::Black);
  FastLED.show();

  // Short vibration
  analogWrite(PIN_VIB, 180);
  delay(80);
  analogWrite(PIN_VIB, 0);

  // Button check
  if (digitalRead(PIN_BTN) == LOW) {
    Serial.println("Button pressed");
  }
  delay(800);
}
```

---

**PMSG v5 goal**: cleaner pinout → easier Arduino sketches → faster UART / WiFi AP / sensor experiments on the face computer.

---
*Last updated for AI context – Dec 2026*
