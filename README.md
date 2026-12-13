<p align="center">
  <img src="assets/banner.jpeg" alt="CruxCap Banner" width="760">
</p>

<p align="center">
  <strong>Native Linux astrophotography suite for planetary, lunar, solar capture, and real-time optical collimation.</strong><br>
  <em>Aplicativo nativo para Linux voltado a astrofotografia planetaria, lunar, solar e colimacao optica em tempo real.</em>
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/Version-1.1.0-00b4d8?style=for-the-badge">
  <img alt="Platform" src="https://img.shields.io/badge/Linux-Ubuntu%20%2F%20Debian-E95420?style=for-the-badge&logo=ubuntu&logoColor=white">
  <img alt="Language" src="https://img.shields.io/badge/Rust-Native-000000?style=for-the-badge&logo=rust&logoColor=white">
  <img alt="Localization" src="https://img.shields.io/badge/Languages-EN%20%7C%20PT--BR%20%7C%20JA-0077b6?style=for-the-badge">
  <a href="https://www.paypal.com/qrcodes/p2pqrc/JADQELPZWRH9G">
    <img alt="Donate via PayPal" src="https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white">
  </a>
</p>

<p align="center">
  <a href="#english"><strong>English</strong></a> &nbsp;|&nbsp;
  <a href="#portugues-pt-br"><strong>Portugues (PT-BR)</strong></a> &nbsp;|&nbsp;
  <a href="#screenshots"><strong>Screenshots</strong></a> &nbsp;|&nbsp;
  <a href="#support-the-project--apoie-o-projeto"><strong>Donate / Apoiar</strong></a>
</p>

---

## English

**CruxCap** is an open-source, native Linux application written in **Rust**, engineered for high-speed **planetary, lunar, and solar astrophotography**, as well as **real-time optical collimation**. Inspired by the Southern Cross (*Crux*), it was created to bring a fast, lightweight, and reliable native capture workflow to Linux astronomers.

### Key Features

- **Cameras & Hardware**
  - **Native V4L2:** High-speed USB planetary cameras (validated on SVBONY SV105C).
  - **DSLR Support:** Direct integration via `libgphoto2`.
  - **INDI Built-In:** Control mounts, motorized focusers, and filter wheels (`indi-bin` is installed automatically with the `.deb` package).
  - **Vendor SDKs:** Dynamic loading of Linux shared libraries (`.so`), such as SVBONY and QHY, with safe process-lifetime memory handling.

- **High-Speed Capture**
  - Lossless recording in **`.SER`**, **`.AVI`**, and **`.FITS`** with automatic **WinJUPOS**-compatible naming.
  - **ROI / CutOut**, **Auto-Align**, and **Surface Feature Tracking**.
  - Real-time **Master Dark** and **Master Flat** calibration.
  - **Autorun**, capture **Sequencer**, and **Folder Monitor**.

- **Smart Collimation & Live Assistants**
  - **Real-Time Optical Collimation (New in v1.1.0):** Automatic concentricity analysis with **Red / Yellow / Green** status feedback and directional offset vector for **Maksutov / SCT** (defocused donut), **Newtonian** (star test + spider vanes / daytime rings), and **Airy Disk** symmetry.
  - **Focus Assist:** Live Contrast, FWHM, and Bahtinov Mask metrics.
  - **Planetary Live Stacking** with **Wavelets** sharpening, **Seeing Monitor**, **ADC Assistant**, **Guided Polar Alignment**, and **Solar/Lunar Mosaic**.

- **Usability & Ecosystem**
  - **Night Vision Modes:** Red, Amber, and Purple UI themes that preserve true colors in the camera preview.
  - **Dual-Monitor Mode:** Detachable live preview window.
  - **Auto-Updater:** Built-in GitHub Releases update checker with one-click `.deb` installation.
  - **Multilingual & Plugins:** Full **EN / PT-BR / JA** interface and community plugins in `~/.config/cruxcap/plugins/`.

### Installation (Ubuntu / Debian)

1. Download `cruxcap_1.1.0_amd64.deb` from the **[Releases](../../releases)** page.
2. Install via terminal (dependencies, including `indi-bin`, are resolved automatically):

    sudo apt install ./cruxcap_1.1.0_amd64.deb

3. Launch **CruxCap** from your application menu or run `cruxcap` in the terminal.

### Building from Source

    sudo apt update
    sudo apt install -y build-essential pkg-config libusb-1.0-0 v4l-utils libgphoto2-dev indi-bin
    cargo build --release

---

## Portugues (PT-BR)

O **CruxCap** e um aplicativo nativo e open source para Linux, escrito em **Rust**, focado em **astrofotografia planetaria, lunar, solar** e **colimacao optica em tempo real**. Inspirado na constelacao do Cruzeiro do Sul (*Crux*), nasceu para oferecer uma alternativa leve, rapida e confiavel para quem fotografa o ceu no Linux.

### Principais Funcionalidades

- **Cameras e Hardware**
  - **V4L2 Nativo:** Cameras planetarias USB de alta velocidade (validado na SVBONY SV105C).
  - **DSLR:** Integracao direta via `libgphoto2`.
  - **INDI Integrado:** Controle de montagens, focalizadores motorizados e rodas de filtros (
