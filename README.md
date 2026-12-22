# Abolfazl Alizadeh

**B.Sc. in Electrical Engineering (Telecommunications)** — Ferdowsi University of Mashhad (FUM), Iran *(Sep 2022 – Sep 2026)*  
**GPA:** `17.21 / 20.00` · **Official Rank:** `15th / 153` (**Top 10%**, certified) · **Final-Year GPAs:** `18.60` & `19.13 / 20` · **Thesis:** `20.00 / 20`

`DAFI Scholar (UNHCR & Germany, 2022–2026)` · `Outstanding Intern of the Year (FUM EE, AY 2024–2025)` · `First Author: Springer Nature & Wiley Submissions`

[![LinkedIn](https://img.shields.io/badge/LinkedIn-abolfazlalizadeh-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abolfazlalizadeh)
[![Email](https://img.shields.io/badge/Email-ab.alizade1%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:ab.alizade1@gmail.com)
[![Location](https://img.shields.io/badge/Location-Mashhad%2C%20Iran-2E8B57?style=flat)](#)

---

## Research Focus

I build and analyze optical wireless and next-generation communication systems from the **photodiode and analog front-end up to system-level wireless simulation**:

- **Photonics & Optical Wireless Communications:** Li-Fi/VLC, 12 m free-space optical (FSO) links, nonlinear fiber propagation (`NLSE` / `SSFM` at 1550 nm), computational Fourier optics, `LG(p,ℓ)` OAM vortex beams, and phase-only SLM holography.
- **Embedded Optoelectronic Hardware:** BPW34 Si photodiode + OPA857 wideband TIA (`>100 MHz`) front-ends, optical lens/amplifier alignment, STM32F103 bare-metal/HAL C firmware (dual-ADC differential calibration, timer CDR, DMA UART, HDLC framing), and FPGA (`VHDL`) prototyping.
- **6G Wireless, RF & Physical-Layer ML:** IMT-2030 (6G) and IEEE 802.15.4z UWB coexistence (`3GPP TR 38.901`, `ITU-R M.2101` 8×16 3D AAS beamforming), flicker-robust causal baseband equalization, 9-tap MLP neural equalizers exported to C headers, multirate DSP, and full-wave 3D EM design (`Ansys HFSS`).

---

## Active First-Authored Manuscripts & Patent Disclosure

| Year | Status / Venue | Title & Companion Code |
| :---: | :--- | :--- |
| **2026** | *In peer review (v2.0)*<br>**Optical and Quantum Electronics** (Springer Nature) | **Optoelectronic Limits of Practical Li-Fi Transceivers: A Convention-Resolved Survey of Emitter Bandwidth, Front-End Noise and Baseband Energy Across 111 Hardware Implementations**<br>A. Alizadeh, M. A. Amirabadi · [`lifi-transceiver-survey-analytics`](https://github.com/abal313/lifi-transceiver-survey-analytics) |
| **2026** | *Under review (submitted Sep 2026)*<br>**International Journal of Communication Systems** (John Wiley & Sons, SCIE Q2) | **Boundary-Anchored Threshold Tracking for Flicker-Robust On-Off Keying Optical Receivers in Low-Complexity Visible Light Communication Links**<br>A. Alizadeh, M. A. Amirabadi · [`vlc-ook-adaptive-threshold`](https://github.com/abal313/vlc-ook-adaptive-threshold) |
| **2026** | *Patent Disclosure & Conference Manuscript (Pending)*<br>Dept. of Electrical Engineering, FUM | **System-Level Characterization of Wideband IMT-2030 (6G) Interference on IEEE 802.15.4z UWB Communications and Proactive RAN-Assisted Coordination**<br>32-module MATLAB simulator (private; available to committees on request) · [`Coexistence-UWB-Cellular`](https://github.com/abal313/Coexistence-UWB-Cellular) |

---

## Selected Repositories

### Flagship Research & Computational Optics

| Repository | Stack | Highlights |
| :--- | :--- | :--- |
| [**`lifi-transceiver-survey-analytics`**](https://github.com/abal313/lifi-transceiver-survey-analytics) | `Python` · `Pytest` · `CLI` | PRISMA-2020 open dataset & analytics across 111 Li-Fi/VLC hardware studies; optical/electrical `√3` bandwidth normalization, GaN μLED scaling, TIA/PD FoMs, and 7.4-decade energy-per-bit audit (`14.0 pJ/bit` CMOS AFE vs. `327.6 nJ/bit` FPGA). |
| [**`vlc-ook-adaptive-threshold`**](https://github.com/abal313/vlc-ook-adaptive-threshold) | `Python` · `Embedded C` | Strictly causal OOK recovery under 100 Hz mains lamp flicker, RC roll-off & 12-bit SAR ADC quantization; benchmarks 5 detectors including a 9-tap raw-HPF MLP equalizer with C-header export (`--export-c`) for bare-metal STM32 deployment. |
| [**`STM32-LiFi-VLC-Optical-Transceiver`**](https://github.com/abal313/STM32-LiFi-VLC-Optical-Transceiver) | `C (STM32)` · `Python` | End-to-end file-agnostic VLC transceiver (`OPA857` TIA + `BPW34` PD + `STM32F103`): dual-ADC dark/light calibration, `EXTI0 + TIM3` CDR, DMA UART, HDLC byte-stuffing & Python Stop-and-Wait ARQ host (Optical Comms Lab & 300-h industrial internship). |
| [**`Coexistence-UWB-Cellular`**](https://github.com/abal313/Coexistence-UWB-Cellular) | `MATLAB` *(overview public)* | 19-site (57-sector) 3GPP TR 38.901 Urban Macro simulator of 6G (IMT-2030) downlink interference into IEEE 802.15.4z UWB Channel 9 (`7.9872 GHz`, `499.2 MHz` BW), quantifying load sensitivity, *Hidden Beam* LBT failure & RAN-assisted coordination. |
| [**`fourier-optics-diffraction-python`**](https://github.com/abal313/fourier-optics-diffraction-python) | `Python` · `NumPy/SciPy` | Band-limited Angular Spectrum diffraction (Airy disk, Gaussian beam & Parseval validation), coherent `4f` spatial filtering, `LG(p,ℓ)` OAM vortex interferograms & GS vs. Weighted-GS phase-only SLM holography (1–8-bit quantization). |
| [**`NLSE-Optical-Pulse-Propagation-SSFM`**](https://github.com/abal313/NLSE-Optical-Pulse-Propagation-SSFM) | `MATLAB` | Symmetric Split-Step Fourier Method (SSFM) solver at `1550 nm` modeling GVD (`β₂ = −20 ps²/km`), Kerr nonlinearity (`γ = 1.3 W⁻¹km⁻¹`), Beer–Lambert loss, SPM chirp & fundamental soliton (`P₀ ≈ 15.38 W`). |

### RF / Electromagnetics & Signal Processing Coursework

| Repository | Stack | Highlights |
| :--- | :--- | :--- |
| [**`RF-Waveguide-Antenna-Design-HFSS`**](https://github.com/abal313/RF-Waveguide-Antenna-Design-HFSS) | `Ansys HFSS` *(3D FEM)* | X-band (`8–10 GHz`) septated waveguide T-junction divider (`S₁₁ = −32 dB` @ `8.95 GHz`), conical horn antenna (`10.1 dBi` peak gain, `S₁₁ ≤ −21.2 dB`), and electrically small (`R ≈ λ/20`) inductive loop antenna (`1–3 GHz`). |
| [**`DSP-Audio-Spectral-Analysis-MATLAB`**](https://github.com/abal313/DSP-Audio-Spectral-Analysis-MATLAB) | `MATLAB` *(Grade: 20/20)* | Seven DSP projects: hand-built `512×512` orthogonal DCT-II compressor (`83.6 dB` SNR @ 10% pruning), FFT overlap-add fast convolution, inverse-IIR echo cancellation, 65-tap Hamming multirate FIR & adaptive DTMF decoding. |

---

## Technical Stack

- **Programming & Scientific Computing:** Python (`NumPy`, `SciPy`, `Matplotlib`, `Pytest`, CLI pipelines, MLP neural networks), MATLAB, Embedded C (`STM32 HAL` / bare-metal, `CMSIS`), C++, VHDL (`FPGA` prototyping), Git, LaTeX
- **Optoelectronic & Embedded Hardware:** `BPW34` Si photodiodes, `OPA857` wideband TIAs (`>100 MHz`), optical lenses & amplifiers, `STM32F103` (ADC, DMA, Timers), bench link alignment
- **EM, Circuit & Photonics Tools:** Ansys HFSS (3D FEM), PSpice, Proteus, Keysight ADS *(basic)*, Optiwave / VPIphotonics / Ansys optical *(introductory)*
- **Standards & Verification:** `3GPP TR 38.901`, `ITU-R M.2101`, `IEEE 802.11bb / 802.15.13 / 802.15.4z`, `ITU-T G.9991`, `PRISMA-2020`, automated unit tests

---

## Highlights & Service

- **Outstanding Intern of the Year** — Faculty of Engineering, FUM *(AY 2024–2025; sole EE winner, 300-h internship at Ghavam Gostar Shargh Group, grade `20.00/20`)*
- **DAFI Undergraduate Scholarship** — UNHCR & Government of Germany *(Sep 2022 – Sep 2026; full 4-year merit scholarship)*
- **Volunteer Mathematics & Science Teacher** — Taught Grade 7 math and science to out-of-school Afghan refugee children in Mashhad *(Sep 2025 – Jun 2026)*

---

## Contact

- **Email:** [ab.alizade1@gmail.com](mailto:ab.alizade1@gmail.com)
- **LinkedIn:** [linkedin.com/in/abolfazlalizadeh](https://www.linkedin.com/in/abolfazlalizadeh)
- **Open to:** Erasmus Mundus Joint Master (EMJM) scholarships & research collaborations in Photonics, Optical Wireless, Microwave Photonics, Computational Imaging, and 6G Communications.
