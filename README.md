# noll — MATLAB Android APK (Offline MATLAB & GNU Octave IDE)

**noll** is a standalone, non-root **MATLAB & GNU Octave IDE for Android** (`arm64-v8a`) with a mobile code editor, console, workspace inspector, and smooth 2D/3D plotting—running completely offline on your phone.

> **Supported Devices:** Android 8 through Android 17 (`arm64-v8a`) • **No Root Required** • **100% Free**

---

## Download

| Component | Version / Size | Download Link |
| :--- | :--- | :--- |
| **noll Android APK** *(includes built-in GNU Octave)* | `v1.0.0` (~63 MB) | **[Download Signed APK (GitHub Releases)](https://github.com/BAO8XN/matlab-android-apk/releases/latest)** |
| **MATLAB Engine Bundle** *(Optional — for 6 GB+ RAM)* | `R2018a` (~4.0 GB) | **[Download via Google Drive](https://drive.google.com/file/d/1gdws1YSDBT6HpDCSgAzwzVOQKU1WdP3d/view?usp=drivesdk)** |

> [!TIP]
> **Quick Setup:**
> 1. Install the APK—**GNU Octave** is already built in and works immediately offline.
> 2. *(Optional)* To enable the full **MATLAB** engine, download `noll_engine_bundle.tar.zst` from the Google Drive link above, open **noll → Engine tab → Import .tar.zst Bundle**, and select the file *(requires ~9–10 GB free storage)*.
> 3. **Best Practice:** Before running your code, open the **Engine** tab, select **Auto** mode, and start the engine first for the smoothest execution and 2D/3D plot rendering.

---

## Screenshots

<table>
  <tr>
    <td align="center"><img src="screenshots/editor.jpg" width="230" alt="Code Editor"/><br/><b>Code Editor</b></td>
    <td align="center"><img src="screenshots/plots-vector.jpg" width="230" alt="Interactive 2D Vector Plots"/><br/><b>Vector Plots (FFT & Contourf)</b></td>
    <td align="center"><img src="screenshots/plots-exact.jpg" width="230" alt="Exact PNG Multi-Subplot Render"/><br/><b>Exact PNG Subplots</b></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/workspace.jpg" width="230" alt="Workspace Inspector"/><br/><b>Workspace Inspector</b></td>
    <td align="center"><img src="screenshots/engine.jpg" width="230" alt="Engine Control & Pre-warm"/><br/><b>Engine Control & Pre-warm</b></td>
    <td align="center"><img src="screenshots/engine-settings.jpg" width="230" alt="Bundle Import & Appearance"/><br/><b>Bundle & Appearance</b></td>
  </tr>
</table>

---

## Compute Engines & Device Recommendations

> [!IMPORTANT]
> **MATLAB First-Time Boot:** The first **1 to 5 launches** of the MATLAB engine take noticeably longer while internal caches and JIT warm up. Subsequent boots are much faster. *(Tip: Tap **Allow** next to **Background Boot** in the Engine tab so Android does not pause MATLAB during boot.)*

| Engine | Best For | Performance & Requirements |
| :--- | :--- | :--- |
| **GNU Octave** *(Built-in)* | Older or lower-RAM phones, fast daily calculations & standard scripts | Very fast startup, lightweight, no extra download, but fewer toolboxes than MATLAB |
| **MATLAB R2018a** *(Optional Bundle)* | Full MATLAB compatibility, symbolic math & specialized engineering toolboxes | Recommended for **6 GB+ RAM** phones (use **Auto** mode); requires the optional ~4.0 GB bundle |
| **Remote PC Bridge** *(Legacy)* | Running everything on your PC while writing code on your phone | Requires a PC connection *(Note: not actively updated since I personally don't use this mode)* |

---

## What Each Engine Can Do

### 1. Built-in GNU Octave Engine
Fast offline execution out of the box for everyday coursework and numerical computing:
* Matrix & linear algebra (`eig`, `svd`, `inv`, linear systems), polynomials, FFT, and numerical ODE solvers
* **Control Systems** (`octave-control` — `tf`, `step`, `bode`, `pzmap`, etc.) & **Signal Processing** (`octave-signal` — filters, windowing, spectral analysis)
* 2D & 3D plotting (`plot`, `stem`, `bar`, `scatter`, `contourf`, `surf`, `mesh`)

### 2. Optional MATLAB Engine (24 Included Products & Toolboxes)
Supports full MATLAB scripting and specialized toolboxes across major engineering and science fields:

| Category | Included Toolboxes | Primary Fields / Majors |
| :--- | :--- | :--- |
| **Core Math & Symbolic** | MATLAB, Symbolic Math (`syms`, `diff`, `int`, `solve`), Partial Differential Equation (PDE) | Mathematics, Physics & All Engineering |
| **Control & Systems** | Control System, Model Predictive Control (MPC), System Identification, Fuzzy Logic | Electrical, Mechanical, Mechatronics & Aerospace |
| **Signal, Audio & Image** | Signal Processing, DSP System, Audio System, Wavelet, Image Processing | Electrical, Communications, Computer & Biomedical |
| **AI, Stats & Optimization** | Statistics & Machine Learning, Neural Network, Optimization, Global Optimization, Curve Fitting | Data Science, Computer, Industrial & Applied Math |
| **Simulink & Physical Modeling** *(CLI / `sim()`)* | Simulink, Simulink Control Design, Simulink Design Optimization, Simscape, Simscape Electronics, Simscape Power Systems | Electrical (Power & Electronics), Control & Mechanical |
| **Code Generation** | MATLAB Coder | Embedded Systems & Software Engineering |

---

## Highlights

* **2D & 3D Plot Rendering:** Smooth interactive 2D plots (lines, markers, `contourf`, `polarplot`, `pzmap`, log scales) and rotatable 3D surfaces/meshes, plus **Exact PNG** rendering and Gallery/PDF export.
* **Smart Auto Mode:** Automatically uses fast GNU Octave for standard scripts and switches to MATLAB when MATLAB-only syntax or toolboxes are needed.
* **Built for Android 8–17:** Non-root architecture with Light/Dark themes (Liquid Glass & Soft surfaces), customizable symbol/arrow bar, and automatic engine cleanup when you swipe the app away from Recent Apps.

---

## Scope, Feedback & Contact

**noll** is not meant to replace the full desktop Windows/Linux version of MATLAB for heavy professional workflows, though it covers everything I need on mobile.

* **Feedback & Bug Reports:** I would genuinely appreciate your feedback and critiques! Open an **[Issue](https://github.com/BAO8XN/matlab-android-apk/issues)** or reach out via email if you spot a bug or have a suggestion—I will do my best to fix it.
* **Need Extra Toolboxes or Full Desktop Parity?** If you need another toolbox or feature from the desktop version, let me know—I can release an update for it, or even provide a complete engine build matching the full PC version (including full offline `help` documentation).
* **Contact Email:** [ali.noroot.r@gmail.com](mailto:ali.noroot.r@gmail.com)

---

## License & Closed-Source Notice

Because this project was built as a personal **self-learning and experimental project**, I have chosen to keep the source code **closed-source**.

* **noll** is free to download and use; all rights to the application and its custom components are reserved (see [`LICENSE`](LICENSE)).
* This application bundles or interfaces with third-party open-source software (including **GNU Octave**, **gnuplot**, and **Box64**), which remain subject to their respective licenses.