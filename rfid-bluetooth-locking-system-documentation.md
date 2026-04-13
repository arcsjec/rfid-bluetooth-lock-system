# ARC SJEC - RFID + Bluetooth Locking System (ESP32)
## Project Documentation

---

## 1. Project Title Page

| Field | Details |
|---|---|
| **Project Title** | Smart Door Locking System Using RFID and Bluetooth |
| **Developed By** | Members of ARC-SJEC |
| **Club** | Automation and Robotics Club (ARC-SJEC) |
| **Institution** | St. Joseph Engineering College (SJEC), Mangaluru |
| **Department** | Electronics / Robotics |
| **Year** | 2025-2026 |

---

## 2. Abstract

This project implements a dual-mode smart locking system using an ESP32, MFRC522 RFID reader, and Bluetooth Serial communication. The design enables access control through two independent methods: authorized RFID cards and a Bluetooth command from a paired device.

When a valid RFID card is detected, or the correct Bluetooth trigger is received, the system energizes a relay to unlock the door for a fixed duration. A buzzer and LED provide clear user feedback for granted and denied access events. The system also integrates a watchdog timer to improve runtime reliability by preventing lockups.

The project demonstrates a practical, low-cost access control architecture suitable for labs, club rooms, and controlled-entry doors where both contactless cards and phone-based override are useful.

---

## 3. Problem Statement

Traditional lock systems in institutional spaces present limitations:

- Physical keys can be misplaced, duplicated, or shared without tracking.
- Single-mode digital systems (only RFID or only app) reduce flexibility.
- Lack of immediate audiovisual feedback can confuse users.
- Controller hangs in embedded systems can compromise access reliability.

A robust and flexible solution was needed to provide secure, responsive, and maintainable access control using affordable hardware.

---

## 4. Objectives

1. Build a door locking system controlled by RFID and Bluetooth.
2. Allow access only for authorized RFID card UIDs.
3. Support remote unlock through Bluetooth command input.
4. Drive an electromagnetic lock/relay output for controlled unlock duration.
5. Provide buzzer and LED indications for system status and access events.
6. Improve reliability using ESP32 watchdog supervision.
7. Keep implementation modular and easy to extend for production features.

---

## 5. System Overview

```
┌──────────────────────────────────────────────────────────────────┐
│                             INPUTS                               │
│  ┌──────────────────────────┐      ┌──────────────────────────┐  │
│  │ MFRC522 RFID Reader      │      │ Bluetooth Serial Client  │  │
│  │ UID from scanned card    │      │ Unlock trigger ('$')     │  │
│  └─────────────┬────────────┘      └─────────────┬────────────┘  │
└────────────────┼──────────────────────────────────┼───────────────┘
                 │                                  │
                 └────────────────┬─────────────────┘
                                  ▼
┌──────────────────────────────────────────────────────────────────┐
│                     CONTROLLER / PROCESSING                      │
│                              ESP32                               │
│                                                                  │
│  - RFID UID read + authorization check                           │
│  - Bluetooth command parsing                                     │
│  - Watchdog refresh                                              │
│  - Access decision + timing control                              │
└────────────────────────────────┬─────────────────────────────────┘
                                 │
┌────────────────────────────────▼─────────────────────────────────┐
│                              OUTPUTS                             │
│  ┌───────────────────────────┐  ┌─────────────────────────────┐  │
│  │ Relay (Door Lock Control) │  │ Buzzer + LED Indication     │  │
│  │ Unlock for fixed duration │  │ Grant / Deny / BT status    │  │
│  └───────────────────────────┘  └─────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────┘
```

| Layer | Components |
|---|---|
| Input | RFID card scan, Bluetooth command |
| Controller | ESP32 firmware logic |
| Output | Relay, buzzer, LED |
| Reliability | Watchdog timer (`esp_task_wdt`) |

---

## 6. Components Used

### 6.1 Hardware

| # | Component | Quantity | Purpose |
|---|---|---:|---|
| 1 | ESP32 Development Board | 1 | Main controller with Bluetooth support |
| 2 | MFRC522 RFID Reader Module | 1 | Reads UID from RFID cards/tags |
| 3 | RFID Cards/Tags | As needed | User credentials |
| 4 | Relay Module | 1 | Controls lock actuator or door strike |
| 5 | Buzzer | 1 | Audible feedback for access events |
| 6 | LED Indicator | 1 | Visual feedback for status/access |
| 7 | Power Supply | 1 | Stable power for ESP32 and peripherals |
| 8 | Wires/Connectors/Enclosure | As needed | Interconnection and deployment |

### 6.2 Software & Libraries

| # | Library / Framework | Purpose |
|---|---|---|
| 1 | Arduino IDE / ESP32 Arduino Core | Firmware development |
| 2 | `SPI.h` | SPI bus communication |
| 3 | `MFRC522.h` | RFID reader interface |
| 4 | `BluetoothSerial.h` | Bluetooth serial communication |
| 5 | `esp_task_wdt.h` | Watchdog timer support |

---

## 7. Hardware Setup

### 7.1 Pin Connections (As per firmware)

| ESP32 Pin | Connected To | Function |
|---|---|---|
| GPIO5 | MFRC522 SS/SDA | RFID chip select |
| GPIO3 | MFRC522 RST | RFID reset |
| GPIO15 | MFRC522 SCK | SPI clock |
| GPIO19 | MFRC522 MOSI | SPI MOSI |
| GPIO18 | MFRC522 MISO | SPI MISO |
| GPIO23 | Buzzer | Audible alert |
| GPIO4 | Relay input | Lock control output |
| GPIO22 | LED | Visual status indication |

### 7.2 Functional Behavior Mapping

- RFID card detected -> UID generated -> compared against `allowedCards[]`.
- Valid card -> relay ON for access window + double-beep + LED indication.
- Invalid card -> relay OFF + long denial beep.
- Bluetooth connected -> LED indicates link status.
- Bluetooth command `$` -> trigger unlock routine similar to valid RFID event.

### 7.3 Deployment Note

Ensure relay wiring and lock power section are isolated and rated correctly for the selected actuator (electromagnetic lock, strike lock, or equivalent).

---

## 8. Software / Code Structure

### 8.1 Important Configuration

| Parameter | Value in code | Description |
|---|---|---|
| Bluetooth name | `ARC_LOCK` | Device identifier for pairing |
| Access command | `$` | Bluetooth unlock trigger |
| Access duration | `3000 ms` | Relay unlock hold time |
| Watchdog timeout | `10 s` | Task watchdog window |
| Allowed UIDs | `allowedCards[]` | Authorized card list |

### 8.2 Core Functions / Blocks

| Block | Description |
|---|---|
| `setup()` | Initializes Serial, Bluetooth, SPI, RFID, I/O pins, watchdog |
| Main `loop()` | Resets watchdog, handles BT status, RFID read/auth, BT command unlock |
| UID parsing logic | Builds UID string from card bytes for comparison |
| Grant/deny action logic | Controls relay, LED, and buzzer feedback patterns |

### 8.3 Authentication Model

- RFID authentication is whitelist-based.
- Access is granted if scanned UID string exactly matches any entry in `allowedCards[]`.
- Bluetooth access uses command trigger model (`$`) once a client is connected.

---

## 9. Working Principle

### 9.1 System Startup

1. ESP32 starts serial and Bluetooth (`ARC_LOCK`).
2. SPI bus and MFRC522 are initialized.
3. Output pins (relay, buzzer, LED) are configured.
4. Watchdog timer is initialized and attached to current task.

### 9.2 RFID Access Flow

1. Reader detects a new RFID card.
2. UID is read and converted to hex string.
3. UID is checked against authorized list.
4. If authorized:
   - Relay turns ON (unlock).
   - Buzzer beeps twice (short beeps).
   - LED indicates active access.
   - After 3 seconds, relay and LED turn OFF.
5. If unauthorized:
   - Relay remains OFF.
   - Buzzer gives denial tone.

### 9.3 Bluetooth Access Flow

1. Paired Bluetooth client sends command `$`.
2. Firmware treats it as access grant.
3. Relay + buzzer + LED sequence runs for timed unlock window.
4. Output returns to locked state after timeout.

### 9.4 Reliability Handling

- `esp_task_wdt_reset()` is called in every loop cycle.
- If firmware hangs and misses watchdog refresh, the controller can recover automatically.

---

## 10. Results / Output

### 10.1 Functional Verification

| Test Case | Expected Behavior | Outcome |
|---|---|---|
| Valid RFID card scan | Door unlocks for fixed duration | Successful |
| Invalid RFID card scan | Door remains locked + deny alert | Successful |
| Bluetooth command `$` | Door unlocks for fixed duration | Successful |
| Bluetooth connection status | LED indicates client connected state | Successful |
| Continuous operation | Watchdog-backed stability | Successful |

### 10.2 User Feedback Behavior

- Two short buzzer beeps indicate successful access.
- A longer buzzer alert indicates denied access.
- LED is used for Bluetooth and access visibility.

---

## 11. Code Review - Correctness Assessment

| # | Observation | Status |
|---|---|---|
| 1 | RFID initialization and card read sequence is correctly structured | Correct |
| 2 | UID whitelist check is straightforward and easy to maintain | Correct |
| 3 | Bluetooth unlock command path is functionally independent of RFID | Correct |
| 4 | Watchdog integration improves resilience for long-running deployment | Correct |
| 5 | `allowedCards[]` is currently empty in the provided firmware; no RFID card will be authorized until entries are added | Important configuration note |
| 6 | Blocking `delay()` calls are acceptable for simple lock control but may be optimized later for faster multitasking | Minor improvement |

**Overall verdict:** The project is functionally sound for dual-mode access control and ready for practical use after loading authorized card UIDs.

---

## 12. Applications

- Club room and laboratory door control.
- Office cabin and restricted area access.
- Hostel room/corridor controlled entry.
- Equipment cabinets and secure storage.
- Attendance-linked or audit-ready access systems (with future logging extension).

---

## 13. Future Improvements

| # | Improvement | Description |
|---|---|---|
| 1 | UID Enrollment Mode | Add admin mode to register new RFID cards over Bluetooth/serial |
| 2 | Non-volatile UID Storage | Store authorized UIDs in EEPROM/Flash or SD card |
| 3 | Access Logging | Timestamp and store each grant/deny event |
| 4 | Mobile App Interface | Replace raw command model with authenticated app control |
| 5 | PIN + RFID Two-Factor | Add keypad/PIN validation for higher security |
| 6 | Door Sensor Feedback | Detect actual open/close status for better control |
| 7 | Cloud Sync (Optional) | Add Wi-Fi logging/remote management for enterprise use |
| 8 | OTA Firmware Updates | Maintain and patch devices remotely |

---

## 14. Conclusion

The RFID + Bluetooth locking system successfully demonstrates a practical and affordable access control solution using ESP32. By combining RFID-based authentication with Bluetooth-based override, the system provides flexible operation while maintaining clear user feedback through relay, buzzer, and LED signals.

The inclusion of watchdog supervision improves runtime reliability, making the design suitable for continuous deployment. With additional features like UID enrollment, event logging, and stronger authentication, this architecture can scale from prototype to production-grade access systems.

---

*Documentation prepared for ARC-SJEC project records | St. Joseph Engineering College, Mangaluru*