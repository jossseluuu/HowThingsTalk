---
title: "¿Cómo aguanta años con una pila de botón un sensor de casa que sigue conectado a la red?"
section: "09_IOT"
language: "es"
status: "published"
order: 4
depth: "intermediate"
summary: "Un sensor a pilas no escucha la radio de forma continua: duerme casi todo el tiempo y solo despierta unos milisegundos para preguntar a su padre si hay algo para él, o en momentos pactados con él. Su padre, siempre encendido, le guarda los mensajes mientras tanto. Para avisar de un evento no tiene que esperar: transmite en cuanto ocurre. La duración de la pila depende sobre todo de cada cuánto pregunta y de lo que gasta dormido."
prerequisites:
  - "Cómo se organiza una red Thread en routers e hijos (artículo 09·02)"
  - "Qué es la corriente media y qué mide un mAh (se explica en el artículo)"
translation: "../../EN/09_IOT/04-HowSmartHomeSensorsLastYearsOnABattery.md"
---

# ¿Cómo aguanta años con una pila de botón un sensor de casa que sigue conectado a la red?

## Pregunta y encuadre

Un sensor de puerta Thread lleva una pila de botón CR2032. Avisa en cuanto abres la puerta y responde si el controlador de casa le pregunta algo. Aun así, la pila dura mucho más que unos días. Una radio que escucha sin parar la agotaría en ese tiempo. La pregunta es qué hace el sensor para seguir en la red sin escuchar casi nunca.

Este artículo explica cómo duermen los aparatos a pilas de una red Thread y cómo Matter ajusta ese sueño. Se centra en el reparto de tiempo de la radio y en las cuentas de energía.

- **Profundidad:** intermedia. Hay cuentas de microamperios y un diagrama de tiempos.
- **Conocimientos previos:** conviene saber qué es un router y un hijo en Thread, explicado en [¿Cómo llega un mensaje de aparato en aparato en una red Thread de casa, y qué pasa si desenchufas uno?](02-ComoSaltanLosMensajesEnUnaRedThread.md). El equivalente en WiFi, para comparar, está en [¿Cómo sigue conectado al WiFi el móvil con la pantalla apagada sin gastar la batería?](../01_RedesWiFi/02-ComoDuermeElMovilSinSoltarElWiFi.md). Lo necesario sobre corriente y capacidad se explica aquí.
- **Fuera de alcance:** el alta del aparato en la red, explicada en [¿Cómo se une un aparato Matter a tu casa con solo escanear su código QR?](03-ComoSeUneUnAparatoMatterATuCasa.md); la química de la pila; Zigbee y otras redes; y la comparación entre productos.

## Respuesta corta

El sensor apaga la radio casi todo el tiempo, transmite en cuanto tiene algo que decir porque su padre siempre escucha, y para recibir solo despierta unos milisegundos cada cierto tiempo a recoger lo que su padre le ha guardado.

### Resumen de 60 segundos

En Thread, los aparatos enchufados hacen de routers y tienen la radio siempre encendida. Un sensor a pilas se cuelga de uno de ellos, su «padre», como hijo dormido.

Enviar no es el problema. Cuando la puerta se abre, el sensor despierta, transmite y vuelve a dormir. Su padre está escuchando siempre, así que el aviso llega en el acto.

Recibir sí lo es. Si alguien quiere mandar algo al sensor, el padre lo guarda. El sensor despierta cada cierto tiempo y le pregunta si hay algo para él. Si no hay nada, vuelve a dormir en pocos milisegundos. En Thread 1.2 existe otra forma: el sensor y el padre pactan momentos fijos en los que el sensor escucha un instante, sin tener que preguntar.

Matter añade encima una política: el sensor pregunta muy espaciado mientras está en reposo y muy seguido durante unos segundos tras cada actividad.

Las cuentas muestran por qué funciona. En una medida de Nordic Semiconductor, cada pregunta cuesta unos 14 µC y el chip dormido gasta unos 2 µA. Preguntando cada segundo, la media sale en unos 16 µA y una CR2032 de 225 mAh duraría alrededor de año y medio. Preguntando cada 30 s, la media baja a unos 2,5 µA. Entonces lo que más gasta es el sueño, no la radio.

## Modelo mental

Piensa en alguien que vive en el campo y tiene un apartado en la oficina de correos del pueblo. La oficina abre todo el día y recibe sus cartas. Él no espera junto al buzón: pasa a mirar cada cierto tiempo. Si hay cartas, se las lleva; si no, se va enseguida. Cuando quiere enviar algo, en cambio, va a la oficina en el momento y lo deja, porque la oficina siempre está abierta.

La oficina es el padre. El apartado es la cola donde el padre guarda los mensajes. Las visitas son las preguntas del sensor. Pasar más a menudo hace que las cartas lleguen antes a su destino, pero cuesta más paseos.

**Dónde se rompe la analogía.** Una oficina guarda las cartas semanas. Un padre Thread solo guarda los mensajes un tiempo limitado y con poca memoria. Si el sensor tarda demasiado en preguntar, los mensajes se pierden. Además, la modalidad de Thread 1.2 no tiene equivalente postal: es el cartero quien acude a la casa a una hora pactada, y el sensor solo tiene que abrir la puerta un instante. Para eso, los dos relojes deben ir sincronizados con un error de microsegundos.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

**La radio.** Thread usa IEEE 802.15.4 en la banda de 2,4 GHz a 250 kbit/s (Nordic, *nRF52840 Product Specification*, características principales). Un router mantiene la radio siempre encendida y reenvía tráfico. Un aparato mínimo se cuelga de un único router, su padre, y le entrega todo (OpenThread, *Node Roles and Types*).

**Tipos de hijo.** Un hijo mínimo con la radio siempre encendida (MED) no necesita preguntar a su padre. Un hijo dormido (SED) tiene la radio apagada casi siempre y despierta de vez en cuando para preguntar (OpenThread, *Node Roles and Types*). Desde Thread 1.2 existe también el hijo dormido sincronizado (SSED), que despierta en momentos pactados en lugar de preguntar (Nordic, *Sleepy End Device types in Thread*).

**Un ciclo de un hijo dormido (SED):**

1. El sensor duerme. La radio está apagada y el procesador, en su modo de menor consumo con un reloj de baja frecuencia en marcha.
2. Vence su temporizador. El sensor enciende la radio y envía a su padre una petición de datos de la capa MAC (Silicon Labs, *Sleepy End Devices*).
3. El padre confirma la petición. En esa confirmación, un bit indica si tiene datos pendientes para él (Silicon Labs, *Sleepy End Devices*).
4. Si el bit dice que no, el sensor apaga la radio y vuelve a dormir.
5. Si dice que sí, el sensor deja el receptor encendido, recibe la trama y después vuelve a dormir.

**Cuando hay un evento.** Si la puerta se abre, el sensor no espera a su próximo turno. Despierta, transmite a su padre y vuelve a dormir. El padre puede recibirle en cualquier momento porque tiene la radio siempre encendida (Nordic, *Thread device types*).

**Un ciclo de un hijo sincronizado (SSED).** El hijo y el padre acuerdan un periodo. Se llama muestreo coordinado (CSL, *Coordinated Sampled Listening*). En cada periodo, el hijo enciende el receptor durante una ventana corta. Si el padre tiene algo, lo transmite justo en esa ventana. Si no hay actividad, el hijo vuelve a dormir sin haber transmitido nada (Nordic, *Sleepy End Device types in Thread*). Si un mensaje no cabe en la ventana, la primera trama llega en ella y el resto se recoge con peticiones de datos normales, como en un SED (Nordic, *Thread device types*).

**La política de Matter.** Matter llama ICD (*Intermittently Connected Device*) a un aparato que no siempre está localizable, como uno a pilas que apaga partes de su hardware (Silicon Labs, *Matter ICD*). Un ICD alterna dos modos:

- **Reposo.** Pregunta a su padre con un intervalo lento.
- **Activo.** Tras una actividad de red o un evento, pregunta con un intervalo rápido durante un tiempo mínimo. Después vuelve al reposo (Nordic, *Reducing power consumption in Matter*).

### 2. Qué hace cada componente

**El padre (un router Thread).** Escucha siempre. Guarda en una cola los mensajes dirigidos a sus hijos dormidos y los entrega cuando el hijo pregunta. En IEEE 802.15.4, cada mensaje guardado así caduca si no se recoge en un plazo, `macTransactionPersistenceTime`; al caducar, se descarta (IEEE 802.15.4-2006, 7.1.1.1.3, recogido en el documento de trabajo 15-09-0829 del grupo IEEE 802.15).

**El hijo dormido.** Decide cada cuánto pregunta. Con un periodo corto recibe antes, pero gasta más (Silicon Labs, *Sleepy End Devices*). Desde Thread 1.2, OpenThread usa además el aviso de pendientes ampliado (*Enhanced Frame Pending*): el hijo puede enterarse de que hay datos esperando al recibir un mensaje normal, sin preguntar.

**La supervisión.** El hijo tiene que saber si su padre sigue ahí. Con la supervisión de hijos de OpenThread, el padre envía una trama vacía al hijo si lleva un tiempo sin transmitirle nada. Si el hijo no oye a su padre en un plazo, da la conexión por perdida y busca otro padre. Por defecto, esos tiempos son 129 s en el padre y 190 s en el hijo (OpenThread, *Child Supervision*). Esta función viene desactivada de serie.

**El clúster de gestión ICD de Matter.** Publica al resto de la red cómo duerme el aparato (Silicon Labs, *Matter ICD*; modelo de datos de Matter, `ICDManagement.xml`):

- `IdleModeDuration`: cuánto puede durar el reposo. Admite de 1 a 64 800 s, es decir, hasta 18 h.
- `ActiveModeDuration`: cuánto dura como mínimo el modo activo, en milisegundos.
- `ActiveModeThreshold`: cuánto sigue activo como mínimo tras una actividad de red. Vale 300 ms por defecto.

**SIT y LIT.** Matter distingue dos clases de ICD. Uno de reposo corto (SIT) pregunta con un intervalo lento de 15 s o menos, así que siempre se le puede alcanzar en poco tiempo; el ejemplo típico es una cerradura. Uno de reposo largo (LIT) pregunta con más de 15 s de intervalo. Necesita sincronizarse con quien le habla; el ejemplo típico es un sensor (Nordic, *Reducing power consumption in Matter*; Silicon Labs, *Matter ICD*). Un LIT debe soportar el protocolo de *check-in* y mantenerse activo al menos 5 s tras cada actividad (Silicon Labs, *Matter ICD*).

**El *check-in*.** Si un LIT pierde las suscripciones de sus clientes, por ejemplo al cambiar la pila, envía un mensaje de *check-in* sin sesión al cliente registrado. Lo protege con un secreto compartido que recibió al registrarse. Así el cliente sabe que el aparato vuelve a estar localizable (Silicon Labs, *Matter ICD*).

### 3. Parámetros que importan

**La pila.** Una CR2032 de Duracell tiene una capacidad nominal de 225 mAh. Está medida con descarga continua sobre 15 kΩ hasta 2,0 V. Su corriente continua máxima es de 3 mA, y admite pulsos de 10 mA durante 1 s. Su autodescarga es menor del 2 % al año a 20 °C (Duracell, ficha de la CR2032). 225 mAh equivalen a 810 C de carga.

**Escuchar sin parar.** Un chip típico de estas redes, el nRF52840, consume 4,6 mA de pico al recibir y 4,8 mA al transmitir a 0 dBm (Nordic, *nRF52840 Product Specification*). Con 4,6 mA continuos, una CR2032 de 225 mAh duraría unas 49 h. Es una estimación que ignora todo lo demás, pero muestra la escala: unos dos días.

**Dormir.** El mismo chip consume 1,5 µA a 3 V con el reloj de tiempo real activo para despertarse, sin retener la RAM (Nordic, *nRF52840 Product Specification*). Es unas 3000 veces menos que escuchando.

**Una medida real.** Nordic mide un hijo dormido de Thread 1.4 en placas de desarrollo a 3,0 V, con 0 dBm y una pregunta por segundo, sin datos pendientes. Con el chip nRF54L15, cada pregunta cuesta 14,3 µC, la corriente media dormido es de 1,98 µA y el total es de 980 µC por minuto (Nordic, *OpenThread power consumption*). 14,3 µC equivalen a unos 3 ms de receptor encendido a 4,6 mA; es una equivalencia aproximada, porque los dos datos son de chips distintos.

**Las cuentas.** Con los datos de esa medida y la pila de 225 mAh, sin contar eventos, sensor ni autodescarga:

| Pregunta cada | Carga por minuto | Corriente media | Parte que gasta el sueño | Duración teórica |
|---|---|---|---|---|
| 1 s | 980 µC | 16,3 µA | 12 % | ~1,6 años |
| 5 s | 290 µC | 4,8 µA | 41 % | ~5,3 años |
| 30 s | 147 µC | 2,5 µA | 81 % | ~10 años |

La fila de 1 s es la medida de Nordic. Las otras dos se calculan con el mismo coste por pregunta y la misma corriente dormido. La corriente media es la carga por minuto dividida entre 60 s. La duración es la capacidad dividida entre la corriente media.

**Lo que dicen las cuentas.** Al espaciar las preguntas, la radio deja de ser lo que más gasta. A partir de unos segundos, manda la corriente dormido. A 10 años, además, la autodescarga de hasta un 2 % anual ya resta una parte apreciable de la pila.

**Los relojes del CSL.** En el modo sincronizado, el hijo debe despertar justo cuando el padre transmite. IEEE 802.15.4-2015 exige osciladores con una precisión de 40 ppm (Nordic, *Sleepy End Device types in Thread*). Con 40 ppm, un reloj puede desviarse hasta 40 µs por cada segundo transcurrido, o 400 µs en 10 s. Por eso la ventana de escucha se ensancha cuanto más tiempo pasa sin resincronizar. La incertidumbre de la programación CSL se expresa en unidades de 10 µs; la documentación de Nordic da como requisito 20 unidades, 200 µs. Un margen menor ahorra energía, pero aumenta el riesgo de perder la transmisión del padre (Nordic, *Sleepy End Device types in Thread*).

**Valores típicos de Matter.** Silicon Labs recomienda para un LIT un reposo de 3600 s y un umbral de actividad de 5000 ms. Para un SIT recomienda un reposo de 600 s y un umbral de 1000 ms. En sus ejemplos, el intervalo lento de un SIT sobre OpenThread es de 5000 ms y el rápido, de 500 ms (Silicon Labs, *Matter ICD*). Son recomendaciones de un fabricante, no valores obligatorios.

### 4. Diagrama o flujo

```text
 HIJO DORMIDO (SED) CON SU PADRE
 tiempo ───────────────────────────────────────────────────────────►

 Padre    escucha siempre ═══════════════════════════════════════════
              ▲  │            ▲  │       ▲          ▲  │
 petición ────┘  │ ACK        │  │ ACK   │ aviso    │  │ ACK (+ datos)
 de datos        ▼ nada       │  ▼ nada  │ puerta   │  ▼
 Sensor   ─zzz─█─zzzzzzzzzzz─█─zzzzzzzz─█─zzzzzzzz─███─zzzzzzzzzzzzz
              ~ms            ~ms        evento      recibe el mensaje
                                        (no espera) guardado por el padre

 HIJO SINCRONIZADO (SSED, CSL)
 Sensor   ─zzz─▌─zzzzzzzz─▌─zzzzzzzz─▌█─zzzzzzzz─▌─zzzz
               ventanas cortas a periodo fijo; ▌█ = el padre transmite
               justo en la ventana y el sensor recibe sin haber preguntado

 POLÍTICA ICD DE MATTER
   reposo:  preguntas espaciadas (intervalo lento)
   evento o actividad ──► activo: preguntas seguidas (intervalo rápido)
                          durante al menos ActiveModeThreshold
   ──► vuelta al reposo
```

## Límites, excepciones y casos reales

- **La latencia hacia el sensor es el precio.** Una orden al sensor, como cambiar su configuración, puede esperar hasta la siguiente pregunta. En un LIT, eso pueden ser minutos. Por eso Matter tiene el modo activo y, en los LIT, el disparador de actividad por el usuario: pulsar un botón del aparato lo pone en modo activo para reconfigurarlo (Silicon Labs, *Matter ICD*).
- **El padre importa.** La cola del padre es limitada. Si se llena, los mensajes nuevos se descartan (IEEE 802.15.4-2006, 7.1.1.1.3). En el modo sincronizado, la fiabilidad y el consumo dependen mucho de la precisión del reloj del padre. Nordic advierte que no se puede garantizar el mejor comportamiento en todas las instalaciones, porque el padre puede ser cualquier router Thread (Nordic, *Thread device types*).
- **Los tiempos de supervisión deben encajar.** Si el hijo pregunta menos a menudo de lo que el padre espera oírle, el padre puede darlo por perdido. Nordic recomienda que los tiempos de expiración del hijo sean mayores que su intervalo lento (Nordic, *Reducing power consumption in Matter*).
- **Cambiar de padre gasta.** Si el padre desaparece, el hijo tiene que volver a unirse a la red. Ese proceso mantiene la radio más tiempo encendida que una pregunta normal. Cuánta energía cuesta en un producto concreto no se ha medido aquí: **no verificado**.
- **El resto del aparato también consume.** Las cuentas anteriores son del chip de radio en placas de desarrollo. Un producto real suma el sensor, los reguladores de tensión, los LED y las fugas de su circuito. La duración real suele ser menor que la teórica.
- **Los picos de corriente.** La radio pide unos 5 mA al transmitir o recibir. Es más que la corriente continua máxima de 3 mA que da la ficha de la CR2032, aunque menos que los pulsos de 10 mA durante 1 s que admite (Duracell; Nordic). Cómo se resuelve eso en cada producto depende de su diseño eléctrico.
- **En WiFi la política la marca el punto de acceso.** Un ICD Matter por WiFi no fija su propio ritmo de preguntas: depende del intervalo de balizas y del DTIM que configure el punto de acceso (Silicon Labs, *Matter ICD*; Nordic, *Reducing power consumption in Matter*).

## Consecuencias prácticas

- **Los avisos de un sensor llegan al instante.** Abrir una puerta no espera a ningún turno: el sensor transmite y su padre lo oye.
- **Hablarle a un sensor es lo lento.** Si la app tarda en aplicar un cambio de configuración, puede ser porque el sensor todavía no ha preguntado. Pulsar un botón del aparato suele despertarlo.
- **Los sensores a pilas dependen de los aparatos enchufados.** Sin un router cerca que escuche siempre y guarde sus mensajes, un hijo dormido no tiene a quién preguntar.
- **El diseñador elige entre latencia y años de pila.** El intervalo lento es la palanca principal. Pasar de 1 s a 30 s multiplica la duración teórica por más de seis en las cuentas de arriba.
- **A partir de cierto punto, lo que manda es dormir bien.** Cuando las preguntas ya son espaciadas, ahorrar más exige bajar la corriente en reposo: apagar RAM que no se usa, quitar los LED y desactivar periféricos (Nordic, *Reducing power consumption in Matter*).

## Preguntas frecuentes

### ¿Es lo mismo que el ahorro de energía del WiFi del móvil?

La idea es parecida: un punto de acceso o un padre guarda los datos mientras el aparato duerme. El detalle cambia. En WiFi, el móvil despierta para escuchar las balizas que el punto de acceso emite a intervalos fijos. En un SED de Thread, es el hijo quien decide cuándo preguntar. Con CSL, el hijo y su padre pactan las ventanas entre los dos.

### ¿El sensor está desconectado mientras duerme?

No para la red. Sigue apuntado como hijo en la tabla de su padre y conserva su dirección. Solo tiene la radio apagada. Para Matter, un ICD está localizable, pero con retraso.

### ¿Por qué no hacen de router los sensores a pilas?

Un router tiene que escuchar siempre para reenviar el tráfico de los demás. Con unos 4,6 mA de recepción continua, una CR2032 duraría unos dos días.

### ¿Un sensor LIT es menos seguro porque se le oye menos?

No. Dormir más no cambia el cifrado ni la autenticación de sus mensajes. El *check-in* de un LIT va protegido con un secreto compartido con el cliente registrado (Silicon Labs, *Matter ICD*).

## Fuentes

- OpenThread (Google). *Thread Primer*: «Node Roles and Types». <https://openthread.io/guides/thread-primer/node-roles-and-types>
- OpenThread (Google). *Child Supervision*. Supervisión del hijo, intervalo de 129 s y plazo de comprobación de 190 s. <https://openthread.io/guides/build/features/child-supervision>
- Silicon Labs. *OpenThread Sleepy Devices* (OpenThread 2.7.0): «Sleepy End Devices (SEDs)». Petición de datos, bit de datos pendientes y *Enhanced Frame Pending*. <https://docs.silabs.com/openthread/2.7.0/openthread-sleepy-devices/02-sleepy-end-devices-seds>
- Nordic Semiconductor. *nRF Connect SDK*: «Sleepy End Device types in Thread». SED frente a SSED, CSL, incertidumbre y precisión de reloj. <https://nrfconnectdocs.nordicsemi.com/ncs/latest/nrf/protocols/thread/sed_ssed.html>
- Nordic Semiconductor. *nRF Connect SDK*: «Thread device types». Cola del padre y ventanas CSL. <https://nrfconnectdocs.nordicsemi.com/ncs/latest/nrf/protocols/thread/device_types.html>
- Nordic Semiconductor. *nRF Connect SDK*: «OpenThread power consumption». Medidas de un hijo dormido Thread 1.4 con pregunta cada 1000 ms. <https://nrfconnectdocs.nordicsemi.com/ncs/latest/nrf/protocols/thread/overview/power_consumption.html>
- Nordic Semiconductor. *nRF Connect SDK*: «Reducing power consumption in Matter». Intervalos lento y rápido, límite SIT/LIT de 15 s y tiempos de expiración. <https://nrfconnectdocs.nordicsemi.com/addons/ncs-matter/latest/_sources/matter/getting_started/low_power_configuration.rst.txt>
- Nordic Semiconductor. *nRF52840 Product Specification*: características principales. Corrientes de recepción, transmisión y reposo. <https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/keyfeatures_html5.html>
- Silicon Labs. *Matter Intermittently Connected Devices (ICD)* (Matter 2.8.0). SIT, LIT, *check-in*, disparador de usuario y valores recomendados. <https://docs.silabs.com/matter/2.8.0/matter-overview-guides/matter-icd>
- Project CHIP (Connectivity Standards Alliance). Modelo de datos de Matter: `data_model/clusters/ICDManagement.xml`. Atributos y límites del clúster de gestión ICD. <https://pigweed.googlesource.com/third_party/github/project-chip/connectedhomeip/+/32401adc182f9c09a7b3c2336026f5927fc88a22/data_model/clusters/ICDManagement.xml>
- IEEE 802.15 TG4e. Documento 15-09-0829-00-004e, que reproduce con cambios el texto de IEEE 802.15.4-2006. Apartado 7.1.1.1.3: transacciones pendientes y `macTransactionPersistenceTime`. <https://mentor.ieee.org/802.15/dcn/09/15-09-0829-00-004e-pdf-version-edits-streamlined-security-and-efficiency-enhancements-to-ieee-802-15-4-2006.pdf>
- Duracell. Ficha técnica de la CR2032 (225 mAh). Capacidad, corrientes máximas y autodescarga. <https://www.duracell.com/wp-content/uploads/2021/06/CR2032CH_225mAh.pdf>
