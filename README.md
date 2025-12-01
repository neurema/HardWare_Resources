ADS1299 product page (TI):
https://www.ti.com/product/ADS1299

ADS1299 datasheet (PDF, TI):
https://www.ti.com/lit/ds/symlink/ads1299.pdf

https://www.ti.com/tool/ADS1299EEGFE-PDK


nRF52840 product page:
https://www.nordicsemi.com/Products/nRF52840

# Neurema EEG Glasses – Hardware Overview & Resource Pack

Audience: hardware / embedded engineers, and anyone you need to convince that this is a serious, technically grounded wearable EEG platform.

---

## 1. System-Level Architecture

Your “Neurema Storm” glasses are a multi-sensor, battery-powered wearable that does all of this:

- Records multi-channel EEG from the scalp (low-amplitude biopotentials in the µV range)
- Optionally records other biosignals (EOG/EMG/etc.) through an instrumentation amplifier
- Tracks head motion via an IMU (accelerometer + gyroscope, optional magnetometer)
- Tracks gaze / pupil (via a small camera + IR illumination)
- Streams data over BLE to the phone/app and optionally runs some on-device processing
- Runs from a small Li-ion / Li-Po battery with proper charging, regulation, and safety

### 1.1 Textual Block Diagram

High-level block diagram (signal flow):

- **EEG Electrodes on frame / around ears / optional headband**
  → ultra-low-noise analog lines  
  → **ADS1299 EEG AFE (8-ch, 24-bit, ΔΣ ADC + PGA)**  
  → SPI digital bus  
  → **Nordic nRF52/nRF53 SoC (MCU + BLE)**  
  → BLE link  
  → **Phone / Tablet (Neurema app)**

- **Aux biosensors (EOG/EMG/etc., optional)**
  → **INA333 instrumentation amplifier**  
  → ADS1299 inputs or separate ADC  
  → nRF SoC

- **Head-motion sensing**
  → **IMU (3-axis accel + 3-axis gyro ± magnetometer)**  
  → I²C/SPI  
  → nRF SoC

- **Pupil / eye-tracking**
  → **Small IR-illuminated camera module**  
  → MIPI/parallel interface or bridge to nRF / companion MCU

- **Power subsystem**
  → Li-ion / Li-Po cell  
  → Charger IC + protection + DC-DC regulators  
  → 3.3 V (nRF, logic, IMU) + analog rails (ADS1299, INA333, reference)

---

## 2. EEG Front End – ADS1299 + Electrodes

### 2.1 ADS1299: What It Is

The **ADS1299** (Texas Instruments) is a low-noise, multi-channel, simultaneous-sampling, 24-bit delta-sigma ADC with an integrated programmable gain amplifier (PGA) and reference, specifically designed for EEG and other biopotential measurements (ECG, EMG, etc.). :contentReference[oaicite:0]{index=0}  

Key characteristics (relevant to your pitch):

- 4/6/8 channels, all sampling simultaneously (good for coherence, connectivity analysis) :contentReference[oaicite:1]{index=1}  
- 24-bit resolution, with on-chip low-noise PGA optimized for microvolt-level signals :contentReference[oaicite:2]{index=2}  
- Designed to connect directly to EEG electrodes without a separate preamp/buffer in many configurations (you still need proper input network and reference design) :contentReference[oaicite:3]{index=3}  
- SPI interface, straightforward to connect to any MCU / SoC (here, your Nordic nRF)

### 2.2 Why This Chip Makes Sense For Neurema

- Industry-standard EEG AFE used in many academic and startup-level wearable EEG projects, so engineers immediately recognize it as “serious” and not some generic ADC. :contentReference[oaicite:4]{index=4}  
- Integrated PGA + simultaneous sampling means fewer external analog parts, smaller PCB, and better channel synchronization.
- Plenty of reference designs and open-source projects use ADS1299, which shortens your hardware design and validation cycle.

### 2.3 Core ADS1299 Resources

**Primary TI docs**

- TI product page (everything in one place – datasheet, app notes, reference designs):  
  `https://www.ti.com/product/ADS1299` :contentReference[oaicite:5]{index=5}  

- ADS1299 datasheet (Rev. C – electrical specs, noise, timing, SPI protocol, etc.):  
  `https://www.ti.com/lit/ds/symlink/ads1299.pdf` :contentReference[oaicite:6]{index=6}  

- TI e-book “Fundamentals of Precision ADC Noise Analysis” (helps justify your SNR/noise design):  
  Linked under “E-book” on the product page above. :contentReference[oaicite:7]{index=7}  

**Evaluation board / reference design**

- ADS1299EEG-FE Performance Demonstration Kit – complete EEG front-end board with schematics & BOM:  
  `https://www.ti.com/lit/ug/slau443a/slau443a.pdf` (User’s Guide) :contentReference[oaicite:8]{index=8}  

This document gives you:

- Proven analog front-end schematic (input resistors, biasing network, reference, right-leg drive)
- PCB layout examples for ultra-low-noise EEG
- Component choices (input protection, anti-aliasing, filters, etc.)

**Example research systems using ADS1299**

- Rashid et al., “An EEG Experimental Study Evaluating the Performance of Texas Instruments ADS1299” – independent evaluation of the chip’s performance for EEG.  
  `https://pmc.ncbi.nlm.nih.gov/articles/PMC6263632/` :contentReference[oaicite:9]{index=9}  

- Uktveris & Jusas, “Development of a Modular Board for EEG Signal Acquisition” – modular EEG board design based on an ADS1298 front-end (architecture similar to ADS1299).  
  `https://www.mdpi.com/1424-8220/18/7/2140` :contentReference[oaicite:10]{index=10}  

---

## 3. Electrodes & Montages (Where Signals Come From)

To make non-engineers understand the hardware, you need to show you’re not just placing random electrodes.

### 3.1 Standard EEG Placement (10–20 System)

The **10–20 system** is the international standard for EEG electrode placement: positions are defined as percentages (10% and 20%) of head distances between anatomical landmarks (nasion, inion, pre-auricular points). :contentReference[oaicite:11]{index=11}  

Useful resources:

- Text + diagrams of 10–20 placement:  
  `https://aset.org/wp-content/uploads/2022/01/10-20_System_Demonstration.pdf` :contentReference[oaicite:12]{index=12}  
- Intro explanation of montages, references, and technical EEG components:  
  `https://www.learningeeg.com/montages-and-technical-components` :contentReference[oaicite:13]{index=13}  

### 3.2 Wearable EEG & Electrode Technology

Wearable EEG reviews that you can cite when you talk about “EEG in real-world, out-of-lab conditions”:

- Casson, “Wearable EEG and beyond” – broad review of wearable EEG hardware with strong focus on electrodes and physical design.  
  `https://pmc.ncbi.nlm.nih.gov/articles/PMC6431319/` :contentReference[oaicite:14]{index=14}  

- Park et al., “Design of Wearable EEG Devices Specialized for Passive BCI” – discusses how to choose electrode configurations for wearable headsets.  
  `https://www.mdpi.com/1424-8220/20/16/4572` :contentReference[oaicite:15]{index=15}  

- Anders et al., “Wearable electroencephalography and multi-modal mental state monitoring” – shows how hardware design affects power, monitoring duration, and multi-modal combinations (EEG + other sensors).  
  `https://www.sciencedirect.com/science/article/pii/S001048252200796X` :contentReference[oaicite:16]{index=16}  

You can say: *“Our electrode layout is a glasses-form-factor adaptation of standard 10–20 placements, optimized with lessons from wearable EEG literature.”*

---

## 4. Instrumentation Amplifier – INA333 (Aux Biosignals / Single-Channel Preamp)

The **INA333** is a low-power, zero-drift instrumentation amplifier. It’s commonly used for biopotentials when you need a precision differential gain stage before an ADC. :contentReference[oaicite:17]{index=17}  

Why it fits your stack:

- Runs from low supply voltages (as low as 1.8 V) and only ~50 µA quiescent current, ideal for wearables. :contentReference[oaicite:18]{index=18}  
- Gain set by a single external resistor (1–1000), so you can tune it for EOG/EMG or other analog sensor inputs.
- Zero-drift architecture maintains accuracy over temperature and time, which matters in a body-worn device.

Core resources:

- TI INA333 datasheet:  
  `https://www.ti.com/lit/gpn/INA333` :contentReference[oaicite:19]{index=19}  

- Alternative PDF copy (robust if TI link is slow):  
  `https://robu.in/wp-content/uploads/2025/03/C19450.pdf` :contentReference[oaicite:20]{index=20}  

Use-case in your narrative:

- “We reserve one channel for an auxiliary instrumentation amplifier (INA333) to support additional biosignals (e.g. eye-movement EOG or EMG) or future sensor expansions, which then feed either the ADS1299 or a secondary ADC.”

---

## 5. Wireless MCU + BLE – Nordic nRF52 / nRF53 Family

This is the digital “brain” of the glasses doing both data acquisition and BLE communication.

### 5.1 nRF52840 (nRF52 Series)

The **nRF52840** is a high-end BLE SoC:

- 64 MHz ARM Cortex-M4F with floating-point and DSP extensions  
- 1 MB Flash, 256 kB RAM  
- Multi-protocol 2.4 GHz radio: BLE 5.x, Bluetooth Mesh, Thread, Zigbee, 802.15.4, ANT, proprietary 2.4 GHz :contentReference[oaicite:21]{index=21}  

This is more than enough to:

- Read SPI data from ADS1299 at 250–500 Hz, multi-channel
- Fuse IMU data
- Optionally run lightweight processing (e.g., band-power, focus metrics)
- Stream to the phone via BLE with good throughput

Core docs:

- Nordic nRF52840 product page:  
  `https://www.nordicsemi.com/Products/nRF52840` :contentReference[oaicite:22]{index=22}  

- nRF52840 product specification (full technical details & peripherals):  
  `https://docs.nordicsemi.com/bundle/ps_nrf52840/page/keyfeatures_html5.html` :contentReference[oaicite:23]{index=23}  

### 5.2 nRF5340 (nRF53 Series – Dual-Core Next Step Up)

The **nRF5340** is a dual-core BLE 5.4 SoC (application core + network core). :contentReference[oaicite:24]{index=24}  

Why you might mention it:

- Gives you headroom for heavier on-device analytics (deep learning / advanced filtering) while keeping the network core dedicated to radio.
- Nordic’s SDK support is strong; migration from nRF52 to nRF53 is manageable.

Core docs:

- nRF5340 DK (dev-board) overview:  
  `https://www.nordicsemi.com/Products/Development-hardware/nRF5340-DK` :contentReference[oaicite:25]{index=25}  

- nRF5340 DK technical documentation:  
  `https://docs.nordicsemi.com/bundle/ug_nrf5340_dk/page/UG/dk/intro.html` :contentReference[oaicite:26]{index=26}  

Narrative line you can use:

> “The EEG front end (ADS1299) is read over SPI by a Nordic nRF52/nRF53 SoC, which simultaneously handles BLE streaming and basic on-device signal processing.”

---

## 6. Inertial Measurement Unit (IMU) – Head Motion & Artefact Tracking

You’re adding an **IMU** (accelerometer + gyroscope ± magnetometer) to:

- Track head orientation and movement during study sessions
- Detect motion artefacts in EEG (e.g., large head turns)
- Potentially correlate focus metrics with head posture

What an IMU is:

- Combines 3-axis accelerometers and gyroscopes (and optional magnetometers) to provide linear acceleration and rotational rate along pitch/roll/yaw. :contentReference[oaicite:27]{index=27}  

Useful IMU resources (generic, vendor-agnostic):

- Comprehensive IMU guide – “What are IMUs and how do they work?”  
  `https://www.jouav.com/blog/inertial-measurement-unit.html` :contentReference[oaicite:28]{index=28}  

- Stanford lecture notes on IMU data and how to read it (good for your firmware person):  
  `https://stanford.edu/class/ee267/lectures/lecture9.pdf` :contentReference[oaicite:29]{index=29}  

- Review of using IMUs for head-motion monitoring (relevant to your glasses form factor):  
  `https://pmc.ncbi.nlm.nih.gov/articles/PMC8708381/` :contentReference[oaicite:30]{index=30}  

- Light tutorial on accelerometer vs gyroscope and typical MEMS parts:  
  `https://www.seeedstudio.com/blog/2019/12/24/what-is-accelerometer-gyroscope-and-how-to-pick-one/` :contentReference[oaicite:31]{index=31}  

You don’t have to commit to a specific IMU in this document; just specify “6-axis IMU (I²C/SPI, 100–400 Hz) integrated near the bridge of the glasses.”

---

## 7. Pupil-Tracking Camera / Eye-Tracking

For pupil/eye tracking, you’re using a **small camera module** plus **IR illumination** pointing at the eyes.

Modern video-based eye trackers:

- Use one or more cameras to capture the eye
- Illuminate the eye with infrared / near-infrared LEDs
- Use algorithms to track the pupil center and corneal reflections (PCCR – pupil-center/corneal-reflection method) :contentReference[oaicite:32]{index=32}  

Good resources to show you’re aligned with current eye-tracking practice:

- Eye tracking overview (Wikipedia – decent quick reference):  
  `https://en.wikipedia.org/wiki/Eye_tracking` :contentReference[oaicite:33]{index=33}  

- Pocket guide to eye tracking technology and device types (remote, mobile, head-mounted, embedded):  
  `https://imotions.com/blog/learning/best-practice/eye-tracking/` :contentReference[oaicite:34]{index=34}  

- Intro to optical eye-tracking: IR illumination + camera + algorithms:  
  `https://www.smarteye.se/blog/introduction-to-eye-tracking-technology/` :contentReference[oaicite:35]{index=35}  

- Bitbrain article on types of eye-tracking devices (head-mounted, embedded – matches your glasses form factor):  
  `https://www.bitbrain.com/blog/eye-tracking-devices` :contentReference[oaicite:36]{index=36}  

You can describe your hardware like this:

> “We integrate a low-power, near-IR camera module with IR LEDs inside the glasses frame. The camera tracks pupil position and size using standard video-based eye-tracking methods (IR illumination + pupil-center/corneal-reflection).”

---

## 8. Power Subsystem – Battery, Charging, Regulation

### 8.1 Battery Choice

- **Single-cell Li-ion or Li-Po** battery is standard for smart glasses / wearable EEG.
- Key considerations: energy density, cycle life, thickness/shape, and **safety certifications** (IEC 62133, UL 1642, UN38.3, etc.). :contentReference[oaicite:37]{index=37}  

Good overviews:

- Role of lithium batteries in smart wearable devices (energy density, form factors, certifications):  
  `https://www.szaspower.com/industry-news/lithium-batteries-for-smart-wearable-devices.html` :contentReference[oaicite:38]{index=38}  

- Design guide for battery safety in wearables (protection IC, thermistor, mechanical safety):  
  `https://oxeltech.de/design-guide-for-battery-safety-in-wearable-electronics/` :contentReference[oaicite:39]{index=39}  

### 8.2 Power Management & Low-Power Design

You need to show that you’re thinking about:

- Ultra-low quiescent current in sleep modes
- Duty-cycling the radio and sensors
- Appropriate DC-DC regulators for analog (ADS1299) vs digital rails (MCU, IMU, camera)

Useful resources:

- “Power management in wearable electronics: strategies for longer life and smarter designs” – high-level but practical.  
  `https://arshon.com/blog/power-management-in-wearable-electronics-strategies-for-longer-life-and-smarter-designs/` :contentReference[oaicite:40]{index=40}  

- Dieffenderfer et al., “Low Power Wearable Systems for Continuous Monitoring of Vital Signs” – explains trade-offs between sensor quality, sampling, and power.  
  `https://pmc.ncbi.nlm.nih.gov/articles/PMC5124429/` :contentReference[oaicite:41]{index=41}  

- Taxonomy of low-power techniques in wearable medical devices (data-driven review):  
  `https://www.mdpi.com/2079-9292/13/15/3097` :contentReference[oaicite:42]{index=42}  

- TI smartwatch battery management reference design (reference for charger + protection + regulators):  
  `https://www.ti.com/lit/pdf/tidub09` :contentReference[oaicite:43]{index=43}  

- TI “Battery management deep dive” training series (for your embedded/power engineer):  
  `https://www.ti.com/video/series/battery-management-deep-dive-on-demand-technical-training.html` :contentReference[oaicite:44]{index=44}  

### 8.3 Battery Management System (BMS)

At minimum, you need:

- Charger IC (linear or switching)
- Battery protection (over-voltage, under-voltage, over-current)
- Optional fuel gauge / coulomb counter

Useful summary:

- BMS explainer:  
  `https://xeratech.in/blogs/battery-management-system-bms-guide` :contentReference[oaicite:45]{index=45}  

---

## 9. End-to-End Wearable EEG Systems & Multi-Modal Examples

To prove you’re not inventing this stack out of nowhere, reference existing multi-modal systems:

- Shin et al., “Wearable EEG electronics for a Brain–AI Closed-Loop System (BACLoS)” – wireless EEG with on-board processing feeding AI.  
  `https://www.nature.com/articles/s41528-022-00164-w` :contentReference[oaicite:46]{index=46}  

- Anders et al. (again), “Wearable electroencephalography and multi-modal mental state monitoring” – examples of combining EEG with motion sensors and other signals.  
  `https://www.sciencedirect.com/science/article/pii/S001048252200796X` :contentReference[oaicite:47]{index=47}  

- Liu et al., 2024, “Design and implementation of a scalable and high-throughput EEG acquisition system” – ADS1299 front-end + microcontroller + expansion to wireless modules.  
  `https://link.springer.com/article/10.1007/s44275-024-00017-w` :contentReference[oaicite:48]{index=48}  

These papers let you say:

> “Our hardware architecture follows the same general principles as recent wearable EEG + AI systems in the literature (ADS1299-class AFE, low-power MCU, wireless link, motion sensing). We extend this with pupil tracking on smart-glasses hardware.”

---

## 10. 60-Second Hardware Pitch You Can Read Out

You can paste this into docs or say it verbally:

> We’re building a battery-powered EEG glasses platform that combines clinical-grade brain signal acquisition with consumer-grade usability.  
>  
> On the analog side, we use Texas Instruments’ ADS1299 EEG front-end – an 8-channel, 24-bit, low-noise delta-sigma ADC specifically designed for EEG and other biopotentials. That connects directly to scalp electrodes integrated into the frame, using standard 10–20-inspired positions and a proven TI reference design for the analog front-end.  
>  
> The digital hub is a Nordic nRF52/nRF53 Bluetooth SoC, which reads ADS1299 data over SPI, fuses it with an IMU for head motion, and streams everything over BLE to the Neurema app, with enough headroom for on-device signal processing.  
>  
> Around this core, we add an INA333-based instrumentation amplifier channel for auxiliary biosignals, a small IR-illuminated camera module for pupil tracking, and a robust power subsystem using a single-cell Li-ion/Li-Po battery, charger, and protection circuits designed according to current wearable-device best practices.  
>  
> The result is a compact, glasses-format brain-and-behavior sensor that can run for hours, capture high-quality EEG and motion/pupil data, and integrate directly with our cognitive-science–driven learning engine.