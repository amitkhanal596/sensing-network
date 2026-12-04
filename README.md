## A Computational Design Pipeline to Fabricate Sensing Network Physicalizations

### Quick Start (Multimodal Touch + Sound Extension)

An extension to the Sensing Network physicalization pipeline that makes a 3D-printed conductive object *speak its data* when touched—using pitch, timbre, pulse rate, and optional speech synthesis.

```bash
# 1. Generate printable STLs (in result/stl_data/) and a matching sonification
python sonify_pipeline.py --network simple --flat

# 2. Check that the audio design is listenable before printing
python check_design.py result/sonification.json

# 3. Start the local server, then open http://localhost:8000/explore (or /network, /calibrate)
cd callibration && npm install && npm start
```

The explorer (`/explore`) and 3D view (`/network`) work **with or without hardware attached**, so you can audition a sonification before printing.

### Documentation Index

- **End Readers & Facilitators:** [One-Page Quick-Start Card](QUICK_START_CARD.md) · [Online User & Admin Manuals (D4)](https://tarheels.live/teambcomp523s2/deliverables/d4-user-manual/)
- **Designers & Researchers:** [SONIFICATION.md](SONIFICATION.md) *(mapping rationale, identity problem, touch classifier, chart forms)* · `python sonify_pipeline.py --help`
- **Administrators & Lab Technicians:** [Administrator Setup & Hardware Guide](#administrator-setup--hardware-guide) below · [Client Hand-Off Plan (D6)](https://tarheels.live/teambcomp523s2/deliverables/client-hand-off-plan/)
- **Developers & Architecture:** [Design Document & Platform Selection (D2)](https://tarheels.live/teambcomp523s2/deliverables/architecture-diagram-and-system-methapor/) · [SONIFICATION.md](SONIFICATION.md)

---

### About the Upstream Project

* Extends the pipeline introduced in **[A Computational Design Pipeline to Fabricate Sensing Network Physicalizations](https://arxiv.org/abs/2308.04714)**, S. Sandra Bae, Takanori Fujiwara, Anders Ynnerman, Ellen Yi-Luen Do, Michael L. Rivera, and Danielle Albers Szafir. IEEE Transactions on Visualization and Computer Graphics, vol. 30, no. 1, pp. 913-923, Jan. 2024 (also, proc. IEEE VIS 2023).
* Upstream links: [Project page](https://sandrabae.github.io/sensing-network/) · [Demo video](https://www.youtube.com/watch?v=WE5tL6YWOTs) · [arXiv paper](https://arxiv.org/abs/2308.04714)

### Repository Contents

* `sensing_network/`: Python modules of the computational pipeline (`flat_print.py`, `print_parts.py` for support-minimal watertight CSG STLs; `sonification/` for the multimodal audio layer).
* `sonify_pipeline.py`: One-shot CLI turning a network or chart (`--form line|bar|scatter`) into printable STLs + `sonification.json`.
* `check_design.py`: Pre-print listenability auditor (`[ok]`, `[warn]`, `[ERROR]`).
* `generate_calibration_stl.py`: Generates a flat 4-feature conductive PLA resistivity calibration coupon (`result/calibration_traces.stl`).
* `arduino/`: Wired USB (`wired_connection.ino`) and WiFi (`wifi_connection.ino`) sketches for Arduino Uno R4, plus bundled `CapacitiveSensorUnoR4` and `CapacitiveSensorUnoR3` libraries.
* `callibration/`: Local Express + Socket.IO bridge server (`app.js`, port `8000`) serving `/explore`, `/calibrate`, `/network`, and the unchanged original `/index.html` calibration page. *(Note the double-`l` folder name from the upstream project.)*
* `network_renderer/`: Upstream WebGL 3D network viewer.
* `hear-a-line-chart.html`: Standalone 4-step interactive Web Audio sonification demo.
* `tests/`: 86 automated tests (`test_sonification.py`, `test_classifier.mjs`, `test_audio.mjs`).

---

### Administrator Setup & Hardware Guide

Everything runs **locally on one host computer** (no cloud hosting, no database, no web-app login).

#### 1. Software & Hardware Requirements

* **Python 3 (< 3.14):** Tested on Python **3.12** and **3.13** (`pyvista` does not support Python 3.14 yet). Packages live in `requirements.txt` (`numpy`, `scipy`, `networkx`, `scikit-learn`, `torch`, `pytorch-lightning`, `sympy`, `lcapy`, `pathos`, `pyvista`, `manifold3d`, `trimesh`).
* **Node.js (v22 LTS recommended) & npm:** Runs `callibration/app.js` (`express`, `serialport`, `socket.io`).
* **Arduino Hardware & IDE:**
  * **Arduino Uno R4 WiFi** (recommended; wired or WiFi) or **Arduino Uno R4 Minima** (wired USB only).
  * *Arduino Uno R3* is supported wired-only after installing the library linked in `arduino/libraries/CapacitiveSensorUnoR3/memo.txt` and updating the `#include` line.
  * **Arduino IDE 2** (latest) with **"Arduino UNO R4 Boards"** installed via Boards Manager.
  * **1 MΩ external resistor**, data-capable USB-C cable, and jumper wires / alligator clips.
* **3D Printer & Filaments:** Multi-material FDM printer with **Conductive PLA** (nodes & resistors) and **Non-conductive PLA** (links), sliced in [PrusaSlicer](https://github.com/prusa3d/PrusaSlicer/) or Luban.
* **Browser:** Google Chrome (supports ES6, Web Audio API, Web Speech API, WebGL 2.0). `/network` and `network_renderer` load CDN libraries over the internet; `/`, `/calibrate`, and `/explore` use local assets.
* **Tested Environments:** Upstream tested on macOS Sequoia + Arduino Uno R4 WiFi + Chrome; Team B tested on macOS 26.6.2 + Chrome and Windows (Python 3.13 + PowerShell).

#### 2. Installation (macOS / Linux & Windows)

**macOS / Linux:**
```bash
git clone https://github.com/amitkhanal596/sensing-network.git
cd sensing-network
python3.12 -m venv .venv          # or python3.13 (must be < 3.14)
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
cd callibration && npm install && cd ..
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/amitkhanal596/sensing-network.git
cd sensing-network
py -3.13 -m venv .venv
.venv\Scripts\activate            # if blocked: Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
pip install -r requirements.txt
cd callibration; npm install; cd ..
```

*(To install only the upstream Python library from PyPI: `pip3 install sensing-network`.)*

#### 3. Verify Installation (86 Automated Tests)

```bash
python tests/test_sonification.py   # 45/45 passed
node tests/test_classifier.mjs      # 28/28 passed
node tests/test_audio.mjs           # 13/13 passed
```

#### 4. Generate, Check & 3D Print a Network

```bash
# Flat 4-node print (minimal supports, watertight CSG parts in result/stl_data/)
python sonify_pipeline.py --network simple --flat

# Or larger 3D network (e.g., 20-node usage_scenario; add --fast --skip-stl for quick iteration)
python sonify_pipeline.py --network usage_scenario --primary degree --secondary betweenness

# Audit listenability before printing
python check_design.py result/sonification.json
```

*Note the `in_node` and `out_node` printed in the terminal summary (for the 4-node `--flat` print, these are **Node 0** and **Node 3**).*

**Slicing Rules (PrusaSlicer / Luban):**
1. **Combine all three STL files (`result/stl_data/*.node.stl`, `*.link.stl`, `*.resistor.stl`) into a single print job** so parts align cleanly.
2. Material & infill settings:
   - `*.node.stl` — Conductive PLA, ~20% infill
   - `*.link.stl` — Non-conductive PLA, ~90% infill
   - `*.resistor.stl` — Conductive PLA, **100% infill**
3. **Keep support structures out of resistor gaps**, as supports alter printed resistance.
4. *(Optional filament check)* Run `python generate_calibration_stl.py` to print a flat conductive PLA resistivity test coupon (`result/calibration_traces.stl`).

#### 5. Flash Arduino & Wire the Circuit

1. Copy `arduino/libraries/CapacitiveSensorUnoR4` into your Arduino `libraries` folder (`~/Documents/Arduino/libraries` on macOS, `Documents\Arduino\libraries` on Windows).
2. Open `arduino/wired_connection/wired_connection.ino` (recommended) or `arduino/wifi_connection/wifi_connection.ino` in **Arduino IDE 2**.
3. Select **Board: Arduino UNO R4 WiFi** (or Minima) and the USB/COM port, then click **Upload**.
4. **Close the Arduino Serial Monitor** after uploading so the Node.js server can open the serial port.
5. Wire the circuit on a **wood or plastic table (never metal)**:
   - **Arduino Pin 5 (Send)** → **1 MΩ resistor** → printed **`in_node`** (Node 0 on the 4-node flat print).
   - **Arduino Pin 2 (Receive)** → printed **`out_node`** (Node 3 on the 4-node flat print; or `in_node` if `out_node` is unused).

#### 6. IDs & Passwords (WiFi Mode Only)

There are no web-app accounts or passwords. For **WiFi mode** (`arduino/wifi_connection/wifi_connection.ino`):
* Update the Uno R4 WiFi radio firmware first (see `arduino/wifi_connection/memo.txt`).
* Default Arduino Access Point credentials: SSID `"networkphys"`, password `"sensing!"` (`192.168.4.1`, TCP port `1021`). Change both before shared/public use (each must be **8+ characters** in AP mode).
* To join an existing WiFi router instead, set `directConnection = false`, enter your router SSID/password, and update `sensorIpAddress` in `callibration/app.js` to the IP shown in Serial Monitor.

#### 7. Run the Server, Calibrate & Redeploy

```bash
cd callibration
npm start
```

* The terminal prints `Using serial port connection` (USB auto-detected on Windows, macOS, and Linux via official Arduino USB Vendor IDs `2341`/`2a03` or `/dev/tty.usbmodem`) or `Using TCP/IP connection` (WiFi).
* Open **`http://localhost:8000/calibrate`**:
  1. Set **# of nodes** (`4` for the flat print; defaults to `20`).
  2. Set dwell time in **milliseconds** (`5000` = 5 seconds; note the label currently reads "seconds per node").
  3. Click **Start**, do **not** touch anything during the initial baseline interval, then touch each node steadily with consistent finger grip as prompted.
  4. Check the sigma report: **> 4 sigma** = well separated, **> 2** = usable, **≤ 2** = poorly separated. Recalibrate if a *"more than one cluster"* warning appears.
  5. Open **`http://localhost:8000/explore`** (or **`/network`**) and click **Enable audio**.
* **Redeploying & Backups:** Restart `npm start` whenever the Arduino is unplugged/reconnected, and recalibrate whenever the model moves to a different table or room. **Important:** All `.json` files are in `.gitignore`, so manually back up a working `callibration/public/data/config.json`.

#### 8. Troubleshooting FAQ

* **`pyvista` fails to install:** You are on Python 3.14+. Switch to Python 3.12 or 3.13.
* **Terminal says `Sensor not reachable via TCP` when USB is plugged in:** Check that your USB cable carries data, **close Arduino IDE's Serial Monitor**, and restart `npm start`.
* **`Error: listen EADDRINUSE :::8000`:** `sample.py`'s preview server and `callibration/app.js` both use port `8000`—stop the other process first.
* **Two nodes keep getting mixed up:** Move the model onto a wood/plastic surface (not metal), verify alligator clips are tight on `in_node`/`out_node`, and recalibrate with a steady, identical touch.
* **`no config.json found` on `/explore`:** Run `/calibrate` first (or use clickable node buttons / **Simulate touches** without hardware).
* **Why do all my nodes sound the same?** On a regular graph (like a 4-node square), every node has the same degree; the pipeline automatically adds distinct identity cues (prefix blip or distinct timbres) so every node remains distinguishable.

#### Hardware Validation Status

* The full touch-to-sound loop has been tested on our 4-node printed conductive network.
* The 86 automated tests validate the classifier and drift models against **synthetic sensor noise**, and no formal human listening study has been conducted yet. Capacitive sensing remains sensitive to surface material and human capacitance.

---

### License

See `LICENSE.txt` (Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International Public License. Upstream copyright: Takanori Fujiwara and S. Sandra Bae; multimodal extension: COMP 523 Team B, 2026.)

### How to Cite

S. Sandra Bae, Takanori Fujiwara, Anders Ynnerman, Ellen Yi-Luen Do, Michael L. Rivera, and Danielle Albers Szafir, "A Computational Design Pipeline to Fabricate Sensing Network Physicalizations." IEEE Transactions on Visualization and Computer Graphics, vol. 30, no. 1, pp. 913-923, 2024.
