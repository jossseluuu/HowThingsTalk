---
title: "¿Por qué el WiFi y el 5G reparten su señal en muchas subportadoras estrechas?"
section: "00_Fundamentos"
language: "es"
status: "published"
order: 5
depth: "intermediate"
summary: "En un canal ancho, los ecos de la señal llegan con retrasos de cientos de nanosegundos y mezclan cada símbolo con los siguientes. El WiFi y el 5G lo evitan con OFDM: parten el canal en decenas o miles de subportadoras estrechas que transmiten despacio y en paralelo. Las subportadoras se solapan sin molestarse porque son ortogonales, se generan todas a la vez con una FFT, y un prefijo cíclico absorbe los ecos. Así, el receptor corrige el canal con una sola multiplicación por subportadora."
prerequisites:
  - "Ancho de banda, símbolo y modulación (artículo 00·02)"
  - "Multitrayecto y dispersión de retardos (artículo 00·03)"
translation: "../../EN/00_Foundations/05-WhyWiFiAnd5GSplitTheirSignalIntoSubcarriers.md"
---

# ¿Por qué el WiFi y el 5G reparten su señal en muchas subportadoras estrechas?

## Pregunta y encuadre

Un canal WiFi de 20 MHz podría usarse como una sola señal que cambia de valor 20 millones de veces por segundo. No se hace así. El WiFi desde 802.11a, el 4G y el 5G parten el canal en muchas señales estrechas, llamadas subportadoras, que transmiten a la vez. La técnica se llama OFDM, multiplexación por división en frecuencias ortogonales. La pregunta es por qué compensa tanta complicación.

Este artículo explica el problema que resuelve OFDM y las tres piezas que lo hacen posible: la ortogonalidad, la transformada rápida de Fourier (FFT) y el prefijo cíclico. Usa los números de 802.11a, 802.11ax y 5G NR.

- **Profundidad:** intermedia. Hay divisiones sencillas con microsegundos y kilohercios. No hace falta saber calcular una transformada de Fourier.
- **Conocimientos previos:** qué son el ancho de banda, un símbolo y la modulación QAM, explicados en [¿Qué decide cuántos bits por segundo caben en una señal de radio?](02-QueDecideLaVelocidadDeUnEnlaceDeRadio.md). Qué son el multitrayecto y la dispersión de retardos, explicados en [¿Por qué la señal cambia tanto al mover el móvil unos centímetros?](03-PorQueLaCoberturaCambiaEnPocosCentimetros.md).
- **Fuera de alcance:** cómo se reparten las subportadoras entre usuarios (OFDMA), MIMO, la sincronización paso a paso y las variantes de OFDM con filtros.

## Respuesta corta

Los ecos de la radio duran cientos de nanosegundos y estropean los símbolos cortos; OFDM transmite muchos símbolos largos en paralelo, en subportadoras estrechas que se solapan sin interferirse, y protege cada símbolo con un margen que absorbe los ecos.

### Resumen de 60 segundos

La señal llega al receptor por varios caminos. Las copias rebotadas llegan tarde: en una ciudad, el reparto típico de esos retrasos ronda varios cientos de nanosegundos. Si un símbolo dura 50 ns, como ocurriría con una sola portadora de 20 MHz, cada eco se mezcla con muchos símbolos posteriores. Deshacer esa mezcla exige un ecualizador complejo.

OFDM cambia el planteamiento. En lugar de una señal rápida, envía muchas lentas a la vez. En 802.11a son 48 subportadoras de datos y cada símbolo útil dura 3,2 µs. Frente a eso, un eco de unos cientos de nanosegundos es pequeño.

Las subportadoras están separadas exactamente la inversa de la duración del símbolo: 312,5 kHz en 802.11a, 15 o 30 kHz en 5G. Con esa separación, sus espectros se solapan pero no se estorban. El emisor las genera todas a la vez con una FFT inversa y el receptor las separa con una FFT.

Antes de cada símbolo se repite su final, el prefijo cíclico. Mientras los ecos sean más cortos que ese prefijo, no pisan el símbolo siguiente. Cada subportadora solo ve su amplitud y su fase cambiadas, y el receptor lo corrige con una multiplicación.

## Modelo mental

Imagina que tienes que leer un texto en voz alta en una iglesia con mucho eco. Si hablas deprisa, cada sílaba se mezcla con el eco de las dos anteriores y nadie entiende nada. La solución clásica es hablar más despacio y dejar una pequeña pausa entre palabras. El eco se apaga durante la pausa.

Hablar despacio reduce lo que dices por segundo. Para recuperarlo, pones un coro: muchas personas leen a la vez trozos distintos del texto, cada una en un tono diferente. Cada lector va despacio, pero entre todos dicen lo mismo que una persona rápida.

Cada lector es una subportadora. La pausa entre palabras es el prefijo cíclico. El tono de cada lector es la frecuencia de su subportadora.

**Dónde se rompe la analogía.** En un coro, voces de tonos cercanos se confunden, y hay que separarlas bastante. En OFDM las subportadoras se solapan en frecuencia y aun así no se mezclan, porque su separación es exacta y el receptor mide durante un intervalo preciso. Además, el prefijo no es silencio. Es una copia del final del símbolo, y esa copia tiene una función que la pausa no tiene: hace que el eco de cada subportadora parezca la misma onda desplazada, no un trozo de otra cosa.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

El recorrido de un símbolo OFDM tiene ocho pasos:

1. **Los bits se codifican y se reparten.** Un código corrector añade redundancia y un entrelazador reparte los bits entre subportadoras (ver [¿Cómo corrige un receptor los bits que llegan mal?](04-ComoCorrigeElReceptorLosBitsQueLleganMal.md)).
2. **Cada grupo de bits se convierte en un punto QAM.** En 802.11a, cada subportadora de datos lleva 1, 2, 4 o 6 bits por símbolo, con BPSK, QPSK, 16-QAM o 64-QAM (IEEE, documento 99/727).
3. **Se asigna un punto a cada subportadora.** Algunas subportadoras llevan pilotos conocidos y otras se dejan vacías.
4. **Una FFT inversa construye la señal.** Convierte la lista de puntos, uno por subportadora, en una forma de onda en el tiempo que contiene todas las subportadoras sumadas.
5. **Se añade el prefijo cíclico.** Se copian las últimas muestras del símbolo y se colocan delante.
6. **La señal viaja por el canal.** Llegan la copia directa y los ecos, cada uno con su retraso.
7. **El receptor descarta el prefijo y aplica una FFT.** Así recupera, para cada subportadora, el punto enviado multiplicado por la respuesta del canal en esa frecuencia.
8. **El receptor corrige cada subportadora.** Divide por la respuesta del canal que ha estimado con los pilotos y las secuencias de entrenamiento. Después decide qué punto QAM era y decodifica.

### 2. Qué hace cada componente

**El problema: la interferencia entre símbolos.** Un símbolo es el intervalo durante el que la señal mantiene un valor que representa unos bits. Con una sola portadora, la duración del símbolo es del orden de la inversa del ancho de banda: unos 50 ns en 20 MHz. Los ecos se reparten en el tiempo. El 3GPP TR 38.901 da, a 2 GHz, una dispersión eficaz de retardos de 39 ns para una oficina típica y de 363 ns para un macro urbano típico, con 1148 ns en el perfil largo (tabla 7.7.3-2). Un eco 500 ns tardío en una portadora de 50 ns se mezcla con unos 10 símbolos posteriores. El receptor tendría que restar esa mezcla con un filtro que se adapte sin parar al canal.

**La subportadora: un símbolo largo y estrecho.** Si se reparten los datos entre N subportadoras, cada una puede ir N veces más despacio. Su símbolo dura N veces más, y el mismo eco ocupa una fracción pequeña. En frecuencia, cada subportadora es tan estrecha que el canal apenas cambia dentro de ella. Los huecos de desvanecimiento que el [artículo 00·03](03-PorQueLaCoberturaCambiaEnPocosCentimetros.md) describe dentro de un canal ancho afectan a unas subportadoras y a otras no. Cada una ve un canal plano: solo una ganancia y un giro de fase.

**La ortogonalidad: solaparse sin estorbarse.** Las subportadoras de los sistemas antiguos se separaban con bandas de guarda, y eso desperdiciaba espectro. Chang (Bell Labs, patente solicitada en 1966) describió cómo dar forma a los canales para que los vecinos se solaparan y siguieran siendo ortogonales, es decir, separables sin interferencia (US 3 488 445). En OFDM la condición es sencilla. Si el receptor mide durante un tiempo T_u, dos ondas cuyas frecuencias se diferencian en un múltiplo exacto de 1/T_u dan cero al multiplicarlas e integrarlas en ese intervalo. Cada una completa un número entero de ciclos de diferencia respecto a la otra. Por eso la separación entre subportadoras es Δf = 1/T_u: 1/3,2 µs = 312,5 kHz en 802.11a y 1/66,7 µs = 15 kHz en 5G con numerología 0. El espectro de cada subportadora tiene su máximo justo donde los de todas las demás valen cero.

**La FFT: todas las subportadoras con un solo cálculo.** Generar cientos de osciladores y filtros separados sería caro. Weinstein y Ebert (Bell Labs, 1971) mostraron que la suma de subportadoras ortogonales es exactamente una transformada discreta de Fourier inversa. Propusieron un módem totalmente digital construido alrededor de la FFT, el algoritmo rápido para calcularla. El emisor aplica una FFT inversa de N puntos y el receptor una FFT directa. En 802.11a la FFT tiene 64 puntos y la frecuencia de muestreo es 20 MHz, de modo que 64 × 312,5 kHz = 20 MHz (Keysight). Una transformada directa de 64 puntos pide 64² = 4096 multiplicaciones complejas; la FFT, unas (64/2)·log₂64 = 192. Con 2048 puntos, el tamaño máximo de 802.11ax, la diferencia es de 4,2 millones a unas 11 000. Según la Eduard Rhein Stiftung, el hardware de FFT rápido y barato tardó unos 20 años más en llegar. Hasta entonces, OFDM fue una idea elegante sin aplicación masiva.

**El prefijo cíclico: el margen contra los ecos.** Delante de cada símbolo se copia su tramo final. En 802.11a son 0,8 µs, es decir, las últimas 16 muestras de 50 ns de las 64 del símbolo (IEEE 99/727; Keysight). El documento de presentación de 802.11a a la FCC lo justifica como intervalo de guarda «para rechazar la interferencia entre símbolos». La extensión cíclica del intervalo de guarda se atribuye habitualmente a Peled y Ruiz (ICASSP 1980).

**Por qué una copia y no un silencio.** El receptor tira el prefijo y se queda con los 3,2 µs siguientes. Si el eco más tardío llega antes de que acabe el prefijo, esa ventana contiene solo muestras del símbolo actual, nunca del anterior. Además, como el prefijo es una copia del final, cada eco desplazado sigue mostrando en la ventana una porción continua de la misma onda periódica. En matemáticas, el canal pasa de una convolución lineal a una circular. La FFT convierte una convolución circular en un producto: el resultado de cada subportadora es el punto enviado multiplicado por la respuesta del canal en esa frecuencia (MathWorks lo muestra con un ejemplo numérico). Corregirlo exige una multiplicación compleja por subportadora, la llamada ecualización de un coeficiente.

**Los pilotos y el entrenamiento.** Para dividir por la respuesta del canal hay que conocerla. En 802.11a, cada trama empieza con un preámbulo de 16 µs: dos secuencias de entrenamiento de 8 µs, una corta y una larga (Keysight). La larga permite medir la respuesta de cada subportadora. Durante los datos, 4 subportadoras piloto con valores conocidos permiten seguir la deriva de fase. La subportadora central se deja vacía, porque la fuga del modulador en cuadratura la contaminaría (IEEE 99/727).

### 3. Parámetros que importan

**Tres numerologías.** T_u es el símbolo útil y T_CP, el prefijo cíclico. Fuentes: IEEE 99/727 y Keysight para 802.11a; NI para 802.11ax; TS 38.211 para 5G NR (prefijo normal, valores calculados con sus fórmulas).

| Sistema | Separación Δf | T_u = 1/Δf | T_CP | Coste del prefijo T_CP/(T_u+T_CP) | Eco máximo absorbido, en diferencia de camino |
|---|---|---|---|---|---|
| 802.11a/g (20 MHz) | 312,5 kHz | 3,2 µs | 0,8 µs | 20 % | 240 m |
| 802.11ax | 78,125 kHz | 12,8 µs | 0,8 / 1,6 / 3,2 µs | 5,9 % a 20 % | 240 m a 960 m |
| 5G NR, 15 kHz | 15 kHz | 66,7 µs | 4,69 µs | 6,6 % | 1,4 km |
| 5G NR, 30 kHz | 30 kHz | 33,3 µs | 2,34 µs | 6,6 % | 700 m |

La última columna es T_CP × 3 × 10⁸ m/s. Es la diferencia de recorrido entre el camino directo y el eco más largo que el prefijo absorbe.

**El dilema del prefijo.** El prefijo no lleva datos nuevos. En 802.11a se come el 20 % del tiempo. Para que pese menos, hay que alargar el símbolo útil, y eso obliga a acercar las subportadoras. Es lo que hizo 802.11ax: subportadoras cuatro veces más juntas y símbolos cuatro veces más largos que 802.11ac. NI lo presenta como una mejora de robustez en multitrayecto y en exteriores. El prefijo de 3,2 µs cubre ecos mucho más largos con el mismo coste relativo que el de 0,8 µs de 802.11a.

**Comprobación con 802.11a.** 48 subportadoras de datos × 6 bits (64-QAM) × 3/4 (tasa de código) ÷ 4 µs por símbolo = 54 Mbit/s. Es la velocidad máxima de la norma (IEEE 99/727). Con BPSK y tasa 1/2 sale 48 × 1 × 1/2 ÷ 4 µs = 6 Mbit/s, la mínima.

**El valor eficaz no es la duración total de los ecos.** La dispersión eficaz de retardos es una media ponderada. Los ecos más tardíos llegan bastante después. Por eso los prefijos se dimensionan con un margen holgado sobre los 39 ns de una oficina o los 363 ns de un macro urbano.

**El ancho de banda ocupado.** 802.11a usa 52 de las 64 posiciones de la FFT. La señal ocupa 16,6 MHz dentro de un canal separado 20 MHz del siguiente (IEEE 99/727). Las posiciones vacías de los bordes actúan como banda de guarda frente a los canales vecinos.

### 4. Diagrama o flujo

```text
EMISOR
 bits ─► código corrector ─► entrelazado ─► QAM ─► [X0 X1 X2 ... XN-1]  un punto por subportadora
                                                        │
                                                        ▼
                                                 FFT inversa (N puntos)
                                                        │
                                  símbolo útil T_u  [ a b c ... x y z ]
                                                        │
                                       copia del final ▼
                             [ x y z | a b c ... x y z ]   prefijo T_CP + símbolo T_u

CANAL
   directo  ──[CP|símbolo n  ]──[CP|símbolo n+1]──
   eco τ     ──[CP|símbolo n  ]──[CP|símbolo n+1]──   (τ < T_CP)
                 ▲
                 el eco del símbolo n-1 acaba dentro del prefijo

RECEPTOR
   descarta T_CP ─► FFT (N puntos) ─► Yk = Hk · Xk ─► Xk ≈ Yk / Hk ─► QAM ─► decodificador
                                         ▲
                       Hk estimado con entrenamiento y pilotos (un coeficiente por subportadora)

FRECUENCIA (subportadoras ortogonales, separadas Δf = 1/T_u)
     ╱╲  ╱╲  ╱╲  ╱╲
    ╱  ╲╱  ╲╱  ╲╱  ╲      cada máximo cae donde las demás valen cero
   ─┴───┴───┴───┴───┴─►  f
```

## Límites, excepciones y casos reales

- **La ortogonalidad es frágil en frecuencia.** Depende de que las subportadoras estén exactamente donde el receptor las espera. Un error en la frecuencia del oscilador, el ruido de fase o el efecto Doppler las desplazan, y cada una se filtra en las vecinas. El estudio de Sahin, Guvenc y Arslan cita la exigencia de sincronización y la sensibilidad a la dispersión en frecuencia como debilidades de OFDM. El prefijo no protege contra eso.
- **Por eso las subportadoras no se estrechan sin límite.** Un móvil a 120 km/h con una portadora de 3,5 GHz sufre un Doppler máximo de unos 390 Hz (v/λ, cálculo ilustrativo). Es el 1,3 % de una separación de 30 kHz y el 2,6 % de una de 15 kHz. Con 78,125 kHz, como en 802.11ax, se puede apurar más porque el WiFi se usa casi siempre a velocidad de peatón. El 5G define también separaciones de 60, 120 kHz y más (TS 38.211, tabla 4.2-1). Se suele explicar que las más anchas sirven en bandas altas porque el ruido de fase de los osciladores crece con la frecuencia; esa justificación no se ha verificado aquí en una fuente primaria.
- **Si el eco es más largo que el prefijo, el problema vuelve.** La parte del eco que sobra cae en el símbolo siguiente. Por eso 802.11ax ofrece tres prefijos y 5G NR fija prefijos más largos en las numerologías bajas, pensadas para celdas grandes.
- **Picos de potencia.** Sumar muchas subportadoras con fases independientes produce de vez en cuando picos muy por encima de la potencia media. El amplificador tiene que dejar margen para no recortarlos y deformar la señal. En la subida del 5G se puede usar una variante con ensanchado DFT que suaviza esos picos (TS 38.300, apartado 5.1; ver [¿Cómo reparte una antena su capacidad?](../02_RedesMoviles/01-ComoReparteUnaAntenaSuCapacidad.md)).
- **Lóbulos laterales.** Cada subportadora, cortada en un símbolo rectangular, tiene un espectro que decae despacio. Sahin, Guvenc y Arslan lo señalan como una fuente de radiación fuera de banda. Las normas lo controlan con subportadoras vacías en los bordes y con máscaras espectrales.
- **Una subportadora en un hueco pierde sus datos.** OFDM no hace desaparecer los huecos de desvanecimiento. Los aísla en unas pocas subportadoras. La protección real viene del código corrector y del entrelazado, que reparten cada dato entre subportadoras distintas.

## Consecuencias prácticas

- **El WiFi de casa aguanta los rebotes sin un ecualizador complejo.** Con 0,8 µs de prefijo, cualquier eco cuyo camino sea hasta 240 m más largo que el directo queda absorbido. En una vivienda los recorridos son mucho más cortos.
- **El 5G puede cubrir celdas grandes y también ir muy rápido.** Separaciones de 15 o 30 kHz dan prefijos de microsegundos para celdas extensas. Separaciones mayores dan símbolos y ranuras más cortos para baja latencia. Es la «numerología» del [artículo sobre el reparto de una antena](../02_RedesMoviles/01-ComoReparteUnaAntenaSuCapacidad.md).
- **Repartir el canal entre usuarios es natural.** Como cada subportadora es independiente, la estación base o el punto de acceso pueden asignar grupos de subportadoras a usuarios distintos en el mismo símbolo. Eso es OFDMA, la base del planificador de 4G y 5G y del reparto de 802.11ax.
- **Para quien diseña el chip.** Casi todo el procesado de la capa física se reduce a FFT y multiplicaciones por subportadora. Escala bien con el ancho de banda: un canal más ancho solo pide una FFT más grande.
- **El amplificador del móvil es el punto delicado.** Tiene que reproducir los picos de OFDM sin deformarlos. Por eso la subida del 5G admite la variante con ensanchado DFT, más suave para el amplificador.

## Preguntas frecuentes

### ¿OFDM es lo mismo que OFDMA?

No. OFDM es la forma de construir la señal con subportadoras ortogonales. OFDMA es repartir esas subportadoras entre varios usuarios a la vez. 802.11a/g/n/ac usan OFDM, pero no reparten subportadoras entre usuarios. 802.11ax, 4G y 5G añaden OFDMA.

### ¿Más subportadoras significa más velocidad?

No por sí mismo. Con el mismo ancho de banda, más subportadoras implican subportadoras más estrechas y símbolos más largos. Los bits por segundo brutos apenas cambian. Lo que mejora es la proporción de tiempo que se pierde en el prefijo. 802.11ax gana algo por ahí, y gana más por sus modulaciones más densas, como 1024-QAM.

### ¿El prefijo cíclico es lo mismo que el avance temporal?

No. El prefijo absorbe los ecos de una misma transmisión. El avance temporal hace que las señales de móviles a distintas distancias lleguen alineadas a la antena. Los dos se complementan: si un móvil lejano no adelantara su emisión, su retraso superaría el prefijo.

### ¿No bastaría con una sola portadora y un buen ecualizador?

Es posible, y se ha hecho. Pero el filtro que deshace los ecos tiene que abarcar toda su duración, medida en símbolos. Si el canal se ensancha, los símbolos se acortan y el mismo eco abarca más símbolos: el ecualizador crece con el ancho de banda. En OFDM, un canal más ancho solo añade subportadoras, cada una con su multiplicación, y la FFT crece de forma mucho más lenta.

## Fuentes

- R. W. Chang. *Orthogonal frequency multiplex data transmission system*. Patente US 3 488 445, solicitada el 1966-11-14, concedida el 1970-01-06. Bell Telephone Laboratories. <https://patents.google.com/patent/US3488445A>
- S. B. Weinstein, P. M. Ebert. «Data Transmission by Frequency-Division Multiplexing Using the Discrete Fourier Transform». *IEEE Transactions on Communication Technology*, vol. 19, n.º 5, pp. 628-634, octubre de 1971. <https://doi.org/10.1109/TCOM.1971.1090705>
- Eduard Rhein Stiftung. *OFDM: A vision that became reality* (premio de investigación básica 2006 a S. B. Weinstein). <https://www.eduard-rhein-stiftung.de/en/?p=1711>
- A. Peled, A. Ruiz. «Frequency domain data transmission using reduced computational complexity algorithms». *IEEE ICASSP '80*, pp. 964-967, 1980. <https://doi.org/10.1109/ICASSP.1980.1171076>
- IEEE 802.11. *Introduction of 802.11a PHY to FCC* (documento 99/727). 1999. <https://www.ieee802.org/11/Documents/DocumentArchives/1999_docs/90727A-Intro%20of%2080211a%20PHY%20to%20FCC.pdf>
- Keysight Technologies. *802.11 OFDM Overview*, ayuda de 89600 VSA. <https://helpfiles.keysight.com/csg/89600b/webhelp/Subsystems/wlan-ofdm/Content/ofdm_80211-overview.htm>
- NI. *Introduction to 802.11ax High-Efficiency Wireless*. <https://www.ni.com/en/solutions/semiconductor/wireless-connectivity-test/introduction-to-802-11ax-high-efficiency-wireless.html>
- ETSI / 3GPP. *TS 38.211: NR; Physical channels and modulation* (V17.8.0, Rel-17). Tabla 4.2-1 y apartado 5.3.1. <https://etsi.org/deliver/etsi_TS/138200_138299/138211/17.08.00_60/ts_138211v170800p.pdf>
- 3GPP. *TS 38.300: NR; NR and NG-RAN Overall description; Stage-2* (V18.11.0, Rel-18). Apartado 5.1. <https://www.3gpp.org/ftp/specs/PDF/2026-09/Rel-18/38_series/38300-ib0.pdf>
- ETSI / 3GPP. *TR 38.901: Study on channel model for frequencies from 0.5 to 100 GHz* (V16.1.0, 2020-11). Tablas 7.7.3-1 y 7.7.3-2. <https://www.etsi.org/deliver/etsi_tr/138900_138999/138901/16.01.00_60/tr_138901v160100p.pdf>
- A. Sahin, I. Guvenc, H. Arslan. «A Survey on Multicarrier Communications: Prototype Filters, Lattice Structures, and Implementation Aspects». *IEEE Communications Surveys & Tutorials*, vol. 16, n.º 3, 2014. Versión abierta: <https://arxiv.org/abs/1212.3374>
- MathWorks. *Equalization, Convolution, and Cyclic Prefix Addition*. Documentación de Communications Toolbox. <https://www.mathworks.com/help/comm/gs/equalization-convolution-and-cyclic-prefix-addition.html>
