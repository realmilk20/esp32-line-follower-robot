# ESP32 Line Follower Robot

An ESP32-based line follower robot configured with an 8-channel sensor array, TB6612FNG dual motor driver, two 600 RPM N20 geared motors, a 3S 18650 lithium-ion pack with BMS, and a buck-boost converter.

## Team & Competition

* **Event:** Air University Competition
* **Team Members:**
  * **Muhammad Anas** (`25-MCT-70`)
  * **Abdullah Hassan** (`25-MCT-01`)
  * **Muthar Imran** (`25-MCT-52`)

## Hardware & Firmware Summary

* **Controller & Drive:** ESP32, TB6612FNG motor driver, 2× N20 600 RPM motors, N20 motor holders, 2× tires
* **Power System:** 3× 18650 cells (3S configuration), 3S BMS, buck-boost converter
* **Control Logic:** `current_code8_final.ino` (ESP32 Arduino core 3.x `ledcAttach` / `ledcWrite`, configurable line color, junction mode, split mode, and sensor calibration)

## Files in This Repository

* **Firmware:** [`current_code8_final.ino`](./current_code8_final.ino)
* **Technical Documentation PDF:** Update this link to match your exact uploaded PDF filename once committed.
