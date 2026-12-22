# Abolfazl Alizadeh

Electrical Engineering (Telecommunications) · Optical Wireless, Photonics, Embedded Hardware & 6G Coexistence

[LinkedIn](https://www.linkedin.com/in/abolfazlalizadeh) · [ab.alizade1@gmail.com](mailto:ab.alizade1@gmail.com) · Mashhad, Iran

---

## Technical Focus

- **Photonics & Optical Wireless Communications:** Li-Fi/VLC, free-space optical (FSO) links, nonlinear fiber pulse propagation (`NLSE` / `SSFM` at 1550 nm), computational Fourier optics, Laguerre–Gaussian OAM vortex modes, and phase-only SLM holography.
- **Embedded Optoelectronic Hardware:** `BPW34` silicon photodiode and `OPA857` wideband TIA (`>100 MHz`) front-ends, optical lens/amplifier alignment, `STM32F103` bare-metal/HAL C firmware (dual-ADC differential calibration, timer-based CDR, DMA UART, HDLC byte-stuffing), and `VHDL` prototyping.
- **6G Coexistence, RF & Signal Processing:** IMT-2030 (6G) downlink interference into IEEE 802.15.4z UWB (`3GPP TR 38.901`, `ITU-R M.2101` 8×16 3D AAS beamforming), strictly causal baseband equalization, lightweight MLP equalizers exported to C headers, multirate DSP, and full-wave 3D EM simulation (`Ansys HFSS`).

---

## Repositories

### Optical Wireless, Photonics & Wave Optics

| Repository | Stack | Summary |
| :--- | :--- | :--- |
| [**`lifi-transceiver-survey-analytics`**](https://github.com/abal313/lifi-transceiver-survey-analytics) | `Python` · `Pytest` · `CLI` | PRISMA-2020 quantitative dataset and analytics across 111 Li-Fi/VLC hardware studies (`√3` optical/electrical bandwidth normalization, GaN μLED scaling, TIA/PD FoMs, and cross-layer energy-per-bit audit). Companion to review manuscript in peer review (*Optical and Quantum Electronics*, Springer Nature). |
| [**`vlc-ook-adaptive-threshold`**](https://github.com/abal313/vlc-ook-adaptive-threshold) | `Python` · `Embedded C` | Strictly causal OOK baseband recovery under 100 Hz indoor lamp flicker, first-order RC roll-off, and 12-bit SAR ADC quantization; compares 5 detectors including a 9-tap raw-HPF MLP equalizer with C-header export (`--export-c`). Companion to manuscript under review (*International Journal of Communication Systems*, Wiley). |
| [**`STM32-LiFi-VLC-Optical-Transceiver`**](https://github.com/abal313/STM32-LiFi-VLC-Optical-Transceiver) | `C` · `Python` | End-to-end file-agnostic VLC transceiver (`OPA857` TIA + `BPW34` PD + `STM32F103`): dual-ADC startup calibration, `EXTI0 + TIM3` CDR, DMA UART, HDLC byte-stuffing, and Python Stop-and-Wait ARQ host. |
| [**`fourier-optics-diffraction-python`**](https://github.com/abal313/fourier-optics-diffraction-python) | `Python` · `NumPy` · `SciPy` | Band-limited Angular Spectrum diffraction (Airy disk, Gaussian beam, and Parseval validation), coherent `4f` spatial filtering, `LG(p,ℓ)` OAM vortex interferograms, and Gerchberg–Saxton vs. Weighted GS SLM holography (1–8-bit quantization). |
| [**`NLSE-Optical-Pulse-Propagation-SSFM`**](https://github.com/abal313/NLSE-Optical-Pulse-Propagation-SSFM) | `MATLAB` | Symmetric Split-Step Fourier Method (SSFM) solver at `1550 nm` modeling GVD (`β₂ = −20 ps²/km`), Kerr nonlinearity (`γ = 1.3 W⁻¹km⁻¹`), Beer–Lambert attenuation, SPM chirp, and fundamental solitons (`P₀ ≈ 15.38 W`). |

### 6G Wireless, RF & Signal Processing

| Repository | Stack | Summary |
| :--- | :--- | :--- |
| [**`Coexistence-UWB-Cellular`**](https://github.com/abal313/Coexistence-UWB-Cellular) | `MATLAB` *(overview public)* | System-level 19-site (57-sector) `3GPP TR 38.901` Urban Macro Monte Carlo simulator of IMT-2030 (6G) interference into IEEE 802.15.4z UWB Channel 9 (`7.125–8.4 GHz`, `7.9872 GHz` center) with `ITU-R M.2101` 3D AAS beamforming and RAN-assisted coordination analysis. |
| [**`RF-Waveguide-Antenna-Design-HFSS`**](https://github.com/abal313/RF-Waveguide-Antenna-Design-HFSS) | `Ansys HFSS` *(3D FEM)* | X-band (`8–10 GHz`) septated rectangular waveguide T-junction divider (`S₁₁ = −32 dB` @ `8.95 GHz`), conical horn antenna (`10.1 dBi` peak gain, `S₁₁ ≤ −21.2 dB`), and electrically small (`R ≈ λ/20`) inductive loop antenna (`1–3 GHz`). |
| [**`DSP-Audio-Spectral-Analysis-MATLAB`**](https://github.com/abal313/DSP-Audio-Spectral-Analysis-MATLAB) | `MATLAB` | Seven DSP implementations: `512×512` orthogonal DCT-II compression, FFT overlap-add fast convolution, inverse-IIR echo cancellation, 65-tap Hamming multirate FIR filtering, Nyquist `sinc` reconstruction, and adaptive DTMF decoding. |

---

## Stack & Tools

- **Languages & Scientific Computing:** Python (`NumPy`, `SciPy`, `Matplotlib`, `Pytest`, CLI pipelines), MATLAB, Embedded C (`STM32 HAL` / bare-metal, `CMSIS`), C++, VHDL, Git, LaTeX
- **Optoelectronic & Embedded Hardware:** `BPW34` Si photodiodes, `OPA857` wideband TIAs (`>100 MHz`), optical lenses and amplifiers, `STM32F103` (ADC, DMA, Timers), optical bench alignment
- **Simulation, EM & Standards:** Ansys HFSS (3D FEM), PSpice, Proteus, Keysight ADS *(basic)*, Optiwave / VPIphotonics / Ansys optical *(introductory)*, `3GPP TR 38.901`, `ITU-R M.2101`, `IEEE 802.11bb / 802.15.13 / 802.15.4z`, `ITU-T G.9991`
