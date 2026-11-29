---
title: "¿Cómo consigue el móvil hablar por primera vez con una antena que todavía no lo conoce?"
section: "02_RedesMoviles"
language: "es"
status: "published"
order: 4
depth: "intermediate"
summary: "Para hablar con una antena que no lo conoce, el móvil usa el acceso aleatorio. Emite un preámbulo, una secuencia elegida al azar entre 64, en un instante reservado para todos. La antena detecta el preámbulo, mide su retraso y responde con una corrección de tiempo, un permiso de transmisión y una identidad provisional. Si dos móviles eligieron el mismo preámbulo, un último intercambio decide quién se queda el turno."
prerequisites:
  - "Cómo reparte una antena su capacidad: estación base, canal de control PDCCH, identificadores RNTI y avance temporal (artículo 02·01)"
  - "Relación señal-ruido y pérdida de trayecto (artículos 00·01 y 00·02)"
translation: "../../EN/02_CellularNetworks/04-HowAPhoneFirstTalksToACellTower.md"
---

# ¿Cómo consigue el móvil hablar por primera vez con una antena que todavía no lo conoce?

## Pregunta y encuadre

En una celda móvil, nadie transmite hacia la antena sin permiso. La estación base reparte cada casilla de tiempo y frecuencia, y cada móvil espera su turno. Pero hay un problema de arranque. Para pedir un turno hay que hablar con la antena, y para hablar hace falta un turno. Además, la antena no sabe que ese móvil existe, ni a qué distancia está, ni con cuánta potencia debería emitir.

La pregunta es cómo se rompe ese círculo. El mecanismo se llama acceso aleatorio (*random access*). El móvil lo usa al encenderse, al salir del reposo para contestar un aviso, al llegar a una antena nueva en un traspaso y en varios casos más. Los artículos anteriores de esta sección lo dan por hecho. Este lo explica con la norma 5G NR de 3GPP. El 4G (LTE) usa el mismo esquema de cuatro mensajes, con otros parámetros.

- **Profundidad:** intermedia. Hay dos fórmulas sencillas y varios cálculos con números.
- **Conocimientos previos:** la estación base, el canal de control PDCCH, los identificadores RNTI y el avance temporal, explicados en [¿Cómo reparte una antena de telefonía móvil su capacidad entre todos los móviles conectados a la vez?](01-ComoReparteUnaAntenaSuCapacidad.md). Ayuda saber qué es la pérdida de trayecto, de [¿Por qué una señal de radio de más frecuencia llega menos lejos?](../00_Fundamentos/01-PorQueMasFrecuenciaLlegaMenosLejos.md).
- **Fuera de alcance:** cómo detecta el móvil la celda y lee su información de sistema antes de empezar, la seguridad y la autenticación que vienen después, y la recuperación de haz en detalle.

## Respuesta corta

El móvil grita una secuencia elegida al azar en un hueco reservado para todos, la antena deduce de ese grito a qué distancia está y le contesta con un permiso para hablar, y un último intercambio deshace el empate si dos móviles gritaron lo mismo.

### Resumen de 60 segundos

Cada celda reserva, de forma periódica, unos huecos de tiempo y frecuencia en los que cualquiera puede transmitir sin permiso. Son las ocasiones de acceso aleatorio. En cada ocasión caben 64 secuencias distintas, llamadas preámbulos.

El móvil elige un preámbulo al azar y lo emite. Calcula la potencia a partir de lo débil que oye la antena. Si nadie contesta, lo repite con un poco más de potencia.

La antena detecta qué preámbulo ha llegado y con cuánto retraso. Con ese retraso calcula cuánto debe adelantar el móvil sus transmisiones. Responde con tres cosas: la corrección de tiempo, un permiso para enviar un primer mensaje y una identidad provisional.

El problema es que la antena no sabe quién emitió el preámbulo. Si dos móviles eligieron el mismo en la misma ocasión, los dos creen que la respuesta es suya. Los dos envían su primer mensaje, que incluye una identidad propia. La antena devuelve la identidad que ha conseguido leer. El móvil que la reconoce se queda el turno. El otro vuelve a empezar tras una espera aleatoria.

## Modelo mental

Imagina una sala de conferencias con un moderador. Las preguntas se hacen por turnos, pero cada pocos minutos el moderador abre un momento de «manos arriba». En ese momento, quien quiera puede decir en voz alta un número del 1 al 64. El moderador oye «¡23!» desde el fondo de la sala. No ve quién lo ha dicho, pero sí de dónde viene la voz. Responde: «El 23: hable más cerca del micrófono y pregunte en el turno 5». En el turno 5, la persona dice su nombre. El moderador repite el nombre que ha entendido. Si dos personas dijeron «23», solo una oye su nombre repetido. La otra espera y vuelve a probar.

El momento de «manos arriba» es la ocasión de acceso aleatorio. El número es el preámbulo. «Hable más cerca» es la corrección de tiempo. El turno 5 es el permiso. Repetir el nombre es la resolución de la contienda.

**Dónde se rompe la analogía.** En la sala, dos voces que dicen números distintos a la vez se pisan. En la radio no: los 64 preámbulos están construidos para no confundirse aunque lleguen superpuestos. La antena puede detectar varios a la vez en la misma ocasión. Además, el moderador corrige la distancia con el volumen. La antena la corrige con el tiempo: le dice al móvil cuántos microsegundos antes debe transmitir.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

**Cuándo se usa.** La norma enumera los casos que disparan un acceso aleatorio (TS 38.300, apartado 9.2.6):

- acceso inicial desde el reposo (RRC_IDLE);
- restablecimiento de una conexión perdida;
- reanudación desde el estado inactivo (RRC_INACTIVE);
- llegada de datos estando conectado pero sin sincronismo de subida;
- llegada de datos de subida sin recursos para la petición de planificación (SR), o fallo de esa petición;
- traspaso a otra celda;
- petición de información de sistema bajo demanda;
- recuperación tras perder el haz;
- otros dos casos más específicos: alinear el tiempo de un grupo de portadoras secundarias y fallos de escucha previa en espectro compartido.

**Antes de empezar.** El móvil ya ha detectado la celda por sus bloques de sincronización (SSB) y ha leído su información de sistema. Esa información le dice dónde están las ocasiones de acceso aleatorio, qué preámbulos puede usar y qué ocasiones corresponden a cada haz (TS 38.300, apartado 5.3.4).

**La secuencia de cuatro mensajes, con contienda** (TS 38.300, apartado 9.2.6; TS 38.321, apartados 5.1.1 a 5.1.5):

1. **Mensaje 1: preámbulo.** El móvil elige un haz, un preámbulo al azar y la siguiente ocasión de ese haz. Lo emite por el canal de acceso aleatorio (PRACH).
2. **Mensaje 2: respuesta (RAR).** La estación base contesta por el canal de datos de bajada, anunciado en el canal de control. La respuesta lleva el número del preámbulo detectado, la corrección de tiempo, un permiso de subida y una identidad provisional.
3. **Mensaje 3: primera transmisión planificada.** El móvil usa ese permiso para enviar un mensaje que lo identifica. En el acceso inicial es la petición de conexión de radio (RRC), que lleva una identidad del móvil.
4. **Mensaje 4: resolución de la contienda.** La estación base devuelve la identidad que ha recibido. El móvil que la reconoce ha ganado. Su identidad provisional pasa a ser su identificador en la celda, el C-RNTI.

### 2. Qué hace cada componente

**Los preámbulos.** En cada ocasión de acceso aleatorio hay 64 preámbulos (TS 38.211, apartado 6.3.3.1). Se generan a partir de secuencias de Zadoff-Chu: secuencias de números complejos con una propiedad útil. Una versión desplazada en el tiempo de la misma secuencia casi no se parece a la original. Por eso, desplazar una secuencia raíz da varios preámbulos distintos. Si una raíz no da para 64, se toman más raíces consecutivas (TS 38.211, apartado 6.3.3.1). La longitud de la secuencia es de 839 muestras en los formatos largos y de 139 en los cortos. La versión 16 añade 571 y 1151 (TS 38.211, apartado 6.3.3.1).

**Por qué sirven para medir la distancia.** La estación base compara lo que recibe con cada preámbulo posible. Cuando coincide, aparece un pico. La posición de ese pico en el tiempo indica cuánto ha tardado la señal en llegar. Esa es la base del avance temporal. La norma no fija cómo hace la estación base esa detección: es diseño de cada fabricante.

**La elección del haz.** El móvil mide la potencia recibida de cada bloque de sincronización (SS-RSRP). Si alguno supera un umbral que fija la red (rsrp-ThresholdSSB), elige uno de esos. Si ninguno lo supera, elige cualquiera (TS 38.321, apartado 5.1.2). Cada haz tiene asociadas sus propias ocasiones y su propio conjunto de preámbulos (TS 38.300, apartado 5.3.4). Así, el instante y el preámbulo que llegan le dicen a la estación base por qué haz debe contestar.

**La elección del preámbulo.** Dentro de los preámbulos del haz, la red puede definir dos grupos, A y B. El grupo B indica que el móvil quiere enviar un mensaje 3 más grande y que tiene margen de potencia para ello (TS 38.321, apartado 5.1.2). Dentro del grupo, el móvil elige un preámbulo con la misma probabilidad para todos (TS 38.321, apartado 5.1.2).

**La potencia del preámbulo.** El móvil no sabe aún nada de la estación base, así que estima la pérdida del camino. Resta la potencia que mide en el bloque de sincronización a la potencia con la que la celda dice que lo emite (TS 38.213, apartado 7.4):

```text
PL      = potencia emitida del SSB (anunciada) − RSRP medido     [dB]
P_PRACH = min( P_CMAX ,  P_objetivo + PL )                      [dBm]
P_objetivo = preambleReceivedTargetPower + DELTA_PREAMBLE
             + (contador_de_subida − 1) · paso_de_subida
```

- **P_CMAX:** la potencia máxima que puede emitir el móvil en esa portadora.
- **preambleReceivedTargetPower:** con cuánta potencia quiere la estación base recibir el preámbulo.
- **DELTA_PREAMBLE:** una corrección según el formato del preámbulo. Vale 0 dB en el formato 0 (TS 38.321, apartado 7.3).
- **contador y paso de subida:** si no hay respuesta, el móvil repite con más potencia. El contador solo sube si el móvil reintenta con el mismo haz. Si cambia de haz, repite con la misma potencia (TS 38.321, apartado 5.1.3).

**La identidad de la respuesta (RA-RNTI).** La estación base no sabe quién ha emitido el preámbulo. Por eso no dirige la respuesta a un móvil, sino a la ocasión en la que llegó (TS 38.321, apartado 5.1.3):

```text
RA-RNTI = 1 + s_id + 14·t_id + 14·80·f_id + 14·80·8·ul_carrier_id
```

- **s_id:** primer símbolo de la ocasión (0 a 13).
- **t_id:** primera ranura de la ocasión dentro de la trama (0 a 79).
- **f_id:** posición de la ocasión en frecuencia (0 a 7).
- **ul_carrier_id:** 0 para la portadora normal, 1 para la portadora de subida suplementaria.

Todos los móviles que emitieron en la misma ocasión vigilan el mismo RA-RNTI. Dentro de la respuesta, cada uno busca el número de su preámbulo.

**La respuesta (RAR).** Cada respuesta de acceso aleatorio ocupa 7 octetos fijos (TS 38.321, apartado 6.2.3):

| Campo | Tamaño | Para qué sirve |
|---|---|---|
| Orden de avance temporal | 12 bits | Cuánto adelantar las transmisiones |
| Permiso de subida | 27 bits | Dónde y cómo enviar el mensaje 3 |
| Identidad provisional (TC-RNTI) | 16 bits | Cómo dirigirse al móvil hasta resolver la contienda |
| Bit reservado | 1 bit | — |

Delante va una cabecera con el número del preámbulo detectado (RAPID), de 6 bits (TS 38.321, apartado 6.2.2). Los 27 bits del permiso se reparten así: salto de frecuencia (1), recursos en frecuencia (14), recursos en tiempo (4), modulación y codificación (4), orden de potencia para el mensaje 3 (3) y un bit reservado (1) (TS 38.213, tabla 8.2-1). La orden de potencia va de −6 dB a +8 dB en pasos de 2 dB (TS 38.213, tabla 8.2-2).

**La resolución de la contienda.** Tras enviar el mensaje 3, el móvil arranca un temporizador y vigila el canal de control (TS 38.321, apartado 5.1.5). Hay dos casos:

- **Móvil que ya tenía C-RNTI** (por ejemplo, conectado pero sin sincronismo). Envía su C-RNTI en el mensaje 3. Gana si recibe una orden dirigida a ese C-RNTI.
- **Móvil sin C-RNTI** (acceso inicial). Envía un mensaje de control de radio por el canal común (CCCH). Gana si recibe un mensaje dirigido a su identidad provisional que contiene una «identidad de resolución de contienda» igual a lo que él envió. Entonces la identidad provisional pasa a ser su C-RNTI (TS 38.321, apartado 5.1.5).

Si el temporizador vence o la identidad no coincide, el móvil descarta la identidad provisional y vuelve al mensaje 1 tras una espera (TS 38.321, apartado 5.1.5).

### 3. Parámetros que importan

**El avance temporal inicial.** La orden de la respuesta tiene 12 bits, pero solo usa los valores de 0 a 3846. Cada unidad vale 16·64·T_c / 2^μ, donde T_c = 1/(480 000 · 4096) s y la separación entre subportadoras es 15·2^μ kHz (TS 38.213, apartado 4.2; TS 38.211, apartado 4.1). Con 15 kHz (μ = 0), los números quedan así (cálculo propio a partir de esas definiciones):

```text
unidad        = 1024 · T_c          ≈ 0,52 µs de ida y vuelta  ≈ 78 m de distancia
valor máximo  = 3846 · 0,52 µs      ≈ 2003 µs de ida y vuelta  ≈ 300 km de distancia
```

La norma no fija un radio de celda. Los 300 km son solo el techo del campo. Después, ya conectado, la estación base corrige el avance con órdenes de 6 bits relativas al valor anterior (TS 38.213, apartado 4.2).

**Los formatos del preámbulo.** El preámbulo se emite antes de tener avance temporal, así que llega con retraso. Para que ese retraso no estropee la detección, el preámbulo lleva un prefijo cíclico largo. Algunos formatos (TS 38.211, tabla 6.3.3.1-1; duraciones calculadas a partir de sus valores):

| Formato | Subportadora | Secuencia | Prefijo cíclico | Total |
|---|---|---|---|---|
| 0 (largo) | 1,25 kHz | 800 µs | 103,1 µs | 903,1 µs |
| 1 (largo) | 1,25 kHz | 1600 µs | 684,4 µs | 2284,4 µs |
| 3 (largo) | 5 kHz | 800 µs | 103,1 µs | 903,1 µs |
| B4 (corto, μ = 0) | 15 kHz | 800 µs | 30,5 µs | 830,5 µs |

Un prefijo de 103,1 µs absorbe un retardo de ida y vuelta equivalente a unos 15 km de distancia (103,1 µs × 3·10⁸ m/s ÷ 2). Es un cálculo propio y orientativo: el alcance real depende también del tiempo de guarda y de cómo se configuren los desplazamientos de la secuencia. Los formatos con más prefijo, como el 1, sirven para celdas más grandes.

**La ventana de respuesta.** El móvil espera la respuesta dentro de una ventana (ra-ResponseWindow). Empieza en la primera ocasión del canal de control posterior al final del preámbulo (TS 38.321, apartado 5.1.4; TS 38.213, apartado 8.2). Su duración la fija la red.

**El número de intentos.** Cada vez que no llega respuesta, o se pierde la contienda, el contador de transmisiones sube. Cuando supera el máximo que fija la red (preambleTransMax), el móvil avisa a las capas superiores de un problema de acceso aleatorio (TS 38.321, apartados 5.1.4 y 5.1.5). Un acceso aleatorio fallido es una de las causas de fallo del enlace de radio (TS 38.300, apartado 9.2.7).

**La espera entre intentos (backoff).** La respuesta puede llevar un indicador de espera de 4 bits. Corresponde a valores de 5 a 1920 ms (TS 38.321, tabla 7.2-1). El móvil espera un tiempo al azar entre 0 y ese valor antes de reintentar (TS 38.321, apartado 5.1.4). Así, la estación base puede repartir los reintentos cuando hay demasiados móviles a la vez.

**Un ejemplo de potencia.** Valores ilustrativos, no de un operador concreto. La red pide recibir el preámbulo a −100 dBm, con un paso de subida de 2 dB. El móvil mide una pérdida de 115 dB y su máximo es de 23 dBm:

```text
intento 1:  −100 + 115 + 0 · 2 = 15 dBm
intento 2:  −100 + 115 + 1 · 2 = 17 dBm
intento 3:                       19 dBm
intento 4:                       21 dBm
intento 5:                       23 dBm  (ya en el máximo)
intento 6:  min(23, 25)        = 23 dBm
```

**Un ejemplo de colisión.** Si dos móviles eligen al azar en la misma ocasión, entre los mismos N preámbulos, la probabilidad de que coincidan es 1/N. Con N = 64, es de 1/64, un 1,6 %. Con más móviles a la vez, o menos preámbulos libres, la probabilidad crece.

### 4. Diagrama o flujo

```text
 Móvil (sin conexión)                                         Estación base (gNB)
   │ ya conoce: SSB, información de sistema, ocasiones PRACH         │
   │ mide RSRP de cada haz → elige haz → elige preámbulo al azar      │
   │                                                                  │
   │ ── Msg1: preámbulo n.º 23 en la ocasión del haz 2 (sin TA) ────►│ detecta el 23
   │       potencia = min(P_CMAX, objetivo + pérdida estimada)        │ y mide su retraso
   │                                                                  │
   │ ◄── Msg2 (RAR), dirigida al RA-RNTI de esa ocasión ─────────────│
   │       RAPID = 23 · TA (12 bits) · permiso (27 bits) · TC-RNTI    │
   │ ¿sin respuesta en la ventana? → espera al azar, sube potencia, Msg1
   │                                                                  │
   │ ── Msg3, ya con avance temporal: petición RRC + identidad ─────►│
   │                                                                  │
   │ ◄── Msg4 al TC-RNTI: identidad de resolución de contienda ──────│
   │ ¿coincide con lo que envié?                                      │
   │    ├─ sí → TC-RNTI pasa a ser mi C-RNTI: estoy dentro            │
   │    └─ no → descarto y vuelvo a Msg1 tras una espera              │
```

## Límites, excepciones y casos reales

- **Acceso sin contienda.** Si la red ya sabe que el móvil va a llegar, por ejemplo en un traspaso, le reserva un preámbulo exclusivo. Entonces no hay empate posible y el proceso termina con la respuesta: no hacen falta los mensajes 3 y 4 (TS 38.300, apartado 9.2.6; TS 38.321, apartado 5.1.4).
- **Acceso en dos pasos.** Desde la versión 16, el móvil puede enviar el preámbulo y el primer mensaje juntos, en un mensaje A. La red contesta con un mensaje B (TS 38.300, apartado 9.2.6). Elige este modo si la red lo ofrece y la señal medida supera un umbral (TS 38.321, apartado 5.1.1). Si la red no puede decodificar el mensaje, puede pedirle que siga como en cuatro pasos. Tras varios intentos fallidos, el móvil puede pasar al modo de cuatro pasos (TS 38.300, apartado 9.2.6).
- **La estimación de pérdida es imperfecta.** El móvil mide la bajada y supone que la subida pierde lo mismo. Si las dos usan frecuencias distintas, o la señal varía, el primer intento puede quedarse corto o pasarse. La subida gradual de potencia corrige lo primero. Lo segundo crea interferencia para otros.
- **Muchos móviles a la vez.** Tras un corte de luz o al acabar un concierto, miles de aparatos intentan acceder casi a la vez. Las colisiones se multiplican. El indicador de espera sirve para repartir los reintentos en el tiempo.
- **Movimiento rápido.** Un tren a gran velocidad desplaza la frecuencia recibida por efecto Doppler. Ese desplazamiento puede hacer que un preámbulo se confunda con otro. Para esos casos existen conjuntos restringidos de preámbulos, de tipo A y B, en los formatos largos (TS 38.211, apartado 6.3.3.1).
- **El algoritmo de detección no está en la norma.** Cómo distingue la estación base un preámbulo real del ruido, y con qué umbral, depende del fabricante. Las tasas de detección que exige la norma de pruebas no se han revisado aquí: quedan **no verificadas**.

## Consecuencias prácticas

- **Por qué una llamada tarda en conectar.** Tras el aviso, el móvil en reposo tiene que hacer un acceso aleatorio completo antes de hablar. Cada reintento añade una ventana de espera y, quizá, una espera aleatoria.
- **Por qué la primera transmisión cuesta batería con mala cobertura.** Con mucha pérdida de trayecto, el móvil empieza con más potencia y puede necesitar varios intentos.
- **Por qué la antena sabe a qué distancia estás.** El avance temporal que fija esta respuesta es una medida del retardo de ida y vuelta. Es uno de los datos que usa la localización sin GPS, explicada en [¿Cómo sabe el móvil dónde está con el GPS apagado y sin conectarse a ninguna red WiFi?](../05_Geolocalizacion/02-ComoTeLocalizaElMovilSinGPS.md).
- **Para quien diseña la red, las ocasiones son un recurso.** Más ocasiones y más preámbulos reducen colisiones, pero quitan recursos al tráfico normal. La red elige ese equilibrio con su configuración.

## Preguntas frecuentes

### ¿Es lo mismo que la petición de planificación (SR)?

No. La petición de planificación es un aviso corto que envía un móvil ya conectado y sincronizado, por un recurso que la red le ha reservado. El acceso aleatorio es para cuando el móvil no tiene ese recurso, no está sincronizado o aún no tiene identidad en la celda. Si la petición de planificación falla, el móvil recurre al acceso aleatorio (TS 38.321, apartado 5.4.4).

### ¿Es lo mismo que el aviso (*paging*)?

No. El aviso va de la red al móvil: le dice que alguien lo busca. El acceso aleatorio va del móvil a la red: es cómo pide la palabra. Suelen ir seguidos: el aviso despierta al móvil y el acceso aleatorio lo conecta. El aviso se explica en [¿Cómo encuentra la red a tu móvil para avisarle de una llamada si está en reposo?](03-ComoEncuentraLaRedATuMovilEnReposo.md).

### ¿Por qué no se usa simplemente la escucha antes de hablar, como en WiFi?

Porque un móvil no oye bien a los demás móviles: puede estar a kilómetros de ellos. Lo que oye es la estación base. Por eso el reparto lo hace la estación base, y el acceso aleatorio solo resuelve el primer contacto. WiFi usa otro enfoque, explicado en [¿Cómo se turnan los aparatos de una red WiFi para no transmitir a la vez?](../01_RedesWiFi/01-ComoSeTurnanLosAparatosDeUnaRedWiFi.md).

### ¿El preámbulo identifica al móvil?

No. Es una de 64 secuencias, elegida al azar en cada intento. La estación base solo sabe que alguien, en esa ocasión y por ese haz, ha emitido ese número. La identidad del móvil llega en el mensaje 3.

## Fuentes

- ETSI / 3GPP. *TS 38.300: NR; NR and NG-RAN Overall description; Stage-2* (V16.14.0, Rel-16). Apartados 5.3.4, 9.2.6 y 9.2.7: eventos que disparan el acceso aleatorio, tipos de cuatro y dos pasos, con y sin contienda, y asociación entre SSB y recursos de acceso. <https://etsi.org/deliver/etsi_TS/138300_138399/138300/16.14.00_60/ts_138300v161400p.pdf>
- ETSI / 3GPP. *TS 38.321: NR; Medium Access Control (MAC) protocol specification* (V16.8.0, Rel-16). Apartados 5.1.1 a 5.1.6, 5.4.4, 6.2.2, 6.2.3, 7.2 y 7.3: selección de haz y preámbulo, potencia objetivo y subida, RA-RNTI, ventana de respuesta, espera, formato de la respuesta y resolución de la contienda. <https://www.etsi.org/deliver/etsi_ts/138300_138399/138321/16.08.00_60/ts_138321v160800p.pdf>
- ETSI / 3GPP. *TS 38.211: NR; Physical channels and modulation* (V16.6.0, Rel-16). Apartados 4.1, 4.3.1 y 6.3.3: unidad de tiempo T_c, 64 preámbulos por ocasión, secuencias de Zadoff-Chu y formatos del preámbulo. <https://etsi.org/deliver/etsi_TS/138200_138299/138211/16.06.00_60/ts_138211v160600p.pdf>
- ETSI / 3GPP. *TS 38.213: NR; Physical layer procedures for control* (V16.14.0, Rel-16). Apartados 4.2, 7.4 y 8.2: avance temporal, potencia del PRACH y contenido del permiso de la respuesta. <https://www.etsi.org/deliver/etsi_ts/138200_138299/138213/16.14.00_60/ts_138213v161400p.pdf>
