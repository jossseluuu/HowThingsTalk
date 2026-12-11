---
title: "¿Cómo decide el WiFi a qué velocidad enviar cada trama?"
section: "01_RedesWiFi"
language: "es"
status: "published"
order: 4
depth: "intermediate"
summary: "En WiFi, el receptor no le dice al emisor cómo le llega la señal. El emisor elige la modulación y la codificación de cada trama por su cuenta, a partir de una sola pista: si recibe o no el acuse de recibo. Algoritmos como Minstrel, el de Linux, envían de vez en cuando tramas de prueba a otras velocidades, miden qué fracción llega en cada una y se quedan con la que entrega más datos por unidad de tiempo, aunque pierda algunas tramas. Por eso el WiFi se frena poco a poco al alejarte del router en lugar de cortarse de golpe."
prerequisites:
  - "Relación señal-ruido, modulación y tasa de código (artículo 00·02)"
  - "Cómo se turnan los aparatos de una red WiFi y qué es un acuse de recibo (artículo 01·01)"
  - "Qué son el decibelio y el dBm (glosario)"
translation: "../../EN/01_WiFiNetworks/04-HowWiFiPicksItsTransmitRate.md"
---

# ¿Cómo decide el WiFi a qué velocidad enviar cada trama?

## Pregunta y encuadre

Con el portátil junto al router, una descarga va rápida. Te alejas dos habitaciones y sigue funcionando, pero más despacio. La conexión no se corta en un umbral: se degrada por escalones. Detrás de esos escalones hay una decisión que el router y el móvil toman miles de veces por segundo: qué modulación y qué tasa de código usar en cada trama. ¿Cómo la toman, si nadie les dice cómo está el canal?

Este artículo explica la adaptación de tasa (*rate adaptation*) en redes IEEE 802.11: qué opciones hay, por qué el emisor tiene que adivinar, qué algoritmos se usan y en qué fallan.

- **Profundidad:** intermedia. Hay cifras en dBm, Mbit/s y microsegundos, y una cuenta sencilla.
- **Conocimientos previos:** ayuda saber por qué la velocidad de un enlace depende de la relación señal-ruido, explicado en [¿Qué decide cuántos bits por segundo caben en una señal de radio?](../00_Fundamentos/02-QueDecideLaVelocidadDeUnEnlaceDeRadio.md), y cómo funcionan el turno y el acuse de recibo en WiFi, explicado en [¿Cómo se turnan los aparatos de una red WiFi para no transmitir a la vez?](01-ComoSeTurnanLosAparatosDeUnaRedWiFi.md).
- **Fuera de alcance:** la elección del ancho del canal y de la banda, la formación de haz con varias antenas, el reparto entre varios usuarios a la vez (OFDMA, MU-MIMO) y el control de potencia. Tampoco se comparan chips ni routers concretos.

## Respuesta corta

El emisor prueba de vez en cuando velocidades distintas, cuenta cuántas de sus tramas se confirman en cada una y usa la que entrega más datos por segundo, sin que el receptor le informe nunca de la señal.

### Resumen de 60 segundos

Un enlace WiFi puede transmitir cada trama con muchas combinaciones de modulación y código. Se numeran como MCS. En un canal de 20 MHz con una antena, la más robusta da 6,5 Mbit/s y una de las más rápidas, 78 Mbit/s. La rápida necesita una señal unos 23 dB más fuerte.

Lo ideal sería que el receptor midiera la señal y dijera qué MCS le conviene. En la red móvil ocurre así: el teléfono informa de la calidad del canal. En WiFi, en la práctica, no. La norma deja el algoritmo a cada fabricante, y la única pista que tiene el emisor es el acuse de recibo: si llega, la trama pasó; si no, falló.

Con esa pista, los primeros algoritmos subían de velocidad tras diez éxitos seguidos y bajaban tras dos fallos. Los actuales, como Minstrel en Linux, hacen estadística. Mandan una pequeña parte de las tramas a otras velocidades, como muestra. Calculan qué fracción llega en cada una y eligen la que da más caudal útil.

Esa velocidad no es la que nunca falla. A menudo conviene una MCS rápida que pierde una trama de cada cuatro antes que una lenta que no pierde ninguna.

El método tiene un punto débil: un fallo por colisión con otro aparato parece igual que un fallo por señal débil. Bajar de velocidad no arregla una colisión y puede empeorar la red.

## Modelo mental

Piensa en un repartidor que tiene que llevar paquetes por una carretera que no ve. Puede ir en bicicleta, en moto o en furgoneta rápida. Nadie le dice cómo está la carretera. Solo sabe, al final de cada viaje, si el paquete llegó o se rompió por el camino. Así que lleva un cuaderno: cuántos viajes hizo con cada vehículo y cuántos salieron bien. De vez en cuando prueba un vehículo distinto para ver si la carretera ha cambiado. Y escoge el que entrega más paquetes enteros por hora, no el que nunca rompe ninguno.

El vehículo es la MCS. El paquete que llega es la trama confirmada con un acuse de recibo. El cuaderno son las estadísticas por MCS. Los viajes de prueba son las tramas de muestra.

**Dónde se rompe la analogía.** El repartidor no comparte la carretera con nadie. En WiFi, una trama puede perderse porque otro aparato transmitió a la vez, aunque el canal fuera bueno. El cuaderno no distingue ese caso de una carretera en mal estado. Además, el repartidor hace unos pocos viajes al día; el emisor WiFi puede enviar miles de tramas por segundo, y el canal cambia en milisegundos al moverse unos centímetros.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

Cada trama de datos que sale de un aparato WiFi lleva en su preámbulo el MCS con el que va codificada. El receptor lo lee y decodifica el resto. La decisión de qué MCS usar la toma solo el emisor, trama a trama, y cada sentido del enlace se decide por separado. El punto de acceso elige la velocidad de bajada para cada cliente. Cada cliente elige la suya de subida.

La norma IEEE 802.11 define las modulaciones, los códigos y cómo se señalizan. No define cómo elegir entre ellos: el algoritmo queda en manos de cada fabricante (Wong *et al.*, 2006).

Ciclo típico de un algoritmo estadístico, como Minstrel-HT en Linux:

1. **Elección.** Para cada destino, el algoritmo mantiene una lista ordenada de MCS: la de mayor caudal estimado, la segunda mejor y la más fiable.
2. **Envío con escalera de reintentos.** El software entrega la trama al chip con esa lista y un número de intentos para cada MCS. Si la trama falla, el propio chip la reintenta con la siguiente MCS de la lista, sin esperar al software.
3. **Acuse de recibo.** El receptor confirma cada trama con un ACK o, si van agregadas, con un *Block Ack* que indica una a una cuáles llegaron. Sin confirmación, el emisor cuenta un fallo.
4. **Estadística.** Cada cierto tiempo, el algoritmo recalcula para cada MCS la probabilidad de éxito y el caudal que daría.
5. **Muestreo.** De vez en cuando, una trama sale con otra MCS que no está en la lista, para descubrir si ahora funcionaría mejor.
6. **Vuelta al paso 1** con las cifras nuevas.

### 2. Qué hace cada componente

**El índice MCS.** Cada MCS fija una modulación y una tasa de código. Con 802.11n y 802.11ac, en un canal de 20 MHz y un solo flujo espacial, hay 52 subportadoras de datos y un símbolo OFDM cada 4 µs (3,2 µs útiles más 0,8 µs de intervalo de guarda). La tasa sale de multiplicar: 52 subportadoras × bits por subportadora × tasa de código ÷ 4 µs. Para MCS 0, BPSK con código 1/2: 52 × 1 × 1/2 ÷ 4 µs = 6,5 Mbit/s. Para MCS 8, 256-QAM con código 3/4: 52 × 8 × 3/4 ÷ 4 µs = 78 Mbit/s. La relación entre modulación, código y relación señal-ruido es la que describe [el artículo 00·02](../00_Fundamentos/02-QueDecideLaVelocidadDeUnEnlaceDeRadio.md).

**La sensibilidad mínima.** La norma exige que un receptor decodifique cada MCS por encima de cierta potencia, con como mucho un 10 % de paquetes perdidos de 4096 bytes. En 20 MHz va de −82 dBm en MCS 0 a −59 dBm en MCS 8 (IEEE 802.11-2020, tabla 21-25, citada por MathWorks). Es un mínimo para cumplir la norma: los chips reales suelen ser algo más sensibles. Esos 23 dB de diferencia son el margen que el algoritmo recorre al alejarte del router.

**El acuse de recibo como única pista.** En la red móvil, el teléfono mide el canal y envía un indicador de calidad (CQI) para que la antena elija la modulación, como cuenta [¿Cómo reparte una antena su capacidad?](../02_RedesMoviles/01-ComoReparteUnaAntenaSuCapacidad.md). En WiFi el emisor suele decidir sin esa información. Sabe la potencia con que él recibe al otro extremo, pero eso no dice cuánto ruido o interferencia hay en el otro lado. La norma 802.11n añadió un mecanismo opcional para que el receptor recomiende un MCS; no hay datos públicos sobre cuánto se usa (no verificado). Lo que sí está siempre es el ACK.

**ARF, el método por rachas.** El primer algoritmo conocido, ARF, vino con las tarjetas WaveLAN-II de Lucent (Kamerman y Monteban, 1997). Sube un escalón tras 10 transmisiones seguidas con éxito o cuando vence un temporizador. Baja tras 2 fallos seguidos. La primera trama tras subir es una prueba: si falla, vuelve abajo de inmediato. Su problema es que, en un canal estable, intenta subir cada 10 tramas y falla una y otra vez. AARF lo corrige duplicando el umbral de éxitos cada vez que falla la prueba, hasta un máximo de 50 (Lacage *et al.*, 2004).

**SampleRate, el método por tiempo de envío.** Bicket (MIT, 2005) cambió la pregunta. En lugar de «¿falla esta MCS?», preguntó «¿cuánto tiempo de aire cuesta entregar una trama con esta MCS, contando los reintentos?». Envía 1 de cada 10 tramas a una MCS elegida al azar entre las que podrían ser mejores. Guarda los resultados de los últimos 10 segundos. Descarta las MCS que fallan 4 veces seguidas.

**Minstrel-HT, el de Linux.** Es el algoritmo por defecto del subsistema WiFi de Linux (mac80211) para los chips que dejan el control al software. Parte de la idea de SampleRate. Recalcula sus estadísticas cada 50 ms y puede lanzar una trama de muestra cada 20 ms. Para cada MCS estima la probabilidad de éxito con una media que suaviza las fluctuaciones y la divide entre el tiempo de aire que ocupa una trama. Así obtiene un caudal estimado. Tres reglas lo hacen más prudente: no cuenta las MCS con menos de un 10 % de éxito, limita la probabilidad al 90 % para no fiarse de rachas buenas y no gasta muestras en una MCS que ya acierta más del 95 % de las veces (código fuente de Linux, `rc80211_minstrel_ht.c`).

**La escalera de reintentos.** El chip recibe con cada trama una lista de hasta cuatro MCS con sus intentos. En Minstrel-HT, el primer escalón es la MCS de mayor caudal, los siguientes son las siguientes mejores y el último es la más fiable, siempre con un solo flujo espacial. Por debajo de un 20 % de éxito, cada escalón tiene solo 2 intentos. Los escalones de reserva van precedidos de RTS/CTS, un pequeño intercambio que reserva el canal antes de enviar (Linux).

### 3. Parámetros que importan

| MCS (20 MHz, 1 flujo) | Modulación y código | Tasa (Mbit/s, guarda de 0,8 µs) | Sensibilidad mínima (dBm) |
|---|---|---|---|
| 0 | BPSK 1/2 | 6,5 | −82 |
| 1 | QPSK 1/2 | 13 | −79 |
| 2 | QPSK 3/4 | 19,5 | −77 |
| 3 | 16-QAM 1/2 | 26 | −74 |
| 4 | 16-QAM 3/4 | 39 | −70 |
| 5 | 64-QAM 2/3 | 52 | −66 |
| 6 | 64-QAM 3/4 | 58,5 | −65 |
| 7 | 64-QAM 5/6 | 65 | −64 |
| 8 | 256-QAM 3/4 | 78 | −59 |

Las tasas salen de la fórmula del apartado anterior. Las sensibilidades son las de la tabla 21-25 de IEEE 802.11-2020. Canales más anchos y más flujos espaciales multiplican las tasas.

- **Tiempo de aire por trama.** 1500 bytes son 12 000 bits. A 78 Mbit/s ocupan unos 154 µs; a 6,5 Mbit/s, unos 1846 µs. Estas cifras no cuentan el preámbulo, las esperas ni el ACK, que suman un coste fijo por trama.
- **Ritmo del algoritmo.** Minstrel-HT actualiza cada 50 ms; SampleRate promedia sobre 10 s; ARF reacciona en 2 tramas para bajar y en 10 para subir.
- **Caudal esperado, no tasa de errores.** La cifra que se compara es «datos entregados por unidad de tiempo». Un ejemplo con números redondos y sin contar el coste fijo: a MCS 8 una trama de 1500 bytes cuesta 154 µs; a MCS 5, 231 µs. Si MCS 8 entrega el 70 % y MCS 5 el 95 %, el tiempo medio por trama entregada es 154 / 0,70 = 220 µs frente a 231 / 0,95 = 243 µs. Gana MCS 8, aunque pierda casi una de cada tres tramas. Si MCS 8 bajara al 60 %, serían 257 µs, y ganaría MCS 5.

### 4. Diagrama o flujo

```text
          ┌───────────────────── estadística por MCS ─────────────────────┐
          │  éxito / intentos  →  probabilidad suavizada  →  caudal       │
          │                       (tope 90 %)                 = p / tiempo│
          └───────────────▲─────────────────────────────┬─────────────────┘
                          │ ACK / Block Ack (o nada)     │ cada 50 ms
                          │                              ▼
 Emisor ── trama ── MCS 7 ──falla──→ MCS 6 ──falla──→ MCS 4 (1 flujo) ──→ Receptor
           (escalera de reintentos que ejecuta el chip sin esperar al software)

           cada ~20 ms: una trama de muestra a otra MCS ──────────────→ Receptor
```

```text
Potencia recibida (20 MHz)    MCS que el receptor puede decodificar según la norma
   −59 dBm o más               hasta MCS 8   (78 Mbit/s)
   −64 dBm                     hasta MCS 7   (65 Mbit/s)
   −70 dBm                     hasta MCS 4   (39 Mbit/s)
   −77 dBm                     hasta MCS 2   (19,5 Mbit/s)
   −82 dBm                     solo MCS 0    (6,5 Mbit/s)
   menos                       ninguna: la conexión se pierde
```

## Límites, excepciones y casos reales

- **La relación señal-ruido predice mal la mejor MCS.** Bicket midió una red real en un edificio y encontró que la SNR que informa la tarjeta apenas sirve para predecir la tasa de pérdidas. Por encima de 30 dB casi todas las velocidades funcionaban sin pérdidas. Pero a 10 dB, la entrega a 1 Mbit/s iba del 2 % al 100 % según el enlace (Bicket, 2005). Ecos, interferencias y el tipo de receptor cambian la relación. Por eso los algoritmos prácticos miden resultados en lugar de confiar en una tabla de SNR.
- **Una MCS más lenta no siempre es más fiable.** En las mismas medidas, algunos enlaces funcionaban a 1 Mbit/s y no a 6 Mbit/s, y otros al revés (Bicket, 2005).
- **Las colisiones engañan al algoritmo.** Si dos aparatos que no se oyen entre sí transmiten a la vez, la trama se pierde aunque la señal sea buena. Un algoritmo que solo mira fallos baja de velocidad. Cada trama ocupa entonces el canal más tiempo, hay más colisiones y la cosa empeora. En un experimento con un punto de acceso oculto, ARF, AARF y SampleRate cayeron a 1 Mbit/s y lograron entre 0,56 y 0,65 Mbit/s; una tasa fija de 11 Mbit/s lograba 1,46 Mbit/s (Wong *et al.*, 2006). Su algoritmo, RRAA, activa RTS/CTS de forma selectiva para separar las pérdidas por colisión de las del canal.
- **El canal cambia más rápido que la estadística.** Moverse media longitud de onda, unos 6 cm a 2,4 GHz, puede hundir la señal 20 o 30 dB, como explica [el artículo 00·03](../00_Fundamentos/03-PorQueLaCoberturaCambiaEnPocosCentimetros.md). Una estadística de 50 ms suaviza esos huecos. La escalera de reintentos es la que salva la trama en el momento.
- **Muchos chips no usan Minstrel.** Cuando el chip lleva su propio control de tasa en el firmware, el software del sistema no decide. Esos algoritmos no suelen publicarse, así que este artículo describe los públicos.
- **No todas las tramas se adaptan.** Las tramas de difusión, como las balizas, van a muchos receptores a la vez y nadie las confirma. Se envían a una de las tasas básicas que anuncia la red, normalmente de las más bajas (IEEE 802.11-2024).

## Consecuencias prácticas

- **El WiFi se frena antes de cortarse.** Al alejarte, el algoritmo baja de MCS escalón a escalón. Entre la MCS más rápida y la más lenta hay unos 23 dB de margen en 20 MHz. En espacio libre, 23 dB equivalen a multiplicar la distancia por unas 14 veces; con paredes, mucho menos ([artículo 00·01](../00_Fundamentos/01-PorQueMasFrecuenciaLlegaMenosLejos.md)).
- **La «velocidad de enlace» que ves en el sistema es una foto.** Suele ser la última MCS usada o la preferida en ese momento. Cambia de un segundo a otro y no es el caudal real, que siempre es menor por el coste fijo de cada trama y por el turno compartido.
- **Un aparato lejano frena a los demás.** Si un cliente solo puede usar MCS 0, cada trama suya ocupa el canal hasta 12 veces más que una de MCS 8. Ese tiempo no lo pueden usar los demás, como explica [el artículo 01·01](01-ComoSeTurnanLosAparatosDeUnaRedWiFi.md).
- **Subida y bajada pueden ir a velocidades distintas.** El router y el móvil eligen cada uno por su lado. Si el router emite con más potencia que el móvil, la bajada puede usar una MCS más alta que la subida.
- **Para quien diseña:** muestrear tiene un coste. Cada trama de prueba a una MCS mala gasta tiempo de aire. Muestrear poco hace que el algoritmo tarde en descubrir que el canal ha mejorado.

## Preguntas frecuentes

### ¿Es lo mismo que el control de congestión de TCP?

No. TCP decide cuántos datos enviar sin saturar el camino entero hasta el servidor, como cuenta [¿Cómo sabe TCP a qué velocidad puede enviar sin saturar la red?](../04_TransferenciaDeDatos/02-ComoSabeTCPAQueVelocidadEnviar.md). La adaptación de tasa decide cómo codificar cada trama en un solo salto de radio. Las dos usan confirmaciones como pista, pero trabajan en capas distintas y con escalas de tiempo distintas.

### ¿Por qué el WiFi no pide al receptor que le diga cómo le llega la señal, como hace la red móvil?

En la red móvil, la antena reparte todos los turnos y necesita saber cómo recibe cada teléfono para planificar. En WiFi cada aparato compite por el canal por su cuenta y no hay un planificador central en el acceso clásico. Además, la potencia o la SNR medidas predicen mal qué MCS va a funcionar. Contar acuses de recibo mide directamente lo que importa: si la trama llegó.

### ¿Perder tramas significa que la velocidad elegida es mala?

No necesariamente. Si la MCS rápida pierde algunas tramas pero cada una tarda mucho menos, entrega más datos por segundo que una lenta sin pérdidas. Las tramas perdidas se reenvían enseguida en la capa de enlace, así que TCP y la aplicación casi no las notan.

## Fuentes

- IEEE. *IEEE Std 802.11-2024: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications*. Define los MCS, el acuse de recibo, el *Block Ack* y las tasas básicas. <https://standards.ieee.org/standard/802_11-2024.html>
- MathWorks. *802.11ac Receiver Minimum Input Sensitivity Test*. Reproduce los valores de sensibilidad mínima de la tabla 21-25 de IEEE 802.11-2020 (apartado 21.3.18.1). <https://www.mathworks.com/help/wlan/ug/802-11ac-receiver-minimum-input-sensitivity-test.html>
- A. Kamerman, L. Monteban. «WaveLAN-II: A High-performance Wireless LAN for the Unlicensed Band». *Bell Labs Technical Journal*, págs. 118-133, verano de 1997. Citado y descrito en Lacage *et al.*, 2004.
- M. Lacage, M. H. Manshaei, T. Turletti. «IEEE 802.11 Rate Adaptation: A Practical Approach». *ACM MSWiM '04*, Venecia, 2004. <https://cs.uwaterloo.ca/~brecht/courses/856-802.11-Network-Performance-2014/readings/rate-adaptation/aarf.pdf>
- J. Bicket. *Bit-rate Selection in Wireless Networks*. Tesis de máster, MIT, 2005. <https://dspace.mit.edu/handle/1721.1/34116>
- S. H. Y. Wong, H. Yang, S. Lu, V. Bharghavan. «Robust Rate Adaptation for 802.11 Wireless Networks». *ACM MobiCom '06*, Los Ángeles, 2006. <https://www.cs.princeton.edu/courses/archive/spring21/cos563/papers/rraa.pdf>
- Núcleo Linux, subsistema mac80211. Código fuente de Minstrel-HT: `net/mac80211/rc80211_minstrel_ht.c` y `rc80211_minstrel_ht.h`. <https://android-kvm.googlesource.com/linux/+/refs/heads/master/net/mac80211/rc80211_minstrel_ht.c>
