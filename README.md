# Venkatesh Kamatham

**M.Sc. student in Embedded Systems Design at Hochschule Bremerhaven, Germany**

I work where hardware meets software: embedded firmware, autonomous robotics, FPGA/SoC design and functional safety.

I'm looking for a **working student (Werkstudent) job, internship or Master's thesis** in embedded systems, robotics, automotive/ADAS or FPGA design.

[LinkedIn](https://www.linkedin.com/in/venkatesh-kamatham) · [Email](mailto:venkateshkvvn@gmail.com)

## Featured project

### [Webots rover simulation and mapping](https://github.com/VenkateshKVVN/webots-rover-mapping)

*Python, Webots, MQTT, LiDAR, Docker, GitHub Actions · Oct 2025 – Mar 2026*

[![Simulated lab next to the map the rover builds of it](https://raw.githubusercontent.com/VenkateshKVVN/webots-rover-mapping/main/docs/images/mapping-demo.gif)](https://github.com/VenkateshKVVN/webots-rover-mapping)

My part of an eight-person M.Sc. project on autonomous rover navigation. I built the simulation, the MQTT communication design and the mapping.

- Simulated an indoor lab and a rover with front and rear 2D LiDARs in Webots.
- Built a mapping module that turns LiDAR scans and the simulator's pose into an occupancy grid at 15.6 frames per second.
- Measured the finished map against the simulated walls: 4.6 cm median error with 10 cm grid cells.
- Mapped 1,963 frames with none dropped and found 100% of the visible walls. A containerized CI test repeats this drive in headless Webots on every push and fails if the map gets worse.

## Experience

### ideaForge — Embedded Electronics Intern

*Embedded C/C++, ARM Cortex-M / STM32, UART, SPI, I2C, CAN · May – Oct 2024 · India*

- Wrote and debugged Embedded C/C++ drivers on ARM Cortex-M / STM32-class microcontrollers.
- Integrated and troubleshot sensor and board-to-board links over UART, SPI, I2C and CAN.
- Bench-tested hardware with oscilloscopes, logic analyzers, multimeters and programmable power supplies to verify I2C pull-up and CAN termination resistors, and to isolate EMI and brownout faults caused by high-current motor/ESC switching.

## More projects

### Robo-Roller autonomous mobile robot

*Raspberry Pi, Raspberry Pi Pico, C++, Python, AprilTag · Bremen Mechatronics Makeathon, Dec 2026 · Team project*

- Wired and bench-tested the upper deck: time-of-flight sensor, camera, emergency stop and main switch.
- Wrote a Python state machine for person tracking, traffic-sign maneuvers and obstacle avoidance. It was tested against a simulated Pico firmware first, then deployed on the robot.
- Built the robot's A\* path planning.
- Implemented 2D EKF-SLAM with outlier rejection, and a live browser dashboard for telemetry and remote control.

### Building height and acceleration measurement

*Embedded C, ATmega32, ADXL335, MATLAB · Dec 2025 – Feb 2026*

- Built an accelerometer data logger with signal conditioning, calibration, ADC sampling and serial output.
- Estimated velocity and displacement in MATLAB using filtering, drift compensation and numerical integration, and checked the results over repeated elevator rides.

### Safety analysis of a car braking system

*FHA, FMEA, FMES, fault-tree analysis · Oct 2025 – Feb 2026*

- Analyzed a dual-circuit hydraulic brake system and set a target of at most 10⁻⁹ per hour for total loss of braking.
- Identified the tandem master cylinder as a single point of failure, and proposed an independent hand brake with a 500-hour inspection interval to meet the target.

### 2-DOF planar robotic arm

*Kinematics, Lagrangian dynamics, actuator sizing · Oct – Dec 2025 · Design study*

- Derived the kinematics and dynamics of a pick-and-place arm for a 5 kg payload, giving joint torques of 67.5 Nm and 36.6 Nm.
- Sized the motors and gearboxes with a 1.5× safety factor and wrote a parts list of about €1,600.

### 8-bit PRBS generator on Zynq-7000

*VHDL, AXI4-Lite, Vivado, Vitis, bare-metal C · Aug 2025*

- Designed a pseudo-random sequence generator (Fibonacci LFSR) in VHDL and packaged it as a custom AXI4-Lite IP core.
- Wrote the bare-metal C application that controls and verifies it from the ARM Cortex-A9.

### Autonomous vehicle on LEGO Mindstorms EV3

*MATLAB, Stateflow · Jun – Jul 2025*

- Built state-machine control for straight, square and circular paths.
- Wrote the safety requirements and test cases, and validated emergency stop, speed modes and user interaction within ±5% tolerance.

### Grid-connected microgrid study

*HOMER · Oct 2023 – Apr 2024 · Team lead*

- Led the design of a hybrid AC/DC microgrid with solar, wind and grid supply.
- Compared cost and feasibility under different load and renewable scenarios.

## Skills

| Area | Tools and methods |
|---|---|
| **Programming** | Embedded C, C++, Python, VHDL, MATLAB |
| **Embedded hardware** | Zynq-7000 (ARM Cortex-A9), Raspberry Pi, Raspberry Pi Pico, ATmega32, Arduino |
| **Sensors and lab work** | LiDAR, IMU, time-of-flight, accelerometers, encoders, calibration, signal conditioning, oscilloscope, hardware bring-up |
| **Communication** | UART, SPI, I2C, CAN, MQTT, overlay networks |
| **Robotics and control** | SLAM, occupancy grids, sensor fusion, A\* path planning, AprilTag vision, pure pursuit, state-space and discrete control, state machines, kinematics |
| **Safety and testing** | FHA, FMEA, FMES, fault-tree analysis, design assurance levels, SIL and HIL validation, integration testing |
| **Engineering tools** | Vivado, Vitis, Simulink, Stateflow, Webots, LTspice, HOMER |
| **Software tools** | Git, GitHub Actions (CI), Docker, Linux, pytest |
| **Energy systems** | Microgrid design, techno-economic analysis, electrical safety |
| **AI and data** | Generative AI, large language models, data analysis |

## Education

- **M.Sc. Embedded Systems Design**, Hochschule Bremerhaven, Germany (2025 – 2027, in progress)
- **Bachelor's in Electrical and Electronics Engineering**, Guru Nanak Institute of Technology, India (2021 – 2024)
- **Diploma in Electrical and Electronics Engineering**, VNR Vignana Jyothi Institute of Engineering and Technology, India (2018 – 2021)

## Certificates

Career Essentials in Generative AI — Microsoft & LinkedIn (Mar 2024)

## Languages

English (C1) · German (A2)
