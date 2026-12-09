# MQ-Series Gas Sensor Monitoring and Threshold-Based Alarm

## Aim
To acquire the analog output of an MQ-series gas sensor and create a threshold-based alarm.

## Learning Objectives
- Read an analog sensor voltage.
- Understand that MQ modules require warm-up and calibration considerations.
- Implement threshold logic.

## Required Components / Software
- Arduino Uno / ESP32
- MQ-2 or MQ-135 Module
- LED
- Buzzer

## Theory
MQ-series modules are useful for relative gas/smoke demonstrations. They should not be presented as calibrated laboratory gas analyzers without suitable calibration and controlled test conditions.

In the lab, use the analog output to learn thresholding, trend monitoring and alarm handling.

## Connection / Tag Table

| Point | Connection / Tag | Purpose |
|---|---|---|
| Sensor AO | Arduino A0 or ESP32 ADC-capable GPIO | Analog input |
| Power VCC | Sensor module supply per its specification | Power |
| GND | Sensor GND → Controller GND | Reference |
| Alarm | D8 / GPIO 2 → LED resistor | Output |
| Buzzer | D9 / GPIO 4 → Buzzer module | Output |

## Procedure
1. Power the module and allow its required warm-up.
2. Read the analog value repeatedly.
3. Select a threshold from observed baseline data; do not assume a universal PPM calibration.
4. Trigger LED/buzzer when the measured value exceeds the threshold.
5. Record clean-air baseline and test values.

## Program / Logic

```cpp
const int GAS_PIN = A0;
const int LED_PIN = 8;
const int BUZZER_PIN = 9;

const int GAS_LIMIT = 450;  // Set from your observed baseline

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);

  Serial.begin(115200);
}

void loop() {
  int value = analogRead(GAS_PIN);

  bool alarm = value >= GAS_LIMIT;

  digitalWrite(LED_PIN, alarm ? HIGH : LOW);
  digitalWrite(BUZZER_PIN, alarm ? HIGH : LOW);

  Serial.print("Gas sensor raw value = ");
  Serial.println(value);

  delay(500);
}
```

## Expected Output
- Normal baseline → Alarm OFF.
- Above threshold → LED and buzzer ON.

## Output
-SETUP

<img width="838" height="462" alt="a36bac88-6381-4e77-b090-2986a27a037f" src="https://github.com/user-attachments/assets/1662fede-0296-44e0-84a0-99c4c25ebff0" />

-Output
<img width="1277" height="811" alt="Screenshot 2026-12-09 105547" src="https://github.com/user-attachments/assets/b5e03719-b0f5-492f-aee7-f23314c13eb2" />



## Result
The sensor analog signal is acquired and a threshold alarm is implemented.
