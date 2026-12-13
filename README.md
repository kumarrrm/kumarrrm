<p align="center">
  <a href="https://www.linkedin.com/in/kumarrrm/">
    <img src="./assets/banner.svg" alt="AKM777 Datasheet — Arun Kumar M, Mechatronics &amp; Digital Twin Engineer" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/kumarrrm/">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2600&pause=900&color=F59E0B&center=true&vCenter=true&width=780&lines=%3E+initializing+AKM777+...+%5BOK%5D;Simulate+the+physics+first.+Build+the+hardware+right.+Close+the+loop.;M.Sc.+Mechatronics+%40+KIT+%C2%B7+Ex-ADA+(MoD)+%C2%B7+Ex-Bosch;%3E+EN+pin%3A+HIGH+%E2%80%94+open+to+Werkstudent+%2F+HiWi+%2F+Internship+roles" alt="AKM777 Status Readout" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/kumarrrm/"><img src="https://img.shields.io/badge/LinkedIn-kumarrrm-121A20?style=for-the-badge&logo=linkedin&logoColor=22D3EE" alt="LinkedIn" /></a>
  <a href="mailto:arunkumar107mak@gmail.com"><img src="https://img.shields.io/badge/Email-arunkumar107mak%40gmail.com-121A20?style=for-the-badge&logo=gmail&logoColor=F59E0B" alt="Email" /></a>
  <a href="https://www.kit.edu/english/"><img src="https://img.shields.io/badge/KIT-Karlsruhe%2C_DE-121A20?style=for-the-badge&logoColor=22D3EE" alt="KIT Karlsruhe" /></a>
  <a href="#ordering-information"><img src="https://img.shields.io/badge/%E2%97%8F_EN_HIGH-Open_to_Work-0F2A1C?style=for-the-badge&labelColor=121A20" alt="Open to Work" /></a>
</p>

---

## FEATURES & PRODUCT DESCRIPTION

<table>
  <tr>
    <td width="46%" valign="top">
      <h3>FEATURES</h3>
      <ul>
        <li><b>Single-Engineer Electro-Mechanical Subsystem:</b> Bridges CAD, physics simulation, embedded control, and physical prototyping</li>
        <li><b>Aerospace Sensor Proven:</b> Designed &amp; characterized EM displacement sensors at <a href="https://www.ada.gov.in/">ADA (Ministry of Defence)</a></li>
        <li><b>Digital Twin Architecture:</b> Multibody AGV dynamics in OpenModelica &amp; published 6-DOF robotic arm digital twin</li>
        <li><b>Industrial Quality &amp; Automation:</b> Ex-<a href="https://www.bosch.in/">Bosch</a> Process Planning Engineer · Rexroth PLC/HMI certified (<code>BITCCREX-01</code>)</li>
        <li><b>Closed-Loop Precision:</b> Real-time ESP32 PID control (<code>&lt; 3.5 s</code> settling, <code>&lt; 1.5 mm</code> error)</li>
        <li><b>Low-Latency Onboarding:</b> Fluent English (C1), Deutsch (A2), EU student visa (20 h/wk)</li>
      </ul>
    </td>
    <td width="54%" valign="top">
      <h3>PRODUCT DESCRIPTION</h3>
      <p>
        The <b>AKM777</b> is a monolithic mechatronics and digital twin engineering subsystem engineered to convert complex physical requirements into validated simulations and working hardware.
      </p>
      <p>
        Currently undergoing its <b>M.Sc. in Mechatronics &amp; Information Technology</b> upgrade at <b><a href="https://www.kit.edu/english/">Karlsruhe Institute of Technology (KIT)</a></b>, the AKM777 combines <b>2+ years of field experience</b> across aerospace R&amp;D and automotive manufacturing. All core disciplines—electromagnetic FEA, multibody dynamics, 3D CAD/PCB design, and embedded control—are integrated on one engineer with minimal external supervision required.
      </p>
      <h3>PRODUCT HIGHLIGHTS</h3>
      <ol>
        <li><b>Physics-First Design:</b> Validates sensor geometry (Ansys Maxwell) and dynamics (OpenModelica / MATLAB) before cutting metal.</li>
        <li><b>End-to-End Ownership:</b> Moves cleanly from CAD concept and test fixtures to calibration UIs and shopfloor analytics.</li>
      </ol>
    </td>
  </tr>
</table>

<br/>

## FUNCTIONAL BLOCK DIAGRAM

<p align="center">
  <img src="./assets/block_diagram.svg" alt="Fig. 1 — AKM777 Functional Block Diagram" width="100%" />
</p>

<br/>

## AKM777—SPECIFICATIONS

<sub>(typical @ T<sub>A</sub> = +25 °C, Karlsruhe CET, nominal deadline, unless otherwise noted — see Fig. 1.)</sub>

<table>
  <thead>
    <tr>
      <th rowspan="2" align="left">Parameter</th>
      <th colspan="3" align="center">AKM777-R&amp;D<br/><sub><i>(Simulation / Aerospace)</i></sub></th>
      <th colspan="3" align="center">AKM777-IND<br/><sub><i>(Hardware / Automation)</i></sub></th>
      <th rowspan="2" align="center">Unit</th>
    </tr>
    <tr>
      <th align="center">Min</th>
      <th align="center">Typ</th>
      <th align="center">Max</th>
      <th align="center">Min</th>
      <th align="center">Typ</th>
      <th align="center">Max</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>TRANSFER FUNCTION</b><sup>1</sup></td>
      <td colspan="6" align="center"><code>V<sub>OUT</sub> = (Physics × Simulation) / Uncertainty × Hardware_Execution</code></td>
      <td align="center">Prototype</td>
    </tr>
    <tr>
      <td colspan="8"><b>SIGNAL &amp; CONTROL CHARACTERISTICS</b></td>
    </tr>
    <tr>
      <td>&nbsp;&nbsp;Ball-Balancer Settling Time (ESP32 PID)</td>
      <td align="center">—</td><td align="center">—</td><td align="center">—</td>
      <td align="center">—</td><td align="center">2.8</td><td align="center"><b>3.5</b></td>
      <td align="center">s</td>
    </tr>
    <tr>
      <td>&nbsp;&nbsp;Ball-Balancer Position Accuracy (MPU6050)</td>
      <td align="center">—</td><td align="center">—</td><td align="center">—</td>
      <td align="center">—</td><td align="center">±1.0</td><td align="center"><b>±1.5</b></td>
      <td align="center">mm</td>
    </tr>
    <tr>
      <td>&nbsp;&nbsp;Articulated Robotic Arm Freedom</td>
      <td align="center">—</td><td align="center"><b>6</b></td><td align="center">—</td>
      <td align="center">—</td><td align="center"><b>6</b></td><td align="center">—</td>
      <td align="center">DOF</td>
    </tr>
    <tr>
      <td>&nbsp;&nbsp;DIY FDM 3D Printer Layer Resolution</td>
      <td align="center">—</td><td align="center">—</td><td align="center">—</td>
      <td align="center">0.1</td><td align="center"><b>0.2</b></td><td align="center">—</td>
      <td align="center">mm</td>
    </tr>
    <tr>
      <td>&nbsp;&nbsp;Industrial PLC / HMI Support (Rexroth XM2)</td>
      <td align="center">—</td><td align="center">—</td><td align="center">—</td>
      <td align="center" colspan="3"><b>Ladder · ST · SFC</b></td>
      <td align="center">IEC 61131</td>
    </tr>
    <tr>
      <td colspan="8"><b>SIMULATION, R&amp;D &amp; PROCESS CHARACTERISTICS</b></td>
    </tr>
    <tr>
      <td>&nbsp;&nbsp;Industry &amp; R&amp;D Operating Time (ADA + Bosch)</td>
      <td align="center"><b>2.0</b></td><td align="center">2+</td><td align="center">—</td>
      <td align="center"><b>2.0</b></td><td align="center">2+</td><td align="center">—</td>
      <td align="center">years</td>
    </tr>
    <tr>
      <td>&nbsp;&nbsp;Aerospace Sensor Data Validated (MATLAB @ ADA)</td>
      <td align="center"><b>1 000</b></td><td align="center">1 000+</td><td align="center">—</td>
      <td align="center">—</td><td align="center">—</td><td align="center">—</td>
      <td align="center">pts</td>
    </tr>
    <tr>
      <td>&nbsp;&nbsp;Process Deviation Reduction (Bosch Control Plans)</td>
      <td align="center">—</td><td align="center">—</td><td align="center">—</td>
      <td align="center">—</td><td align="center"><b>~10</b></td><td align="center">—</td>
      <td align="center">% Δσ</td>
    </tr>
    <tr>
      <td>&nbsp;&nbsp;Peer-Reviewed / Academic Publications</td>
      <td align="center"><b>1</b></td><td align="center">1</td><td align="center">—</td>
      <td align="center">—</td><td align="center">—</td><td align="center">—</td>
      <td align="center">paper</td>
    </tr>
    <tr>
      <td colspan="8"><b>OPERATING CONDITIONS &amp; AVAILABILITY</b></td>
    </tr>
    <tr>
      <td>&nbsp;&nbsp;English Language Interface</td>
      <td align="center">—</td><td align="center"><b>C1</b></td><td align="center">—</td>
      <td align="center">—</td><td align="center"><b>C1</b></td><td align="center">—</td>
      <td align="center">CEFR</td>
    </tr>
    <tr>
      <td>&nbsp;&nbsp;German / Deutsch Interface</td>
      <td align="center"><b>A2</b></td><td align="center">A2 ↗</td><td align="center">—</td>
      <td align="center"><b>A2</b></td><td align="center">A2 ↗</td><td align="center">—</td>
      <td align="center">CEFR</td>
    </tr>
    <tr>
      <td>&nbsp;&nbsp;Semester Duty Cycle (EU Student Visa)</td>
      <td align="center">10</td><td align="center"><b>20</b></td><td align="center">20</td>
      <td align="center">10</td><td align="center"><b>20</b></td><td align="center">20</td>
      <td align="center">h / week</td>
    </tr>
    <tr>
      <td>&nbsp;&nbsp;Break / Internship Duty Cycle</td>
      <td align="center">35</td><td align="center"><b>40</b></td><td align="center">40</td>
      <td align="center">35</td><td align="center"><b>40</b></td><td align="center">40</td>
      <td align="center">h / week</td>
    </tr>
  </tbody>
</table>

<sub><sup>1</sup> Validated across electromagnetic displacement sensors, multibody AGV models, and closed-loop robotic testbeds.</sub>

<br/>

## TRANSIENT RESPONSE — CAREER TIMELINE

<p align="center">
  <img src="./assets/scope.svg" alt="Fig. 2 — AKM777 Career Step Response Oscilloscope" width="100%" />
</p>

<details>
<summary><b>📜 Expand Full Revision History (v1.0 → v3.0)</b></summary>
<br/>

| Rev | Period | Organization | Role | Engineering Changelog |
| :--- | :--- | :--- | :--- | :--- |
| **v3.0** | 2025 – Present | [KIT Karlsruhe](https://www.kit.edu/english/) 🇩🇪 | M.Sc. Mechatronics &amp; IT | Digital Twin Engineering, Cyber-Physical Systems, Robotics Vision &amp; Perception, Systems Engineering |
| **v2.2** | 2024 – 2025 | [ADA, Ministry of Defence](https://www.ada.gov.in/) 🇮🇳 | Project Assistant (JRF) | EM displacement sensors, Ansys Maxwell FEA, custom test fixtures, MATLAB DACS calibration UI, Python aero-engine monitoring tools |
| **v2.1** | 2023 – 2024 | [Bosch Ltd](https://www.bosch.in/) 🇮🇳 | Process Planning Engineer | Control plans (SPC · PPAP · CpK) cutting deviation by ~10%, RCA, Industry 4.0 test upgrades, Power BI dashboards |
| **v2.0** | 2022 – 2023 | Bharat3DP 🇮🇳 | Design Engineer, 3D Printing | Industrial CAD proof-of-concepts, end-to-end additive manufacturing across PLA, PETG, ABS, and TPU |
| **v1.2** | 2022 | [Bosch Ltd](https://www.bosch.in/) 🇮🇳 | Electrical Maintenance Intern | Rexroth XM2 PLCs &amp; VR HMIs (Ladder, ST, SFC), electrical fault diagnosis · `BITCCREX-01` certified |
| **v1.1** | 2020 – 2023 | AIT Bengaluru 🇮🇳 | B.E. Mechatronics | Published *Development of a Digital Twin of an Articulated Robot* · Built 6-DOF robot arm &amp; PID ball balancer |
| **v1.0** | 2017 – 2020 | SJ Polytechnic 🇮🇳 | Diploma, Mechatronics | Foundations in electronics, machining (CNC/Lathe QC @ Dynamic Systems), and microcontrollers |

**Community Service:** Former Director &amp; Treasurer, Rotaract Club of Marathahalli (blood camps, tree-plantation drives, career counselling).

</details>

<br/>

## TYPICAL PERFORMANCE — PROJECT I–V OPERATING POINTS

<sub>Click the diagram to open the full-resolution interactive SVG (hover any operating point dot to highlight specs), or hover/click the Q-point index below as project repos go live.</sub>

<p align="center">
  <a href="./assets/iv_projects.svg" title="Open interactive I-V Project Quadrant SVG">
    <img src="./assets/iv_projects.svg" alt="Fig. 3 — AKM777 I-V Characteristics Project Quadrant" width="100%" />
  </a>
</p>

<!-- Update the href="#" links below as you upload each project repository! -->
<p align="center">
  <a href="https://github.com/kumarrrm?tab=repositories" title="Q1 · KIT · OpenModelica 2.5D chassis dynamics &amp; Pacejka slip-based tire friction model (Repo uploading soon)">
    <img src="https://img.shields.io/badge/Q1-AGV_Digital_Twin_(KIT)-121A20?style=flat-square&labelColor=22D3EE" alt="Q1 AGV Digital Twin" />
  </a>
  <a href="https://github.com/kumarrrm?tab=repositories" title="Q2 · ADA (MoD) · Electromagnetic displacement sensors, Ansys Maxwell FEA, MATLAB DACS panel &amp; Python aero-engine web app">
    <img src="https://img.shields.io/badge/Q2-Aero--Engine_%26_EM_Sensors_(ADA)-121A20?style=flat-square&labelColor=F59E0B" alt="Q2 Aero-Engine & EM Sensors" />
  </a>
  <a href="https://github.com/kumarrrm?tab=repositories" title="Q3 · AIT · Physical 6-DOF robotic arm + live digital twin in RoboDK/SolidWorks/KiCad/Python (Published paper)">
    <img src="https://img.shields.io/badge/Q3-6--DOF_Robot_Arm_%2B_Twin_(Published)-121A20?style=flat-square&labelColor=F59E0B" alt="Q3 6-DOF Robotic Arm" />
  </a>
  <br/>
  <a href="https://github.com/kumarrrm?tab=repositories" title="Q4 · AIT · 2-DOF closed-loop PID ball balancer on ESP32 + MPU6050 IMU (&lt;3.5s settling, &lt;1.5mm accuracy)">
    <img src="https://img.shields.io/badge/Q4-PID_Ball_Balancer_(ESP32)-121A20?style=flat-square&labelColor=F59E0B" alt="Q4 PID Ball Balancer" />
  </a>
  <a href="https://github.com/kumarrrm?tab=repositories" title="Q5 · Hobby · Custom-built DIY FDM 3D printer (Marlin/RAMPS 1.4) &amp; ESP32 Home Automation via Telegram Bot API">
    <img src="https://img.shields.io/badge/Q5-DIY_3D_Printer_%26_ESP32_IoT-121A20?style=flat-square&labelColor=64748B" alt="Q5 DIY 3D Printer & IoT" />
  </a>
  <a href="https://github.com/kumarrrm?tab=repositories" title="Q6 · Bosch / AIT · Power BI shopfloor tool &amp; defect tracking dashboards (-10% process deviation) + LabVIEW monitoring UI">
    <img src="https://img.shields.io/badge/Q6-Shopfloor_Analytics_%26_LabVIEW-121A20?style=flat-square&labelColor=22D3EE" alt="Q6 Shopfloor Analytics" />
  </a>
</p>

<br/>

## PIN CONFIGURATION — WORKBENCH TOOLCHAIN

<p align="center">
  <img src="./assets/pinout_workbench.svg" alt="Fig. 4 — AKM777 16-Pin Workbench Tool &amp; Software Diagram" width="100%" />
</p>

<br/>

## ORDERING INFORMATION

| Model | Engagement Mode | Preferred Location | Schedule / Availability | Target Engineering Domains |
| :--- | :--- | :--- | :--- | :--- |
| **`AKM777-WS`** | **Werkstudent** *(Working Student)* | Karlsruhe · Baden-Württemberg · Hybrid / Germany | Up to **20 h/week** *(semester)* · **40 h/week** *(breaks)* | Mechatronics Design, Robotics, Digital Twins, FEA / CAD |
| **`AKM777-HW`** | **HiWi** *(Student Research Assistant)* | Karlsruhe Institute of Technology (KIT) / Local Institutes | **10 – 20 h/week** *(flexible around lectures)* | Mechanical / EM FEA, Simulation, Sensor Test Rigs, Cyber-Physical Systems |
| **`AKM777-IN`** | **Internship** *(Praktikum)* | Germany · DACH · European Union | **Full-time (35 – 40 h/week)** · 3 – 6 months | Embedded Control, Industrial Robotics, Aerospace / Automotive R&amp;D |
| **`AKM777-TH`** | **Master's Thesis** *(Collaboration)* | Karlsruhe · Germany · Industry / Institute | **Full-time** *(upcoming)* | Digital Twins, Sensor Fusion, Autonomous / Underactuated Robotics |

<p>
  <b>Application Note:</b> I am actively looking for hands-on engineering roles where simulation meets real hardware — specifically in <b>mechatronic system design, robotics and embedded control, digital twin engineering, CAD/FEA simulation, and sensor/test-bench development</b>. Based in <b>Karlsruhe, Germany</b>, I am available for on-site or hybrid roles across Karlsruhe, Stuttgart, Munich, and the broader Baden-Württemberg / Germany region (and open to EU internships). Under my EU student visa, I can work up to <b>20 hours/week during the semester</b> and <b>full-time during semester breaks or mandatory internships</b>. If your team builds physical systems that demand careful modeling and clean execution, let's connect via <a href="mailto:arunkumar107mak@gmail.com">email</a> or <a href="https://www.linkedin.com/in/kumarrrm/">LinkedIn</a>.
</p>

<br/>

<!-- Replace href below with your final Resume PDF path (e.g. ./resume/AKM777_Arun_Kumar_M_CV.pdf) or hosted link once ready -->
<p align="center">
  <a href="mailto:arunkumar107mak@gmail.com?subject=AKM777%20Datasheet%20(Resume)%20Request" title="Download / Request Full AKM777 Engineering Resume (PDF)">
    <img src="./assets/download_btn.svg" alt="Download AKM777 Datasheet (PDF Resume)" width="380" />
  </a>
</p>

<p align="center">
  <sub>
    <b>AKM777 Technical Data Sheet · Rev 3.0</b> &nbsp;·&nbsp;
    Karlsruhe, Germany &nbsp;·&nbsp;
    <a href="https://www.linkedin.com/in/kumarrrm/">LinkedIn</a> &nbsp;·&nbsp;
    <a href="mailto:arunkumar107mak@gmail.com">arunkumar107mak@gmail.com</a>
  </sub>
</p>
