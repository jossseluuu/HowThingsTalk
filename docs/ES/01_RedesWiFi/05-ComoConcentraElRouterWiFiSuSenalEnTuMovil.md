---
title: "¿Cómo concentra el router WiFi su señal en tu móvil si sus antenas no se mueven?"
section: "01_RedesWiFi"
language: "es"
status: "published"
order: 5
depth: "intermediate"
summary: "Un router WiFi con varias antenas puede enviar la misma señal por todas a la vez, con un pequeño desfase y una potencia distinta en cada una, para que las copias se sumen en fase justo donde está tu móvil. Para saber qué desfases usar, el router manda primero un paquete de sondeo sin datos. El móvil mide cómo le ha llegado desde cada antena y devuelve un resumen comprimido de esa medida. A eso se le llama formación de haz (beamforming). La medida caduca en cuanto el móvil o lo que lo rodea se mueve unos centímetros, así que el sondeo se repite cada pocas decenas de milisegundos."
prerequisites:
  - "Por qué la señal cambia al mover el móvil unos centímetros: ecos y desvanecimiento (artículo 00·03)"
  - "Qué son las subportadoras OFDM (artículo 00·05)"
  - "Qué es una MCS y cómo elige el WiFi su velocidad (artículo 01·04)"
  - "Qué son el decibelio y el dBm (glosario)"
translation: "../../EN/01_WiFiNetworks/05-HowAWiFiRouterFocusesItsSignalOnYourPhone.md"
---

# ¿Cómo concentra el router WiFi su señal en tu móvil si sus antenas no se mueven?

## Pregunta y encuadre

Muchos routers WiFi anuncian *beamforming*, «formación de haz». La palabra sugiere un foco que gira hacia ti. Pero las antenas del router están fijas, y a menudo escondidas dentro de la carcasa. ¿Cómo puede entonces el router concentrar su señal en tu móvil y no en el de tu vecino? ¿Y cómo sabe dónde estás?

Este artículo explica la formación de haz explícita de IEEE 802.11ac (WiFi 5) y 802.11ax (WiFi 6): qué hace el router con sus antenas, cómo le cuenta el móvil lo que ha medido y por qué esa información caduca tan rápido.

- **Profundidad:** intermedia. Aparecen matrices, pero no hace falta operar con ellas. Hay cifras en decibelios, microsegundos y bytes.
- **Conocimientos previos:** ayuda saber por qué la señal cambia mucho al moverse unos centímetros, explicado en [¿Por qué la señal cambia tanto al mover el móvil unos centímetros?](../00_Fundamentos/03-PorQueLaCoberturaCambiaEnPocosCentimetros.md), y qué son las subportadoras, explicado en [¿Por qué el WiFi y el 5G reparten su señal en muchas subportadoras estrechas?](../00_Fundamentos/05-PorQueWiFiY5GRepartenLaSenalEnSubportadoras.md). La relación entre la señal y la velocidad está en [¿Cómo decide el WiFi a qué velocidad enviar cada trama?](04-ComoDecideElWiFiAQueVelocidadEnviar.md).
- **Fuera de alcance:** enviar a varios móviles a la vez con las mismas antenas (MU-MIMO) más allá de una mención, el reparto en subportadoras entre usuarios (OFDMA), la formación de haz por sectores de WiFi a 60 GHz (802.11ad/ay), que funciona de otra manera, y la comparación entre routers concretos.

## Respuesta corta

El router no apunta nada: emite la misma señal por todas sus antenas con desfases calculados para que las copias se sumen en el punto exacto donde está tu móvil, y esos desfases salen de una medida que el propio móvil le devuelve.

### Resumen de 60 segundos

Una onda de radio que sale de dos antenas a la vez llega a cada punto del espacio como dos copias. Si llegan en fase, se suman. Si llegan desfasadas, se restan. Con una sola antena, el router no controla nada de eso. Con cuatro, sí puede elegir: retrasa un poco la señal en unas antenas y la adelanta en otras, de forma que en tu móvil todas las copias coincidan.

El problema es que el router no sabe qué desfases hacen falta. La respuesta depende de las paredes, de los muebles y de cómo sujetas el teléfono. Así que pregunta. Envía un anuncio y, 16 µs después, un paquete de sondeo sin datos (NDP). Ese paquete lleva unas secuencias conocidas que permiten al móvil medir cómo le llega la señal desde cada antena, subportadora a subportadora. El móvil resume esa medida en unos cuantos ángulos por subportadora y la devuelve. Con ella, el router calcula los pesos de cada antena y los aplica a los paquetes siguientes.

La ganancia ideal crece con el número de antenas: unos 3 dB cada vez que se duplican. En una simulación de MathWorks con 4 antenas en el router y 2 en el móvil, la potencia recibida del flujo principal pasó de 0,73 a 2,08 W en las unidades de la simulación: unos 4,5 dB más, según un cálculo propio con sus cifras.

La medida caduca deprisa. Si el móvil se mueve unos centímetros, los ecos cambian y los desfases dejan de servir. Por eso el sondeo se repite, y cada sondeo cuesta tiempo de aire.

## Modelo mental

Imagina cuatro altavoces fijos en una sala con mucho eco. Quieres que una persona sentada en una butaca concreta oiga la música lo más fuerte posible. No puedes girar los altavoces. Lo que sí puedes hacer es retrasar unas milésimas la música en cada uno. Si aciertas, las ondas de los cuatro llegan a esa butaca a la vez, con los ecos incluidos, y se refuerzan. Para acertar, pones un pitido de prueba por cada altavoz y le pides a la persona que te diga cómo le ha llegado cada uno. Con esa respuesta ajustas los retrasos.

Los altavoces son las antenas del router. El pitido de prueba es el paquete de sondeo. La respuesta de la persona es el informe que devuelve el móvil.

**Dónde se rompe la analogía.** Con el sonido hay un solo ajuste para toda la música. En WiFi, la señal se reparte en cientos de subportadoras, y cada una tiene sus propios desfases porque los ecos afectan distinto a cada frecuencia. El router calcula un juego de pesos por subportadora o por grupo de subportadoras. Además, no hay un «haz» con forma de cono que apunte a una dirección. En una casa, la mayor parte de la señal llega por reflexiones. Lo que se forma es un patrón de interferencia con un máximo en el sitio exacto de tu antena. A pocos centímetros de ahí, el refuerzo puede desaparecer.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

En la formación de haz explícita, el emisor se llama *beamformer* (normalmente el router) y el receptor, *beamformee* (normalmente el móvil). La secuencia de 802.11ac es esta (Cisco, 2012; iFOR, 2022):

1. **Anuncio (NDPA).** El router envía una trama de anuncio de paquete nulo, *Null Data Packet Announcement*. Lleva la dirección del móvil o móviles que deben medir y qué tipo de informe se pide.
2. **Sondeo (NDP).** Un SIFS después, 16 µs, el router envía un paquete sin datos. Solo lleva el preámbulo. En él van unos campos de entrenamiento (VHT-LTF en 802.11ac, HE-LTF en 802.11ax) que salen por cada antena con un patrón conocido.
3. **Medida.** El móvil compara lo que recibe con lo que sabe que se envió. Obtiene, para cada subportadora, cómo ha llegado la señal de cada antena del router a cada antena suya: amplitud y fase. Es la matriz de canal **H**.
4. **Compresión.** El móvil no devuelve **H** entera. Calcula a partir de ella la matriz **V**, que dice qué combinación de antenas conviene usar, y la describe con unos pocos ángulos cuantificados.
5. **Informe.** Un SIFS después del NDP, el móvil responde con una trama *Compressed Beamforming*. Incluye los ángulos y la relación señal-ruido media de cada flujo. Si había varios móviles en el anuncio, el router pide el informe a los demás uno por uno con una trama de sondeo (*poll*).
6. **Uso.** El router convierte los ángulos de nuevo en una matriz y la aplica como matriz de direccionamiento (*steering matrix*) a cada subportadora de los paquetes de datos siguientes.
7. **Repetición.** Cuando la medida envejece, el router vuelve al paso 1.

En 802.11ax el procedimiento es el mismo para un móvil. Para varios, el router puede pedir todos los informes a la vez con una trama de disparo (*trigger*), y los móviles responden en paralelo (iFOR, 2022).

### 2. Qué hace cada componente

**Las antenas y sus pesos.** Cada antena del router emite la misma señal multiplicada por un número complejo distinto: un factor de amplitud y un giro de fase. A ese número se le llama peso. Con 4 antenas y una subportadora hay 4 pesos. Si los pesos compensan justo los desfases que el camino de radio introduce hasta el móvil, las cuatro copias llegan en fase y se suman. Ninguna antena se mueve; todo ocurre en el procesado digital antes del convertidor.

**La ganancia de array.** Sumar copias en fase aumenta la potencia útil sin aumentar la potencia total emitida. Tse y Viswanath lo llaman ganancia de potencia o ganancia de array y la cuantifican en 3 dB por cada vez que se duplica el número de antenas (Tse y Viswanath, 2005, apartado 3.3.1, para la combinación en el receptor; con el canal conocido en el emisor, la cuenta es la misma). Con 4 antenas, el límite ideal frente a una sola es de unos 6 dB. En espacio libre, 6 dB equivalen a doblar la distancia, como explica [el artículo 00·01](../00_Fundamentos/01-PorQueMasFrecuenciaLlegaMenosLejos.md). En la práctica se queda en menos, porque la medida nunca es perfecta.

**La matriz V y los flujos.** Si el móvil tiene varias antenas, el router puede enviar varios flujos de datos a la vez (MIMO). El móvil descompone **H** con la descomposición en valores singulares, una operación estándar de álgebra lineal. El resultado separa el canal en «caminos» independientes ordenados de más fuerte a más débil. Las primeras columnas de **V** dicen con qué pesos alimentar las antenas para usar esos caminos (MathWorks, *802.11ac Transmit Beamforming*). Por eso, en la simulación de MathWorks, el primer flujo gana mucho y el segundo casi nada: el segundo camino del canal es más débil.

**La compresión con ángulos.** **V** tiene una propiedad útil: sus columnas son perpendiculares entre sí y miden 1. Una matriz así se puede describir solo con ángulos, mediante rotaciones de Givens. La norma define dos tipos de ángulo, φ y ψ. El número de ángulos por subportadora es Nc × (2Nr − Nc − 1), donde Nr es el número de antenas del router y Nc el de flujos (iFOR, 2022). Con 4 antenas y 1 flujo son 6 ángulos. Con 4 antenas y 2 flujos, 10.

**La cuantificación.** Cada ángulo se envía con pocos bits. Para un solo usuario, 802.11ax permite dos resoluciones: 4 bits para φ y 2 para ψ, o 6 bits para φ y 4 para ψ (MathWorks, *802.11ax Compressed Beamforming*, citando la tabla 9-29a de IEEE 802.11ax-2021). Para MU-MIMO el informe lleva más detalle (Cisco, 2012), porque allí un error de fase deja pasar interferencia hacia el otro usuario.

**La agrupación de subportadoras.** Las subportadoras vecinas tienen canales parecidos. El móvil puede informar solo de una de cada Ng y el router interpola el resto. 802.11 contempla Ng = 1, 2, 4 y 16; 802.11ax usa 4 o 16 (iFOR, 2022; MathWorks, citando el apartado 9.4.1.65 de IEEE 802.11ax-2021).

**Las capacidades.** El sondeo es opcional en la norma (Cisco, 2012). Cada aparato anuncia en su campo de capacidades (VHT Capabilities en IEEE 802.11-2020) si puede actuar como *beamformer*, como *beamformee* o como ambos. Si el móvil no sabe responder al sondeo, el router no recibe informe y no puede usar este método con él.

### 3. Parámetros que importan

| Parámetro | Valor | Fuente |
|---|---|---|
| Separación entre NDPA, NDP e informe | SIFS = 16 µs | iFOR, 2022 |
| Duración del NDPA (modelo del artículo) | 28 µs | iFOR, 2022 |
| Tiempo de sondear un móvil de una antena en 80 MHz | unos 250 µs | Cisco, 2012 |
| Tamaño del informe, router de 4 antenas | de 180 a 1800 bytes, según antenas del móvil y compresión | Cisco, 2012 |
| Bits por ángulo (φ, ψ), un usuario | (4, 2) o (6, 4) | IEEE 802.11ax-2021, vía MathWorks |
| Agrupación de subportadoras en 802.11ax | Ng = 4 o 16 | IEEE 802.11ax-2021, vía MathWorks |
| Ganancia de array ideal | unos 3 dB por cada duplicación de antenas | Tse y Viswanath, 2005 |
| Intervalo de sondeo que maximiza el caudal (MU-MIMO, laboratorio) | 10–20 ms con gente moviéndose; 50–100 ms en entorno quieto | Ma *et al.*, 2017 |

**Una cuenta de tamaño.** Caso: router de 4 antenas, móvil con 2 flujos, resolución (6, 4) y canal de 80 MHz. Son 10 ángulos por subportadora: 5 de tipo φ a 6 bits y 5 de tipo ψ a 4 bits, 50 bits en total. Con Ng = 4 y unas 60 subportadoras informadas, salen unos 3000 bits, cerca de 380 bytes. Sin agrupar, con unas 250, unos 1500 bytes. Es un cálculo propio de orden de magnitud y encaja con el intervalo que da Cisco.

**El coste en tiempo.** Cisco estima que los 250 µs de un sondeo habrían bastado para enviar unos 13 000 bytes más a 433 Mbit/s. Si un sondeo se repite cada 10 ms, ocupa del orden del 2,5 % del tiempo de aire para un solo móvil. Es una cuenta propia; el coste real depende del número de móviles, de su número de antenas y del ancho del canal.

### 4. Diagrama o flujo

```text
 Router (4 antenas)                                    Móvil (2 antenas)
        │                                                      │
        │── NDPA: «móvil X, mide y responde» ─────────────────→│
        │                    16 µs (SIFS)                      │
        │── NDP: solo preámbulo, campos LTF por antena ───────→│  mide H
        │                    16 µs (SIFS)                      │  por subportadora
        │←───── Compressed Beamforming: ángulos φ, ψ + SNR ────│  calcula V
        │                                                      │  y la comprime
 reconstruye V,                                                │
 pesos por subportadora                                        │
        │== datos con pesos: las copias se suman en el móvil ==→│
        │== datos con pesos ===================================→│
        │        … decenas de milisegundos después …           │
        │── NDPA ─────────────────────────────────────────────→│  (nuevo sondeo)
```

```text
 Sin pesos (todas las antenas igual)       Con pesos calculados
   antena 1 ──┐                              antena 1 ·w1 ──┐
   antena 2 ──┼── ecos ──→ copias con        antena 2 ·w2 ──┼── ecos ──→ copias
   antena 3 ──┤          fases al azar:      antena 3 ·w3 ──┤          en fase:
   antena 4 ──┘          a veces se restan   antena 4 ·w4 ──┘          se suman
```

## Límites, excepciones y casos reales

- **La medida caduca.** Basta con mover el móvil media longitud de onda, unos 3 cm a 5 GHz, para que el patrón de ecos cambie de forma notable, como explica [el artículo 00·03](../00_Fundamentos/03-PorQueLaCoberturaCambiaEnPocosCentimetros.md). Una persona que cruza la habitación también lo cambia. En los experimentos de laboratorio de Ma *et al.*, con gente en movimiento, la calidad de la señal en MU-MIMO cayó mucho más deprisa que en un entorno quieto. El intervalo de sondeo que daba más caudal fue de 10 a 20 ms con movimiento y de 50 a 100 ms sin él.
- **Sondear más no siempre es mejor.** Cada sondeo ocupa el canal sin transportar datos. Un router que sondea demasiado pierde lo que gana. Uno que sondea poco usa pesos viejos, que pueden ser peores que no usar ninguno. Cuántas veces sondea cada router comercial no es público (no verificado).
- **La ganancia depende del móvil.** Con un móvil de una sola antena y un único flujo, el router puede concentrar toda la ganancia en ese flujo. Con dos flujos, la potencia se reparte y el segundo flujo puede ganar poco, como en la simulación de MathWorks.
- **802.11n no llegó a funcionar entre marcas.** 802.11n (WiFi 4) definía varias formas incompatibles de formación de haz con ayuda del cliente. Según Cisco, la industria no adoptó ninguna. 802.11ac dejó una sola, la del sondeo NDP con informe comprimido, que es la que describe este artículo. El sondeo de 802.11ac no es compatible con el de 802.11n (Cisco, 2012).
- **La formación de haz implícita.** Un router puede intentar estimar el canal a partir de las tramas que le envía el móvil, sin pedirle nada. Se apoya en que el canal de ida y el de vuelta son parecidos. Pero cada cadena de radio introduce sus propios desfases, que habría que calibrar. 802.11ac no estandarizó este método, y las versiones que existen son propias de cada fabricante (Cisco, 2012).
- **El informe va sin cifrar.** Las tramas de informe viajan sin cifrar. Cualquiera cerca puede leer los ángulos. Un preprint de 2026, todavía no revisado por pares, los usa para detectar movimiento de personas (arXiv 2611.16185). El informe describe el canal de radio, no el contenido de tus datos.
- **No sirve para tramas de difusión.** Las balizas y otras tramas dirigidas a todos no pueden llevar pesos pensados para un solo receptor.

## Consecuencias prácticas

- **Las antenas no tienen que «apuntar».** Girar las antenas externas del router cambia su polarización y su diagrama individual, pero no es lo que hace la formación de haz. Esa parte la hace el procesado digital.
- **Más señal útil, más velocidad.** Unos decibelios más en el receptor permiten al algoritmo del [artículo 01·04](04-ComoDecideElWiFiAQueVelocidadEnviar.md) subir de MCS. El efecto se nota más en el borde de la cobertura que junto al router.
- **Funciona mejor con aparatos quietos.** Un portátil sobre una mesa aprovecha más el sondeo que un móvil que llevas andando por la casa, porque sus pesos siguen siendo válidos durante más tiempo.
- **Es la base de MU-MIMO.** Para enviar a dos móviles a la vez con las mismas antenas, el router necesita saber el canal de cada uno con mucha precisión. Así puede reforzar la señal en uno y anularla en el otro. Sin sondeo no hay MU-MIMO (Cisco, 2012).
- **Para quien diseña:** el equilibrio está entre la frescura de la medida y el tiempo de aire. Agrupar subportadoras y cuantificar con menos bits abarata el informe, a cambio de pesos menos exactos.

## Preguntas frecuentes

### ¿Es lo mismo que MIMO?

No exactamente. MIMO es usar varias antenas en los dos extremos para enviar varios flujos a la vez. La formación de haz es una forma de alimentar esas antenas con pesos calculados a partir del canal. Se puede hacer formación de haz con un solo flujo, y se puede hacer MIMO sin formación de haz, por ejemplo repartiendo la señal entre las antenas sin conocer el canal.

### ¿El router sabe en qué dirección estoy?

No le hace falta y, en general, no lo sabe. Lo que conoce es una matriz de números complejos por subportadora. En una casa, esa matriz mezcla el camino directo con muchos rebotes. El máximo de señal cae donde está tu antena, pero no tiene por qué haber un cono que apunte hacia ti.

### ¿Se parece a lo que hace una antena 5G?

El principio es el mismo: varias antenas con pesos distintos. Cambia cómo se mide el canal y cómo se informa de él. Las redes móviles tienen sus propias señales de referencia y sus propios informes, definidos por 3GPP, y en ondas milimétricas usan barridos de haces. Este artículo se limita al WiFi.

## Fuentes

- IEEE. *IEEE Std 802.11ax-2021: Enhancements for High-Efficiency WLAN*. Define el sondeo HE, la cuantificación de ángulos (tabla 9-29a) y la agrupación de subportadoras (apartado 9.4.1.65). <https://standards.ieee.org/standard/802_11ax-2021/>
- IEEE. *IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications*. Incluye el sondeo VHT de 802.11ac y el informe *Compressed Beamforming*. <https://standards.ieee.org/ieee/802.11/7028/>
- Cisco. *802.11ac: The Fifth Generation of Wi-Fi*. Libro blanco técnico, agosto de 2012, apartados 2.3.3 y 2.3.9 y apéndice. Copia consultada: <https://dmdc.unimap.edu.my/images/pdf/802.11ac-Cisco-White-Paper.pdf>
- MathWorks. *802.11ac Transmit Beamforming*. Simulación 4×2 en 20 MHz con canal TGac modelo B: potencia por flujo y EVM con y sin formación de haz. <https://www.mathworks.com/help/wlan/ug/802-11ac-transmit-beamforming.html>
- MathWorks. *802.11ax Compressed Beamforming Packet Error Rate Simulation*. Resoluciones de los ángulos y agrupación de subportadoras en 802.11ax. <https://www.mathworks.com/help/wlan/ug/802-11ax-compressed-beamforming-packet-error-rate-simulation.html>
- D. Tse, P. Viswanath. *Fundamentals of Wireless Communication*. Cambridge University Press, 2005. Capítulo 3, apartado 3.3.1 (ganancia de array). <https://web.stanford.edu/~dntse/Chapters_PDF/Fundamentals_Wireless_Communication_chapter3.pdf>
- X. Ma, Q. Gao, J. Wang, V. Marojevic, J. H. Reed. «Dynamic Sounding for Multi-User MIMO in Wireless LANs». 2017. <https://arxiv.org/abs/1812.01234>
- iFOR. «Intelligent Feedback Overhead Reduction (iFOR) in Wi-Fi 7 and Beyond». 2022. Secuencia de sondeo, número de ángulos y parámetros de tiempo (tabla I). <https://arxiv.org/abs/2203.04493>
- «Enabling Versatile Human Sensing through Wi-Fi Beamforming Feedback». Preprint, 2026. Pasos del sondeo y envío sin cifrar del informe. <https://arxiv.org/abs/2611.16185>
