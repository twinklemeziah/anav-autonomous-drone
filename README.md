# ANAV – Autonomous Drone Platform

![Domain](https://img.shields.io/badge/domain-UAV%20%26%20Embedded%20Electronics-blue)
![Status](https://img.shields.io/badge/status-documentation%20%2F%20starter-blue)

**ANAV** is an autonomous drone development project focused on integrating UAV flight-control electronics, embedded systems, propulsion, and sensor subsystems.

> *Note:* ANAV is tracked separately from the **ISRO IRoC-U 2025** Mars-themed GPS-denied UAV competition entry (which is not hosted as a standalone repo here).

---

## Core UAV Architecture

| Subsystem | Role |
| :--- | :--- |
| Flight controller | Attitude estimation & flight stabilization |
| IMU | Acceleration and angular-rate sensing |
| ESCs | Brushless motor speed control |
| BLDC motors & propellers | Thrust generation |
| Battery & power distribution | Electrical energy and regulated rails |
| Receiver / telemetry | Operator commands & flight monitoring |

## Flight Control Fundamentals *(Reference)*

- Controlled motions: **Roll, Pitch, Yaw, Thrust**
- Control error: `e(t) = r(t) - y(t)`
- PID stabilization: `u(t) = Kp·e(t) + Ki·∫e(t)dt + Kd·de(t)/dt`

## Repository Structure

```text
anav-autonomous-drone/
├── firmware-config/  # Parameter exports, PID tuning, flight-mode notes
├── hardware/         # Power distribution, ESC/motor specs, wiring diagrams
├── logs/             # Summarized flight test notes (raw .bin/.tlog gitignored)
├── docs/             # Interview prep & individual contribution log
├── LICENSE
└── README.md
```

## Pending Details to Add

- [ ] Exact airframe, flight controller, ESC, BLDC motor, and battery specs
- [ ] Sensor suite and communication links specific to ANAV
- [ ] Clear documentation of individual contribution (separate from IRoC-U)
- [ ] Ground/flight test observations and photos

## License

Released under the [MIT License](LICENSE).
