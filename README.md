# Entregable ml5.js & p5.js

Colección interactiva de ejercicios de Visión Artificial y Machine Learning en el navegador utilizando **ml5.js v1** y **p5.js**. Incluye un menú principal unificado para navegar entre los cuatro módulos en tiempo real mediante cámara web.

## Ejercicios incluidos

| # | Módulo | Modelo | Descripción |
| :---: | :--- | :---: | :--- |
| **01** | **Seguimiento de manos** | `HandPose` | Detección y seguimiento en tiempo real de puntos clave de las manos mediante cámara web. |
| **02** | **Selector de partes faciales** | `FaceMesh` | Detección del rostro con un menú desplegable para resaltar y sombrear individualmente los **ojos**, la **nariz**, la **boca** o todas las zonas a la vez. |
| **03** | **Filtro de lentes** | `FaceMesh` | Colocación automática de lentes circulares sobre los ojos, escalables según la distancia a la cámara, con botones para activar o desactivar el filtro. |
| **04** | **Línea entre índices y captura** | `HandPose` | Detecta cuando ambas manos muestran únicamente el dedo índice, traza una línea recta midiendo la distancia en píxeles y guarda automáticamente una captura en PNG tras mantener el gesto por 1 segundo. |
## Tecnologías utilizadas

* **HTML & CSS** — Interfaz oscura responsiva con diseño unificado.
* **JavaScript** — Lógica de detección, geometría y control de eventos.
* **[p5.js]** — Captura de video y renderizado en canvas.
* **[ml5.js]** — Modelos preentrenados `FaceMesh` y `HandPose` (basados en MediaPipe).

## Cómo ejecutarlo

1. Abre la carpeta del proyecto en **Visual Studio Code**.
2. Haz clic derecho sobre `index.html` y selecciona **Open with Live Server**.
3. Concede permisos de cámara cuando el navegador los solicite.

## Notas de uso

* Se recomienda buena iluminación para mejorar la precisión de `FaceMesh` y `HandPose`.
* En el **Ejercicio 04**, las fotos se descargan automáticamente en tu carpeta de Descargas en formato `.png` (incluye un tiempo de espera de 3 segundos entre capturas y un botón para pausar la autocaptura).