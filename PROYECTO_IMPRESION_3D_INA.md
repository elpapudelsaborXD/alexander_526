# 🖨️ Proyecto de Modelado e Impresión 3D: Prototipado con Tinkercad y Ultimaker Cura

![Estado del Proyecto](https://img.shields.io/badge/Estado-Completado-brightgreen?style=for-the-badge)
![Tecnología](https://img.shields.io/badge/Tecnología-FDM%203D%20Printing-blue?style=for-the-badge)
![Institución](https://img.shields.io/badge/Institución-INA%20Apopa-orange?style=for-the-badge)
![Software](https://img.shields.io/badge/Software-Tinkercad%20%7C%20Ultimaker%20Cura-purple?style=for-the-badge)

---

## 👤 Perfil del Desarrollador e Información Académica

* **Estudiante:** Edwin Alexander Hernández Gómez
* **Edad:** 20 años
* **Carrera / Especialidad:** Desarrollo de Software
* **Institución Educativa:** Instituto Nacional de Apopa (INA)
* **Enfoque Profesional:** Programación, Desarrollo Web/Móvil, Modelado 3D y Prototipado Tecnológico.

> *"Apasionado por la tecnología, la programación y el aprendizaje continuo. Este proyecto documenta el flujo de trabajo práctico implementado en el **Instituto Nacional de Apopa (INA)** para integrar herramientas de diseño digital 3D con tecnologías de fabricación aditiva."*

---

## 📌 Descripción General del Proyecto

Este proyecto documenta de forma detallada el ciclo completo de diseño, preparación e impresión de un objeto tridimensional mediante tecnología de **Modelado por Deposición Fundida (FDM)**. La práctica tuvo una duración aproximada de **40 minutos de impresión continua**, tiempo durante el cual se analizó en tiempo real el funcionamiento mecánico de la máquina, la extrusión del filamento y el papel fundamental del software de laminado (*slicing*).

El objetivo principal de esta experiencia fue conectar la teoría del diseño y la programación con la fabricación física, comprendiendo cómo las instrucciones numéricas (*G-Code*) permiten controlar con alta precisión los ejes cartesianos ($X, Y, Z$) y la temperatura de los componentes de la impresora.

---

## 🛠️ Herramientas y Ecosistema Tecnológico

| Etapa del Proceso | Herramienta / Software | Descripción y Función Técnica |
| :--- | :--- | :--- |
| **Modelado 3D** | **Tinkercad** | Entorno CAD basado en la nube que utiliza Geometría Constructiva de Sólidos (CSG). Permite crear y modificar figuras tridimensionales sencillas y complejas para exportarlas en formato `.STL`. |
| **Laminado (*Slicing*)** | **Ultimaker Cura** | Software laminador que traduce la malla 3D (`.STL`) en un conjunto de capas y rutas de movimiento traducidas a código G (`.gcode`), configurando velocidades, temperaturas y densidad. |
| **Fabricación Aditiva** | **Impresora 3D FDM** | Equipo de impresión por extrusión termoplástica equipado con boquilla (*hotend*), cama caliente (*heated bed*) y motores paso a paso de alta precisión. |

---

## 🔄 Flujo de Trabajo Detallado (Workflow)

```
 [1. Diseñar en Tinkercad] ➡️ [2. Exportar .STL] ➡️ [3. Laminar en Ultimaker Cura] ➡️ [4. Generar .GCODE] ➡️ [5. Impresión en FDM (40 min)]
```

### 1. Fase de Diseño 3D (Tinkercad)
1. **Planteamiento Geométrico:** Definición de dimensiones, agujeros, tolerancias y simetría de la pieza.
2. **Construcción en Workspace:** Manipulación de sólidos y formas huecas agrupadas en Tinkercad.
3. **Exportación:** Conversión del objeto digital a archivo **.STL** (Standard Tessellation Language), que almacena la superficie tridimensional mediante triángulos.

### 2. Fase de Laminado y Configuración (Ultimaker Cura)
1. **Importación:** Carga del archivo `.STL` sobre el plano de trabajo de Cura.
2. **Orientación de Pieza:** Alineación estratégica de la cara base sobre la plataforma para asegurar buena adherencia y reducir el uso de soportes.
3. **Ajuste de Parámetros de Impresión:**
   * **Altura de Capa (*Layer Height*):** $0.2\,	ext{mm}$ (equilibrio óptimo entre acabado estético y tiempo de fabricación).
   * **Relleno (*Infill*):** $15\% - 20\%$ con patrón cúbico/reticular para garantizar buena resistencia estructural sin consumo excesivo de material.
   * **Temperatura de Boquilla (*Hotend*):** $200^\circ	ext{C} - 205^\circ	ext{C}$ (parámetro estándar para filamento PLA).
   * **Temperatura de Cama (*Heatbed*):** $60^\circ	ext{C}$ para evitar el desprendimiento de la base.
   * **Velocidad de Impresión:** $50\,	ext{mm/s}$.
4. **Procesamiento (*Slice*) y Exportación:** Generación del archivo `.gcode` listo para ser leído por la impresora 3D.

### 3. Fase de Extrusión y Control en Tiempo Real (40 Minutos)
1. **Calibración y Nivelación:** Verificación de la altura inicial entre la boquilla y la cama de impresión (*Bed Leveling*).
2. **Precalentamiento:** Elevación gradual de la temperatura en el bloque calefactor y la superficie base.
3. **Monitoreo Práctico:**
   * Evaluación de la primera capa (*First Layer*), fundamental para evitar fallos de adherencia (*Warping*).
   * Control visual de la deposición capa a capa y el desempeño de los motores a pasos.
   * Verificación del funcionamiento del ventilador de capa (*Part Cooling Fan*).

---

## 📷 Evidencia Fotografíca e Inspección Práctica

Durante la sesión técnica realizada en el laboratorio del **Instituto Nacional de Apopa (INA)**, se registró el siguiente proceso de extrusión en la impresora 3D:

![Proceso de Impresión 3D en el INA](./impresion_3d_ina.png)

### 🔍 Detalles Técnicos Observados en la Fotografía:
* **Módulo de Extrusión e Iluminación LED:** Se aprecia el cabezal de impresión en pleno movimiento con la luz LED activada, facilitando el monitoreo constante de la boquilla mientras deposita el filamento incandescente.
* **Superficie de Adherencia:** Utilización de una cama magnética texturizada (tipo PEI / Vidrio Templado), ideal para favorecer la fijación térmica de las primeras capas de PLA.
* **Sistema de Guiado Rígido:** Perfiles de aluminio y poleas de alta precisión que garantizan desplazamientos estables en los ejes $X$, $Y$ y $Z$.

---

## ⚙️ Ficha Técnica Resumen

| Parámetro | Valor / Especificación |
| :--- | :--- |
| **Proyecto** | Prototipado e Impresión 3D FDM |
| **Autor** | Edwin Alexander Hernández Gómez |
| **Institución** | Instituto Nacional de Apopa (INA) |
| **Tiempo Total de Impresión** | ~40 minutos |
| **Material** | Filamento PLA $1.75\,	ext{mm}$ |
| **Temperatura Extrusor** | $200^\circ	ext{C}$ |
| **Temperatura Cama** | $60^\circ	ext{C}$ |
| **Software CAD** | Tinkercad |
| **Software CAM / Slicer** | Ultimaker Cura |

---

## 💡 Conclusiones y Aprendizaje Adquirido

1. **Comprensión del Ciclo Digital a Físico:** Se comprendió de forma práctica cómo un modelo tridimensional virtual se convierte en un código de instrucciones máquina ($G	ext{-Code}$) y posteriormente en un objeto físico funcional.
2. **Importancia de los Parámetros del Slicer:** Seleccionar adecuadamente la altura de capa, el patrón de relleno y las temperaturas reduce errores comunes como hilos de filamento (*stringing*) o falta de adherencia.
3. **Valor para el Desarrollo de Software:** La manufactura aditiva se complementa directamente con la programación. Comprender hardware, controladores de movimiento y firmware embebido amplía las capacidades para desarrollar proyectos multidisciplinarios en Robótica, IoT e Industria 4.0.

---

## 🚀 Aplicaciones Futuras en el Área de Software

* **Diseño de Carcasas para IoT:** Creación de cajas y estantes personalizados para albergar placas como Arduino, Raspberry Pi o ESP32 en proyectos de automatización.
* **Automatización del Proceso de Impresión:** Integración de servidores web como OctoPrint o Klipper para controlar la impresora 3D vía API web o interfaz móvil.
* **Prototipado Rápido de Interfaces Físicas:** Construcción de carcasas ergonométricas para dispositivos interactivos desarrollados a medida.

---

## 📬 Contacto y Perfil

* **Desarrollador:** Edwin Alexander Hernández Gómez
* **Especialidad:** Estudiante de Desarrollo de Software
* **Institución:** Instituto Nacional de Apopa (INA)
* **Ubicación:** Apopa, El Salvador 🇸🇻

---
*Documento preparado y estructurado para su publicación en repositorios de GitHub.*
