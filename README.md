# OrcaSlicer Profile: Kingroon PA12-CF (Nylon Carbon Fiber)

[English](#english) | [Español](#español)


## 📊 Technical Specifications / Especificaciones Técnicas

| Property / Propiedad | Value / Valor | Standard / Norma |
| :--- | :--- | :--- |
| **Density / Densidad** | 1.24 g/cm³ | Official Datasheet |
| **Tensile Strength / Resistencia a la tracción** | ≥ 76 MPa | Official Datasheet |
| **Flexural Strength / Resistencia a la flexión** | 123 MPa | Official Datasheet |
| **Flexural Modulus / Módulo de flexión** | 4,980 MPa | Official Datasheet |
| **Heat Deflection Temp (HDT) / Distorsión Térmica** | 153 °C (0.45 MPa) | Official Datasheet |
---

## English

This repository contains a calibrated configuration profile for **Kingroon PA12-CF** filament in **OrcaSlicer**. Since this technical material lacks a native preset from the manufacturer, this independent tuning was developed to ensure excellent layer adhesion, minimized stringing, and optimal dimensional stability.

### 📦 Files
* `Kingroon PA12-CF.orca_filament`: OrcaSlicer filament bundle with the profile inside.
* `Kingroon_PA12-CF.json`: the same profile as a plain file.

Both contain the same settings. The first upload (June 2026) only included the bundle manifest, without the profile; this version fixes that.

### 🛠️ Hardware Specifications
This profile was developed, tested, and fine-tuned using the following setup:
* **Printer:** Elegoo Centauri Carbon (original model, running Klipper firmware). **Not tested on the Centauri Carbon 2.**
* **Nozzle:** 0.4 mm
* **Enclosure:** Yes (Stock enclosed chamber active)
* **Created with:** OrcaSlicer 2.3.2
* **Import tested on:** OrcaSlicer 2.5.3 (clean install, both files)

### ⚙️ Key Profile Parameters
The main values stored in the profile are summarized below:

| Parameter | Value | Notes |
| :--- | :--- | :--- |
| **Nozzle Temperature** | `260 °C` (first layer `265 °C`) | Allowed range in the profile: 255–275 °C |
| **Textured PEI Plate** | `90 °C` (first layer `95 °C`) | |
| **Max Volumetric Speed** | `8 mm³/s` | Crucial to prevent clogging due to high material viscosity |
| **Flow Ratio / Pressure Advance** | `0.98` / `0.064` | Tuned on the original Centauri Carbon |
| **Retraction** | `1.2 mm` at `45 mm/s` | Strict control to mitigate thermal stringing |
| **Part Cooling Fan** | Off for the first 3 layers, then `0–15 %` | Kept low to maximize layer bonding |

### ⚠️ Mandatory Material Preparation (Drying)
Nylon (PA12) is highly hygroscopic and absorbs ambient moisture rapidly. Printing it wet will ruin the surface finish and drastically reduce part strength.
* **Recommended Drying Condition:** **70 °C for 12 hours** in a dedicated filament dryer or convection oven before printing.
* It is highly recommended to print directly from a dry box for extended print jobs.

### 🚀 How to Import into OrcaSlicer
1. Download `Kingroon PA12-CF.orca_filament` (or `Kingroon_PA12-CF.json`) from this repository.
2. Open **OrcaSlicer**.
3. Go to **File > Import > Import Configs…** and select the downloaded file.
4. Select the **Elegoo Centauri Carbon 0.4 nozzle** printer.
5. The profile will appear in your filament list as **Kingroon PA12-CF** (with the `.orca_filament` file, under *Bundle presets › Kingroon PA12-CF (Centauri Carbon 0.4)*; with the `.json` file, under *User presets*).

The profile only shows up for the Elegoo Centauri Carbon with a 0.4 mm nozzle. If you already have a profile with the same name, OrcaSlicer will ask before replacing it.

---

## Español

Este repositorio contiene el perfil de configuración calibrado para el filamento **Kingroon PA12-CF** en **OrcaSlicer**. Dado que este material técnico no cuenta con un perfil nativo preconfigurado por el fabricante, este ajuste independiente se desarrolló para garantizar una excelente adhesión de capas, reducción de *stringing* (hilos) y una estabilidad dimensional óptima.

### 📦 Archivos
* `Kingroon PA12-CF.orca_filament`: paquete de filamento de OrcaSlicer con el perfil adentro.
* `Kingroon_PA12-CF.json`: el mismo perfil como archivo suelto.

Los dos traen los mismos ajustes. La primera versión (junio 2026) solo traía el manifiesto del paquete, sin el perfil; esta versión lo corrige.

### 🛠️ Especificaciones del Hardware Utilizado
El perfil fue desarrollado, probado y afinado utilizando la siguiente configuración:
* **Impresora:** Elegoo Centauri Carbon (modelo original, con firmware Klipper). **No está probado en la Centauri Carbon 2.**
* **Boquilla (Nozzle):** 0.4 mm
* **Gabinete (Enclosure):** Sí (Cámara/gabinete cerrado de fábrica activado)
* **Creado con:** OrcaSlicer 2.3.2
* **Importación probada en:** OrcaSlicer 2.5.3 (instalación limpia, ambos archivos)

### ⚙️ Parámetros Clave del Perfil
A continuación se detallan los valores principales guardados en el perfil:

| Parámetro | Valor | Notas |
| :--- | :--- | :--- |
| **Temperatura de Boquilla** | `260 °C` (primera capa `265 °C`) | Rango permitido en el perfil: 255–275 °C |
| **Cama PEI texturizada** | `90 °C` (primera capa `95 °C`) | |
| **Velocidad Volumétrica Máxima** | `8 mm³/s` | Crucial para evitar atascos (*clogging*) debido a la alta viscosidad |
| **Flujo / Pressure Advance** | `0.98` / `0.064` | Ajustados en la Centauri Carbon original |
| **Retracción** | `1.2 mm` a `45 mm/s` | Control estricto para mitigar el *stringing* térmico |
| **Ventilador de capa** | Apagado las primeras 3 capas, después `0–15 %` | Bajo para favorecer la unión entre capas |

### ⚠️ Preparación Obligatoria del Material (Secado)
El Nylon (PA12) es un material altamente higroscópico (absorbe humedad del aire con mucha facilidad). Imprimirlo húmedo arruinará el acabado superficial y debilitará estructuralmente la pieza.
* **Condición de secado recomendada antes de imprimir:** **70 °C durante 12 horas** en un secador de filamentos o un horno de convección deshidratador.
* Se recomienda imprimir directamente desde una *Dry Box* (caja seca) si la impresión toma varias horas.

### 🚀 Cómo importar este perfil en OrcaSlicer
1. Descarga `Kingroon PA12-CF.orca_filament` (o `Kingroon_PA12-CF.json`) de este repositorio.
2. Abre **OrcaSlicer**.
3. Ve a **File > Import > Import Configs…** (en español: Archivo > Importar > Importar configuraciones…) y selecciona el archivo.
4. Selecciona la impresora **Elegoo Centauri Carbon 0.4 nozzle**.
5. El perfil aparecerá en tu lista de filamentos como **Kingroon PA12-CF** (con el archivo `.orca_filament`, dentro de *Bundle presets › Kingroon PA12-CF (Centauri Carbon 0.4)*; con el `.json`, en *User presets*).

El perfil solo aparece para la Elegoo Centauri Carbon con boquilla de 0.4 mm. Si ya tienes un perfil con el mismo nombre, OrcaSlicer te preguntará antes de reemplazarlo.

---
## 🤝 Contributions / Contribuciones
If you test this profile with 0.6 mm nozzles, on the Centauri Carbon 2, or find optimizations for higher speed settings, feel free to open a *Pull Request* or submit an *Issue*!

Si realizas pruebas con boquillas de 0.6 mm, en la Centauri Carbon 2, o encuentras mejoras en las velocidades de impresión para este filamento en específico, ¡siéntete libre de abrir un *Pull Request* o reportar un *Issue*!

--
## 📝 Acknowledgments / Agradecimientos

* **English:** Special thanks to **Dr. Florencia Renteria del Toro** ([@florenciaren](https://github.com/florenciaren)) for compiling and verifying the technical datasheet and patent research metadata used to complement this repository.
* **Español:** Un agradecimiento especial a la **Dra. Florencia Renteria del Toro** ([@florenciaren](https://github.com/florenciaren)) por compilar y verificar la ficha técnica y los metadatos de investigación de patentes que complementan este repositorio.

* **Slicer:** Formatted and optimized for [OrcaSlicer](https://github.com/SoftFever/OrcaSlicer).
* **Filament:** Calibrated specifically for the official [Kingroon PA12-CF Nylon Black](https://www.mercadolibre.com.mx/filamento-3d-nylon-fibra-de-carbono-pa12-cf-negro-para-impresora-175mm-1kg/p/MLM46148662) available on Mercado Libre.
