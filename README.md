# Hi, I'm Kaleb 👋

**Energy engineer working on heat pumps and industrial heat decarbonisation, building energy systems, CFD, wind energy and machine learning for energy.**

M.Sc. candidate in Energy Engineering at the **University of Padova** (average 28/30), with a B.Tech. in Mechanical Engineering from **VIT** (9.33/10, top 5 of the school). My background spans mechanical design, thermal and fluid engineering, robotics and machine learning, and I have studied and worked in Ethiopia, India and Italy.

🌐 [kalebkassa.com](https://www.kalebkassa.com) · 💼 [LinkedIn](https://www.linkedin.com/in/kaleb-kassa)

---

## 🔭 Now

- 🏢 **Master's thesis:** Design and Development of a Digital Twin Framework for Energy Optimisation (University of Padova)
- ♨️ **Heat pumps:** from compressor and cycle models to the cost of heat and energy policy

---

## 📂 Projects

### Heat pumps, refrigeration and industrial heat

| Project | What it is | Key result | Stack |
|---|---|---|---|
| 🏭 [HeatPolicy-EU](https://github.com/Kaleb-kass/HeatPolicy-EU) | Heat pump thermodynamics, levelised cost of heat and policy for 24 EU countries, with a dashboard and white paper (prototype) | Heat pumps already cheaper than gas in **17, 11 and 7** of 24 countries at 120, 150 and 180 °C | Python, CoolProp, Eurostat data, Streamlit |
| 📈 [Industrial heat pump outlook to 2050](https://github.com/Kaleb-kass/industrial-heat-pump-outlook) · [live dashboard](https://kaleb-kass.github.io/industrial-heat-pump-outlook/) | Machine-learning diffusion model for the EU-27 with price, carbon and barrier scenarios | **103 TWh by 2050** at today's prices (14 % of the 722 TWh potential); 14.5 % error on hold-out years | Python, Eurostat data, Chart.js |
| ⚙️ [Data-driven compressor design](https://github.com/Kaleb-kass/Data-Driven-Compressor-Design.) | Crank-angle model of propane (R290) reciprocating compressors with pressure-driven valves, fitted to and tested on published data | Held-out mean errors of **1.9 %** (mass flow) and **0.8 %** (power) for a hermetic compressor | Python, CoolProp, SciPy, Streamlit |
| 🔥 [High-heat-flux condensation system](https://github.com/Kaleb-kass/Thermal-Design-and-Performance-Analysis-of-a-High-Heat-Flux-Condensation-System) | Shell-and-tube steam condenser: tube layout, Nusselt condensation, Kern and Lockhart–Martinelli pressure drops | **43 kW** in 2.40 m², U ≈ 2050 W/(m²·K) | Python, REFPROP |

### Buildings and life-cycle assessment

| Project | What it is | Key result | Stack |
|---|---|---|---|
| 🏬 [Full-air HVAC for an office building](https://github.com/Kaleb-kass/Full-Air-HVAC-System-Design-Office-Building) | 1,325 m² office in Copenhagen: airflows to EN 16798-1, recirculation, ducts and fan (with Abenezer Leulseged Wolde) | **10,150 m³/h** supply air, 61 % recirculated | Excel/VBA, AutoCAD, Revit |
| 🏠 [Residential HVAC design](https://github.com/Kaleb-kass/Residential-HVAC-System-Design) | 104 m² apartment in Padova: loads, hot water storage, EN 1264 radiant floor and heat pump selection | Loads of **2.51 kW** (heating) and **3.28 kW** (cooling); R290 air-to-water heat pump selected | Python, Excel, AutoCAD |
| 🌍 [Open-data LCA of electricity in Italy](https://github.com/Kaleb-kass/LCA-Study) | Life-cycle carbon of gas, solar and wind power with joint uncertainty analysis and a test of ML explanations (preprint, not peer reviewed) | **473, 25 and 15 g CO₂-eq/kWh** for gas CCGT, utility PV and onshore wind | Python, Brightway |

### CFD, wind and robotics

| Project | What it is | Key result | Stack |
|---|---|---|---|
| 🌬️ [Micro-scale wind turbine](https://github.com/Kaleb-kass/Micro-Scale-Wind-Turbine-Design-ML-Optimization) | 1.17 m rotor: Weibull analysis, BEM blade design, Gaussian-process search for the rotor speed, 3D CFD check | Cp = **0.487** from BEM at 7 m/s; about **0.42** from CFD | Python, scikit-learn, Ansys CFX |
| 🔌 [Actively cooled EV charging cable](https://github.com/Kaleb-kass/2D-CFD-Thermofluidic-Analysis-EV-Charging-Cable) | 2D-axisymmetric conjugate heat transfer of a 500 A liquid-cooled cable, with grid independence | Peak copper **≈ 64 °C** against a 90 °C limit | Ansys Fluent |
| 🤖 [Mobile-robot path planning](https://github.com/Kaleb-kass/Mobile-robot-motion-planing-CNN) | Dataset collection script for learning-based path planning | Early work | Python |

**Not public:**
- 🦾 **Vision-guided autonomous navigation:** a Pioneer P3-DX in CoppeliaSim that finds a person with YOLOv5, plans with A\* and drives there with pure pursuit. In simulation (one scene), 8 of 8 missions succeeded after tuning the stop distance and 6 of 8 before, against 3 of 8 for a CNN baseline.
- 🕳️ **Ground-coupled heat pump:** vertical borehole field sizing with the ASHRAE method.
- 🏢 **Building digital shadow:** an EnergyPlus model fed with measured data through its Python API (first layer built).

---

## 🛠️ Toolbox

**Energy & thermal:** CoolProp · REFPROP · EES · EnergyPlus · PVsyst · SimaPro · Brightway · techno-economic and levelised cost of heat modelling · Monte Carlo and Sobol sensitivity analysis

**Programming & ML:** Python (NumPy, pandas, SciPy, scikit-learn, PyTorch, Plotly, Streamlit) · C++ · R · Git · LaTeX · Jupyter

**Simulation & optimisation:** Ansys Fluent / CFX / Workbench · OpenFOAM · Gurobi · LabVIEW · CoppeliaSim · RoboDK

**Design:** SolidWorks (CSWA) · AutoCAD · Revit · KeyShot

---

## 🎓 Background

- **M.Sc. Energy Engineering**, University of Padova · 2024 – present · MAECI scholarship (Italian Ministry of Foreign Affairs)
- **Researcher**, VM Thomas Robotics Lab, IIT Madras · 08/2023 – 08/2024 · Global Engagement Scholarship
- **Teaching staff**, ZD Valley College, Hossaina, Ethiopia · 09/2022 – 07/2023: Python, mathematics and object-oriented programming
- **B.Tech. Mechanical Engineering**, Vellore Institute of Technology · 2018 – 2022 · CGPA 9.33/10
- **Registered design:** *A Portable Wind Energy Generator* (Intellectual Property India, No. 366876-001), co-inventor
- **Courses:** CISM Wind Engineering (Udine, 2026) · Empowering Energy Engineers (Padova, 2026)
- **Languages:** Amharic (C2) · English (C1) · Italian (A1–B1)

---

## 🤝 Open to

Industrial heat pumps and heat decarbonisation · energy policy and techno-economics · building energy modelling and digital twins · CFD and thermal design · wind energy · ML for energy systems
