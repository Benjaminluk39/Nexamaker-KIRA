# KIRA 🐾 — A 9-Channel Mechanical Desktop Cat Robot (ESP32-P4 + Custom eFuse Carrier + Modular Swappable Shell)

<p align="center">
  <b>English</b> | <a href="./README.zh-CN.md">简体中文</a>
</p>

![Platform](https://img.shields.io/badge/MCU-ESP32--P4%20%2B%20ESP32--C6-blue)
![Actuators](https://img.shields.io/badge/Motion-9x%20Hardware%20MCPWM-orange)
![Vision](https://img.shields.io/badge/Camera-OV5647%20In--Eye-green)
![Status](https://img.shields.io/badge/Status-Mass%20Production%20%7C%20Pre--Order%20Open-brightgreen)
![Dispatch](https://img.shields.io/badge/Dispatch-Ships%20in%203--5%20Days-informational)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./kira-hero.jpg" alt="Kira latest production-intent shell on desk" width="340" /><br />
      <sub><b>Latest Production-Intent Shell</b> — compact silhouette, flush split mouth &amp; in-eye OV5647 camera</sub>
    </td>
    <td align="center" width="50%">
      <!-- Optional full-desk version with coding bot also available as ./kira-demo.gif -->
      <img src="./kira-solo.gif" alt="Kira solo real-speed mechanical close-up" width="340" /><br />
      <sub><b>Real-Speed Mechanical Close-Up (Early Prototype)</b> — in-eye OV5647 gaze shift &amp; mechanical eyelid blink</sub>
    </td>
  </tr>
</table>

Hi GitHub 👋

Most desktop AI companions slap an OLED screen on a plastic box and call it a robot. We wanted something that actually **moves like a creature** — real mechanical eyelids, dual articulated ears, a voice-driven jaw, a geared neck, and an eyeball with a camera mounted right inside it.

This is our first public post introducing **Kira** (by **nexamaker**): a 9-channel mechanical desktop cat robot built from the ground up with a custom 4-layer power-protected carrier PCB, an ESP32-P4/C6 compute stack, and a collision-verified modular shell architecture.

> 🚀 **Entering Mass Production — Pre-Orders Open Now**  
> 📦 **Dispatch:** Ships in **3–5 days**  
> 🔗 **Pre-Order & Details:** [nexamaker.com/products/kira](https://nexamaker.com/products/kira) *(US$249 · Free standard shipping / Optional DHL +US$25)*

---

## 🧠 System Architecture

```text
                    +-------------------------------------------+
                    |      Waveshare ESP32-P4-WIFI6 Module      |
                    |   ESP32-P4 (32MB Flash) + ESP32-C6 (WiFi6)|
                    +-----+---------------+---------------+-----+
                          | MIPI-CSI      | I2S (24kHz)   | 9x Native MCPWM
                          v               v               | (GPIO 20-23,28,29,49-51)
                +------------------+  +--------------+    v
                |  OV5647 Camera   |  | ES8311 Codec |  +-----------------------+
                | (Inside Moving   |  | Mic + Speaker|  |  2x SN74LVC244A Bus   |
                |  Left Eyeball!)  |  | WakeNet/AFE  |  |  Buffers + HW Gate    |
                +------------------+  +--------------+  |  (GPIO3 Motion Enable)|
                                                        +-----------+-----------+
                                                                    |
  5V Input --> [NEXA R08A 4-Layer Carrier PCB (1/0.5/0.5/1oz)]      v
                 |-- Branch 0: TPS259474L eFuse (~2.78A) --> P4 VSYS
                 |-- Branch 1: TPS259474L eFuse (~3.67A) --> Servo Rail S1 (CH0-2)
                 |-- Branch 2: TPS259474L eFuse (~3.67A) --> Servo Rail S2 (CH3-5)
                 |-- Branch 3: TPS259474L eFuse (~3.67A) --> Servo Rail S3 (CH6-8)
                 +-- Shared PG (GPIO27) + Rail Req (GPIO26) + 5x Debug LEDs
```

---

## ⚙️ Hardware & Mechanical Deep-Dive

### 1. Why We Ditched PCA9685 & Built the R08A 4-Layer Carrier Board
Driving 9 micro-servos alongside a high-speed MCU, camera stream, and Wi-Fi radio from a single 5V rail is notorious for inrush brownouts and I2C bus stalls. On our custom **R08A 4-layer PCB** (`1 / 0.5 / 0.5 / 1 oz`, `1.6 mm`):
- **Direct Hardware MCPWM:** All 9 channels (`TS90MD` servos) run straight off ESP32-P4’s native MCPWM peripheral (9 of 12 hardware generators used) through dual `SN74LVC244A` buffers with `100 Ω` series termination — zero I2C latency, zero CPU bit-banging.
- **4-Branch Latching eFuse Protection:** Four `TI TPS259474L` eFuses isolate the P4 logic rail (`~2.78 A` nominal trip) from three grouped 3-servo power rails (`~3.67 A` nominal trip each), backed by `470 µF` local bulk capacitance per branch and 5 hardware diagnostic LEDs (`IN / P4 / S1 / S2 / S3`).
- **Hardware Safety Gating:** A shared Power-Good (`GPIO27`) and explicit hardware motion gate (`GPIO3`) keep all servo outputs physically gated off during boot/reset or power faults.

### 2. 9-Channel Actuator Map & Frozen Mechanical Skeleton
Kira’s internals are built around a **32+ part standardized mechanical skeleton** (`55.0 mm` pupil distance, `Ø92 mm` 16-roller bearing yaw turntable, geared pitch/roll neck tower, and dual non-parallel R8 ear pivot axes):

| Ch | Role | Mechanical Subsystem |
| :---: | :--- | :--- |
| `CH0` | **Head Pitch** | Geared neck pitch carrier (nodding) |
| `CH1` | **Base Yaw** | 16-roller bearing desktop turntable (in-place rotation) |
| `CH2` | **Mouth** | V10 split-screw mouth linkage (unidirectional open, PCM-amplitude driven) |
| `CH3` | **Left Eye** | `Ø30 mm` moving eyeball housing the **OV5647 camera** |
| `CH4` | **Right Eye** | Synchronized `Ø30 mm` moving eyeball |
| `CH5` | **Left Ear** | Independent articulated ear carrier |
| `CH6` | **Right Ear** | Independent articulated ear carrier |
| `CH7` | **Eyelids** | Linked curved eyelid assembly (`-25°..+25°` blink sweep) |
| `CH8` | **Head Yaw / Tilt** | Geared neck lateral/roll articulation |

### 3. Code-Driven CAD & Zero-Interference Modular Shell Pipeline
Instead of hand-tweaking decorative covers that bind during blinks or ear swings, Kira’s outer shell is generated by a **parametric Python / SDF pipeline** around the frozen skeleton:
- **5-Part Modular Enclosure:** `HEAD_FRONT`, `HEAD_REAR`, `BODY_FRONT`, `BODY_REAR`, plus a `~1 g` **V10 split-screw front mouth shield** (mating to the rear S-rod via a dual-wedge pocket + `Ø2.1 mm` blind pilot hole — swap character mouths without touching the drivetrain).
- **Volumetric Collision Gating (`manifold3d`):** Every shell revision is verified to **`0.0000 mm³`** intersection across static assembly, `-25°..+25°` eyelid blink, `-2°..+20°` ear swing, `0°..+30°` mouth opening, `360°` base yaw, and rigid-body slide-on assembly paths.
- **Print-Engineered for Makers:** All 5 shell pieces nest onto a **single `256 × 256 mm` build plate** (`~186 g` PETG, `~7.5 h` on a `0.4 mm` nozzle) with 12 counterbored mounting bosses and a rear `54 × 24.5 mm` PCB service/power window.

---

## 💻 Firmware & Control Stack (`ESP-IDF 5.5.4`)

- **On-Device Voice & Vision:**
  - Local wake-word detection (**`"Hey Kira"`**) via Espressif `WakeNet / AFE` (`24 kHz` I2S via `ES8311`).
  - Cloud conversational voice Q&A & snapshot visual Q&A over `2.4 GHz Wi-Fi` (Xiaozhi online service).
  - On-device face position detection (`esp-dl` human face detect on `320×180` frames fed from a `1920×1080` OV5647 pipeline).
- **Motion Control & Next-Gen Tracking Architecture (`Fresh / R18` branch in active development):**
  - **Inrush-Safe Bring-Up:** Staged power-rail activation (`300 ms` PG settle → `450 ms` per-channel bring-up) + per-tick update budgeting (max 2 servo updates per `20 ms` frame) with pulse-domain acceleration/braking envelopes.
  - **Moving-Camera Gaze Compensation:** Because the OV5647 rides inside the *moving* left eye, naive visual servoing oscillates. Our new `Fresh / R18` tracker pairs a 3-buffer latest-frame mailbox with command-history latency compensation, **One Euro adaptive filtering**, and eye-first tracking with hysteresis handoff to the rotating base.
  - **Arbitration Stack:** Deterministic priority (`Power/Fault/Sleep > Probe > Transient Gesture > Persistent Expression > Gaze Tracking`), with independent PCM-envelope jaw modulation and randomized organic blinking (`2.8–6.5 s` interval).
- **Maker Control Interfaces:**
  - Phone-browser Wi-Fi provisioning (no mandatory mobile app).
  - Serial JSON (`115200 baud`) & local HTTP Web Console (`:8080` on the Fresh branch) for per-channel probing, calibration, camera preview, and choreography:

```json
NEXA_FRESH {"command":"status"}
NEXA_FRESH {"command":"expression","name":"curious"}
NEXA_FRESH {"command":"action","name":"nod"}
NEXA_FRESH {"command":"tracking","enabled":true}
```

---

## 🔍 Radical Honesty: What Kira Is (and Isn't)

We hate overhyped robotics marketing, so here are the real engineering boundaries of this edition:
- **Tabletop, not legged/wheeled:** The base rotates in place on your desk; Kira does not walk around the room.
- **Face *position*, not identity:** On-device vision detects where a face is in the frame to steer gaze — it does **not** enroll identities or recognize who you are.
- **Cloud AI, local wake-word:** Wake-word detection and face localization run locally; open-ended voice Q&A and visual Q&A require `2.4 GHz Wi-Fi` and an active online service (not an offline local LLM).
- **Audio-envelope mouth:** The jaw moves dynamically with spoken audio amplitude, not phoneme-level lip-sync.
- **Pure mechanical focus:** No capacitive touch pads, no screen face, no BLE app — every dollar of BOM went into real mechanics, eFuse power protection, vision, and voice.

---

## 🗺️ Roadmap & Pre-Order

We’re building Kira as a **platform**, not a sealed black box:
1. **Complete Kira Robot *(Mass Production · Pre-Order Open)*** — Ships in **3–5 days** → [nexamaker.com/products/kira](https://nexamaker.com/products/kira)
2. **Kits & Bare Parts *(Next)*** — Carrier boards, mechanical kits, and spares for builders.
3. **Swappable Character Shell Ecosystem *(Roadmap)*** — Custom shells built on the same frozen skeleton & V10 split-mouth interface.

Drop a ⭐ **Star** if you love real mechanical desktop robots, and let us know in the comments/Discussions:
- What custom character shell would you put on this 9-channel skeleton?
- Which hardware/firmware docs would you like us to share first?
