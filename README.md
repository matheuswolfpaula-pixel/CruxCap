<p align="center">
  <img src="assets/banner.jpeg" alt="CruxCap Banner" width="760">
</p>

<p align="center">
  <strong>Native Linux astrophotography suite for planetary, lunar, solar capture, and real-time optical collimation.</strong><br>
  <em>Aplicativo nativo para Linux voltado \u00e0 astrofotografia planet\u00e1ria, lunar, solar e colima\u00e7\u00e3o \u00f3ptica em tempo real.</em>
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
  <a href="#-english"><strong>\ud83c\uddfa\ud83c\uddf8 English</strong></a> &nbsp;|&nbsp;
  <a href="#-portugu\u00eas-pt-br"><strong>\ud83c\udde7\ud83c\uddf7 Portugu\u00eas (PT-BR)</strong></a> &nbsp;|&nbsp;
  <a href="#-screenshots"><strong>\ud83d\udcf8 Screenshots</strong></a> &nbsp;|&nbsp;
  <a href="#-support-the-project--apoie-o-projeto"><strong>\ud83d\udc99 Donate / Apoiar</strong></a>
</p>

---

## \ud83c\uddfa\ud83c\uddf8 English

**CruxCap** is an open-source, native Linux application written in **Rust**, engineered for high-speed **planetary, lunar, and solar astrophotography**, as well as **real-time optical collimation**. Inspired by the Southern Cross (*Crux*), it was created to bring a fast, lightweight, and reliable native capture workflow to Linux astronomers.

### \u2728 Key Features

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

### \ud83d\udce6 Installation (Ubuntu / Debian)

1. Download `cruxcap_1.1.0_amd64.deb` from the **[Releases](../../releases)** page.
2. Install via terminal (dependencies, including `indi-bin`, are resolved automatically):

    sudo apt install ./cruxcap_1.1.0_amd64.deb

3. Launch **CruxCap** from your application menu or run `cruxcap` in the terminal.

### \ud83d\udee0\ufe0f Building from Source

    sudo apt update
    sudo apt install -y build-essential pkg-config libusb-1.0-0 v4l-utils libgphoto2-dev indi-bin
    cargo build --release

---

## \ud83c\udde7\ud83c\uddf7 Portugu\u00eas (PT-BR)

O **CruxCap** \u00e9 um aplicativo nativo e open source para Linux, escrito em **Rust**, focado em **astrofotografia planet\u00e1ria, lunar, solar** e **colima\u00e7\u00e3o \u00f3ptica em tempo real**. Inspirado na constela\u00e7\u00e3o do Cruzeiro do Sul (*Crux*), nasceu para oferecer uma alternativa leve, r\u00e1pida e confi\u00e1vel para quem fotografa o c\u00e9u no Linux.

### \u2728 Principais Funcionalidades

- **C\u00e2meras e Hardware**
  - **V4L2 Nativo:** C\u00e2meras planet\u00e1rias USB de alta velocidade (validado na SVBONY SV105C).
  - **DSLR:** Integra\u00e7\u00e3o direta via `libgphoto2`.
  - **INDI Integrado:** Controle de montagens, focalizadores motorizados e rodas de filtros (o pacote `.deb` j\u00e1 instala o `indi-bin` automaticamente).
  - **SDKs de Fabricantes:** Carregamento din\u00e2mico de bibliotecas Linux (`.so`), como SVBONY e QHY, com gerenciamento seguro de mem\u00f3ria.

- **Captura de Alta Velocidade**
  - Grava\u00e7\u00e3o em **`.SER`**, **`.AVI`** e **`.FITS`** com nomenclatura autom\u00e1tica compat\u00edvel com **WinJUPOS**.
  - **ROI / CutOut**, **Auto-Align** e **Surface Feature Tracking**.
  - Calibra\u00e7\u00e3o ao vivo com **Master Dark** e **Master Flat**.
  - **Autorun**, **Sequenciador** de capturas e **Folder Monitor**.

- **Colima\u00e7\u00e3o Inteligente e Assistentes ao Vivo**
