---
title: "¿Cómo mide el móvil por UWB la distancia a otro aparato con precisión de centímetros?"
section: "05_Geolocalizacion"
language: "es"
status: "published"
order: 6
depth: "intermediate"
summary: "Con UWB, el móvil no adivina la distancia por la fuerza de la señal: cronometra cuánto tarda un pulso de radio en ir y volver. La luz recorre 30 cm en un nanosegundo, así que hace falta medir tiempos con un error de decenas de picosegundos. Lo consiguen tres cosas: una señal de unos 500 MHz de ancho, un intercambio de mensajes que anula el desfase de los relojes y una secuencia cifrada que impide falsear la llegada."
prerequisites:
  - "Cómo calcula el GPS una posición a partir del tiempo de viaje de la señal (artículo 05·01)"
  - "Por qué la señal cambia en pocos centímetros: caminos múltiples (artículo 00·03)"
  - "Cómo marca el ritmo un cristal de cuarzo y qué son las ppm (artículo 00·07)"
translation: "../../EN/05_Positioning/06-HowAPhoneMeasuresDistanceWithUWB.md"
---

# ¿Cómo mide el móvil por UWB la distancia a otro aparato con precisión de centímetros?

## Pregunta y encuadre

Algunos móviles te dicen que tu llavero está «a 1,2 m, a tu izquierda». Otros abren el coche cuando te acercas y no cuando pasas por la acera de enfrente. Detrás de esas funciones suele estar la banda ultraancha (UWB, *Ultra Wide Band*). La pregunta es cómo mide el móvil esa distancia con un error de pocos centímetros, cuando el Bluetooth solo puede estimarla a grandes rasgos.

El artículo explica la medida de distancia de UWB tal como la define el estándar IEEE 802.15.4z. Cubre el tiempo de vuelo, el intercambio de mensajes de ida y vuelta, el problema de los relojes y la dirección de llegada. No cubre cómo una red de búsqueda localiza objetos perdidos ni cómo se configuran las aplicaciones. Tampoco describe cómo atacar estos sistemas: la frontera está en la [guía de estilo](../../../guides/StyleGuide.md).

Conviene haber leído cómo el GPS convierte tiempos de viaje en distancias ([artículo 05·01](01-ComoCalculaElGPSTuPosicion.md)). También ayudan el artículo sobre los caminos múltiples de la señal ([artículo 00·03](../00_Fundamentos/03-PorQueLaCoberturaCambiaEnPocosCentimetros.md)) y el del cristal de cuarzo ([artículo 00·07](../00_Fundamentos/07-ComoMarcaElRitmoUnCristalDeCuarzo.md)). La profundidad es intermedia. Las cuentas propias se marcan como «calculado».

## Respuesta corta

El móvil envía un pulso de radio muy corto, el otro aparato responde, y la distancia sale de cronometrar el viaje con relojes que se corrigen entre sí; la anchura de la señal, de unos 500 MHz, es lo que permite marcar el instante de llegada con una precisión de picosegundos.

### Resumen de 60 segundos

La luz recorre unos 30 cm en un nanosegundo. Si un aparato sabe cuánto tarda su señal en llegar al otro, sabe a qué distancia está. Para acertar a 10 cm hay que medir ese tiempo con un error de unos 330 picosegundos (calculado).

Una señal estrecha, como la de Bluetooth, no tiene bordes nítidos en el tiempo. UWB usa canales de 499,2 MHz de ancho, con pulsos de unos 2 ns. Un pulso tan corto tiene un frente de llegada nítido, y el receptor lo localiza con mucha más finura que su duración.

Los dos aparatos no comparten reloj. Por eso uno manda un mensaje, el otro responde y cada uno anota sus tiempos. Con dos intercambios, los errores de ritmo de los dos cristales se cancelan casi del todo.

Para que nadie pueda hacer parecer que estás más cerca, la parte que se cronometra es una secuencia pseudoaleatoria generada con AES-128. Solo la conocen los aparatos que comparten la clave.

En móviles reales, un estudio midió errores medios por debajo de 20 cm. Si hay varias antenas, la diferencia de fase entre ellas da además la dirección.

## Modelo mental

Imagina que gritas hacia una pared y cronometras el eco. Sabes que el sonido viaja a unos 340 m/s. Si el eco tarda 0,2 s, la pared está a 34 m: el sonido ha hecho 68 m entre ida y vuelta.

UWB hace lo mismo, con dos diferencias. La pared es otro aparato que responde a propósito. Y la onda es de radio, unas 880 000 veces más rápida que el sonido (calculado).

La analogía se rompe en dos puntos. Primero, la pared devuelve el eco al instante, pero el otro aparato tarda en responder: tiene que recibir, procesar y transmitir. Esa espera dura cientos de microsegundos, miles de veces más que el propio viaje, y hay que restarla con exactitud. Segundo, en el eco solo hay un cronómetro. Aquí hay dos, uno en cada aparato, y ninguno va exactamente al mismo ritmo que el otro.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

Una medida típica entre un móvil y una etiqueta sigue estos pasos:

1. **Preparación por otro canal.** Antes de usar UWB, los dos aparatos se encuentran por Bluetooth Low Energy u otro canal. Por ahí acuerdan los parámetros de la sesión: direcciones, canal, quién inicia y una clave de sesión. La documentación de Android lo llama intercambio fuera de banda y deja su implementación a cada aplicación.
2. **Roles.** Un aparato es el controlador, que inicia los mensajes. El otro es el controlado, que responde.
3. **Primer mensaje.** El controlador envía una trama UWB y anota el instante exacto en que sale de su antena.
4. **Respuesta.** El controlado anota cuándo le llegó, espera un tiempo y responde. Anota también cuándo sale su respuesta.
5. **Segundo intercambio.** En la variante de doble cara, el controlador vuelve a enviar otro mensaje y el controlado anota su llegada.
6. **Cálculo.** Con las cuatro o seis marcas de tiempo, uno de los dos calcula el tiempo de vuelo. La distancia es ese tiempo multiplicado por la velocidad de la luz.
7. **Dirección, si hay varias antenas.** El receptor compara la fase con que llega la señal a cada antena y calcula el ángulo.

El ciclo se repite varias veces por segundo. En las pruebas de un estudio de la TU Darmstadt, diez medidas tardaban menos de 2 s.

### 2. Qué hace cada componente

**La señal ancha.** Un canal de UWB ocupa 499,2 MHz. El canal 5 está centrado en 6489,6 MHz y el canal 9 en 7987,2 MHz. Cada chip de la señal dura 1/499,2 µs, unos 2 ns. Como regla general, la finura con la que se puede marcar un instante de llegada mejora con la anchura de banda. Un canal de Bluetooth LE mide 2 MHz ([artículo 03·01](../03_CortoAlcance/01-ComoConviveBluetoothConElWiFi.md)). Es unas 250 veces más estrecho (calculado), y su señal no tiene un frente tan definido.

**La trama.** Una trama UWB empieza con un preámbulo de sincronización (SYNC). Es una secuencia conocida que se repite. Le sigue un delimitador (SFD), que marca dónde acaba el preámbulo. Después pueden venir la secuencia cifrada (STS), la cabecera física (PHR) y los datos. El instante que se cronometra es un punto de referencia de la trama llamado RMARKER.

**La respuesta al canal y el primer camino.** La señal llega por muchos caminos: uno directo y varios reflejos en paredes y muebles. El receptor correlaciona el preámbulo recibido con el que espera. El código del preámbulo tiene una autocorrelación periódica perfecta. Gracias a eso, el resultado es directamente la respuesta del canal: una lista de ecos con su retardo y su fuerza. El receptor no busca el eco más fuerte, sino el primero. El primero es el camino más corto, y es el que corresponde a la distancia real.

**Los relojes.** Cada aparato cuenta el tiempo con su propio cristal de cuarzo. El estándar admite un desvío de ±20 ppm. El chip Qorvo DW3000, por ejemplo, usa un cristal de 38,4 MHz con esa tolerancia. Entre dos aparatos, el desfase relativo puede llegar a 40 ppm.

**La secuencia cifrada (STS).** El preámbulo es una secuencia conocida y repetitiva. Si el tiempo se marcara solo con él, un tercero podría predecir lo que viene y adelantar una copia. Eso haría parecer que el otro aparato está más cerca. La enmienda 802.15.4z añadió la STS para cerrar esa puerta. Es una secuencia de ±1 generada con AES-128 en modo contador a partir de una clave de sesión de 128 bits. El receptor compara la STS recibida con la suya. Solo acepta la marca de tiempo si coinciden. Android pide una clave de 16 bytes para la STS aprovisionada, la variante en que la clave llega por el canal seguro previo.

**Las antenas para la dirección.** Con dos antenas separadas una distancia d, la señal que llega con un ángulo θ recorre d·sen θ más hasta una de ellas. Esa diferencia se nota como un desfase de 2π·d·sen θ/λ. La longitud de onda λ es de unos 4,6 cm en el canal 5 y 3,8 cm en el canal 9 (calculado). Para que el desfase no sea ambiguo, las antenas se separan como mucho media longitud de onda: unos 2,3 cm en el canal 5 (calculado).

### 3. Parámetros que importan

**Tiempo y distancia.** La luz recorre 29,98 cm por nanosegundo. Un centímetro equivale a unos 33 ps. A 10 m, el viaje de ida dura unos 33 ns (calculado).

**Ida y vuelta simple (SS-TWR).** El controlador mide el tiempo total entre su envío y la respuesta. El controlado mide su tiempo de espera. El tiempo de vuelo es la mitad de la diferencia. El problema es el reloj. Si el reloj del controlado va desviado, su tiempo de espera queda mal medido, y ese error pasa entero al resultado. El sesgo es la mitad del desfase relativo por el tiempo de espera. Con 20 ppm y una espera de 0,35 ms, el sesgo es de 3,5 ns: unos 1,05 m de error (calculado con la fórmula de Shalaby y colaboradores).

**Ida y vuelta doble (DS-TWR).** Se añade un segundo intercambio. Cada aparato mide entonces dos intervalos, y el cociente entre ellos revela cuánto se desvía un reloj respecto al otro. El cálculo lo compensa. Según el análisis de Shalaby y colaboradores, el error medio de este método es cero. A cambio, el ruido de las marcas de tiempo pesa algo más.

**Precisión de un chip.** La hoja de datos del Qorvo DW3000 da ±6 cm con visión directa tras calibrar, y unos ±15 cm sin calibrar. Su desviación típica es de 1,5 cm a −85 dBm con ida y vuelta doble. Para la diferencia de fase entre antenas da ±10°, y estima el ángulo de llegada con unos ±5°.

**Precisión medida en móviles.** El estudio de Heinrich y colaboradores comparó tres móviles con UWB y un chip de referencia. Los errores cuadráticos medios fueron de entre 15 y 18 cm. El error absoluto medio quedó por debajo de 20 cm.

**Potencia.** En EE. UU., un aparato UWB de mano debe emitir dentro de 3,1 a 10,6 GHz, con un límite de −41,3 dBm medidos en cada megahercio. En 499,2 MHz, eso suma unos −14,3 dBm, unos 37 µW (calculado). La FCC exige además dejar de transmitir en 10 s si no hay respuesta del receptor.

**Consumo del chip.** El DW3000 consume, a 3,0 V, unos 14 mA al transmitir una trama y 16 mA al recibirla en el canal 5. En reposo profundo baja a 260 nA.

### 4. Diagrama o flujo

```text
Controlador (A)                          Controlado (B)
     |                                          |
  t1 |---- trama 1 (SYNC·SFD·STS) ------------->| t2
     |                                          |   espera Rb = t3 − t2
  t4 |<--- trama 2 -----------------------------| t3
     |   ronda Ra = t4 − t1                     |
     |                                          |
  t5 |---- trama 3 ---------------------------->| t6
     |   espera Da = t5 − t4                    |   ronda Db = t6 − t3

SS-TWR:  vuelo ≈ (Ra − Rb) / 2          → arrastra el desfase de los relojes
DS-TWR:  combina Ra, Rb, Da y Db        → el desfase se cancela en primera aproximación
Distancia = vuelo × 299 792 458 m/s

Dirección (con dos antenas en el receptor):
  señal --->  antena 1 ·
                         \ d ≤ λ/2 (≈ 2,3 cm en canal 5)
  señal --->  antena 2 ·
  desfase Δφ = 2π · d · sen θ / λ   → ángulo θ
```

## Límites, excepciones y casos reales

**El cuerpo y la propia carcasa tapan la señal.** En el estudio de la TU Darmstadt, la batería, la placa y la pantalla del propio móvil hacían de escudo. El brazo del usuario también influía en los fallos. A 5 m en exterior, las medidas fallaban cuando el otro aparato quedaba detrás del móvil, entre 90° y 270°. Un móvil falló en el 37,8 % de las posiciones de esa prueba. A 0,5 m el efecto no se notaba.

**Sin visión directa, el error va hacia más distancia.** Si el camino directo queda muy atenuado, el receptor puede tomar un reflejo como primer camino. Un reflejo siempre recorre más que la línea recta. Por eso el error tiende a alargar la distancia, no a acortarla.

**La dirección es más frágil que la distancia.** Necesita al menos dos antenas y que la señal llegue por delante del móvil. La documentación de Apple prevé que la sesión entregue la distancia o la dirección vacías cuando no puede calcularlas. Android ofrece además estimaciones que combinan UWB con la cámara y los sensores de movimiento.

**Los valores que ve el usuario están filtrados.** Los autores del estudio de la TU Darmstadt usaron registros internos del iPhone. Las distancias que muestra el sistema pasan por un modelo de aprendizaje automático. Cómo lo hace cada fabricante no es público.

**Calibrar importa.** El retardo de la antena y de los circuitos se suma a cada marca de tiempo. El DW3000 pasa de unos ±15 cm a ±6 cm al calibrarlo. Un aparato mal calibrado mide con un error fijo.

**Interoperar no es automático.** El estudio de la TU Darmstadt solo pudo hacer medidas entre móviles de distintas marcas en algunos casos. Android recomienda que los accesorios cumplan la especificación MAC 1.3 del consorcio FiRa.

**Las reglas varían por país.** El límite de −41,3 dBm/MHz y la banda de 3,1 a 10,6 GHz son de la FCC estadounidense. Las bandas y condiciones exactas de otras regiones no se han verificado para este artículo.

## Consecuencias prácticas

Para el usuario, la diferencia con Bluetooth es de naturaleza. La fuerza de una señal Bluetooth cambia con la mano, el bolsillo o un reflejo, así que solo indica «cerca» o «lejos». UWB mide un tiempo, y el tiempo no cambia porque la señal llegue más débil. Por eso puede decir «1,2 m» y apuntar con una flecha.

Para una llave digital, la STS es la pieza importante. Con una medida basada en la fuerza de la señal, un repetidor podría hacer creer al coche que la llave está cerca. Con la STS, la marca de tiempo solo vale si la secuencia coincide con la que genera la clave compartida. Hacer que la distancia parezca menor que la real es mucho más difícil.

Para quien diseña el aparato, la colocación de las antenas manda. Tienen que estar separadas menos de media longitud de onda y orientadas hacia donde se espera al otro aparato. El cuerpo del usuario y la batería del propio móvil son el principal obstáculo.

En energía, UWB es barato por medida pero no gratis. Por eso los sistemas usan Bluetooth Low Energy para descubrirse y solo encienden UWB cuando hace falta precisión.

## Preguntas frecuentes

### ¿No puede el Bluetooth medir la distancia igual?

No con la misma técnica. La forma habitual de estimar distancia con Bluetooth es la fuerza de la señal recibida. Esa fuerza cambia mucho con obstáculos y reflejos, como explica el [artículo 00·03](../00_Fundamentos/03-PorQueLaCoberturaCambiaEnPocosCentimetros.md). Además, un canal de Bluetooth LE mide 2 MHz, unas 250 veces menos que uno de UWB. Su señal no permite marcar el instante de llegada con la misma finura. Las versiones más recientes de Bluetooth incorporan otras técnicas de medida de distancia, que no se tratan aquí.

### ¿Es lo mismo que el GPS?

La idea de partida es la misma: tiempo de viaje por velocidad de la luz. Pero el GPS escucha a satélites que ya llevan relojes atómicos sincronizados y solo recibe. UWB mide entre dos aparatos que no comparten reloj, y por eso necesita el intercambio de ida y vuelta.

### ¿Hace falta conexión a internet?

No. La medida ocurre por radio entre los dos aparatos. Solo hace falta un canal previo, normalmente Bluetooth Low Energy, para acordar los parámetros y la clave de la sesión.

### ¿Con UWB se puede saber la posición en un mapa?

Con un solo aparato, no: da distancia y dirección relativas a él. Con varias balizas fijas de posición conocida, el receptor puede combinar varias distancias y calcular su posición, igual que el GPS combina varios satélites.

## Fuentes

- [X. Luo, C. Kalkanli, H. Zhou, P. Zhan y M. Cohen (Apple), «Secure Ranging with IEEE 802.15.4z HRP UWB», arXiv:2312.03964 (2024)](https://arxiv.org/abs/2312.03964). Estructura de la trama (SYNC, SFD, PHR, STS, RMARKER); periodo de chip de 1/499,2 µs; STS generada con AES-128 en modo contador y clave de 128 bits; desvío de reloj de ±20 ppm; ida y vuelta doble.
- [I. Domuta, T. P. Palade, E. Puschita y A. Pastrav, «Timestamp Estimation in P802.15.4z Amendment», Sensors 20(18), 5422 (2020)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7571033/). Motivo de la STS frente a ataques de la versión 2015; estimación de la respuesta del canal correlacionando con el preámbulo de autocorrelación perfecta; marca de tiempo sobre la STS; canal de 499,2 MHz.
- [M. A. Shalaby, C. C. Cossette, J. R. Forbes y J. Le Ny, «Reducing Two-Way Ranging Variance by Signal-Timing Optimization», IEEE (2023), arXiv:2211.00538](https://arxiv.org/abs/2211.00538). Fórmulas de ida y vuelta simple y doble; sesgo de la simple proporcional al desfase y al tiempo de espera; error medio nulo de la doble; desfases de hasta 40 ppm; esperas de 0,35 ms en los experimentos.
- [A. Heinrich, S. Krollmann, F. Putz y M. Hollick (TU Darmstadt), «Smartphones with UWB: Evaluating the Accuracy and Reliability of UWB Ranging», arXiv:2303.11220 (2023)](https://arxiv.org/abs/2303.11220). Errores medidos en tres móviles y un chip de referencia; efecto del cuerpo y de la orientación; fallos en el 37,8 % de las posiciones de un móvil; canal 9; valores filtrados por aprendizaje automático.
- [Qorvo — DW3000 Data Sheet](https://www.mouser.com/datasheet/2/412/DW3000_Data_Sheet-3532945.pdf). Canales 5 (6489,6 MHz) y 9 (7987,2 MHz) de 499,2 MHz; precisión de ±6 cm calibrado y ±15 cm sin calibrar; desviación típica de 1,5 cm; diferencia de fase ±10° y ángulo ±5°; cristal de 38,4 MHz y ±20 ppm; consumos.
- [eCFR — 47 CFR Part 15, Subpart F (Ultra-Wideband Operation), §§ 15.503 y 15.519](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-A/part-15/subpart-F). Definición de UWB (500 MHz o ancho relativo de 0,20); aparatos de mano entre 3100 y 10 600 MHz; −41,3 dBm de PIRE en 1 MHz; pico de 0 dBm en 50 MHz; fin de la transmisión en 10 s sin respuesta.
- [Android Developers — Ultra-wideband (UWB) communication](https://developer.android.com/develop/connectivity/uwb). Roles de controlador y controlado; intercambio fuera de banda por Bluetooth Low Energy; clave de sesión de 16 bytes; estimaciones combinadas con odometría visual; recomendación de FiRa MAC 1.3; precisión de 10 cm.
- [Apple Developer — NINearbyObject (Nearby Interaction)](https://developer.apple.com/documentation/nearbyinteraction/ninearbyobject). Distancia en metros, vector de dirección y ángulo horizontal; valores vacíos cuando no se pueden calcular.
