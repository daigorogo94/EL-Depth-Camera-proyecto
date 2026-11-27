# EL Depth Camera · EL Depth Studio

<p align="center">
  <img src="assets/branding/el-depth-studio-hero.svg" alt="EL Depth Studio — captura de movimiento en tiempo real" width="100%">
</p>

<p align="center">
  <strong>Captura. Visualiza. Anima.</strong><br>
  Una herramienta experimental de captura de movimiento para Minecraft, que conecta cámaras convencionales y dispositivos Android con un flujo de seguimiento y animación de avatares cúbicos.
</p>

---

## Visión del proyecto

**EL Depth Studio** es el entorno de escritorio para captura y seguimiento corporal. **EL Depth Camera** es su aplicación complementaria para utilizar teléfonos y tablets Android como fuentes de vídeo auxiliares.

El objetivo es construir una herramienta flexible para experimentar con captura de movimiento, marcadores visuales y animación de modelos 3D sin depender exclusivamente de equipamiento especializado.

## Arquitectura de captura

<p align="center">
  <img src="assets/diagrams/arquitectura-captura-multicamara.svg" alt="Arquitectura de captura con cámara principal y cámaras Android auxiliares" width="100%">
</p>

La configuración prevista utiliza una webcam conectada directamente al PC como cámara principal y hasta dos dispositivos Android conectados por USB mediante ADB Reverse. La aplicación organiza sus paneles de acuerdo con la cantidad de cámaras seleccionada y mantiene estados independientes para cada fuente.

**Alcance técnico actual:** las cámaras Android son auxiliares en esta fase. La recepción de varios flujos y las pruebas con marcadores no equivalen a reconstrucción geométrica 3D: todavía no se implementa calibración, triangulación ni fusión espacial multicámara.

## Componentes principales

| Componente | Tecnologías | Propósito |
|---|---|---|
| EL Depth Studio · Windows | Python, PySide6, OpenCV | Captura, visualización y seguimiento |
| EL Depth Camera · Android | Kotlin, CameraX | Captura de vídeo móvil |
| Transporte USB | ADB Reverse, protocolo ELDC/1 | Envío local de fotogramas al PC |
| Seguimiento experimental | MediaPipe, ArUco | Referencias corporales y marcadores |
| Avatar de referencia | Blockbench · MODELO_CERO | Validación del rig y retargeting |

## Galería del desarrollo

Las imágenes muestran hitos reales de trabajo y prototipos. Se conserva la composición original de las capturas que se enviaron; únicamente se difuminó el rostro donde aparece una persona. No representan certificación de estabilidad ni rendimiento final.

<table>
<tr>
<td width="50%">
<img src="assets/screenshots/01-phase3-depth-engine.webp" alt="Prueba inicial de profundidad" width="100%">
<p><strong>Fase 3 · Motor de profundidad</strong><br>Primeras pruebas de captura y visualización.</p>
</td>
<td width="50%">
<img src="assets/screenshots/02-phase4-avatar-depth-view.webp" alt="Vista del avatar y mapa de profundidad" width="100%">
<p><strong>Fase 4 · Avatar y profundidad</strong><br>Integración visual de avatar y mapa de profundidad.</p>
</td>
</tr>
<tr>
<td width="50%">
<img src="assets/screenshots/03-phase43-live-avatar.webp" alt="Prueba de movimiento del avatar en vivo" width="100%">
<p><strong>Fase 4.3 · Avatar en vivo</strong><br>Prueba de seguimiento y transferencia de movimiento.</p>
</td>
<td width="50%">
<img src="assets/screenshots/04-modelocero-blockbench-rig.webp" alt="Rig de MODELO_CERO en Blockbench" width="100%">
<p><strong>MODELO_CERO · Rig de referencia</strong><br>Jerarquía de huesos y estructura del modelo.</p>
</td>
</tr>
</table>

## Organización y distribución

<p align="center">
  <img src="assets/diagrams/repositorios-publico-privado.svg" alt="Separación entre repositorio público de presentación y repositorio privado de desarrollo" width="100%">
</p>

Este repositorio es el **escaparate público** del producto. Presenta su visión, tecnologías generales, imágenes y novedades. El código fuente, los modelos internos, los scripts, los APK y los instaladores se mantienen en un repositorio privado con acceso restringido.

## Identidad Minecraft

El escaparate representa el avatar de referencia como un Steve clásico, cúbico y sin skin, construido visualmente como holograma. El diseño enfatiza la geometría por bloques que corresponde al destino del proyecto, en lugar de usar modelos humanos realistas.

## Estado de desarrollo

La versión de escritorio Fase 4.5 incorpora una cuadrícula para 1, 2 o 3 fuentes, enumeración de cámaras de Windows y un puente USB Android. Las verificaciones locales del protocolo ELDC/1 (un flujo y dos flujos simulados) y del rig MODELO_CERO han pasado.

Quedan pendientes la prueba de la webcam dentro de la aplicación en el equipo objetivo, la transmisión con dispositivos Android físicos, el funcionamiento simultáneo prolongado y el desarrollo de una futura solución de reconstrucción espacial multicámara.

Consulta [NOVEDADES](NOVEDADES.md) para conocer los avances públicos.

---

<p align="center">
  <strong>EL Depth Camera / EL Depth Studio</strong><br>
  <sub>Un proyecto de investigación y desarrollo de Entertainment LAND · © 2026</sub>
</p>
