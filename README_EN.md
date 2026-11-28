![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Domain: PC Cooling](https://img.shields.io/badge/Domain-PC%20Cooling-blue)
![Status: Hardware Concept](https://img.shields.io/badge/Status-Hardware%20Concept-orange)

**[🇬🇧 English](README_EN.md) | [🇨🇳 简体中文](README.md)**

# RGB-Shift-Fan
正叶风扇“平移”发光技术开源 | Shifting RGB to the rear frame for 100% airflow.

## 📝 Project Notes

1. **About Language**:
   The project creator's native language is Chinese. The English README was generated with the assistance of a translation tool. We ask for your understanding if there are any inaccuracies in terminology or unclear expressions. Contributions and PRs for better wording are highly welcome.

2. **About the Open-Source License**:
   This project is fully open-source under the MIT License. DIY builds, modifications, and commercial production are all welcome, but please comply with the license and retain the original author's attribution.

3. **About Other Platforms**:
   The original drafts and updates were first published on Coolapk and CSDN. Full links are provided at the end of this README or in the Issues section. To verify the originality and avoid counterfeit designs, feel free to cross-check the timestamps across these platforms.

> **💡 Design Principle (Core Principle)**
> **“Since a standard pull-fan blocks the light when flipped, move the light source directly to the rear frame.”**

## 📝 Project Notes

1. **About Language**:
   The project lead’s native language is Chinese. The English README was generated with the assistance of translation tools. Please excuse any inaccuracies in terminology or unclear phrasing, and feel free to submit a PR to correct them.

2. **About Open-Source Licensing**:
   This project is fully open-source under the MIT License. DIY projects, modifications, and commercial mass production of any kind are welcome, but please be sure to comply with the license and retain the original author’s attribution.

3. **About Other Platforms**:
   The original manuscript and updates were first published on KuAn and CSDN; see the end of this post or the comments section for the full links. Projects with the same name or fan-made versions may exist across the web; please verify authenticity.
   👉 **📖 Complete Chinese Technical Analysis (CSDN)**: [【Open-Source Hardware】“Translation” Lighting Technology for Forward-Curved Fans](https://blog.csdn.net/2501_93233255/article/details/171556214)

## 📖 Project Background (The Problem)

In the PC DIY community, enthusiasts often face a dilemma when trying to ensure airflow through the bottom or sides of their cases:

1. **Buying reverse-blade fans**: To ensure users can see the RGB lighting, reverse-blade fans make significant compromises in fluid dynamics, resulting in static pressure and airflow that are far lower than those of forward-curved fans in the same price range—and they’re expensive (the “reverse-blade tax”).
2. **Reversing the rotation of a forward-curved fan**: While this preserves full performance, the back reveals an unsightly motor cross-brace, which not only blocks the view of the lighting but also severely compromises the case’s aesthetics.
   *(Note: The few “dual-sided illuminated fans” available on the market can solve this issue, but they are extremely expensive.)*

## 🛠️ Core Solution: Translation Technology (The Solution)

This design utilizes a minimalist **“translation”** approach without altering any aerodynamic structure or motor bracket:

* **Spatial Translation**: The light strip or light guide, originally located on the front face, is directly translated and embedded into the rear end face of the outer frame (the air outlet side).
* **Technical Translation**: 100% reuse of existing supply chain technologies—including FPC wiring, milky white light-diffusing panels, and surface-mount LEDs—requires only minor adjustments to the slots in the existing front blade mold, resulting in extremely low costs.

## 🚀 Engineering Advantages

* 🌪️ **Zero Aerodynamic Interference**: The light strip is concealed in a blind spot of the outer frame, obstructing no airflow whatsoever, ensuring 100% full performance in both air pressure and airflow.
* 🛡️ **Absolute Structural Safety**: Perfectly avoids the high-vibration stress zones of the motor bracket, eliminating the risk of resonance-induced deformation and shaft breakage.
* 💰 **Extremely Low Mass Production Costs**: The mass-production retail price can be kept as low as a few dozen yuan, allowing gamers to enjoy a top-tier experience at the lowest possible price.

## 🎨 Design Draft
<img width="1800" height="4000" alt="IMG_20261107_220312" src="https://github.com/user-attachments/assets/c8a01d0f-62ea-4b03-b979-e6412c9bee3a" />
<img width="1800" height="4000" alt="IMG_20261113_204413" src="https://github.com/user-attachments/assets/ffce614c-ba70-4c6d-8eec-9dab0c8283fd" />

*⚠️ **Disclaimer**: This 3D rendering/hand-drawn illustration is intended solely to visually demonstrate the structural logic behind the “translation” theory and has not undergone any fluid dynamics testing or physical prototyping verification. I am not a professional modeler, and I strongly advise against anyone using this image directly as the basis for physical mold making. If you choose to proceed and it results in hardware damage, I assume no responsibility.*
