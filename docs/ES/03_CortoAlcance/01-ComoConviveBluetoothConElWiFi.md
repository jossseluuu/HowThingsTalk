---
title: "¿Cómo comparte Bluetooth la banda de 2,4 GHz con el WiFi sin que se pisen?"
section: "03_CortoAlcance"
language: "es"
status: "published"
order: 1
depth: "intermediate"
summary: "Bluetooth no se queda quieto en una frecuencia: salta cientos de veces por segundo entre canales estrechos siguiendo una secuencia que los dos extremos calculan por su cuenta, y tacha de la lista los canales donde fallan los paquetes. Dentro del mismo móvil eso no basta, y un árbitro reparte el tiempo de antena entre las dos radios."
prerequisites:
  - "Qué es una banda, un canal y un decibelio (glosario)"
  - "Desvanecimiento por multitrayecto (artículo 00·03)"
  - "Cómo se turnan los aparatos WiFi (artículo 01·01)"
translation: "../../EN/03_ShortRangeRadio/01-HowBluetoothSharesTheBandWithWiFi.md"
---

# ¿Cómo comparte Bluetooth la banda de 2,4 GHz con el WiFi sin que se pisen?

## Pregunta y encuadre

Tus auriculares Bluetooth y el WiFi de casa usan la misma franja de radio: la banda de 2,4 GHz, que va de 2400 a 2483,5 MHz. Es una banda sin licencia. Cualquiera puede emitir en ella si respeta unos límites de potencia. Ahí conviven routers, ratones, relojes, mandos de consola y hornos microondas. Aun así, la música suele llegar sin cortes mientras el portátil descarga a toda velocidad. La pregunta es cómo. ¿Qué hace Bluetooth para no chocar con el WiFi, si ninguno de los dos manda sobre el otro?

Este artículo explica el salto de frecuencia de Bluetooth, en sus dos variantes: el Bluetooth clásico (BR/EDR, el de los auriculares de siempre) y Bluetooth de baja energía (LE). Explica también el salto adaptativo, que aprende qué canales están sucios, y el árbitro que reparte el tiempo cuando WiFi y Bluetooth viven en el mismo chip.

- **Profundidad:** intermedia. Hay cifras de frecuencia, tiempo y potencia, pero ninguna ecuación difícil.
- **Conocimientos previos:** saber qué es un canal y un decibelio (están en el [glosario](../../../guides/TaxonomyAndGlossary.md)). Ayuda haber leído [¿Por qué la señal cambia tanto al mover el móvil unos centímetros?](../00_Fundamentos/03-PorQueLaCoberturaCambiaEnPocosCentimetros.md) y [¿Cómo se turnan los aparatos de una red WiFi para no transmitir a la vez?](../01_RedesWiFi/01-ComoSeTurnanLosAparatosDeUnaRedWiFi.md).
- **Fuera de alcance:** cómo se emparejan dos aparatos, los perfiles de audio y sus códecs, el cifrado de Bluetooth, la medición de distancia (Channel Sounding) y otras radios de la misma banda, como Zigbee o Thread.

## Respuesta corta

Bluetooth no se queda en una frecuencia: salta sin parar entre canales estrechos siguiendo una secuencia que los dos aparatos calculan por separado, y deja de usar los canales donde sus paquetes fallan, que suelen ser los que ocupa el WiFi.

### Resumen de 60 segundos

El WiFi ocupa un canal ancho, de unos 20 MHz, y se queda en él. Bluetooth hace lo contrario. Divide la banda en canales estrechos: 79 de 1 MHz en el clásico y 40 de 2 MHz en LE. Cambia de canal en cada paquete o en cada cita entre los dos aparatos. El clásico puede saltar hasta 1600 veces por segundo.

Los dos extremos no se dicen en cada momento a qué canal ir. Ambos conocen un reloj y una dirección compartidos, y con ellos calculan la misma secuencia pseudoaleatoria.

Si un paquete cae en un canal ocupado por el WiFi, se pierde y se repite en el siguiente salto. Pero perder uno de cada cuatro paquetes es caro. Por eso existe el salto adaptativo (AFH): el aparato que dirige la conexión lleva la cuenta de los canales que fallan y los tacha de la lista. A partir de ahí la secuencia solo usa canales limpios.

Hay un caso que el salto no resuelve: WiFi y Bluetooth dentro del mismo móvil. Las antenas están a pocos centímetros. Cuando el WiFi emite, deja sordo al receptor Bluetooth aunque estén en canales distintos. Ahí actúa un árbitro en el hardware, que decide en cada momento cuál de las dos radios puede usar la antena.

## Modelo mental

Imagina una pareja que conversa en una feria llena de puestos con altavoces. En vez de quedarse en un rincón, cambian de mesa cada pocos segundos. No necesitan avisarse: los dos llevan la misma lista de mesas y el mismo reloj. Si en una mesa no se oyen, la tachan, y la próxima vez que toque esa mesa van a otra de las que quedan.

El WiFi sería un grupo grande que ha ocupado una zona entera de la feria y no se mueve de allí. La pareja acaba por evitar esa zona sin tener que hablar con el grupo.

**Dónde se rompe la analogía.** La pareja oye el ruido antes de sentarse. Bluetooth no escucha el canal antes de emitir: transmite y descubre que el canal estaba sucio porque el paquete no llega. Aprende mirando sus errores, con unos segundos de retraso. Además, en el móvil hay un problema que la feria no tiene. La radio WiFi y la Bluetooth comparten casi la misma boca. Cuando una grita, la otra no oye nada, por lejos que esté su mesa. Eso no se arregla cambiando de mesa, sino turnándose.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

La convivencia se resuelve en tres capas. Cada una ataca un problema distinto.

1. **Canales estrechos.** Bluetooth parte la banda en trozos mucho más finos que un canal WiFi. Un canal WiFi de 20 MHz tapa unos 21 canales del clásico o unos 10 de LE. El resto queda libre.
2. **Salto de frecuencia.** La conexión cambia de canal constantemente. Si un salto cae en un canal ocupado, solo se pierde ese paquete. La corrección de errores y la retransmisión cubren la pérdida (ver [¿Cómo corrige un receptor los bits que llegan mal?](../00_Fundamentos/04-ComoCorrigeElReceptorLosBitsQueLleganMal.md)). Saltar también protege contra los desvanecimientos por multitrayecto, que hunden unas frecuencias y no otras.
3. **Salto adaptativo (AFH, *adaptive frequency hopping*).** El aparato que dirige la conexión clasifica los canales en buenos, malos o desconocidos. Después envía al otro un mapa de canales con los que se pueden usar. La secuencia de saltos se recalcula para caer solo en ellos.

Una cuarta pieza vive fuera de la especificación de Bluetooth: el arbitraje de tráfico dentro del aparato, cuando WiFi y Bluetooth comparten chip o antena.

### 2. Qué hace cada componente

**El plan de canales.** El Bluetooth clásico usa 79 canales de 1 MHz. Sus frecuencias centrales son 2402 + k MHz, con k de 0 a 78. Es decir, de 2402 a 2480 MHz (Rohde & Schwarz, nota 1C108). Bluetooth LE usa 40 canales separados 2 MHz, también entre 2402 y 2480 MHz (Bluetooth SIG, *LE Regulatory Aspects*, apartado 6.1). De ellos, 37 sirven para las conexiones. Los otros 3 (numerados 37, 38 y 39) son los canales de anuncio, donde un aparato avisa de que existe.

**Los canales de anuncio están colocados a propósito.** Están en 2402, 2426 y 2480 MHz. Los tres canales WiFi más usados en 2,4 GHz son el 1, el 6 y el 11, centrados en 2412, 2437 y 2462 MHz. Con una anchura nominal de 20 MHz, ocupan más o menos 2402-2422, 2427-2447 y 2452-2472 MHz. El canal 38 cae en el hueco entre el WiFi 1 y el 6. El 39 queda por encima del 11. El 37 está en el borde inferior del canal 1. Texas Instruments resume la intención: estos canales se eligieron para no coincidir con los tres canales WiFi más comunes (nota SWRA475A).

**El reloj y la dirección.** En el clásico, el aparato que dirige la conexión (la central) impone su reloj y su dirección. Cada intervalo de 625 µs es una ranura de tiempo. La secuencia de saltos sale de esos dos datos. El ciclo es tan largo que tarda unas 23,3 horas en repetirse a 1600 saltos por segundo (Rohde & Schwarz). En LE, la central fija una dirección de acceso para la conexión. Cada vez que toca hablar, los dos cuentan un evento más y calculan el canal siguiente con esa dirección y ese contador.

**Cuándo se salta.** En el clásico hay un salto por paquete. Un paquete ocupa 1, 3 o 5 ranuras, y el salto es el mismo sea cual sea su longitud. Con paquetes de una ranura, eso da 1600 saltos por segundo. En LE, la central y el periférico quedan en citarse cada cierto tiempo, el intervalo de conexión. En cada cita (un evento de conexión) intercambian uno o varios paquetes en el mismo canal. La siguiente cita será en otro canal (Bluetooth SIG, *LE Primer*, apartado 7.8.1).

**Cómo se elige el canal en LE.** Hay dos algoritmos. El primero suma cada vez un salto fijo, elegido al azar entre 5 y 16, y toma el resto de dividir entre 37. El segundo, introducido en Bluetooth 5.0, mezcla la dirección de acceso con el contador de eventos. Da una secuencia más difícil de predecir que se repite cada 65 536 elecciones (Bluetooth SIG, *LE Regulatory Aspects*, 7.4.2; Core Specification, vol. 6, parte B, 4.5.8). Con los 37 canales en uso, cada canal se ocupa de media un 2,7 % de las veces. Con solo 15, sube a un 6,7 %.

**El mapa de canales.** Es una lista que marca cada canal como usado o no usado: 79 posiciones en el clásico y 37 en LE. La central lo mantiene. El periférico puede enviarle informes que califican cada canal como bueno, malo o desconocido (Bluetooth SIG, *LE Primer*, 7.4). Cuando el algoritmo cae en un canal no usado, no transmite ahí: lo sustituye por uno de los canales usados, con una regla que ambos conocen. El nuevo mapa se envía con un procedimiento que fija el evento exacto a partir del cual entra en vigor. Así los dos cambian a la vez.

**Cómo se decide que un canal es malo.** La especificación define las tres categorías, pero deja el método a cada fabricante. En el clásico, un canal es malo si se supera un umbral de fallos de paquetes o de interferencia medida (Rohde & Schwarz, citando la especificación 4.2). Por ejemplo, un equipo de pruebas de Rohde & Schwarz marca un canal como malo tras seis errores seguidos en él.

**El árbitro dentro del aparato (PTA).** En un móvil, las antenas de WiFi y Bluetooth están a pocos centímetros, o son la misma. Silicon Labs da cifras: en aparatos pequeños, el aislamiento entre antenas suele quedarse en 15-20 dB. Para recibir Bluetooth a −92 dBm mientras el WiFi emite a +20 dBm, aun con frecuencias lejanas, harían falta unos 50 dB. No es alcanzable. La solución es repartir el tiempo. El mecanismo se llama arbitraje de tráfico de paquetes (PTA), y está descrito en la práctica recomendada IEEE 802.15.2 de 2003, cláusula 6. En su versión de tres hilos, la radio Bluetooth levanta una línea de petición (REQUEST) y otra de prioridad (PRIORITY). La radio WiFi contesta con una línea de permiso (GRANT). Si llega el permiso, Bluetooth transmite. Si no, espera (Silicon Labs, AN1128 y guía de coexistencia).

### 3. Parámetros que importan

| Parámetro | Bluetooth clásico (BR/EDR) | Bluetooth LE |
|---|---|---|
| Canales | 79 de 1 MHz | 40 de 2 MHz (37 de datos y 3 de anuncio) |
| Frecuencias centrales | 2402 a 2480 MHz | 2402 a 2480 MHz |
| Ritmo de salto | Hasta 1600 saltos/s, uno por paquete | Uno por evento de conexión |
| Ranura de tiempo | 625 µs | No aplica: manda el intervalo de conexión |
| Mínimo de canales con AFH | 20 | 2 según la especificación |
| Ciclo de la secuencia | 2²⁷ saltos (unas 23,3 h) | 65 536 elecciones (algoritmo n.º 2) |

Fuentes de la tabla: Rohde & Schwarz (clásico), Bluetooth SIG *LE Primer* y *LE Regulatory Aspects* (LE) y Core Specification, vol. 6, parte B (mínimo de 2 canales en LE).

Otras cifras útiles:

- **Cuánto tapa un canal WiFi.** Un canal de 20 MHz cubre unos 21 de los 79 canales del clásico. Sin salto adaptativo, alrededor del 27 % de los saltos caerían en él (21/79, cálculo propio con la anchura nominal).
- **Tres redes WiFi a la vez.** Si los canales 1, 6 y 11 están activos y cerca, quedan libres unos 16 canales del clásico y unos 6 de los 37 de datos de LE (cálculo propio con anchuras nominales de 20 MHz). En el clásico eso no llega al mínimo de 20. El aparato tiene que conservar algunos canales malos en la lista.
- **Lo que piden las normas.** La norma europea EN 300 328 exige adaptación a los equipos que emiten 10 dBm PIRE o más. Además, un equipo de salto adaptativo debe usar al menos 15 frecuencias. En LE, la especificación permite mapas con muchos menos canales. Si un aparato baja de 15, tiene que cumplir las reglas de otro tipo de equipo (Bluetooth SIG, *LE Regulatory Aspects*, 8.2).
- **Cuánto tarda en adaptarse.** No está fijado por la especificación. En las pruebas de Rohde & Schwarz con un aparato real, tachar un canal suele llevar menos de 5 s. Recuperarlo es más lento, y el mapa puede tardar 30 s o más en cambiar.
- **Cuánto puede esperar Bluetooth al WiFi.** Sin interrupción forzada, una transmisión WiFi larga (MCS0, 20 MHz, paquetes agregados grandes) puede ocupar hasta 16 ms antes de soltar la antena (Silicon Labs).

### 4. Diagrama o flujo

Así se ve la banda con una red WiFi en el canal 6 y una conexión Bluetooth LE con salto adaptativo. Cada carácter equivale a 2 MHz:

```text
MHz                 2402        2426       2448            2480
                    |           |          |               |
WiFi canal 6                    [==========]
LE datos             *********** xxxxxxxxxx****************
LE anuncio          A           A                          A

*  canal de datos en el mapa: se usa
x  canal marcado como malo: el algoritmo lo sustituye por uno de los *
A  canales de anuncio 37, 38 y 39 (2402, 2426 y 2480 MHz)
```

Y así se decide, dentro del móvil, quién usa la antena:

```text
Radio Bluetooth                    Árbitro (en la radio WiFi)
     |                                       |
     |-- REQUEST + PRIORITY (alta) --------->|  ¿WiFi está a mitad de envío?
     |                                       |  ¿qué prioridad gana?
     |<-------------------- GRANT -----------|  WiFi aplaza su transmisión
     |========= paquete Bluetooth ==========>|
     |-- suelta REQUEST -------------------->|  WiFi vuelve a transmitir
```

## Límites, excepciones y casos reales

**Bluetooth carga con casi todo el esfuerzo.** El WiFi escucha antes de emitir, pero distingue entre señales. Para una trama WiFi, se detiene con niveles muy bajos. Para energía sin formato WiFi necesita unos 20 dB más para darse por aludido (ver [el artículo 01·01](../01_RedesWiFi/01-ComoSeTurnanLosAparatosDeUnaRedWiFi.md)). Una señal Bluetooth débil apenas le hace esperar. Es Bluetooth quien se aparta.

**El salto adaptativo aprende tarde.** Clasifica con errores ya cometidos, en escalas de segundos. Una interferencia que aparece y desaparece rápido, como una ráfaga de descarga o un microondas que se enciende, causa pérdidas antes de que el mapa cambie.

**No hay sitio para todos.** Con tres redes WiFi cercanas en 1, 6 y 11, la banda queda casi llena. El clásico debe mantener al menos 20 canales y acaba usando algunos sucios. Las redes WiFi de 40 MHz en 2,4 GHz empeoran la cuenta.

**Los anuncios no saltan por toda la banda.** Los anuncios básicos solo usan los canales 37, 38 y 39. En cada ronda añaden un retraso aleatorio de 0 a 10 ms para no coincidir siempre con otros (Bluetooth SIG, *LE Primer*, 7.8.2.2.2). Si esos tres canales están sucios, descubrir aparatos cuesta más. Desde Bluetooth 5, los anuncios extendidos dejan en esos tres canales solo un aviso corto. El resto del contenido va en los canales de datos.

**Dentro del móvil, el árbitro decide quién pierde.** Si el WiFi descarga a tope en 2,4 GHz y el árbitro da prioridad al audio, la descarga se frena. Si da prioridad al WiFi, el audio necesita más retransmisiones. Silicon Labs mide un ejemplo con Bluetooth mesh: para bajar la pérdida de mensajes del 1 %, el rendimiento WiFi cayó alrededor de un 50 %. El reparto concreto depende de cada fabricante.

**Muchos aparatos Bluetooth juntos también chocan entre sí.** Cada conexión salta con su propia secuencia, sin coordinarse con las demás. En un vagón lleno de auriculares, a veces dos conexiones caen en el mismo canal a la vez. El salto convierte esas coincidencias en pérdidas sueltas en vez de cortes largos.

## Consecuencias prácticas

- **Para quien usa el aparato.** Si el audio Bluetooth se entrecorta durante una descarga grande, la causa más probable es la red WiFi de 2,4 GHz. Una red WiFi en 5 o 6 GHz no comparte banda con Bluetooth. Elimina tanto la interferencia por el aire como la competencia por la antena en 2,4 GHz.
- **Por qué los cortes son breves.** El salto reparte las pérdidas entre muchos paquetes. Un búfer de audio en los auriculares las absorbe casi siempre. Se oye un corte cuando muchas pérdidas seguidas vacían ese búfer.
- **Por qué el ratón no deja de funcionar al encender el microondas.** Una interferencia que tapa una parte de la banda solo afecta a los saltos que caen ahí. El resto pasa.
- **Para quien diseña aparatos.** Separar antenas, conectar las dos radios con un árbitro y elegir bien las prioridades pesa tanto como el propio protocolo. La especificación de Bluetooth solo resuelve la convivencia entre aparatos distintos, no dentro del mismo.

## Preguntas frecuentes

### ¿El salto de frecuencia es para que no te espíen?

No es su función. La secuencia es pseudoaleatoria y difícil de seguir sin conocer el reloj y la dirección, pero no es un secreto criptográfico. La confidencialidad la da el cifrado. El salto existe para convivir con otras señales y para esquivar los desvanecimientos.

### ¿Bluetooth escucha el canal antes de hablar, como el WiFi?

No. La especificación no incluye esa escucha previa. Bluetooth emite con poca potencia y en paquetes cortos, y confía en el salto. Las normas europeas solo exigen mecanismos de adaptación por encima de 10 dBm PIRE.

### ¿Es lo mismo AFH que el cambio de canal del router?

No. El router WiFi elige un canal y se queda en él durante horas. AFH cambia la lista de canales por los que salta una conexión Bluetooth, y la secuencia sigue cambiando de canal cientos de veces por segundo.

### ¿Y si mi WiFi está en 5 GHz?

Entonces no hay solape en frecuencia con Bluetooth, que solo usa 2,4 GHz. Puede quedar algo de competencia dentro del móvil si comparten antena o circuitos de radio, pero el choque por el aire desaparece.

## Fuentes

- Bluetooth SIG. *Bluetooth Core Specification 6.0*, vol. 2, partes A y B (radio y banda base del clásico) y vol. 6, parte B, apartado 4.5.8 (algoritmos de selección de canal en LE). <https://www.bluetooth.com/specifications/specs/core-specification-6-0/>
- Bluetooth SIG. *Bluetooth LE Regulatory Aspects* (documento informativo, v1.01), apartados 6.1, 7.4 y 8.2. <https://www.bluetooth.com/wp-content/uploads/2023/03/bluetooth-le-regulatory-aspects-document.pdf>
- M. Woolley, Bluetooth SIG. *The Bluetooth Low Energy Primer*, apartados 6.1, 7.4 y 7.8. <https://www.bluetooth.com/bluetooth-le-primer/>
- Rohde & Schwarz. *Bluetooth Adaptive Frequency Hopping on R&S CMW*, nota de aplicación 1C108. <https://scdn.rohde-schwarz.com/ur/pws/dl_downloads/dl_application/application_notes/1c108/1C108_0e_Bluetooth_BR_EDR_AFH.pdf>
- Texas Instruments. *Bluetooth low energy Beacons* (SWRA475A), apartado de coexistencia. <https://www.ti.com/document-viewer/lit/html/SWRA475A/coexistence-swra4755506>
- Silicon Labs. *AN1128: Bluetooth Coexistence with Wi-Fi*. <https://www.silabs.com/documents/public/application-notes/an1128-bluetooth-coexistence-with-wifi.pdf>
- Silicon Labs. *Multiprotocol Wi-Fi Coexistence Fundamentals: Managed Coexistence* (cita IEEE 802.15.2-2003, cláusula 6). <https://docs.silabs.com/coexistence/latest/multiprotocol-wifi-coexistence-fundamentals/04-managed-coexistence>
- MathWorks. *WLAN Radio Frequency Channels* (canales de 2,4 GHz separados 5 MHz; canales sin solape 1, 6 y 11). <https://www.mathworks.com/help/wlan/gs/wlan-radio-frequency-channels.html>
