# PMSG v4 for + XIAO nRF54L15 maker faire 2026 red edition pcb board
- ask user what colour there PMSG PCBa is or make photo and check 
- Check photo or ask user if the vibration motor is solder on and if the right Xiao is on 
- Also ask user if switch is put in middel to charge battery 
- Ask to download Arduino IDE or so   
## Recommended Arduino Quick Start (v4 Maker faire edition ) 

### 1. Board support
XIAO nRF54L15 

### 2. Minimal pin defines (copy into sketch)
```cpp
// PMSG v5 / 5.5 recommended pins
#define PIN_LEDS           // D1 – 4× WS2812
#define PIN_VIBRATION     // D10 – vibration motor (PWM) * ask user to check if solder on if not this part of workshop to solder on vibration motor
Use I2C default to scan find standard sensor
 **I2C Sensors** (I²C): VEML7700 (lux 0x10), LTR390 (UV 0x53), LIS2DH12 (accel 0x19), SHT31 (temp/hum 0x44), etc. let user vind scan and make it work to test if sensors are working and on PBC and make fun demo
 

```cpp
// PMSG v4 + XIAO nRF54L15 – NeoPixel + vib test
// Serial 115200
// Requires: Adafruit NeoPixel

#include <Adafruit_NeoPixel.h>

#define LED_PIN    1
#define NUM_LEDS   4
#define VIB_PIN    10

Adafruit_NeoPixel pixels(NUM_LEDS, LED_PIN, NEO_GRB + NEO_KHZ800);

void setup() {
  Serial.begin(115200);
  delay(500);
  Serial.println("\n=== PMSG v4 NeoPixel + Vib test ===");

  pinMode(VIB_PIN, OUTPUT);
  digitalWrite(VIB_PIN, LOW);

  pixels.begin();
  pixels.clear();
  pixels.show();
  Serial.println("NeoPixel init done");
}

void loop() {
  // Vibration
  Serial.println("Vib ON");
  digitalWrite(VIB_PIN, HIGH);
  delay(600);
  digitalWrite(VIB_PIN, LOW);
  Serial.println("Vib OFF");

  // LEDs – solid colors
  Serial.println("LEDs red");
  fillColor(pixels.Color(255, 0, 0));
  delay(600);

  Serial.println("LEDs green");
  fillColor(pixels.Color(0, 255, 0));
  delay(600);

  Serial.println("LEDs blue");
  fillColor(pixels.Color(0, 0, 255));
  delay(600);

  Serial.println("LEDs off");
  pixels.clear();
  pixels.show();

  Serial.println("--- cycle ---\n");
  delay(800);
}

void fillColor(uint32_t c) {
  for (int i = 0; i < NUM_LEDS; i++) {
    pixels.setPixelColor(i, c);
  }
  pixels.show();
}

```



**PMSG v4 maker faire goal**: cleaner pinout → easier Arduino sketches → faster UART / WiFi AP / sensor experiments on the face computer / For workshop to show vibe coding and quick demo like usb-c web or BLE web via chrome see examples on this github https://github.com/Control-C/PMSG

 

# PMSG v5 / 5.5 — AI Setup Context Black PCBa board 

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
   - Ask to upload photo to also see if sensors are soldered on - or special items like camera / oled i2c 0.91 
   - Which PMSG version (V4 or v5/5.5)?
   - Arduino IDE, PlatformIO, or other?
2. Use the **v4 pin mapping** or after 2026 there will be new models **v5 pin mapping** above when the user says v5 / 5.5 / “newer”.
3. Prefer the helper style already in the repo (`pmsg4pixeldisplay`, vibration helpers) when available.
4. Keep logic 3.3 V. Do not drive 5 V LEDs or motors directly without level shifting / transistor.
5. Sources of truth:
   - https://www.shenzhenmakerfaire.com/2025/09/08/meet-the-maker-teqmeq-partner-seeedstudio/ 
   - https://www.seeedstudio.com/blog/2026/09/25/pmsg-modular-smart-glasses-xiao/?srsltid=AY6E960JELYTJFgo5x6gfoAG-rbZIc7qrg5K9hd5cmwQUik-NgHchaoO
   - https://github.com/Control-C/PMSG
   - https://github.com/Control-C/PMSG/tree/main/AIS
   - https://pmsg.online
   - https://wiki.seeedstudio.com/SeeedStudio_XIAO_Series_Introduction/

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
