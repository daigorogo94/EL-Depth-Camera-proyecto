# EL Depth Studio

**Sistema de captura de movimiento para animación de avatares 3D.**

EL Depth Studio es un proyecto en desarrollo que busca convertir cámaras convencionales y dispositivos Android en una estación accesible de captura de movimiento para animar avatares 3D.

## Evolución del proyecto

Las siguientes imágenes muestran hitos visuales del desarrollo. Son capturas de trabajo y vistas de prototipo; no representan una certificación de rendimiento final.

![Motor de profundidad y vista de captura — etapa inicial](assets/screenshots/01-phase3-depth-engine.webp)

*Fase 3 — Pruebas iniciales del motor de profundidad y captura. La identidad del usuario de la demostración está difuminada.*

![Vista de avatar y profundidad — fase 4](assets/screenshots/02-phase4-avatar-depth-view.webp)

*Fase 4 — Evolución de la visualización de profundidad y del avatar durante las pruebas. La identidad del usuario está difuminada.*

## Componentes

- **EL Depth Studio para Windows:** entorno de captura, visualización y retargeting de movimiento hacia un avatar 3D.
- **EL Depth Camera para Android:** aplicación complementaria para utilizar teléfonos y tablets como cámaras auxiliares.
- **Sistema de marcadores:** herramientas de referencia visual ArUco para pruebas y seguimiento experimental.
- **Avatar MODELO_CERO:** modelo de referencia para validar la jerarquía del rig y la transferencia de movimiento.

## Funciones en desarrollo

- Captura con webcam USB conectada al PC.
- Distribución visual de una, dos o tres fuentes de cámara.
- Conexión de dispositivos Android por USB mediante ADB.
- Vista previa individual y estado de conexión por cámara.
- Seguimiento corporal y pruebas con marcadores.
- Animación de avatares 3D.

## Estado actual

EL Depth Studio se encuentra en etapa de desarrollo y validación. La conexión física simultánea de todas las cámaras, la estabilidad prolongada y la reconstrucción geométrica 3D multicámara todavía requieren pruebas y evolución.

La versión de desarrollo contempla una cámara principal conectada al PC y hasta dos cámaras Android auxiliares. La presencia de cámaras auxiliares no significa, por sí sola, que exista triangulación o fusión 3D entre sus imágenes.

## Código y distribución

EL Depth Studio es un producto comercial en desarrollo. **Este repositorio no distribuye el código fuente, instaladores, APK ni compilaciones descargables.** El desarrollo y la compilación se administran en un repositorio privado separado.

## Novedades y consultas

Consulta [NOVEDADES.md](NOVEDADES.md) para conocer el estado público del proyecto. Para demostraciones, licencias o disponibilidad comercial, utiliza el canal de contacto oficial del titular.

---

© 2026 EL Depth Studio. Todos los derechos reservados.
