# CMOS Inverter Design and Performance Analysis (180 nm)



## 🔧 Overview



This project presents the transistor-level design and performance characterization of a CMOS inverter using **Cadence Virtuoso and GPDK180 technology**. The study focuses on switching characteristics, transistor sizing, supply voltage variation, loading effects and frequency response.



## 📏 Design Specifications



* Technology: 180 nm (GPDK180)
* Nominal supply voltage (VDD): 1.8 V
* PMOS width: 2 µm
* NMOS width: 2 µm
* Channel length: 180 nm
* PMOS width sweep: 1–4 µm (NMOS width fixed at 2 µm)
* Supply voltage sweep: 1.0–1.8 V



## 🧰 Tools Used



* Cadence Virtuoso – Schematic Editor
* Analog Design Environment (ADE)
* GPDK180 and AnalogLib libraries



## 🛠️ Design and Analysis Steps



1. Designed the CMOS inverter using PMOS pull-up and NMOS pull-down transistors.
2. Created the inverter symbol and simulation testbench.
3. Performed DC analysis to obtain the Voltage Transfer Characteristic (VTC), switching threshold and voltage gain.
4. Investigated noise margins using the VTC and its derivative.
5. Performed parametric sweeps of supply voltage and PMOS width.
6. Analyzed transient behavior with and without a diode-connected load, including timing and power measurements.
7. Studied fanout-zero and fanout-one configurations using AC analysis.



## 📊 Simulation Results



|**Parameter**|**Recorded result**|
|-|-|
|Switching threshold at VDD = 1.8 V|756 mV|
|Switching threshold for VDD = 1.0–1.8 V|468–756 mV|
|Switching threshold for PMOS width = 1–4 µm|701.433–828 mV|

* Increasing supply voltage shifts the switching threshold upward.
* Increasing PMOS width strengthens the pull-up network relative to the NMOS and increases the switching threshold.
* Loading affects the output swing and transient response.

**Measurement note:** Timing, power, noise margin and AC margin measurements require further verification before quantitative conclusions are drawn. See [measurement notes](docs/measurement-notes.md).



## 🖼️ Circuit and Simulation Outputs



**CMOS inverter schematic**

!\[CMOS inverter schematic](schematics/inverter.png)

**Voltage transfer characteristic (VTC)**

!\[Voltage transfer characteristic](simulations/vtc.png)

**Transient response without load**

!\[Transient response without load](simulations/transient-unloaded.png)

Additional original simulation outputs:

* [Supply voltage sweep](simulations/vdd-sweep.png)
* [PMOS width sweep](simulations/width-sweep-unloaded.png) and [loaded width sweep](simulations/width-sweep-loaded.png)
* [VTC derivative](simulations/vtc-derivative.png)
* [Transient response with load](simulations/transient-loaded.png)
* [Fanout-one schematic](schematics/fanout-1.png) and [transient response](simulations/fanout-1-transient.png)
* AC response: [Fanout 0](simulations/ac-fanout-0.png) and [Fanout 1](simulations/ac-fanout-1.png)



## 📁 Files Included

* Schematics – Circuit schematic, symbol, testbench and load configurations.
* Simulation – Original Cadence DC, transient and AC simulation images.
* results – Supply voltage and transistor sizing sweep datasets (CSV).
* docs – Technical measurement notes.

\---



## 📌 Summary

This project demonstrates how supply voltage, transistor dimensions and loading influence the electrical characteristics of a CMOS inverter. It provides a foundation for transistor-level digital IC design and circuit performance characterization.

The repository documents schematic-level simulations from my laboratory work. Native Cadence cell views, PDK model files and raw simulation data are not included; no fabricated silicon or post-layout results are claimed.



**Ashwin Kumar A**  
M.E. VLSI Design | Government College of Technology, Coimbatore

