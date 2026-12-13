# Tinaco Water Monitor v2

## Overview

This ESP32-based water monitor extends the Unit 5 project for **MATH 215,
Unit 6: Self-Directed Learning**. An HC-SR04 ultrasonic sensor measures
the distance to the water surface in a straight-walled glass jar. The
firmware combines Unit 5 cylindrical triple-integral equations (depth,
volume, fill percentage, mass, structural weight, and center-of-mass
height) with Unit 6 vector calculus (gravitational potential and the
Fundamental Theorem of Line Integrals) to calculate the pump work
required to lift the water to a simulated rooftop tank.

A 20x4 I2C LCD displays live readings (including pump work in joules),
a Low-Water LED turns on automatically when the fill drops below 20%,
and CSV telemetry streams over USB Serial at 115200 baud. A 9-sample
median filter rejects false wall echoes, and timeout handling reports
sensor faults.

## Hardware & Wiring

### Setup

![Setup image 1: water monitor hardware](images/setup_image_1.jpeg)

![Setup image 2: water monitor hardware](images/setup_image_2.jpeg)

### Components

- ESP32 development board
- HC-SR04 ultrasonic distance sensor
- SunFounder 2004 20x4 I2C LCD
- Low-water warning LED with a 220 Ω current-limiting resistor
- Straight-walled glass jar (calibrated effective inner diameter ~7.6 cm)
- Custom 3D-printed sensor cap, 62.6 mm inner diameter
- 1 kΩ and 2 kΩ resistors for the HC-SR04 echo voltage divider
- Jumper wires and a shared ground

The HC-SR04 `ECHO` pin outputs 5 V logic. The ESP32 uses 3.3 V logic, so
connect `ECHO` through a voltage divider: place a 1 kΩ resistor in series
from `ECHO` to GPIO 27, and connect a 2 kΩ resistor from GPIO 27 to ground.
Do not connect the 5 V echo signal directly to an ESP32 GPIO.

### Pin Connections

| Component | Pin | ESP32 connection |
|:--|:--|:--|
| HC-SR04 | `VCC` | 5 V |
| HC-SR04 | `GND` | `GND` |
| HC-SR04 | `TRIG` | GPIO 26 |
| HC-SR04 | `ECHO` | GPIO 27 through the voltage divider |
| I2C LCD | `VCC` | Supply voltage supported by the LCD module |
| I2C LCD | `GND` | `GND` |
| I2C LCD | `SDA` | GPIO 21 |
| I2C LCD | `SCL` | GPIO 22 |
| Low-Water LED | Anode (`+`) | GPIO 25 through a 220 Ω resistor |
| Low-Water LED | Cathode (`-`) | `GND` |

Use a common ground for the ESP32, sensor, LCD, and LED.

### Schematic

![Wiring schematic for the ESP32, HC-SR04, voltage divider, and I2C LCD](images/schematic.jpeg)

## The Multivariable Calculus Behind It

The tank is modeled as a cylinder with inner radius $R$ and water depth $h$.
The sensor is mounted above the water and measures the distance
$d_{\text{sensor}}$ from the sensor to the water surface.

### Unit 5: Cylindrical Triple Integrals

**Water depth:**

$$
h = \min\left(H_{\max},\,\max\left(0,\,D_{\text{empty}} - d_{\text{sensor}}\right)\right)
$$

Here, $D_{\text{empty}}$ is the calibrated empty baseline, and
$H_{\max} = D_{\text{empty}} - D_{\text{full}}$ is the usable straight-wall
height.

**Volume:**

$$
V(h)
= \int_0^{2\pi}\int_0^R\int_0^h r\,dz\,dr\,d\theta
= \pi R^2 h
$$

With lengths in centimeters, volume is in $\text{cm}^3$ ($1\text{ cm}^3 = 1\text{ mL}$).

**Mass, weight, center of mass, and fill percentage:**

For water density $\rho_0 = 1.00\text{ g/cm}^3$ and $g = 9.81\text{ m/s}^2$:

$$
m_g(h) = \rho_0 V(h), \qquad m(h) = \frac{m_g(h)}{1000}\text{ (kg)}, \qquad W_{\text{struct}}(h) = m(h)g\text{ (N)}
$$

$$
\bar{z}_{\text{cm}}(h) = \frac{h}{2}, \qquad \bar{z}_m(h) = \frac{\bar{z}_{\text{cm}}(h)}{100}, \qquad \text{Fill\%} = \frac{h}{H_{\max}} \times 100
$$

### Unit 6: Conservative Force Field, Potential & Pump Work

To lift water of mass $m$ against gravity from a ground intake ($z = 0$)
to a rooftop tinaco at elevation $H_{\text{roof}} = 3.00\text{ m}$, the
pump applies an upward force field:

$$
\mathbf{F}_{\text{pump}}(x, y, z) = \langle M, N, P \rangle = \langle 0,\,0,\,mg \rangle
$$

**Conservative field verification (curl test):**

$$
\nabla \times \mathbf{F}_{\text{pump}}
= \langle P_y - N_z,\, M_z - P_x,\, N_x - M_y \rangle
= \langle 0,\,0,\,0 \rangle
= \mathbf{0}
$$

Because $\nabla \times \mathbf{F}_{\text{pump}} = \mathbf{0}$ everywhere on
$\mathbb{R}^3$, $\mathbf{F}_{\text{pump}}$ is conservative with scalar
gravitational potential function $f(x, y, z) = mgz$ (with $f(x, y, 0) = 0$).

**Pump work via the Fundamental Theorem of Line Integrals (FTLI):**

Integrating slice-by-slice across the water column connects Unit 5's mass
$m(h)$ and center-of-mass height $\bar{z}_m(h)$ directly into Unit 6:

$$
W_{\text{pump}}(h)
= \int_C \mathbf{F}_{\text{pump}} \cdot d\mathbf{r}
= f(B) - f(A)
= m(h)\,g\left(H_{\text{roof}} + \bar{z}_m(h)\right) \quad \text{(J)}
$$

**Low-water alert rule:**

The warning LED on GPIO 25 turns **ON** whenever $\text{Fill\%} < 20.0\%$
($h < 1.32\text{ cm}$, $V < 59.97\text{ mL}$), signaling that the pump
needs to run.

### Calibration Values

The current values in `tinaco_water_monitor.ino` are:

| Constant | Value | Meaning |
|:--|--:|:--|
| `R_INNER_CM` | 3.80 cm | Effective inner radius (calibrated via pour test) |
| `D_EMPTY_CM` | 9.70 cm | Straight-wall empty baseline (physical floor ~11.4 cm) |
| `D_FULL_CM` | 3.09 cm | Sensor-to-water distance at the 100% full mark |
| `H_MAX_CM` | 6.61 cm | Usable calibrated height |
| `H_ROOF_M` | 3.00 m | Simulated 1-story rooftop tank elevation |
| `LOW_WATER_PCT` | 20.0% | Low-water warning LED trigger threshold |

The ideal cylindrical capacity at the full mark is approximately
$\pi(3.80)^2(6.61) = 299.86\text{ mL}$, requiring $8.92\text{ J}$ of
gravitational pump work from ground intake.

### Math Documentation

The Unit 6 math documentation PDFs are available in [`data/`](data/):

1. [Vector Field, Curl & Gravitational Potential](data/Math%20Documentation%20%28Part%201%20of%203%29_%20Vector%20Field%2C%20Curl%20%26%20Gravitational%20Potential.pdf)
2. [Pump Work via FTLI & Center-of-Mass Link](data/Math%20Documentation%20%28Part%202%20of%203%29_%20Pump%20Work%20via%20FTLI%20%26%20Center-of-Mass%20Link.pdf)
3. [Ready-to-Use Equations Reference](data/Math%20Documentation%20%28Part%203%20of%203%29_%20Ready-to-Use%20Equations%20Reference.pdf)

Previous Unit 5 documentation is archived in [`data/previous_docs/`](data/previous_docs/).

## Firmware Files

- [`tinaco_water_monitor.ino`](firmware/tinaco_water_monitor/tinaco_water_monitor.ino) — Main program. Filters HC-SR04 readings, computes Unit 5 & Unit 6 metrics (including pump work in joules), drives the Low-Water LED on GPIO 25, updates the 20x4 LCD, and streams 9-column CSV telemetry over Serial at 115200 baud.
- [`LCD_test.ino`](firmware/LCD_test/LCD_test.ino) — Checks LCD and I2C communication.
- [`sensor_test.ino`](firmware/sensor_test/sensor_test.ino) — Checks HC-SR04 distance readings and prints them over Serial.

## Validation Results

Pour-test validation was performed in 50 mL increments from 0 to 300 mL
using the straight-walled glass jar and 3D-printed sensor cap. The complete
[pour-test validation workbook](data/Pour-Test%20Validation%20%28MATH%20215%20Unit%206%29.xlsx)
is included in [`data/`](data/).

| Trial | $V_{\text{actual}}$ (mL) | $d_{\text{sensor}}$ (cm) | $h_{\text{calc}}$ (cm) | $V_{\text{calc}}$ (mL) | Fill (%) | $\bar{z}$ (cm) | $W_{\text{pump}}$ (J) | $W_{\text{theory}}$ (J) | Vol Error (mL) | Work Error (%) | Low-Water LED |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| 0 | 0 | 10.70 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | — | ON (1) |
| 1 | 50 | 8.60 | 1.10 | 49.90 | 16.64 | 0.55 | 1.47 | 1.47 | -0.10 | 0.20% | ON (1) |
| 2 | 100 | 7.50 | 2.20 | 99.80 | 33.28 | 1.10 | 2.95 | 2.95 | -0.20 | 0.20% | OFF (0) |
| 3 | 150 | 6.50 | 3.20 | 145.17 | 48.41 | 1.60 | 4.30 | 4.44 | -4.83 | 3.24% | OFF (0) |
| 4 | 200 | 5.20 | 4.50 | 204.14 | 68.08 | 2.25 | 6.05 | 5.93 | +4.14 | 2.09% | OFF (0) |
| 5 | 250 | 4.20 | 5.50 | 249.51 | 83.21 | 2.75 | 7.41 | 7.43 | -0.49 | 0.20% | OFF (0) |
| 6 | 300 | 3.00 | 6.61 | 299.86 | 100.00 | 3.31 | 8.92 | 8.93 | -0.14 | 0.05% | OFF (0) |

- **Mean signed volume error (Trials 1–6):** -0.27 mL
- **Mean pump-work error (Trials 1–6):** 0.99%
- **Low-Water LED verification:** Switched cleanly across the 20% threshold—**ON** at 0 mL (0.00%) and 50 mL (16.64%), **OFF** from 100 mL (33.28%) through 300 mL (100.00%).
- **Calibration note:** The empty straight-wall baseline (`9.70 cm`) differs slightly from the jar's physical floor (`~11.4 cm`) due to the curved glass base and sensor seating offset, while tracking the straight-walled cylindrical region within 0.05%–3.24% work error.

## License

This project is distributed under the [MIT License](LICENSE).