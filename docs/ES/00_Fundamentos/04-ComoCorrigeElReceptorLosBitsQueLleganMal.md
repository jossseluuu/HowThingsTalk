---
title: "¿Cómo corrige un receptor los bits que llegan mal sin pedir que se los repitan?"
section: "00_Fundamentos"
language: "es"
status: "published"
order: 4
depth: "intermediate"
summary: "El emisor añade bits de redundancia calculados a partir de los datos. Esos bits obligan a que las palabras válidas se parezcan poco entre sí. Si el ruido cambia algunos bits, el receptor busca la palabra válida más cercana y deshace el error. El 5G, el WiFi, los códigos QR y la memoria flash usan esta idea con códigos mucho más grandes que el ejemplo clásico de Hamming."
prerequisites:
  - "Qué es un bit y la operación XOR (suma sin acarreo)"
  - "Relación señal-ruido y límite de Shannon (artículo 00·02)"
translation: "../../EN/00_Foundations/04-HowReceiversFixCorruptedBits.md"
---

# ¿Cómo corrige un receptor los bits que llegan mal sin pedir que se los repitan?

## Pregunta y encuadre

Ningún enlace de radio es perfecto. El ruido térmico y los huecos de señal cambian algunos bits por el camino: un 0 llega como 1 o al revés. Aun así, el móvil descarga archivos sin fallos y un código QR manchado se sigue leyendo. La pregunta es cómo. ¿Cómo sabe el receptor qué bits están mal y cuál era su valor, si nadie se lo dice?

Este artículo explica la idea de los códigos correctores de errores, que en inglés se llaman *forward error correction* (FEC). Empieza por el código de Hamming de 1950, que cabe en una hoja. Después muestra cómo la misma idea escala a los códigos LDPC y polares del 5G y el WiFi, a los Reed-Solomon de los códigos QR y a las memorias flash.

- **Profundidad:** intermedia. Hay sumas de bits (XOR) y una tabla, pero ninguna demostración.
- **Conocimientos previos:** saber qué es un bit. Conviene haber leído [¿Qué decide cuántos bits por segundo caben en una señal de radio?](02-QueDecideLaVelocidadDeUnEnlaceDeRadio.md), donde aparecen la tasa de código y el límite de Shannon.
- **Fuera de alcance:** el álgebra de los cuerpos finitos, los algoritmos de decodificación paso a paso, la retransmisión con combinación (HARQ), el cifrado y la compresión.

## Respuesta corta

El emisor añade bits calculados que hacen que las palabras válidas sean muy distintas entre sí; si el ruido cambia unos pocos bits, la palabra recibida sigue más cerca de la original que de cualquier otra, y el receptor la recupera.

### Resumen de 60 segundos

Un código corrector toma k bits de datos y envía n bits, con n mayor que k. Los n − k bits extra no son copias: se calculan con reglas fijas a partir de los datos. La fracción k/n es la tasa de código.

Esas reglas hacen que solo unas pocas combinaciones de n bits sean válidas. Además, dos palabras válidas cualesquiera se diferencian en varios bits. A ese número mínimo de diferencias se le llama distancia mínima.

Cuando llega una palabra, el receptor comprueba las reglas. Si alguna falla, sabe que hay un error. Si la distancia mínima es 3, un solo bit cambiado deja la palabra más cerca de la original que de ninguna otra. El receptor cambia ese bit y listo.

Los sistemas reales usan bloques de miles de bits. El 5G usa códigos LDPC para los datos y códigos polares para el control. El WiFi usa LDPC. Los códigos QR usan Reed-Solomon y aguantan hasta un 30 % de daño en el nivel más alto. Con bloques grandes, los mejores códigos se quedan a centésimas de decibelio del límite de Shannon.

## Modelo mental

Piensa en un sudoku resuelto que alguien te dicta por teléfono con mala línea. Algún número llega mal. No hace falta volver a llamar. Cada número pertenece a una fila, una columna y un cuadro, y los tres deben contener del 1 al 9 sin repetir. Si un número rompe una fila y una columna a la vez, sabes dónde está el fallo. Las demás cifras de esa fila te dicen cuál era el número correcto.

Las reglas del sudoku son los bits de redundancia. Cada bit de datos participa en varias comprobaciones. Un error rompe un patrón concreto de comprobaciones, y ese patrón señala su posición.

**Dónde se rompe la analogía.** En el sudoku ves cada cifra con claridad, aunque sea la equivocada. El receptor de radio no ve bits, sino una tensión con ruido. Lo que tiene es una probabilidad: «esto parece un 1, con bastante seguridad». Los decodificadores modernos trabajan con esas probabilidades, no con cifras seguras. Además, un sudoku tiene una sola solución. Un código sí puede equivocarse. Con demasiados errores, la palabra recibida puede quedar más cerca de otra palabra válida. Entonces el receptor «corrige» hacia la palabra equivocada.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

El recorrido de un bloque de datos tiene seis pasos:

1. **El emisor añade un CRC.** Es una suma de comprobación que solo detecta errores, no los corrige. Sirve para saber al final si la corrección ha funcionado.
2. **El codificador añade redundancia.** Convierte k bits en n bits siguiendo las reglas del código.
3. **Se reparten los bits.** Un entrelazador desordena los bits de forma conocida. Así, una ráfaga de errores seguidos (por ejemplo, un hueco de señal) se convierte en errores sueltos repartidos por el bloque.
4. **El canal añade ruido.** Algunos bits llegan dudosos y otros cambiados.
5. **El receptor decodifica.** Estima cada bit con su grado de confianza y usa las reglas del código para encontrar la palabra válida más probable.
6. **El receptor comprueba el CRC.** Si cuadra, entrega los datos. Si no, el bloque se da por perdido y entra en juego la retransmisión. En redes móviles esa retransmisión combina la redundancia nueva con la recibida antes (ver [¿Cómo reparte una antena de telefonía móvil su capacidad?](../02_RedesMoviles/01-ComoReparteUnaAntenaSuCapacidad.md)).

La corrección ocurre en el paso 5 sin ningún mensaje de vuelta. Por eso se llama corrección «hacia delante».

### 2. Qué hace cada componente

**La paridad.** Es la pieza más simple. Un bit de paridad vale la suma XOR de un grupo de bits: 1 si el grupo tiene un número impar de unos y 0 si es par. Si un bit del grupo cambia, la paridad deja de cuadrar. Un solo bit de paridad detecta un error, pero no dice dónde está.

**El código de Hamming (7,4).** Richard Hamming lo publicó en 1950. Trabajaba con calculadoras de relés que se paraban ante cualquier fallo, y él contaba alrededor de un fallo por cada dos o tres millones de operaciones de relé (Hamming, 1950, introducción). Su idea fue usar varias paridades que se solapan.

En la versión de 7 bits hay 4 bits de datos y 3 de paridad. Las paridades ocupan las posiciones 1, 2 y 4. Cada una vigila las posiciones cuyo número en binario tiene un 1 en su lugar:

```text
Posición:      1    2    3    4    5    6    7
Contenido:     p1   p2   d1   p4   d2   d3   d4
p1 vigila:     1         3         5         7
p2 vigila:          2    3              6    7
p4 vigila:                    4    5    6    7
```

Al recibir, el decodificador repite las tres comprobaciones. Cada una da 0 si cuadra y 1 si falla. Leídas como un número binario (p4 p2 p1), dan la posición del bit erróneo. Si dan 000, no hay error detectable (Hamming, 1950, apartado 3).

Un ejemplo con los datos 1011:

```text
Datos:            d1=1  d2=0  d3=1  d4=1
p1 = d1⊕d2⊕d4 = 0     p2 = d1⊕d3⊕d4 = 1     p4 = d2⊕d3⊕d4 = 0
Palabra enviada:  0 1 1 0 0 1 1
Ruido en pos. 5:  0 1 1 0 1 1 1
Comprobaciones:   c1 = 1   c2 = 0   c4 = 1   →  101 en binario = 5
Corrección:       se invierte el bit 5  →  0 1 1 0 0 1 1
```

**La distancia mínima.** Hamming describió la capacidad de un código con un solo número: cuántos bits, como mínimo, separan dos palabras válidas. Con distancia 2 se detecta un error. Con distancia 3 se corrige uno. Con distancia 4 se corrige uno y se detectan dos (Hamming, 1950, apartado 5). En general, un código con distancia d corrige hasta ⌊(d − 1)/2⌋ errores por palabra.

**La decisión blanda.** El demodulador no tiene por qué decidir «0» o «1». Puede entregar un número que mide la confianza, llamado razón de verosimilitud logarítmica (LLR). Un valor muy positivo significa «casi seguro un 0». Un valor cercano a cero significa «no lo sé». El decodificador usa más información así. Los decodificadores LDPC del 5G trabajan con estos valores blandos (Sy, 2025, apartado II-D).

**Los códigos LDPC.** Robert Gallager los describió en su tesis doctoral de 1960 en el MIT. Son códigos de paridad, como el de Hamming, pero con miles de comprobaciones. Cada comprobación vigila solo unos pocos bits, y cada bit entra en pocas comprobaciones: de ahí «baja densidad». El decodificador funciona por rondas. Cada comprobación avisa a sus bits de lo que «cree» que deberían valer. Cada bit combina esos avisos con su propia LLR. Tras varias rondas, el bloque suele converger a una palabra válida.

**Los códigos polares.** Los usa el 5G para la información de control, que va en bloques cortos (3GPP TS 38.212, tablas 5.3-1 y 5.3-2). Se construyen de forma que algunas posiciones del bloque resultan muy fiables y otras muy poco fiables. Los datos van en las fiables y las demás se fijan a valores conocidos (Sy, 2025, apartado III).

**Los códigos Reed-Solomon.** No trabajan con bits sueltos, sino con símbolos de varios bits. En un código QR cada símbolo es un byte de 8 bits. Por eso toleran bien las ráfagas: una mancha que estropea 8 bits seguidos daña un solo símbolo. Denso Wave, creadora del QR, señala que también se usan en los CD de música (Denso Wave, «Error correction feature»).

### 3. Parámetros que importan

**Cuánto ayuda el código más simple.** Escenario: cada bit llega mal con probabilidad p, de forma independiente. Se comparan bloques de 4 bits de datos.

| Esquema | Bits enviados | Tasa | Bloque erróneo con p = 10⁻³ | Bloque erróneo con p = 10⁻² |
|---|---|---|---|---|
| Sin código | 4 | 1 | 4,0 × 10⁻³ | 3,9 × 10⁻² |
| Repetir cada bit 3 veces | 12 | 1/3 | 1,2 × 10⁻⁵ | 1,2 × 10⁻³ (aprox.) |
| Hamming (7,4) | 7 | 4/7 | 2,1 × 10⁻⁵ | 2,0 × 10⁻³ |

Cálculo propio con la distribución binomial. El bloque Hamming falla si hay 2 o más errores entre sus 7 bits. Con p = 10⁻³, Hamming reduce los bloques erróneos unas 190 veces y solo gasta 3 bits extra. La repetición triple consigue algo parecido, pero gasta 8.

La tabla supone la misma p con y sin código. En un enlace real no es así: con la misma potencia, enviar más bits deja menos energía por bit, y p sube. Por eso los ingenieros miden la «ganancia de codificación» en decibelios, comparando a igual energía por bit de información.

**Los códigos de los aparatos actuales.**

| Sistema | Código | Tamaño | Tasas | Fuente |
|---|---|---|---|---|
| 5G NR, datos | LDPC, grafo base 1 | Hasta 8448 bits de datos por bloque | De 1/3 a 8/9 | TS 38.212, 5.2.2; Sy, II-C |
| 5G NR, datos cortos o tasa baja | LDPC, grafo base 2 | Hasta 3840 bits de datos por bloque | De 1/5 a 2/3 | TS 38.212, 5.2.2; Sy, II-C |
| 5G NR, control | Polar | Hasta 512 bits (bajada) y 1024 (subida) | Variable | TS 38.212, 5.3; Sy, III-C |
| WiFi (IEEE 802.11) | LDPC | Palabras de 648, 1296 y 1944 bits | 1/2, 2/3, 3/4, 5/6 | IEEE 802.11-24/1992r2 |
| Código QR | Reed-Solomon | Símbolos de 8 bits | Niveles L, M, Q, H | Denso Wave; Keyence |
| Memoria flash (SSD, móvil) | BCH o LDPC | Depende del controlador | Depende del controlador | Cai et al., 2017, 2.3 |

Algunos detalles de la tabla:

- **Elección del grafo en 5G.** El grafo base 2 se usa si el bloque tiene como mucho 292 bits, si tiene como mucho 3824 bits con tasa ≤ 0,67, o si la tasa es ≤ 0,25. En los demás casos se usa el grafo base 1 (TS 38.212, apartado 6.2.2).
- **Tamaño de la matriz.** El grafo base 1 es una tabla de 46 × 68 que se «expande» con un factor de hasta 384 (Sy, II-C). La matriz de comprobaciones resultante llega a 17 664 filas por 26 112 columnas. Cada fila es una paridad que vigila solo unos pocos bits.
- **CRC en 5G.** Un bloque de transporte de más de 3824 bits lleva un CRC de 24 bits. Uno más pequeño lleva 16 bits (TS 38.212, apartado 6.2.1).
- **WiFi 8.** El borrador de IEEE 802.11bn añade una palabra LDPC más larga, de 3888 bits, con las mismas cuatro tasas (IEEE 802.11-24/1992r2). Es un borrador y puede cambiar.
- **QR.** Los niveles L, M, Q y H recuperan aproximadamente un 7 %, un 15 %, un 25 % y un 30 % del código (Keyence). El porcentaje se cuenta sobre el total de símbolos, incluidos los de corrección (Denso Wave). El nivel M es el más usado.

**Lo cerca que se puede llegar del límite.** Shannon demostró en 1948 que existen códigos que funcionan casi sin errores por debajo de la capacidad del canal. No dijo cómo construirlos. En 2001, Chung, Forney, Richardson y Urbanke diseñaron un código LDPC de tasa 1/2 cuyo umbral teórico queda a 0,0045 dB del límite de Shannon. En simulación, con bloques de 10⁷ bits, se quedaron a 0,04 dB con una tasa de error de bit de 10⁻⁶ (Chung et al., 2001; Chung, 2000, resumen). Los bloques de los móviles son mucho más cortos, así que en la práctica quedan más lejos.

### 4. Diagrama o flujo

```text
EMISOR
  datos (k bits) ──► + CRC ──► CODIFICADOR ──► n bits ──► ENTRELAZADOR ──► MODULADOR
                                (LDPC, polar,     │
                                 Reed-Solomon)    └─ tasa de código = k / n
                                                              │
                                                              ▼
                                                   CANAL: ruido, huecos, ráfagas
                                                              │
                                                              ▼
RECEPTOR
  DEMODULADOR ──► una LLR por bit ("0 casi seguro" … "no sé" … "1 casi seguro")
       │
       ▼
  DESENTRELAZADOR ──► las ráfagas quedan repartidas en errores sueltos
       │
       ▼
  DECODIFICADOR ──► rondas: comprobaciones ⇄ bits, hasta cumplir todas las paridades
       │
       ▼
  ¿CRC correcto? ── sí ──► datos al usuario
       │
       no ──► bloque perdido ──► retransmisión (fuera del alcance de este artículo)
```

## Límites, excepciones y casos reales

**Ningún código corrige todo.** Un código con distancia 3 corrige un error por palabra. Con dos errores, el Hamming (7,4) suele «corregir» un tercer bit y entrega una palabra válida, pero equivocada. Por eso los sistemas añaden un CRC aparte: el código corrige y el CRC confirma.

**Las ráfagas son el caso difícil.** Muchos códigos están pensados para errores sueltos. Un hueco de señal o un rayón en un disco produce muchos errores seguidos. Hay dos defensas: entrelazar los bits antes de enviarlos o usar códigos por símbolos, como Reed-Solomon. Los huecos de señal se explican en [¿Por qué la señal cambia tanto al mover el móvil unos centímetros?](03-PorQueLaCoberturaCambiaEnPocosCentimetros.md).

**La redundancia cuesta capacidad.** Con tasa 1/3, dos de cada tres bits enviados son redundancia. Por eso los aparatos ajustan la tasa a la calidad del canal: tasas bajas con mala señal y tasas cercanas a 1 con buena señal. Es la elección de modulación y codificación descrita en el artículo 00·02.

**Decodificar gasta energía y tiempo.** Un decodificador LDPC repite rondas hasta cumplir todas las paridades o agotar un máximo. El número de rondas no lo fija la norma, sino el diseño de cada chip. Más rondas corrigen más, pero suman retardo y consumo.

**Los bloques cortos están más lejos del límite.** Las cifras de Chung y colaboradores usan bloques de diez millones de bits. Un mensaje de control del 5G tiene decenas o cientos de bits. Con tan pocos bits, ningún código se acerca tanto a Shannon. Por eso el 5G usa códigos distintos para bloques cortos y largos.

**En la memoria flash el ruido crece con el uso.** Cada ciclo de escritura y borrado desgasta las celdas y sube la tasa de errores en bruto. El controlador corrige con BCH o LDPC (Cai et al., 2017, apartado 2.3). Cuando el código ya no da abasto, la página deja de ser fiable. El desgaste se trata en [¿Qué ocurre en las celdas de memoria flash cuando borras una foto?](../06_Almacenamiento/01-QuePasaEnLaFlashCuandoBorrasUnaFoto.md).

## Consecuencias prácticas

- **La cobertura no cae de golpe por un bit.** Con poca señal, el móvil baja la tasa de código y sigue funcionando más despacio. Sin códigos correctores, una SNR algo peor bastaría para cortar el enlace.
- **Las retransmisiones son la excepción, no la regla.** Pedir que se repita un bloque cuesta un viaje de ida y vuelta. Corregir en el receptor evita la mayoría de esas esperas. TCP sigue teniendo su propio mecanismo para los paquetes que se pierden del todo ([¿Cómo entrega TCP los datos en orden?](../04_TransferenciaDeDatos/01-ComoEntregaTCPLosDatosEnOrden.md)).
- **Un QR con logotipo en medio se sigue leyendo.** El logo tapa parte del código, y la corrección Reed-Solomon reconstruye lo tapado si el daño no supera el nivel elegido. Un nivel más alto aguanta más daño, pero el QR tiene que ser más grande para los mismos datos (Denso Wave).
- **Para quien diseña un enlace, el código es parte del presupuesto.** La ganancia de codificación equivale a varios decibelios de señal. Eso se traduce en más alcance o en menos potencia de emisión con la misma fiabilidad.

## Preguntas frecuentes

### ¿Es lo mismo que una suma de comprobación o un CRC?

No. Un CRC solo detecta que algo ha cambiado. No dice qué ni dónde. Un código corrector añade redundancia suficiente para localizar y deshacer los errores. Los sistemas reales usan los dos: el código corrige y el CRC confirma que la corrección es buena.

### ¿Por qué no repetir cada bit tres veces y votar?

Funciona, pero gasta mucho. La repetición triple tiene tasa 1/3 y corrige un error cada 3 bits. El Hamming (7,4) tiene tasa 4/7 y corrige un error cada 7 bits, con una fiabilidad parecida en la tabla de arriba. Los códigos LDPC y polares van mucho más allá: tasas altas y bloques grandes que se acercan al límite de Shannon.

### ¿Es lo mismo que la retransmisión?

No. La retransmisión (ARQ) pide al emisor que vuelva a enviar el bloque. Necesita un canal de vuelta y añade el retardo de un viaje de ida y vuelta. La corrección hacia delante actúa solo en el receptor. Las redes móviles combinan las dos: corrigen lo que pueden y piden más redundancia para lo que no.

### ¿Tiene algo que ver con el cifrado?

No. El cifrado oculta el contenido a quien no tiene la clave. La corrección de errores protege el contenido del ruido y no oculta nada: las reglas del código son públicas. En un móvil, los datos se cifran en capas superiores y la corrección se aplica después, en la capa física.

## Fuentes

- R. W. Hamming. «Error Detecting and Error Correcting Codes». *The Bell System Technical Journal*, vol. 29, n.º 2, pp. 147-160, abril de 1950. Motivación con calculadoras de relés (introducción), código corrector de un error con paridades en posiciones 1, 2 y 4 y ejemplo de 7 bits (apartado 3), modelo geométrico y distancia mínima (apartado 5). Copia: <https://zoo.cs.yale.edu/classes/cs323/doc/Hamming.pdf> · Archivo: <https://archive.org/details/bstj29-2-147>
- C. E. Shannon. «A Mathematical Theory of Communication». *The Bell System Technical Journal*, vol. 27, 1948. Teorema de codificación para canales con ruido. Copia: <https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf>
- R. G. Gallager. *Low Density Parity Check Codes*. Tesis doctoral (Sc.D.), Massachusetts Institute of Technology, 1960. <https://dspace.mit.edu/handle/1721.1/11804>
- 3GPP. *TS 38.212: NR; Multiplexing and channel coding*, versión 16.14.0 (ETSI TS 138 212). Tamaño máximo de bloque LDPC (apartado 5.2.2), códigos por canal (apartado 5.3, tablas 5.3-1 y 5.3-2), CRC del bloque de transporte (apartado 6.2.1), elección del grafo base (apartado 6.2.2). <https://www.etsi.org/deliver/etsi_ts/138200_138299/138212/16.14.00_60/ts_138212v161400p.pdf>
- M. Sy. «Demystifying 5G Polar and LDPC Codes: A Comprehensive Review and Foundations». arXiv:2502.11053v2, 2025. Dimensiones y tasas de los grafos base y factores de expansión (apartado II-C), decodificación por propagación de creencias con valores blandos (apartado II-D), longitudes máximas de los códigos polares (apartado III-C). <https://arxiv.org/html/2502.11053v2>
- IEEE 802.11 Working Group. *Doc. IEEE 802.11-24/1992r2: PDT PHY Longer LDPC Coding* (TGbn), noviembre de 2024. Longitudes LDPC existentes (648, 1296 y 1944 bits), tasas 1/2, 2/3, 3/4 y 5/6, y nueva longitud de 3888 bits propuesta para 802.11bn. <https://mentor.ieee.org/802.11/dcn/24/11-24-1992-02-00bn-pdt-phy-longer-ldpc-coding.docx>
- S.-Y. Chung, G. D. Forney Jr., T. Richardson, R. Urbanke. «On the design of low-density parity-check codes within 0.0045 dB of the Shannon limit». *IEEE Communications Letters*, vol. 5, n.º 2, pp. 58-60, 2001. DOI: [10.1109/4234.905935](https://doi.org/10.1109/4234.905935). Ficha: <https://infoscience.epfl.ch/record/95797>
- S.-Y. Chung. *On the construction of some capacity-approaching coding schemes*. Tesis doctoral, MIT, 2000. Resumen con el umbral de 0,0045 dB y la simulación a 0,04 dB con bloques de 10⁷ bits y tasa de error de 10⁻⁶. <https://dspace.mit.edu/handle/1721.1/8981>
- Denso Wave. «Error correction feature». Uso de Reed-Solomon en el QR, porcentajes sobre el total de palabras de código, nivel M como el más habitual y uso en CD de música. <https://www.qrcode.com/en/about/error_correction.html>
- Keyence. «What is a QR code?». Tabla de niveles de corrección L (7 %), M (15 %), Q (25 %) y H (30 %). <https://www.keyence.com/ss/products/auto_id/codereader/basic_2d/qr.jsp>
- Y. Cai, S. Ghose, E. F. Haratsch, Y. Luo, O. Mutlu. «Error Characterization, Mitigation, and Recovery in Flash-Memory-Based Solid-State Drives». *Proceedings of the IEEE*, vol. 105, n.º 9, 2017 (arXiv:1706.08642). Códigos BCH y LDPC en los controladores de flash (apartado 2.3). <https://arxiv.org/pdf/1706.08642>
