# EL Depth Camera / EL Depth Studio
## Alcance técnico y hoja de ruta pública

> Este documento describe el estado del escaparate público. No sustituye al repositorio privado ni certifica funciones que aún no han sido probadas con hardware real.

## 1. Objetivo

EL Depth Studio es el entorno de escritorio previsto para experimentar con captura y seguimiento corporal. EL Depth Camera es la aplicación complementaria para utilizar teléfonos y tablets Android como fuentes de vídeo auxiliares.

El objetivo de producto es explorar un flujo que permita capturar vídeo y datos de seguimiento, trabajar con un rig cúbico de referencia y preparar futuras integraciones con Minecraft. El avatar Steve sin skin se utiliza como referencia gráfica del destino del proyecto.

## 2. Arquitectura documentada

| Componente | Tecnologías indicadas | Responsabilidad |
|---|---|---|
| Aplicación de escritorio Windows | Python, PySide6, OpenCV | Captura, visualización y seguimiento |
| Aplicación complementaria Android | Kotlin, CameraX | Captura de vídeo móvil |
| Transporte USB | ADB Reverse, protocolo ELDC/1 | Envío local de fotogramas al PC |
| Seguimiento experimental | MediaPipe, ArUco | Referencias corporales y marcadores |
| Avatar de referencia | Blockbench, MODELO_CERO | Validación del rig y retargeting |

La configuración prevista es una webcam conectada al PC como cámara principal y hasta dos dispositivos Android como fuentes auxiliares. La aplicación de escritorio organiza entre uno y tres paneles según la selección de fuentes.

## 3. Estado documentado

La versión de escritorio identificada como Fase 4.5 incorpora:

- Cuadrícula de interfaz para una, dos o tres fuentes.
- Enumeración de cámaras de Windows.
- Puente para recibir fotogramas Android mediante USB.
- Protocolo de transporte identificado como ELDC/1.
- Rig de referencia MODELO_CERO.

La documentación del repositorio informa que las verificaciones locales del protocolo ELDC/1 con uno y dos flujos simulados han pasado, al igual que la validación del rig MODELO_CERO. Estas pruebas locales no equivalen a una validación completa con cámaras físicas.

## 4. Pruebas pendientes

Los siguientes puntos siguen expresamente pendientes según el estado publicado:

1. Probar la webcam dentro de la aplicación en el equipo objetivo.
2. Verificar la transmisión desde dispositivos Android físicos.
3. Comprobar el funcionamiento simultáneo y sostenido de las fuentes.
4. Medir rendimiento, latencia, estabilidad y recuperación ante desconexiones.
5. Completar la integración con Minecraft y probar el movimiento dentro del juego.

## 5. Límites conocidos

- Tener varias fuentes de vídeo no implica reconstrucción geométrica 3D.
- En esta fase no se documenta calibración espacial multicámara.
- No se documentan triangulación ni fusión geométrica 3D.
- Las cámaras Android son auxiliares; no se presentan como sensores de profundidad calibrados.
- La integración final con plugins, mods o datapacks permanece como objetivo futuro.
- El repositorio público no contiene el código fuente, modelos internos, APK, instaladores ni compilaciones.

## 6. Hoja de ruta propuesta

La hoja de ruta separa los hitos ya descritos en el repositorio de las tareas necesarias para completar el producto.

### Hito A · Validación de captura física
- Verificar webcam principal en el equipo objetivo.
- Conectar y probar cada dispositivo Android físico.
- Registrar resultados de latencia, FPS, resolución y estabilidad.
- Probar desconexión, reconexión y errores de transporte.

### Hito B · Seguimiento y retargeting
- Definir el mapeo entre puntos de seguimiento y huesos del rig.
- Probar orientación, escala, límites articulares y suavizado.
- Documentar los movimientos que se reconocen de forma fiable.
- Verificar sincronización temporal y comportamiento ante pérdida de seguimiento.

### Hito C · Integración Minecraft
- Definir una interfaz de salida estable y versionada.
- Elegir el mecanismo de integración (plugin, mod o puente externo).
- Validar el mapeo hacia un modelo cúbico dentro de un entorno Minecraft de prueba.
- Probar rendimiento y compatibilidad antes de anunciar soporte para una versión concreta.

### Hito D · Beta distribuible
- Preparar compilaciones reproducibles para Windows y Android.
- Añadir instrucciones de instalación, permisos y solución de problemas.
- Publicar notas de versión y limitaciones conocidas.
- Distribuir solo artefactos que hayan superado las pruebas documentadas.

## 7. Criterios mínimos para anunciar una versión funcional

Una versión no debe anunciarse como beta pública hasta que:

- La webcam y los dispositivos Android previstos funcionen físicamente en el equipo de referencia.
- La captura simultánea haya superado una prueba prolongada registrada.
- El seguimiento y el retargeting estén demostrados con el rig publicado.
- La salida se haya probado dentro de Minecraft mediante una integración identificable.
- Existan instrucciones de instalación, versión, requisitos y limitaciones.
- Los archivos distribuidos correspondan a una compilación reproducible.

## 8. Privacidad y material visual

Las capturas de la galería muestran hitos de trabajo. Se conserva su composición original; donde aparece una persona, se difumina únicamente su rostro. Las imágenes ilustrativas de banners y diagramas no deben confundirse con capturas de ejecución ni con pruebas de rendimiento.

## 9. Estructura de distribución

Este repositorio es un escaparate público. El repositorio privado del titular contiene el entorno de desarrollo y los artefactos que no forman parte de esta presentación. No se deben inferir rutas privadas ni disponibilidad de descargas a partir de esta página.

## 10. Publicación de esta página web

El archivo index.html permite publicar este escaparate mediante GitHub Pages:

1. Abrir Settings del repositorio en GitHub.
2. Entrar en Pages.
3. En Build and deployment, seleccionar Deploy from a branch.
4. Elegir la rama main y la carpeta / (root).
5. Guardar y esperar a que GitHub Pages publique la página.

La publicación web no convierte el escaparate en el instalador ni en la aplicación de escritorio.
