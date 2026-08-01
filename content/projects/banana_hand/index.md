---
title: "BananaHand: Open Source Anthropomorphic Robotic Hand"
date: 2025-08-05
type: 'project'

tags: ["Rust", "KiCAD", "Robotics", "Embedded"]

weight: 1

summary: "An open-source humanoid hand that combines proportional design, dexterity, tactile sensing, and affordability."
description: "An open-source humanoid hand that combines proportional design, dexterity, tactile sensing, and affordability."
---

## Background

For our final-year engineering project, my team and I built **BananaHand**, a fully open-source humanoid robotic hand designed for dexterous manipulation research. The goal was to create something more capable than a simple parallel gripper, but far more accessible than commercial anthropomorphic hands that can cost tens of thousands of dollars and are difficult to modify.

The final system is a five-finger humanoid hand with 16 degrees of freedom, 6 degrees of actuation, integrated tactile sensing, a custom palm-mounted control board, Rust firmware, and a ROS 2 software stack for teleoperation and grasp selection. More importantly, the full project was built around reproducibility: the CAD, PCB files, firmware, software, BOM, and assembly resources are open-source so that future teams can build on the platform instead of starting from scratch.

{{<github repo="bananaHand-project/bananaHand" showThumbnail=false >}}

![BananaHand holding everyday objects.]( bh_grasping_objects.jpg)

## Project Summary

Robotic manipulation research has a hardware problem. When we looked into the space, we found that existing options tend to fall into two extremes. On one end, there are relatively cheap humanoid hands, but they often lack the dexterity, sensing, robustness, or documentation needed for meaningful research. On the other end, there are highly capable open-source and commercial hands, but many are too expensive or difficult to reproduce for smaller labs, startups, and student teams.

BananaHand was our attempt to sit in the middle of that tradeoff.

We wanted a hand that was:

* human-proportional enough to interact naturally with everyday objects
* dexterous enough to perform common grasp families
* robust enough for repeated testing
* electrically and mechanically compact enough to mount on a lightweight robot arm
* inexpensive enough that other teams could realistically build one
* open-source across the mechanical, electrical, firmware, and software stack

The final prototype demonstrated five target grasp types: pinch, tripod, hook, cylindrical, and spherical. It used Actuonix PQ12 linear actuators to drive the fingers through linkage mechanisms, measured contact through force-sensitive resistors in the fingertips and palm, and communicated with a host computer through a ROS 2 interface.

At the system level, BananaHand was able to hold representative everyday objects, sustain a textured cylindrical payload of about 5 lb, complete 100+ full-power open-close cycles without visible or functional damage, and return live position, force, and current telemetry during operation.

<!-- markdownlint-disable MD034 -->
{{< video
  src="bh-demo-video.mp4"
  autoplay=true
  muted=true
  loop=true
  controls=false
  caption="Video demo of hand teleportation (left live feed, right telemetry UI + webcam teleop feed). "
>}}
<!-- markdownlint-enable MD034 -->

## Design Overview

BananaHand is split into four major layers: mechanical design, electrical hardware, embedded firmware, and high-level software. I’ll keep this section high-level, since the diagrams and photos show the architecture more clearly than a long written breakdown.

{{< expandable-h title="Mechanical" level="3" defaultOpen="false" >}}

Mechanically, BananaHand uses a five-finger anthropomorphic layout. Each of the four fingers is driven by a compact linear actuator through a coupled linkage mechanism. The MCP joint is actively driven, while the PIP and DIP joints follow through the linkage geometry. This allowed the hand to get human-like finger curling from a relatively small number of actuators. The linkage design is heavily inspired by the [research paper published by Uikyum Kim and Dawoon Jung on linkage-driven robotic hands](https://www.nature.com/articles/s41467-021-27261-0#author-information).

{{< columns >}}
![Full hand CAD model](final_hand_design.png "CAD assembly screenshot.")
{{< column >}}
![Finger linkage mechanism.](finger-linkage-images.png "Finger linkage cross-section.")
{{< endcolumns >}}

The thumb uses a modified version of the same linkage idea, with a second actuator dedicated to opposition. That thumb opposition axis is what lets the hand move beyond simple wrap grasps and perform more useful interactions like pinch and tripod grasps.

Most of the custom mechanical components are FDM 3D printed, with off-the-shelf fasteners, pins, bushings, washers, and actuators used where possible. Protective shells cover the palm, back of hand, and fingers, protecting the internal mechanisms while also creating more realistic and practical contact surfaces for grasping.

{{< /expandable-h >}}

{{< expandable-h title="Electrical" level="3" defaultOpen="true" >}}

The electrical system is built around a custom main board mounted directly in the palm of the hand. The board consolidates power distribution, motor driving, actuator position sensing, motor-current sensing, force-sensor acquisition, and external communication.

![Simplified electrical block diagram.](simplified-elec-block-diagram.png "Simplified electrical block diagram.")

The board takes a single 12 V input. The PQ12 actuators run from the 12 V rail, while an onboard buck converter generates 3.3 V for the microcontrollers and logic-level electronics.

The final architecture uses two microcontrollers. An STM32G474 acts as the primary controller, handling host communication, motor control, position feedback, current feedback, and telemetry. An STM32C071 acts as a dedicated force-sensing front end, reading the fingertip and palm FSRs and streaming force data to the G4.

The motor drive stage uses DRV8876 H-bridge drivers. Six drivers are used for the current hand build, with eight motor-driver circuits present on the board. Each actuator gets PWM drive signals, analog position feedback from the PQ12’s built-in potentiometer, and current-sense feedback from the motor driver. The board also exposes UART, CAN, and half-duplex RS485 so the hand is not locked into a single integration path.

{{< /expandable-h >}}

{{< expandable-h title="Software" level="3" defaultOpen="false" >}}

On the high-level software side, the project includes two main user-facing paths.

The first is vision-based teleoperation. A webcam tracks a human operator’s hand, extracts hand landmarks, normalizes finger motion, and maps that motion into actuator commands for BananaHand. This gave us a lightweight control method that did not require a glove, markers, or a motion-capture system.

![Vision-based teleoperation pipeline overview.](vision-based-teleoperation_white.png "Vision-based teleoperation pipeline overview.")

The second is a scan-based grasp-selection pipeline. Using RGB-D data from a RealSense camera, the software reconstructs a partial point cloud of an object, removes the table plane, extracts geometric descriptors, and classifies the object into one of the supported grasp families. Instead of using a trained model, we used a rule-based geometric classifier so the decisions were interpretable and easier to debug within the project timeline.

![Autonomous grasping pipeline overview.](autonomous_grasping_pipeline-compact.png "Autonomous grasping pipeline overview.")

{{< /expandable-h >}}

{{< expandable-h title="Firmware" level="3" defaultOpen="true" >}}

The firmware is the bridge between the ROS-side software and the physical hardware. Commands arrive from the host, sensor readings are collected from the board, control loops compute motor outputs, and telemetry is sent back for visualization and debugging.

The final firmware is written in Rust using Embassy. There are two firmware targets: one for the STM32G474 primary controller and one for the STM32C071 sensing controller. The C0 samples 10 force-sensitive resistor channels and streams packed 12-bit readings to the G4. The G4 runs concurrent tasks for command reception, telemetry transmission, force-packet reception, position ADC sampling, current ADC sampling, and actuator control.

The main control loop runs at 200 Hz. It supports both position control and force control. In position mode, commands are interpreted as actuator position targets. In force mode, commands are interpreted as force targets for channels with force feedback. In both cases, the firmware converts the controller output into motor-driver PWM commands.

![Software architecture overview.](sw-arch-diag.jpg "Software architecture overview.")

{{< /expandable-h >}}

## A Deeper Look At My Contributions

My main ownership areas were the electrical subsystem and embedded firmware. I was the only team member working directly on the electrical design, so I was responsible for turning the hand’s system requirements into a real PCB architecture that could fit inside the mechanical envelope and support the firmware, controls, and software goals.

That meant the electrical design could not be done in isolation. The PCB had to match the actuator choices from the mechanical team, fit into the palm packaging, expose the right signals for firmware, provide enough observability for tuning and debugging, and remain simple enough to one-shot design and bring up within 2-months.

I also wrote a significant portion of the firmware, especially the low-level embedded infrastructure needed to drive the actuators. For me, the most technically interesting part of that work was building a custom HAL layer for the STM32G474 HRTIM peripheral so it could be used cleanly from the Embassy-based firmware stack.

![bananaHand with palm cover removed.](hand-teardown.jpg "bananaHand with palm cover removed.")

### Firmware

The firmware had to turn the electrical system into an actual controllable robotic hand. At a high level, that meant coordinating host commands, actuator position feedback, motor-current readings, force-sensor data from the second MCU, control-loop outputs, and telemetry back to the PC. This combination of concurrent sensing, communication, and control made the overall firmware architecture as important as the individual peripheral drivers.

#### Embedded Rust

I chose to write the firmware in Rust using Embassy because its async execution model fit the structure of the system. The hand needed to receive commands, sample sensors, process force data, run control loops, and transmit telemetry as largely independent activities. A conventional RTOS could handle the same workload using blocked threads, but I would have needed to configure per-thread stacks and priorities alongside the usual synchronization and shared-state ownership. Embassy instead represents each async task as a compiler-generated state machine that stores the state required across suspension points. Tasks are statically allocated without requiring a heap and are repolled when an interrupt, timer, channel, or other event marks them ready, which maps naturally to firmware that spends much of its time waiting for UART data, DMA transfers, timers, or peripheral interrupts. Embassy is cooperative by default, so long-running synchronous work can delay other tasks on the same executor, but the model suited this system because its most timing-sensitive workload was a 200 Hz control loop and most communication and sensing operations were event driven. The [Tweede Golf comparison of Embassy and Rust with FreeRTOS and C](https://tweedegolf.nl/en/blog/65/async-rust-vs-rtos-showdown/) provides a useful introduction for readers interested in exploring the tradeoffs between async embedded Rust and a conventional RTOS in more detail.

Rust also helped by moving several common firmware errors into the compiler. Ownership, borrowing, lifetimes, mutability rules, and type checking made shared-state relationships explicit and prevented many memory-safety, aliasing, and data-race errors in safe code. Compilation did not guarantee correct hardware configuration, timing, protocol handling, or control behaviour, but once the ownership and type relationships were valid, most remaining issues came from incorrect assumptions about the hardware rather than accidental memory or state-management mistakes.

The main disadvantage was the relative maturity of the embedded Rust ecosystem. At the time I wrote the firmware, Embassy did not provide a high-level STM32G474 HRTIM driver suitable for the hand’s multi-channel PWM architecture. The peripheral was exactly what I wanted for generating many PWM channels, but the abstraction I needed did not exist yet.

So I wrote it.

#### The custom HRTIM HAL

The hand uses DRV8876 H-bridge motor drivers, and each driver needs two PWM control inputs. With eight actuators to control, that meant a lot of PWM outputs. The STM32G474 has a High Resolution Timer peripheral that is well suited to this kind of motor-control workload. It provides multiple subtimers, each with PWM-capable outputs, and it is intended for applications like motor control and power conversion.

The hard part was that HRTIM is not shaped like a basic timer channel. A usable output depends on several pieces lining up: the global HRTIM clock enable, the master enable bit, each subtimer’s counter enable, prescaler and period registers, output set/reset events, compare registers, output-enable bits, and the GPIO alternate-function mapping for the selected pins. I only needed a narrow subset of that complexity: continuous PWM outputs with a fixed period and duty-cycle updates through compare registers.

I wrote a small `no_std` HAL crate around that subset. The main abstraction is `HrtimCore`, which is parameterized over the six HRTIM subtimers. A newly created core starts with every subtimer represented as `NoTimer`. Builder methods such as `add_tim_a_ch1_ch2()` consume the core and return a new core type where subtimer A has been replaced by a concrete `SubTimerAConfig<Ch1, Ch2>`. In other words, the configured state of the peripheral is carried in the Rust type itself.

The same pattern is used one level lower for channels. A subtimer configuration starts with `NoChannel` markers, and adding a pin changes the channel type from absent to present. The pin arguments are constrained by Embassy’s HRTIM pin traits, such as `ChannelAPin<HRTIM1>` or `ChannelAComplementaryPin<HRTIM1>`, so the compiler rejects pins that cannot physically serve as that HRTIM output. That prevents an entire class of board-map mistakes from becoming runtime debugging problems.

Activation is also explicit. Calling `split_active()` consumes the configured `HrtimCore`, performs the hardware setup for each configured subtimer, and returns active PWM handles. Unconfigured subtimers become `NoTimerActive`, not fake PWM objects. Configured subtimers become concrete handle types like `SubtimerAPwm<Ch1, Ch2>`, and channel methods such as `ch1_en()` or `ch1_set_dc_percent()` only exist when the corresponding channel type satisfies the right HRTIM pin trait. If a channel was never configured, there is no method available to drive it.

That structure made misuse nearly impossible in the rest of the firmware. The application code does not pass around raw subtimer letters, channel numbers, GPIO ports, alternate-function values, or compare-register indices. It receives typed PWM handles that only expose the operations valid for the configured hardware ([see my post on type-states in embedded applications for more details](https://simongorbet.com/projects/lis3dh_driver/)).

The duty-cycle path is deliberately simple. Each active subtimer handle stores its period and prescaler, and duty updates write compare values derived from a 0-100 percent command. The HAL accounts for the output mode it configured: the output is set on the period event and reset on the compare event, so 0 percent and 100 percent need explicit handling rather than falling out of the linear calculation by accident.

This was one of my favorite parts of the project because the abstraction boundary was so concrete. HRTIM is powerful but easy to misconfigure if every call site has to remember the register model. The HAL turns the parts I cared about into a type-checked construction process: choose valid pins, build configured subtimers, activate them once, and then use only the PWM handles that actually exist.

<!-- markdownlint-disable -->
{{< codetabs default="With HAL" >}}
{{< codetab title="With HAL" lang="rust" >}}
let prescaler = HrtimPrescaler::DIV32;
let period = period_reg_val(
    clocks(&p.RCC),
    APBPrescaler::DIV1,
    prescaler,
    Hertz(20_000),
)?;

let (tim_a, _, _, _, _, _) = HrtimCore::new()
    .add_tim_a_ch1_ch2(p.PA8, p.PA9, period, prescaler)
    .split_active()?;

tim_a.ch1_en();
tim_a.ch2_en();

tim_a.ch1_set_dc_percent(50);
tim_a.ch2_set_dc_percent(75);
{{< /codetab >}}

{{< codetab title="Without HAL" lang="rust" >}}
// PAC-style setup for HRTIM1 Timer A, channels 1 and 2.
// Illustrative: this is the kind of register choreography the HAL avoids.

let period: u16 = period_reg_val(...)?;

// Enable HRTIM1 and GPIOA.
pac::RCC.apb2enr().modify(|w| w.set_hrtim1en(true));
pac::RCC.ahb2enr().modify(|w| w.set_gpioaen(true));

// Put PA8 / PA9 into alternate-function mode for HRTIM.
pac::GPIOA.moder().modify(|w| {
    w.set_moder(8, pac::gpio::vals::Moder::ALTERNATE);
    w.set_moder(9, pac::gpio::vals::Moder::ALTERNATE);
});

pac::GPIOA.ospeedr().modify(|w| {
    w.set_ospeedr(8, pac::gpio::vals::Ospeedr::VERY_HIGH_SPEED);
    w.set_ospeedr(9, pac::gpio::vals::Ospeedr::VERY_HIGH_SPEED);
});

// Set the correct AF number for HRTIM on these pins.
pac::GPIOA.afr(1).modify(|w| {
    w.set_afr(0, hrtim_af_for_pa8);
    w.set_afr(1, hrtim_af_for_pa9);
});

// Enable the HRTIM master.
pac::HRTIM1.mcr().modify(|w| w.set_mcen(true));

// Configure Timer A.
pac::HRTIM1.tim(0).cr().modify(|w| {
    w.set_cont(true);
    w.set_ckpsc(HrtimPrescaler::DIV32 as u8);
});

pac::HRTIM1.tim(0).per().modify(|w| w.set_per(period));

// Channel 1: set on period, reset on compare 1.
pac::HRTIM1.tim(0).setr(0).modify(|w| w.set_per(true));
pac::HRTIM1.tim(0).rstr(0).modify(|w| w.set_cmp(0, true));

// Channel 2: set on period, reset on compare 2.
pac::HRTIM1.tim(0).setr(1).modify(|w| w.set_per(true));
pac::HRTIM1.tim(0).rstr(1).modify(|w| w.set_cmp(1, true));

// Set duty cycles.
pac::HRTIM1.tim(0).cmp(0).modify(|w| w.set_cmp(period / 2));       // 50%
pac::HRTIM1.tim(0).cmp(1).modify(|w| w.set_cmp(period * 75 / 100)); // 75%

// Enable Timer A counter and outputs.
pac::HRTIM1.mcr().modify(|w| w.set_tcen(0, true));
pac::HRTIM1.oenr().modify(|w| {
    w.set_t1oen(0, true);
    w.set_t2oen(0, true);
});
{{< /codetab >}}
{{< /codetabs >}}
<!-- markdownlint-enable -->
<!-- markdownlint-disable MD013 -->

Ironically, only a few months later, Embassy added proper HRTIM support. That is a little funny, but mostly it is a good sign. It shows how quickly the embedded Rust ecosystem is moving. During the project, writing that HAL was necessary. In a future revision, I would likely replace my custom implementation with the upstream Embassy support once I have the hardware back in hand and can test the migration properly.

#### Tasks, control, and telemetry

The final firmware uses two targets: one for the STM32G474 primary controller and one for the STM32C071 force-sensing controller. This matched the electrical architecture of the board.

The C0 firmware is intentionally narrow. It samples the 10 force-sensitive resistor channels at 200 Hz, packs the 12-bit ADC readings into a compact packet, adds a checksum, and sends the result to the G4 over UART. I thought of it almost like a smart ADC. It does not need to know about grasp modes, host commands, motor outputs, or control loops. Its job is to turn a set of analog force sensors into a clean digital stream. At the start of the project we deliberately left the door open to more advanced force-signal processing, since there was potential to extract more useful information from these relatively cheap sensors. Having a dedicated MCU handle the sensing layer made it much easier to explore, iterate, and eventually deploy more complex processing without interfering with the main control firmware.

The G4 firmware handles the rest of the hand. It receives commands from the host, receives force packets from the C0, samples actuator positions, samples motor currents, runs the control loop, updates the motor PWM outputs, and sends telemetry back to the PC.

The G4 side is where Embassy’s task model helped the most. Host command reception, telemetry transmission, force-packet reception, position ADC sampling, and current ADC sampling can all be treated as separate tasks. Each task updates shared state with the latest value it is responsible for. The control loop then reads snapshots of that state and computes the next motor outputs.

That structure made the firmware much easier to reason about. UART parsing does not block ADC sampling. Telemetry does not block command reception. The force reader can keep ingesting packets from the C0 without being tangled into the control loop. Each part of the system has a clear job, and the control loop only needs to care about the latest coherent view of commands and sensors.

The main control loop runs at 200 Hz. It supports position control and force control. In position mode, the host sends actuator position targets. The firmware reads the PQ12 potentiometer feedback through the G4 ADC channels, converts the raw ADC readings into approximate actuator stroke position, and runs a PID loop for each controlled actuator. In force mode, the host sends force targets, and the controller uses the corresponding FSR readings from the C0 where force feedback exists.

One design choice I like is that host commands are treated as targets, not direct motor outputs. The ROS side does not command motor duty cycle. It says what state it wants the hand to move toward, and the firmware decides how to drive the actuators based on feedback. That makes the firmware the boundary between high-level intent and physical hardware behaviour.

The motor-command layer also intentionally uses meaningful driver states: move in, move out, brake, and coast. That made the control output easier to reason about than raw PWM percentages alone. It also gave the firmware safer behaviour during mode changes. For example, when switching between position and force control, the firmware waits for a fresh command before applying outputs instead of blindly reusing stale command data from the previous mode.

Telemetry became just as important as control. During integration, it was not enough to watch the hand move and guess what was happening. We needed to see what the firmware thought was happening. The G4 sends position, force, and current data back to the host, which let us compare commanded positions against measured positions, check that FSRs responded to contact, and monitor motor-current behaviour during actuation.

That observability was critical during ROS integration. The software could publish commands, the firmware could execute them, and the telemetry stream closed the loop for debugging. The final measured round-trip latency through the ROS-to-firmware-to-ROS path was about 89 ms, which was responsive enough for the teleoperation demo.

The packet design was practical, but not perfect. Early in development, we chose COBS framing because we had not finalized exactly what the host packets would look like. COBS gave us a flexible and reliable way to frame variable packet contents over UART while the protocol was still moving. Then, as often happens, the temporary thing became the thing. The project timeline was short, everyone was stretched thin, and the protocol worked well enough for the demo, so it stayed.

It is funny how tech debt can show up even in a short project. The packet structure is one of the first things I want to clean up when I have time again and physical access to the hand. At the moment, I have moved to the US and the hardware is still in Canada, so protocol cleanup is waiting until I can properly test changes on the real system.

#### What worked and what I would improve

Overall, the firmware architecture worked well for the MVP. The two-MCU split was manageable, Embassy tasks matched the structure of the system, the 200 Hz control loop was sufficient for the actuators, and the telemetry path gave us the visibility needed to debug the integrated hand.

There are still several things I would improve in a next revision.

The communication protocol should be hardened. The current packet structure was good enough for development and demonstration, but a more mature release should include stronger CRCs, sequence IDs, ACK/NACK behaviour, command timeouts, and explicit fault states. I would also revisit whether COBS is still necessary now that the actual packet structure is better understood.

The current-sensing path should be used more actively. Right now, current feedback is mostly telemetry and future potential. A better controller could use it for overcurrent protection, stall detection, load estimation, and more intelligent grasp behaviour.

I would also add a more formal calibration procedure. The firmware currently uses simple conversions from ADC counts to estimated actuator position or force. That was fine for an MVP, but a research platform should have per-actuator and per-sensor calibration so telemetry is more meaningful and repeatable across different builds of the hand.

Even with those future improvements, the firmware reached the most important milestone: it turned a custom PCB, six actuators, ten force sensors, and a ROS command stream into a functioning robotic hand.

### Electrical

The electrical design started from a simple  requirement: the hand needed one compact board that made the whole system usable. It had to drive the actuators, read position feedback, read tactile sensors, provide telemetry, communicate with a host computer, and physically fit inside the palm.

{{< columns >}}
![Front photo of PCBA labeled.](Front-PCBA-with-callouts.png "Front photo of PCBA labeled.")
{{< column >}}
![Back photo of PCBA labeled.](Back-PCBA-with-callouts.png "Back photo of PCBA labeled.")
{{< endcolumns >}}

#### You only get one shot -- Eminem

The difficult part was that I had to one-shot the design. In a normal product cycle, you would expect at least one PCB revision after bring-up. For capstone, that was not realistic. The schedule was short, the mechanical design was still moving, firmware needed hardware to develop against, and PCB fabrication landed in the worst part of the calendar. Lunar New Year overlaps with some of the most important months of the capstone timeline, which makes overseas PCB fabrication and assembly timing even less forgiving. A board respin late in the term would not just have been inconvenient, it would have missed the window for integration entirely.

That changed how I approached the design. I could not treat the custom PCB as the first time the circuits were tested. Before committing to the board, I used development hardware and breakout boards to validate as much as possible: STM32 Nucleo boards, DRV8876 motor-driver breakouts, Actuonix interface boards, and simple FSR test circuits. These setups were never meant to look like the final hand, but they let me check the important assumptions while the PCB was still being designed and while we were waiting on fabrication.

This also affected component selection. Wherever possible, I wanted parts that had development boards, breakout boards, example circuits, or at least a clear path for bench validation. This strategy was not just for convenience, but also risk management. If a part could not be prototyped before the PCB arrived, then choosing it meant accepting that the first integrated board would also be the first real test of that subsystem. For a one-shot board, that was a bad trade unless the part was simple enough to trust from the datasheet alone.

#### Embedded architecture and sensor choices

The final architecture uses two MCUs instead. The STM32G474 acts as the primary controller, handling motor control, actuator position sensing, motor-current sensing, host communication, and telemetry. The STM32C071 acts as a dedicated force-sensing controller.

That split worked well because it separated the part of the system that was repetitive and sensor-heavy from the part that needed better timing and peripheral support. The G4 had the compute headroom, ADCs, communication peripherals, and timer resources needed for control. The C0 kept the force-sensing path isolated and gave us flexibility if the FSR data turned out to need more processing than expected.

The force-sensing design was intentionally simple. Each FSR is read through a voltage divider using a 10 kΩ fixed resistor, which provides greater sensitivity at lighter loads. Because the tactile system was intended to detect initial contact and changes in contact force rather than provide precise force measurements, this configuration prioritized responsiveness over measurement accuracy.

FSRs are cheap, thin, easy to mount, and easy to read, but they are not precision load cells. More advanced tactile sensing would have been interesting, especially [Hall-effect-based](https://shadowrobot.com/sensors/) approaches or more mechanically integrated sensors, but that could easily become an entire project on its own. For BananaHand, FSRs were the right level of complexity. They were affordable, reproducible, and good enough for the MVP. The final testing supported that choice: the system detected fingertip activation around 16 g and palm activation around 10 g, which was sensitive enough for early contact detection during grasping.

The actuator choice also shaped the electrical design. We used Actuonix PQ12P linear actuators, which include built-in potentiometer feedback. Earlier in the project, we considered external magnetic encoders for position feedback. They would have provided a cleaner sensing path in theory, but they also would have added cost, routing complexity, mechanical alignment requirements, and another failure mode during integration.

Using the actuator’s built-in potentiometer feedback was a practical and well-matched choice for this system. The PQ12P already provides a reliable internal position signal, which is sufficient for closed-loop control and repeatable actuation at the resolution required for the MVP. Rather than introducing an external encoder system with additional alignment, mounting constraints, and failure points, the design leveraged a sensing mechanism that was already co-located with the actuator’s motion.

Routing the PQ12P feedback directly into ADC channels on the G4 kept the sensing path simple and robust while still giving the firmware the information it needs for stable position control. This approach reduced mechanical and electrical integration complexity, minimized board space usage, and improved overall system reliability by avoiding an additional subsystem that would have required its own calibration and validation effort.

#### Motor drive, power, and interfaces

For motor driving, I used DRV8876 H-bridge drivers because they were simple to integrate while still providing useful control features for the firmware. Each driver is controlled with two PWM inputs, which maps cleanly to the STM32G474 timer outputs and allows forward, reverse, braking, and coasting operation. The choice of the DRV8876 was primarily driven by its integrated current-sense feedback and support for coasting, with the current sense routed to ADC inputs on the G4 for telemetry and future use in stall detection, overcurrent protection, and improved grip control.

I also included eight motor-driver channels even though the final MVP used only six actuators. This additional capacity accounted for the fact that the mechanical design was still changing while the PCB was being developed and that the original design targeted a greater number of actuators. Because this was effectively a one-shot PCB, the small increase in electrical cost and board area was justified by the reduced risk of the mechanism outgrowing the available motor-driver capacity.

The power architecture was designed to minimize complexity while still providing the protection and regulation required by the system. A single 12 V input supplies the actuators directly, while an onboard MPM3610 buck converter generates 3.3 V for the microcontrollers and supporting logic. The estimated system draw was approximately 21 W, corresponding to about 1.75 A from the 12 V source, and the input and 3.3 V rail were protected with resettable fuses selected around this expected operating range.

The PCB had to accommodate several electrical functions within the compact, palm-shaped mechanical envelope. These included motor-current paths, low-level analogue sensor signals, UART communication, CAN and RS485 transceivers, two microcontrollers, debug headers, actuator connections, and FSR inputs. A four-layer stack-up made the required routing density practical while providing more consistent return paths for the mixed-signal circuitry. Although a two-layer design would have reduced manufacturing cost, the additional routing constraints and signal-integrity risk were not justified for a first-revision board of this density.

UART served as the primary development interface because it was straightforward to debug and could connect directly to the ROS serial bridge. CAN and half-duplex RS485 transceivers were also included to support potential integration with robot arms, embedded controllers, and distributed systems where noise immunity and multi-node communication would be more important. These interfaces were not required for the initial demonstration, but their inclusion allowed the same hardware to support applications beyond a bench-top prototype.

#### It works, with almost no mistakes

The assembled PCBA was brought up through a staged validation process because it combined power conversion, mixed-signal sensing, two microcontrollers, motor drivers, and several communication interfaces. Testing began with visual inspection and power-to-ground resistance checks, followed by a current-limited first power-up and validation of the supply rails. The microcontrollers were then programmed through SWD before the PWM outputs, ADC inputs, FSR divider circuits, and inter-MCU UART link were tested independently. Integrated actuator control and telemetry testing were performed only after these lower-level functions had been verified.

The board completed bring-up without requiring any rework that affected its core operation. It powered up correctly, accepted firmware through the debug interfaces, drove the actuators, measured position feedback and force-sensor signals, transmitted telemetry, and fit within the available volume inside the hand.

The first revision still contained several minor implementation issues. Some connector labels and channel conventions could have been more consistent, and one motor-channel mapping required additional care in firmware. These issues did not prevent the system from operating, but they identified clear improvements for a future revision of the schematic, silkscreen, and firmware interface.

The completed board provided the electrical integration layer required to combine the mechanical hand, embedded firmware, and ROS software into a functioning prototype. Its value was therefore not limited to successful PCB bring-up; it enabled the major project subsystems to operate together as a complete robotic hand.

#### Improvements for the next revisionn

The biggest thing that worked was the level of pragmatism in the architecture. The design avoided
The main thing I would improve in a second revision is polish and integration cleanliness. I would fix the connector labelling issues, clean up the channel conventions so the firmware needs fewer hardware-specific corrections, and revisit the connector placement after seeing how the board actually fits into the assembled hand.

I would also make better use of the current-sense hardware. The signals are routed and available, but the MVP mainly used them for telemetry. A more mature version of the hand should use current feedback for protection and control: stall detection, overcurrent limits, grip-load estimation, and fault reporting.

Finally, I would revisit the tactile sensing architecture. The simple FSR divider approach was the right MVP decision, but future versions could justify more advanced sensing if the goal shifts from contact detection to richer manipulation feedback. The important thing is that the first version gave us a working baseline without turning sensing into a separate research project.

## Closing Thoughts

BananaHand was easily one of the most rewarding projects I’ve worked on. It combined mechanical design, embedded electronics, firmware, controls, perception, and system integration into one physical thing that people could actually interact with.

From my side, the most valuable part was owning the electrical system end-to-end and then writing enough firmware to bring that hardware to life. Designing a PCB is one thing; making it drive motors, stream sensor data, survive integration, and respond to a real control stack is the part where the design actually becomes real.

It was also my first serious contribution to an open-source robotics platform. That changed how I thought about the project. The goal was not just to get a demo working for ourselves, but to leave behind something that another team could inspect, build, modify, and improve.

Showing the hand at symposium was a lot of fun. People immediately understood what it was trying to do, and the open-source angle made the project feel larger than a one-off capstone demo. The best outcome would be for BananaHand to become a launch point for future student teams, researchers, and hobbyists working on dexterous manipulation.

Huge thanks to my teammates, mentors, sponsors, and everyone who helped us turn this from a rough idea into a working hand :yellow_heart:

Team members: [Caleb Wong](https://www.linkedin.com/in/caleb-wong-uw/), [Edwin Giang](https://www.linkedin.com/in/egiang/), [Lokesh Patel](https://www.linkedin.com/in/1lokeshpatel/), [Dew Bhaumik](https://www.linkedin.com/in/dew-bhaumik-55309a212/)
