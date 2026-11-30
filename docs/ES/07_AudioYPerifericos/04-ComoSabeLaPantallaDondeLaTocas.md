---
title: "¿Cómo sabe la pantalla táctil del móvil en qué punto la estás tocando?"
section: "07_AudioYPerifericos"
language: "es"
status: "published"
order: 4
depth: "intermediate"
summary: "Bajo el cristal del móvil hay una rejilla de electrodos transparentes en filas y columnas. Cada cruce forma un condensador diminuto. El controlador envía una señal por cada fila y mide cuánta carga llega a cada columna. Un dedo cercano desvía parte del campo eléctrico hacia tu cuerpo y la carga que llega a ese cruce baja. Comparando varios cruces vecinos, el controlador calcula el punto con una precisión mucho más fina que la separación entre electrodos, unos 4 mm."
prerequisites:
  - "Qué es un condensador: dos conductores separados por un aislante que guardan carga"
  - "Qué es la relación señal-ruido (repasada en el artículo 00·02)"
translation: "../../EN/07_AudioAndPeripherals/04-HowATouchscreenKnowsWhereYouTouch.md"
---

# ¿Cómo sabe la pantalla táctil del móvil en qué punto la estás tocando?

## Pregunta y encuadre

Apoyas el dedo sobre un cristal de casi un milímetro de grosor. No aprietas ningún botón ni deformas nada. Aun así, el móvil sabe qué tecla del teclado has pulsado, aunque mida apenas unos milímetros. ¿Qué detecta exactamente y cómo convierte eso en un punto?

Este artículo explica la pantalla táctil capacitiva proyectada, la que usan hoy casi todos los móviles. Cubre la rejilla de electrodos, qué cambia cuando se acerca un dedo, cómo se mide ese cambio y cómo se calcula la posición. Termina con los casos en que falla: guantes, agua, cargadores ruidosos.

- **Profundidad:** intermedia. Hay una fórmula sencilla y algunos cálculos propios con números redondos.
- **Conocimientos previos:** saber qué es un condensador y qué significa relación señal-ruido. El artículo [¿Qué decide cuántos bits por segundo caben en una señal de radio?](../00_Fundamentos/02-QueDecideLaVelocidadDeUnEnlaceDeRadio.md) explica la segunda idea. El artículo [¿Cómo convierte el micrófono del móvil el sonido en números?](02-ComoConvierteElMicrofonoElSonidoEnNumeros.md) usa también un condensador como sensor y ayuda, pero no es imprescindible.
- **Fuera de alcance:** las pantallas resistivas antiguas, los lápices activos con electrónica propia, la detección de presión, los lectores de huellas bajo la pantalla y la comparación entre modelos comerciales.

## Respuesta corta

La pantalla es una rejilla de condensadores transparentes. Tu dedo, conectado eléctricamente a tu cuerpo, roba una fracción de picofaradio a los cruces que tiene debajo, y el controlador localiza el punto exacto comparando cuánto ha perdido cada cruce vecino.

### Resumen de 60 segundos

Bajo el cristal hay dos capas de pistas transparentes de óxido de indio y estaño (ITO). Unas van en filas y otras en columnas. Donde se cruzan, forman un pequeño condensador.

El controlador excita las filas con una señal alterna de unos pocos voltios, a cientos de kilohercios. Por las columnas mide cuánta carga llega a cada cruce.

Cuando acercas el dedo, parte del campo eléctrico que iba de la fila a la columna termina en tu piel. Tu cuerpo lo lleva a tierra. Al cruce llega menos carga. El cambio es diminuto: a menudo no pasa de 0,2 pF.

El dedo cubre varios cruces a la vez. Cada uno pierde más o menos según lo cerca que esté del centro del dedo. Con una media ponderada de esas pérdidas, el controlador calcula la posición con una resolución muy inferior a la separación entre electrodos, que ronda los 4 mm.

Como cada cruce se mide por separado, la pantalla distingue diez dedos a la vez sin confundirlos.

## Modelo mental

Imagina un campo de riego en cuadrícula. Por cada fila corre una tubería con aspersores. Junto a cada aspersor hay un cubo, y todos los cubos de una misma columna vacían en el mismo canal. El encargado abre una tubería cada vez y mide cuánta agua llega a cada canal. Así sabe cuánta agua recibe cada cubo.

Si pones la mano sobre un cruce, interceptas parte del chorro. El cubo de ese cruce recibe menos agua. Los cubos vecinos, que la mano solo roza, reciben algo menos. Comparando los cubos, el encargado sabe dónde está la mano con más precisión que la separación entre aspersores.

**Dónde se rompe la analogía.** No viaja ninguna sustancia de la fila a la columna. Lo que las une es un campo eléctrico, y lo que se mide es carga. El dedo tampoco «bloquea» el campo como una mano bloquea el agua: lo atrae y lo desvía hacia tierra a través de tu cuerpo. Por eso importa lo bien conectado a tierra que estés. Una mano de plástico no interceptaría nada. Un dedo que no estuviera unido a un cuerpo robaría mucha menos señal.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

En cada barrido, que se repite unas cien veces por segundo, el controlador hace esto:

1. **Excita una fila.** Aplica una señal alterna a un electrodo de fila (transmisor, TX). Algunos controladores excitan varias filas a la vez con fases distintas y luego separan las contribuciones por cálculo. Así ganan señal sin alargar el barrido.
2. **Mide todas las columnas.** Cada electrodo de columna (receptor, RX) tiene su propio canal de medida. Integra la carga que le llega a través del cruce con la fila activa.
3. **Repite para todas las filas.** Al final tiene un mapa con un número por cruce.
4. **Resta la línea base.** Compara cada número con el valor que tenía ese cruce sin nada encima. Esa línea base se actualiza despacio para seguir la temperatura y el envejecimiento.
5. **Busca zonas con caída.** Un grupo de cruces vecinos que superan un umbral es un posible dedo.
6. **Calcula el centro de cada zona.** Usa una media ponderada de las caídas de los cruces del grupo.
7. **Sigue cada dedo en el tiempo.** Asocia cada punto con el del barrido anterior y envía las coordenadas al sistema operativo.

### 2. Qué hace cada componente

**El cristal de cubierta.** Es lo que tocas. En móviles mide típicamente 0,55, 0,75 o 1,1 mm. El campo eléctrico tiene que atravesarlo para llegar al dedo. Cuanto más fino es el cristal y mayor su constante dieléctrica, más señal recibe el controlador. Un plástico como el PMMA tendría que ser la mitad de grueso que el vidrio para rendir igual.

**Los electrodos de ITO.** El óxido de indio y estaño conduce la electricidad y es casi transparente. Se deposita en forma de rombos encadenados: los rombos de una fila se unen por sus puntas y los de las columnas ocupan los huecos. Los rombos miden de 4 a 8 mm. Esa forma maximiza el borde entre fila y columna, que es donde el dedo puede desviar el campo. En los bordes de la pantalla, pistas metálicas finas llevan las señales al controlador.

**El cruce como condensador.** La fila y la columna están separadas por un aislante. La carga que pasa de una a otra depende de su capacidad mutua. Por eso esta técnica se llama de capacidad mutua.

**El dedo y el cuerpo.** Aquí está el núcleo del mecanismo. El dedo hace dos cosas a la vez. Por un lado, actúa como un tercer conductor que podría acoplar algo más la fila con la columna. Por otro, abre un camino hacia tierra: del electrodo al dedo a través del cristal, del dedo al resto del cuerpo y del cuerpo a tierra. Ese camino se lleva parte de la carga que iba a llegar a la columna. En un dedo real gana el segundo efecto. El resultado neto es que la capacidad medida en el cruce **baja**.

La nota de aplicación AN2934 de Microchip lo modela con tres condensadores en serie: dedo-electrodo (Ct), cuerpo (Ch, de 100 a 200 pF en un adulto) y cuerpo-tierra (Cg). En serie manda el más pequeño. En un aparato pequeño con batería, Cg puede bajar hasta 1 pF.

**El controlador.** Es un chip de señal mixta. Genera la excitación de las filas, tiene un canal de medida por columna, convierte la carga en números y ejecuta el firmware que filtra el ruido y calcula las posiciones.

### 3. Parámetros que importan

| Parámetro | Valor típico | Contexto y fuente |
|---|---|---|
| Cambio que produce un dedo | a menudo ≤ 0,2 pF | Señal completa de un toque. Klein, Cypress, 2013 |
| Resolución de medida buscada | 2 fF (0,002 pF) | Una centésima parte de esa señal. Klein, 2013 |
| Tensión de excitación | 2-3 V habituales; hasta 10 V con elevador | Pasar de unos 2,7 V a 10 V multiplica por cuatro la relación señal-ruido. Klein, 2013 |
| Frecuencia de excitación | cientos de kHz; 350 kHz en un ejemplo | Límite del controlador en el ejemplo de Infineon AN200156 |
| Separación entre electrodos | unos 4-5 mm; 4,3 mm por defecto | Rombos de 4-8 mm (Barrett y Omote); valor por defecto de AN200156 |
| Grosor del cristal | 0,55 / 0,75 / 1,1 mm | Móviles. Barrett y Omote |
| Acoplamiento del dedo a tierra | 1-3 pF | Klein, 2013 |
| Relación señal-ruido objetivo | ≥ 10 (pico a pico) | Recomendación de ajuste de AN200156 |
| Intervalo entre barridos | 9 ms por defecto | Unos 111 Hz, cálculo propio sobre el valor de AN200156 |

Un cálculo propio da idea de la carga en juego. Con 0,2 pF y 2,5 V, la carga que el dedo desvía es Q = C × V = 0,2 pF × 2,5 V = 0,5 pC, es decir, 500 femtoculombios. Es del orden de tres millones de electrones por ciclo.

Otro cálculo propio, con números redondos: una pantalla de 70 × 150 mm con electrodos cada 4,3 mm tiene unas 16 columnas y unas 35 filas. En capacidad mutua eso son 16 × 35 = 560 cruces medidos en cada barrido.

**El cálculo de la posición.** Supón que un dedo cae entre tres columnas separadas 4,3 mm. Las caídas medidas son 40, 100 y 60 unidades. El centroide, en unidades de separación, es:

```text
x = (−1 × 40 + 0 × 100 + 1 × 60) / (40 + 100 + 60) = 20 / 200 = +0,1
```

El dedo está a 0,1 × 4,3 mm ≈ 0,43 mm a la derecha de la columna central. El ejemplo es ilustrativo. Los controladores reales usan ventanas de 3 × 3 o 5 × 5 cruces y correcciones adicionales en los bordes.

### 4. Diagrama o flujo

```text
          col 1      col 2      col 3        (RX: miden carga)
            │          │          │
fila 1 ─────┼──────────┼──────────┼─────     (TX: excitada)
            │          │          │
fila 2 ─────┼─────────[X]─────────┼─────     [X] = cruce bajo el dedo:
            │          │          │                 llega menos carga
fila 3 ─────┼──────────┼──────────┼─────

Dedo cerca de [X]:

  TX (fila 2) ──campo──► RX (col 2)        sin dedo: carga completa
        │
        └──► dedo ──► cuerpo ──► tierra     con dedo: parte de la carga
                                             se desvía; RX mide menos

Mapa de caídas ──► umbral ──► grupos ──► centroide ──► seguimiento ──► (x, y)
```

## Límites, excepciones y casos reales

**Autocapacidad y dedos fantasma.** Existe otra técnica: medir cada electrodo entero respecto a tierra, sin cruces. Se llama autocapacidad y aquí el dedo **aumenta** la capacidad medida. Es más sensible y solo necesita filas + columnas lecturas en vez de filas × columnas. Su problema es que no sabe qué fila va con qué columna. Dos dedos en (1, 1) y (3, 3) activan las filas 1 y 3 y las columnas 1 y 3. Son cuatro candidatos posibles: los dos reales y dos fantasmas en (1, 3) y (3, 1). Por eso la autocapacidad sola no sirve para la multitáctil completa. Los controladores actuales la combinan con la mutua para tareas concretas: detectar un dedo con poco consumo, rechazar agua, funcionar con guantes o detectar un dedo que flota sobre la pantalla.

**El móvil sobre la mesa.** El camino a tierra pasa por tu cuerpo, y el móvil también tiene que estar «referido» a algo. Si sostienes el móvil, tu mano lo une a ti. Si está sobre una mesa de madera y lo tocas con un dedo, el aparato queda casi flotando. Con los valores del ejemplo de Microchip, Ct = 1 pF, Ch = 100 pF y Cg = 100 pF dan una capacidad en serie de 0,98 pF. Si Cg baja a 2 pF, el total cae a 0,66 pF: la señal del toque se reduce un 33 %.

**Cargadores ruidosos.** Un cargador barato puede inyectar ruido de modo común en el móvil. Los mejores se quedan en 1-3 V; los malos llegan a 40 V de pico. Cuando tocas la pantalla, ese ruido entra por tu dedo en la misma banda que usa el controlador, entre 100 y 500 kHz. El síntoma son toques fantasma o un cursor que salta. Los controladores responden con filtros y cambiando de frecuencia de excitación hacia una zona tranquila del espectro.

**El ruido de la propia pantalla.** Los electrodos táctiles están a unas décimas de milímetro de la pantalla, que maneja señales de 10-20 V. Ese ruido llega casi igual a todas las columnas a la vez, así que se puede restar comparando columnas. También se puede sincronizar el barrido táctil con los momentos tranquilos del refresco de la pantalla.

**Agua.** Una gota aislada no tiene camino hacia tierra. Su efecto sobre los cruces no es el de un dedo y puede confundir la medida mutua. Combinar la medida mutua con la de autocapacidad permite reconocerla y descartarla en buena parte. Bajo un chorro de agua o con la pantalla sumergida, el sistema deja de ser fiable.

**Guantes.** Un guante grueso aleja el dedo del cristal. El condensador dedo-electrodo se hace pequeño y, en serie, manda el más pequeño. Algunos controladores tienen un modo con más ganancia para guantes, probado con espesores de 1 y 4 mm. Los guantes «táctiles» llevan hilo conductor en la yema.

**No mide presión.** Apretar más aplasta un poco la yema y aumenta el área de contacto, lo que cambia algo la señal. Pero la técnica no mide fuerza.

## Consecuencias prácticas

- **Los lápices pasivos necesitan punta gruesa y conductora.** Tienen que imitar a un dedo: superficie suficiente sobre varios cruces y conexión eléctrica con tu mano. Una punta fina de plástico no hace nada.
- **Los protectores de pantalla tienen un coste.** Añaden grosor entre el dedo y los electrodos. Un protector fino de vidrio apenas se nota. Uno grueso o de material con poca constante dieléctrica reduce la señal.
- **Un toque fantasma mientras cargas suele ser el cargador.** Es ruido de modo común que entra por tu dedo, no una avería de la pantalla.
- **La precisión es mejor en el centro que en los bordes.** En el borde faltan cruces a un lado para calcular el centroide.
- **Para el diseñador, todo es relación señal-ruido.** Cristal más fino, más tensión de excitación, sincronizar con la pantalla y elegir bien la frecuencia: cada decisión gana o pierde margen sobre una señal de décimas de picofaradio.

## Preguntas frecuentes

### ¿Es lo mismo que una pantalla resistiva?

No. Una pantalla resistiva tiene dos láminas conductoras separadas por un hueco. Al apretar, se tocan y se mide dónde. Necesita presión, funciona con cualquier objeto y su lámina superior es plástica. La capacitiva no necesita presión, va bajo un cristal rígido y solo responde a objetos conductores unidos a algo con capacidad hacia tierra.

### ¿Por qué no funciona con la uña?

La uña es queratina, un aislante. No ofrece camino hacia tierra. Si la tocas de lado, el dedo queda cerca del cristal y a veces sí responde.

### ¿Cómo distingue la pantalla la mejilla del dedo durante una llamada?

Una zona muy grande de cruces activados a la vez no tiene forma de dedo. El firmware la reconoce como mejilla o como móvil en el bolsillo y la ignora. Además, el móvil suele apagar la pantalla con el sensor de proximidad durante las llamadas.

### Si los electrodos están cada 4 mm, ¿cómo puedo pulsar una tecla más pequeña?

Porque el dedo nunca activa un solo cruce. La forma de la caída sobre varios cruces vecinos permite interpolar la posición con una resolución muy inferior a la separación entre electrodos. Lo que limita la precisión práctica es más bien el tamaño del dedo y la parte de la pantalla que tapa.

## Fuentes

- G. L. Barrett and R. Omote. "Projected Capacitive Touch Screens". *Information Display*, Society for Information Display. Copia distribuida por Future Electronics. <https://media.futureelectronics.com/semiconductors/lcd-display-solutions/touch-screens/ProjectedCapacitiveTechnology.pdf>
- Microchip Technology. *AN2934: Capacitive Touch Sensor Design Guide*, sección 1.1 «Self-Capacitance Measurement». <https://onlinedocs.microchip.com/oxy/GUID-A8A0085D-58D1-4E41-A07D-B93BFDE11AFE-en-US-4/GUID-057D7429-BF1E-4084-A4BA-296ABD29CE00.html>
- Microchip Technology. *AN2934: Capacitive Touch Sensor Design Guide*, sección 2.1 «Mutual Capacitance Measurement». <https://onlinedocs.microchip.com/oxy/GUID-A8A0085D-58D1-4E41-A07D-B93BFDE11AFE-en-US-4/GUID-F186B556-F266-4585-830D-1CCE04045D0E.html>
- Infineon Technologies. *AN200156: CYAT6165X/8165X/8168X touchscreen controller, Tuning best practices*. Documento 002-00156, Rev. *J, abril de 2024. <https://www.mouser.com/pdfDocs/Infineon-AN200156_CYAT6165X_8165X_8168X_touchscreen_controller_tuning_best_practices-ApplicationNotes-v11_00-EN.pdf>
- H. W. Klein. "Noise Immunity of Touchscreen Devices". Cypress Semiconductor, white paper, febrero de 2013. <https://www.eenewseurope.com/download_whitepaper/25442>
- L. Du. "An Overview of Mobile Capacitive Touch Technologies Trends". arXiv:1612.08227, 2016. <https://arxiv.org/abs/1612.08227>
