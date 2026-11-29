# EL Depth Camera · EL Depth Studio

<p align="center">
  <img src="assets/branding/el-depth-studio-hero.svg" alt="EL Depth Studio — avatar cúbico tipo Steve en holograma" width="100%">
</p>

<p align="center">
  <strong>Captura. Visualiza. Anima.</strong><br>
  Proyecto experimental de captura de vídeo, profundidad y movimiento con destino a avatares cúbicos de Minecraft.
</p>

<p align="center">
  <a href="index.html">Página web del proyecto</a> ·
  <a href="NOVEDADES.md">Novedades</a> ·
  <a href="docs/ALCANCE-Y-ROADMAP.md">Alcance técnico y hoja de ruta</a>
</p>

---

## Visión del proyecto

**EL Depth Studio** es el entorno de escritorio para captura y seguimiento corporal. **EL Depth Camera** es su aplicación complementaria para utilizar teléfonos y tablets Android como fuentes de vídeo auxiliares.

El propósito es experimentar con cámaras convencionales, visualización de profundidad, referencias corporales y animación de un rig cúbico. La identidad visual utiliza un avatar tipo Steve sin skin como referencia clara del destino Minecraft.

> **Importante:** este repositorio es el escaparate público del proyecto. No contiene el código fuente, los modelos internos, los scripts, los APK ni los instaladores. Esos materiales se mantienen en un repositorio privado.

## Arquitectura de captura

<p align="center">
  <img src="assets/diagrams/arquitectura-captura-multicamara.svg" alt="Arquitectura de captura con cámara principal, cámaras Android auxiliares y salida visual cúbica" width="100%">
</p>

La configuración documentada utiliza una webcam conectada directamente al PC como cámara principal y hasta dos dispositivos Android conectados por USB mediante ADB Reverse. La aplicación organiza sus paneles de acuerdo con la cantidad de cámaras seleccionada y mantiene estados independientes para cada fuente.

**Límite técnico actual:** las cámaras Android son auxiliares en esta fase. La recepción de varios flujos y las pruebas con marcadores no equivalen a reconstrucción geométrica 3D. Todavía no se documentan calibración espacial, triangulación ni fusión geométrica multicámara.

## Componentes principales

| Componente | Tecnologías documentadas | Propósito |
|---|---|---|
| EL Depth Studio · Windows | Python, PySide6, OpenCV | Captura, visualización y seguimiento |
| EL Depth Camera · Android | Kotlin, CameraX | Captura de vídeo móvil |
| Transporte USB | ADB Reverse, protocolo ELDC/1 | Envío local de fotogramas al PC |
| Seguimiento experimental | MediaPipe, ArUco | Referencias corporales y marcadores |
| Avatar de referencia | Blockbench · MODELO_CERO | Validación del rig y retargeting |

## Estado de desarrollo

La versión de escritorio identificada como **Fase 4.5** incorpora una cuadrícula para 1, 2 o 3 fuentes, enumeración de cámaras de Windows y un puente USB Android.

La documentación del proyecto informa que las verificaciones locales del protocolo ELDC/1 con uno y dos flujos simulados han pasado, al igual que la validación del rig MODELO_CERO. Estas pruebas no sustituyen las pruebas con hardware físico.

### Pendiente de validar

- Prueba de la webcam dentro de la aplicación en el equipo objetivo.
- Transmisión desde dispositivos Android físicos.
- Funcionamiento simultáneo y prolongado de las fuentes.
- Medición de rendimiento, latencia y recuperación ante desconexiones.
- Integración completa con Minecraft y validación dentro del juego.

Consulta el documento de [alcance técnico y hoja de ruta](docs/ALCANCE-Y-ROADMAP.md) para ver los criterios de validación y los siguientes hitos.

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

## Identidad Minecraft

El banner y el diagrama de arquitectura representan el avatar de referencia como un personaje de geometría cúbica, tipo Steve, sin skin y construido visualmente como holograma. Esta identidad evita mostrar modelos humanos realistas en la presentación principal.

Las capturas del avance se mantienen separadas de las ilustraciones conceptuales: no se les añaden modelos 3D ni elementos decorativos.

## Organización y distribución

<p align="center">
  <img src="assets/diagrams/repositorios-publico-privado.svg" alt="Separación entre repositorio público de presentación y repositorio privado de desarrollo" width="100%">
</p>

Este repositorio público presenta la visión, tecnologías generales, capturas, diagramas, página web y novedades. El código fuente, los modelos internos, los scripts, los APK y los instaladores se mantienen en un repositorio privado con acceso restringido.

## Publicar la página web

El archivo index.html contiene un escaparate adaptable a escritorio y móvil. Para publicarlo con GitHub Pages:

1. Abrir **Settings** del repositorio.
2. Entrar en **Pages**.
3. En **Build and deployment**, seleccionar **Deploy from a branch**.
4. Elegir la rama main y la carpeta / (root).
5. Guardar y comprobar la URL que GitHub Pages muestre en esa sección.

La página web es una presentación del proyecto; no es el instalador ni la aplicación de escritorio.

---

<p align="center">
  <strong>EL Depth Camera / EL Depth Studio</strong><br>
  <sub>Un proyecto de investigación y desarrollo de Entertainment LAND · © 2026</sub>
</p>
