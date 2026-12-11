# Montaña Rusa AR (WebXR + Three.js)

## **Autor**: Yenedey Morán Delgado
<img width="1080" height="1552" alt="ejemplo" src="https://github.com/user-attachments/assets/b6b6acac-7677-4586-93b8-a17d8ef5899e" />



Aplicación de Realidad Aumentada desarrollada con **WebXR** y **Three.js (r126)** a partir del ejemplo avanzado de detección de superficies (`hit-test`) visto en clase. Permite diseñar y probar una montaña rusa a escala sobre cualquier superficie real (una mesa o el suelo) colocando pilares de forma interactiva.

* **CodeSandbox:** [`enlace`](https://codesandbox.io/p/sandbox/psycvf?file=%2Findex.html%3A24%2C22)
---

## Funcionalidades implementadas

* **Detección de superficies (`hit-test`) y previsualización en tiempo real:** Al escanear el entorno, aparece un anillo sobre la superficie detectada acompañado de un pilar semitransparente que muestra exactamente la altura que tendrá el siguiente soporte antes de colocarlo.
* **Construcción dinámica de la vía:** Al tocar la pantalla se colocan pilares en el espacio real. A partir de **3 pilares**, el sistema genera automáticamente un circuito cerrado y suave mediante `THREE.CatmullRomCurve3`, compuesto por doble raíl metálico (`TubeGeometry`) y traviesas orientadas a lo largo de la curva.
* **Tren articulado de 3 vagones:** Una vez abierto el circuito, un tren de tres vagones recorre la pista de forma continua manteniendo la separación y orientación entre ellos.
* **Física básica y peralte en curvas:**
  * La velocidad del tren varía según la pendiente de la vía (frena al subir cuestas y acelera en las bajadas por gravedad).
  * Los raíles, las traviesas y los vagones calculan el peralte (*banking*) de forma dinámica en función del giro de la tangente en cada punto de la curva.
* **Interfaz superpuesta en AR (`dom-overlay`):** Barra superior de estado (pilares colocados y velocidad actual en m/s) y controles táctiles en la parte inferior protegidos con `beforexrselect` para evitar colocar pilares accidentalmente al pulsar un botón.

---

## Controles y modo de uso

1. Abre el enlace directo `*.csb.app` en un dispositivo compatible y pulsa **START AR**.
2. Apunta a una mesa o al suelo con buena iluminación y mueve el dispositivo suavemente unos segundos hasta que aparezca el anillo cian.
3. Toca la pantalla en **3 o más puntos** para construir el recorrido. En cuanto coloques el tercer pilar, se crearán los raíles y el tren comenzará a moverse.

| Control / Acción | Función |
| :--- | :--- |
| **Tocar la pantalla** | Coloca un nuevo pilar en la posición actual del anillo (`target`). |
| **Auto** | Alterna automáticamente entre distintas alturas (`0.18 m` a `0.64 m`) para generar subidas y bajadas sin cambiar de modo. |
| **Bajo** | Fija la altura del siguiente pilar en `0.18 m`. |
| **Alto** | Fija la altura del siguiente pilar en `0.58 m`. |
| **Turbo** | Activa o desactiva un multiplicador de velocidad (`x1.75`) para el tren. |
| **Deshacer** | Elimina el último pilar colocado y recalcula la vía al instante. |
| **Borrar** | Reinicia por completo los pilares, la vía y el tren. |
| **Salir** | Finaliza la sesión de Realidad Aumentada. |


---

## Estructura técnica del proyecto

Todo el proyecto está contenido en un único archivo `index.html` (plantilla *Static / HTML + CSS* de CodeSandbox) utilizando Three.js r126 y `ARButton.js`.

* `initConfiguration()` y `initScene()`: Inicializan la escena, cámara, luces (`HemisphereLight` y `DirectionalLight`), `WebGLRenderer` con soporte XR y el botón `ARButton` con `hit-test` y `dom-overlay`.
* `addTargetObject()` y `initializeHitTestSource()`: Configuran el puntero sobre la superficie real y la sesión de *hit-testing* sincronizada con el espacio de referencia de Three.js.
* `addInteraction()`: Captura el evento `select` del controlador XR para registrar nuevos pilares en las coordenadas del `target`.
* `calcularFrame()`: Calcula el sistema de ejes locales `(X, Y, Z)` y el ángulo de peralte en cualquier punto `u` de la curva.
* `actualizarVia()`: Reconstruye los pilares, la spline cerrada (`CatmullRomCurve3`), las traviesas y los dos raíles paralelos.
* `moverTren(dt)`: Actualiza la aceleración según la pendiente vertical de la tangente y posiciona los 3 vagones en cada fotograma.
