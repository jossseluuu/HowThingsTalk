---
title: "¿Por qué HTTP/3 deja TCP y viaja sobre UDP?"
section: "04_TransferenciaDeDatos"
language: "es"
status: "published"
order: 4
depth: "intermediate"
summary: "UDP no garantiza nada, pero HTTP/3 no renuncia a la fiabilidad: la rehace encima con QUIC. QUIC entrega cada petición en su propio flujo, de modo que un paquete perdido no frena a las demás. Además junta el saludo de transporte y el de cifrado en un solo viaje de ida y vuelta, y cifra casi toda la cabecera. Ir sobre UDP es la forma de cruzar los routers y cortafuegos actuales y de poder cambiar el protocolo con una actualización del navegador, no del sistema operativo."
prerequisites:
  - "Cómo entrega TCP los datos en orden (artículo 04·01)"
  - "Cómo decide TCP a qué velocidad enviar (artículo 04·02)"
  - "Qué es TLS y cómo se comprueba un certificado (artículo 10·02)"
translation: "../../EN/04_DataTransfer/04-WhyHTTP3LeavesTCPAndRunsOverUDP.md"
---

# ¿Por qué HTTP/3 deja TCP y viaja sobre UDP?

## Pregunta y encuadre

Durante décadas, la web ha viajado sobre TCP. TCP numera los bytes, reenvía lo que se pierde y lo entrega todo en orden. UDP no hace nada de eso: lleva datagramas sueltos que pueden perderse o llegar desordenados. Sin embargo, cuando el navegador del móvil abre hoy una web grande, muchas veces ya no usa TCP. Usa HTTP/3, que va sobre QUIC, y QUIC va dentro de datagramas UDP. ¿Por qué cambiar un transporte fiable por uno que no garantiza nada?

Este artículo explica qué problemas de TCP motivaron QUIC, qué reconstruye QUIC encima de UDP y qué cuesta ese cambio.

- **Profundidad:** intermedia. Hay cuentas sencillas con tiempos de ida y vuelta (RTT) y algunos tamaños en bytes.
- **Conocimientos previos:** ayuda saber cómo ordena TCP los bytes, explicado en [¿Cómo entrega TCP los datos en orden si los paquetes llegan desordenados?](01-ComoEntregaTCPLosDatosEnOrden.md), y cómo regula su velocidad, explicado en [¿Cómo sabe TCP a qué velocidad puede enviar sin saturar la red?](02-ComoSabeTCPAQueVelocidadEnviar.md). Para la parte del cifrado sirve [¿Cómo sabe el móvil que la web a la que se conecta es de verdad quien dice ser?](../10_SeguridadYCriptografia/02-ComoSabeElMovilQueUnaWebEsAutentica.md).
- **Fuera de alcance:** el detalle de la compresión de cabeceras (QPACK), las extensiones como QUIC multicamino o WebTransport, y qué ve un observador de la red, que trata [¿Qué puede ver tu operador de internet de lo que haces aunque la web use HTTPS?](../11_PrivacidadYHuella/02-QueVeTuOperadorAunqueUsesHTTPS.md). Tampoco se comparan navegadores ni servidores.

## Respuesta corta

HTTP/3 no abandona la fiabilidad: QUIC la rehace encima de UDP de una forma que TCP no puede adoptar, con flujos independientes y cifrado integrado, y UDP es solo el sobre que la red actual ya deja pasar.

### Resumen de 60 segundos

TCP tiene tres problemas para la web moderna. El primero es el bloqueo en cabeza de línea. HTTP/2 mete muchas peticiones en una sola conexión TCP, pero TCP solo ve una fila de bytes. Si se pierde un paquete, todo lo que va detrás espera, aunque pertenezca a otra imagen (RFC 9114, sección 1.1).

El segundo es el arranque. TCP necesita un viaje de ida y vuelta para abrir la conexión, y TLS 1.3 otro para acordar las claves. Son dos RTT antes de poder pedir nada.

El tercero es la osificación. TCP vive en el núcleo del sistema operativo, y cambiarlo exige actualizar sistemas que tardan años en renovarse. Además, muchos aparatos de la red leen y tocan las cabeceras TCP, y rompen lo que no reconocen (Langley *et al.*, 2017, sección 2).

Un protocolo de transporte nuevo tampoco sirve, porque los cortafuegos y los NAT bloquean lo que no conocen. UDP sí pasa. Por eso QUIC va dentro de UDP y reconstruye encima la fiabilidad, el orden y el control de congestión.

QUIC lo hace por flujos: cada petición tiene el suyo y se ordena por separado. Junta el saludo de transporte con el de TLS 1.3 y abre en un solo RTT, o en cero si ya conocía al servidor. Cifra casi toda la cabecera, así que la red no puede depender de ella. Y identifica la conexión con un número propio, no con la dirección IP, para sobrevivir a un cambio de red.

El precio es más trabajo de CPU y una vía de escape: en una pequeña parte de las redes UDP está bloqueado, y el navegador vuelve a TCP.

## Modelo mental

Imagina un túnel de un solo carril por el que pasan los coches de muchas empresas de reparto. Si un coche se avería, todos los de detrás se paran, aunque vayan a otro destino y no tengan nada que ver con él. Eso es HTTP/2 sobre TCP: muchas peticiones en una única fila.

QUIC pinta varios carriles dentro del mismo túnel, uno por petición. Si un coche se para en un carril, solo espera ese carril. Los demás siguen.

La analogía se rompe en un punto importante. Los carriles de QUIC no son anchura extra: todos comparten los mismos paquetes y el mismo control de congestión. Un solo paquete puede llevar trozos de varios flujos. Si ese paquete se pierde, esperan todos los flujos que iban en él. Y cuando hay congestión, la conexión entera frena, no solo un carril.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

Así es la primera visita a una web con HTTP/3:

1. **Descubrimiento.** El navegador necesita saber que el servidor habla HTTP/3. Puede saberlo por la cabecera `Alt-Svc` de una respuesta anterior por HTTP/1.1 o HTTP/2 (RFC 9114, sección 3.1). También puede leerlo antes de conectar, en un registro DNS de tipo HTTPS con el valor `alpn=h3` (RFC 9460, secciones 7.1 y 10.4.1).
2. **Primer datagrama.** El cliente envía un paquete *Initial* dentro de un datagrama UDP, normalmente al puerto 443 (RFC 9308, sección 8). Dentro va el saludo de TLS 1.3 (*ClientHello*) en una trama CRYPTO. El datagrama se rellena hasta al menos 1200 bytes (RFC 9000, sección 14.1).
3. **Respuesta del servidor.** El servidor contesta con sus propios paquetes *Initial* y *Handshake*. Llevan el resto del saludo TLS: su parte del acuerdo de claves, el certificado y la confirmación. Hasta comprobar la dirección del cliente, no puede enviarle más del triple de bytes de los que ha recibido de ella (RFC 9000, sección 8.1).
4. **Petición.** El cliente cierra su parte del saludo y, en el mismo envío, manda ya su petición HTTP. Ha pasado un RTT. El saludo completo cabe en tan solo cuatro datagramas (RFC 9000, sección 7.1).
5. **Flujos.** Cada petición y su respuesta van en su propio flujo bidireccional: el 0, el 4, el 8 y así sucesivamente (RFC 9114, sección 6.1). Los datos viajan en tramas STREAM, y un paquete puede llevar tramas de varios flujos.
6. **Acuses y pérdidas.** El receptor confirma los paquetes con tramas ACK. Si uno se pierde, el emisor no reenvía el paquete: vuelve a mandar su contenido en paquetes nuevos, con número nuevo (RFC 9000, sección 13.3). Mientras tanto, los flujos que no tenían datos en el paquete perdido siguen entregando.
7. **Visitas siguientes.** Si el cliente guardó datos de una conexión anterior, puede mandar la petición en el primer datagrama, sin esperar ningún RTT. Es el modo 0-RTT, que tiene un riesgo de repetición que se explica más abajo (RFC 9001, sección 4.6).
8. **Cambio de red.** Si el móvil pasa del WiFi a la red móvil, cambia su dirección IP. El servidor reconoce la conexión por su identificador y comprueba el nuevo camino con un intercambio PATH_CHALLENGE y PATH_RESPONSE (RFC 9000, secciones 8.2 y 9).

### 2. Qué hace cada componente

**UDP.** Solo añade puertos, longitud y una suma de comprobación: una cabecera de 8 bytes (RFC 768). No ordena, no reenvía y no controla la congestión. Su papel aquí es otro: es un tipo de tráfico que los NAT y los cortafuegos ya saben tratar. Y al no hacer casi nada, deja que todo lo demás viva dentro de la aplicación.

**Paquete QUIC.** Durante el saludo se usan paquetes de cabecera larga (*Initial*, *0-RTT*, *Handshake*, *Retry*). Después, paquetes de cabecera corta (RFC 9000, sección 17). Casi todo va cifrado y autenticado. Incluso el número de paquete se oculta con una protección de cabecera aparte (RFC 9001, sección 5.4). A la vista quedan pocos campos, como el identificador de conexión.

**Tramas.** Dentro de cada paquete van tramas de distinto tipo: STREAM lleva datos de un flujo, ACK confirma paquetes, CRYPTO lleva el saludo TLS y PATH_CHALLENGE comprueba un camino nuevo (RFC 9000, sección 19).

**Flujos.** Cada flujo entrega sus bytes en orden, pero QUIC no ordena unos flujos respecto a otros (RFC 9000, sección 2). Así, un hueco en un flujo no retiene a los demás (RFC 9308, sección 4). El control de flujo, que evita llenar la memoria del receptor, se aplica por flujo y por conexión (RFC 9000, sección 4).

**Números de paquete y acuses.** Los números de paquete solo crecen y nunca se reutilizan (RFC 9000, sección 12.3). En TCP, una retransmisión lleva el mismo número de secuencia que el original. Por eso, cuando llega el acuse, TCP no sabe cuál de los dos envíos confirma. En QUIC esa ambigüedad no existe, y la medida del RTT es más limpia (RFC 9002, sección 4.2). Los ACK de QUIC pueden describir muchos rangos recibidos, frente a los tres bloques SACK que suele admitir TCP (RFC 9002, sección 4.5).

**TLS 1.3 integrado.** QUIC no usa los registros de TLS. Transporta los mensajes del saludo TLS en tramas CRYPTO y protege los paquetes con las claves que ese saludo produce (RFC 9001, sección 4.1.3). No admite versiones de TLS anteriores a la 1.3 (RFC 9001, sección 4.2).

**Identificadores de conexión.** Cada extremo elige los suyos, de hasta 20 bytes en la versión 1 (RFC 9000, sección 19.15). Permiten seguir la conexión aunque cambien la IP o el puerto. Tras migrar, el cliente usa un identificador nuevo para que un observador no pueda enlazar el camino antiguo con el nuevo (RFC 9000, sección 9.5).

**Control de congestión.** QUIC lo implementa él mismo. El RFC 9002 describe uno parecido a NewReno de TCP, y permite que el emisor use otro, como CUBIC (RFC 9002, sección 7). La lógica es la del [artículo 04·02](02-ComoSabeTCPAQueVelocidadEnviar.md). Lo que cambia es que se aplica a toda la conexión, con todos sus flujos juntos (RFC 9114, sección 1.2).

**Implementación en espacio de usuario.** TCP está en el núcleo del sistema operativo. QUIC suele ir en una biblioteca dentro del navegador o de la aplicación. Así puede cambiar al ritmo de las actualizaciones de la aplicación (Langley *et al.*, 2017, sección 1).

### 3. Parámetros que importan

| Parámetro | Valor | Fuente |
|---|---|---|
| Puerto de HTTP/3 por defecto | UDP 443 | RFC 9308, sección 8 |
| Tamaño mínimo de datagrama que debe soportar el camino | 1200 bytes; si no, QUIC no se usa | RFC 9000, sección 14 |
| Límite antiamplificación antes de validar al cliente | 3 veces los bytes recibidos | RFC 9000, sección 8.1 |
| Viajes de ida y vuelta hasta poder enviar la petición | 1 RTT la primera vez; 0 RTT al reanudar | RFC 9001, sección 4.6; RFC 9000, sección 7 |
| Números de paquete | de 0 a 2⁶²−1, codificados en 1 a 4 bytes | RFC 9000, secciones 12.3 y 17.1 |
| Identificador de conexión | hasta 20 bytes (versión 1) | RFC 9000, sección 19.15 |
| Umbrales de pérdida | 3 paquetes posteriores confirmados, o 9/8 del RTT | RFC 9002, secciones 6.1.1 y 6.1.2 |
| RTT inicial si no hay medida | 333 ms, que da un primer temporizador de sondeo de 1 s | RFC 9002, sección 6.2.2 |
| Ventana de congestión inicial | 10 veces el tamaño máximo de datagrama, con tope en el mayor de 14 720 bytes o 2 datagramas | RFC 9002, sección 7.2 |
| Caducidad del estado UDP en un NAT | unos 30 s sin tráfico | RFC 9308, sección 3.2 |
| Redes que bloquean UDP | entre el 3 % y el 5 %, según medidas citadas | RFC 9308, sección 2 |

**Ejemplo de cuenta.** Supón un RTT de 50 ms, un valor ilustrativo para una red móvil. Ignora el tiempo de proceso del servidor.

- **TCP + TLS 1.3.** El saludo TCP tarda un RTT (RFC 9293) y el de TLS 1.3 otro (RFC 8446, sección 2). La petición sale a los 100 ms y el primer byte de respuesta llega a los 150 ms.
- **QUIC, primera visita.** La petición sale a los 50 ms y la respuesta llega a los 100 ms.
- **QUIC con 0-RTT.** La petición sale con el primer datagrama y la respuesta llega a los 50 ms.

La diferencia es de un RTT por conexión nueva. Con 50 ms apenas se nota. Con 200 ms, en una red móvil mala o en un enlace por satélite, son 200 ms por conexión.

### 4. Diagrama o flujo

Apertura de conexión, con el tiempo hacia abajo:

```text
TCP + TLS 1.3                          QUIC (primera visita)

Cliente            Servidor            Cliente            Servidor
  |--- SYN ----------->|                 |--- Initial ------->|  ClientHello
  |<-- SYN-ACK --------|  1 RTT          |<-- Initial -------|  ServerHello
  |--- ACK ----------->|                 |<-- Handshake -----|  certificado, Finished
  |--- ClientHello --->|                 |--- Handshake ---->|  Finished
  |<-- ServerHello ----|                 |--- petición ----->|  (1 RTT)
  |<-- cert, Finished -|  2 RTT          |<-- respuesta -----|  2 RTT
  |--- Finished ------>|
  |--- petición ------>|
  |<-- respuesta ------|  3 RTT
```

Bloqueo en cabeza de línea, con tres respuestas (A, B y C) y un paquete perdido que solo lleva datos de B:

```text
HTTP/2 sobre TCP: una sola fila de bytes
  [A1][B1][C1][A2][B2 perdido][C2][A3][C3]
                    ^
                    A2 ya se entregó. A3, C2 y C3 esperan al reenvío de B2.

HTTP/3 sobre QUIC: un flujo por respuesta
  flujo A: [A1][A2][A3]        -> se entrega sin esperar
  flujo B: [B1][ hueco ][...]  -> espera al reenvío de B2
  flujo C: [C1][C2][C3]        -> se entrega sin esperar
```

## Límites, excepciones y casos reales

- **El bloqueo en cabeza de línea no desaparece del todo.** Dentro de un flujo los bytes siguen yendo en orden. Si un paquete perdido llevaba datos de varios flujos, todos ellos esperan. La compresión de cabeceras también puede crear dependencias entre flujos; QPACK deja al codificador elegir entre comprimir más o bloquear menos (RFC 9114, sección 4.2.1).
- **La congestión es común.** Una pérdida frena la ventana de congestión de toda la conexión, no solo la del flujo afectado (RFC 9114, sección 1.2).
- **UDP no siempre pasa.** Entre el 3 % y el 5 % de las redes bloquean UDP, según las medidas que cita el RFC 9308 (sección 2). En el despliegue de Google, un 4,4 % de los clientes de vídeo no pudo usar QUIC, sobre todo en redes corporativas (Langley *et al.*, 2017, sección 7.2). En ese caso el cliente debe volver a HTTP sobre TCP (RFC 9114, sección 3.1).
- **Cuesta más CPU.** En el despliegue de Google, QUIC empezó gastando unas 3,5 veces más CPU de servidor que TLS sobre TCP, y tras optimizarlo, unas 2 veces (Langley *et al.*, 2017, sección 6.7). Esas cifras son de la versión inicial de Google, anterior al estándar del IETF. El coste en las implementaciones actuales del RFC 9000 no está verificado aquí.
- **El 0-RTT se puede repetir.** Un atacante que capture el primer datagrama puede reenviarlo, y el servidor no puede descartar solo una parte de esos datos (RFC 9001, sección 2.1; RFC 9308, sección 3.1). Por eso solo debe usarse para peticiones que no cambian nada si se repiten, como leer una página, y nunca para un pago.
- **La migración tiene límites.** En la versión 1 solo el cliente puede cambiar de dirección. Validar el nuevo camino cuesta al menos un RTT, y el control de congestión vuelve a empezar (RFC 9308, sección 9).
- **Los NAT olvidan antes.** El estado UDP en un NAT puede caducar a los 30 s sin tráfico. Una conexión inactiva necesita paquetes de mantenimiento, que gastan datos y batería (RFC 9308, sección 3.2).
- **Las mejoras dependen de la red.** Google midió con su versión inicial de QUIC un 8,0 % menos de latencia en la búsqueda en escritorio y un 3,6 % en móvil. Las interrupciones de vídeo en YouTube bajaron un 18,0 % en escritorio y un 15,3 % en móvil (Langley *et al.*, 2017, tablas 1 y 2). Son medias de un servicio concreto en 2017, no una ganancia garantizada.

## Consecuencias prácticas

- **Páginas con muchos recursos en redes con pérdidas.** Una pérdida no congela todas las imágenes a la vez, solo las que tenían datos en el paquete perdido.
- **Conexiones nuevas más rápidas.** Cada conexión nueva ahorra un RTT, y una visita repetida puede ahorrar dos. Se nota más cuanto mayor es el RTT.
- **Cambiar de WiFi a datos sin reconectar.** Si cliente y servidor lo admiten, una descarga o una videollamada puede seguir tras el cambio de red sin un saludo nuevo.
- **Redes corporativas.** Donde UDP está bloqueado, el navegador vuelve a HTTP/2 o HTTP/1.1 sobre TCP. La web funciona igual, pero sin estas ventajas.
- **Evolución más rápida.** Como QUIC va en la aplicación y casi todo va cifrado, el protocolo se puede mejorar con una actualización del navegador. Los aparatos de la red no pueden depender de campos que no ven.
- **Para quien diseña.** La aplicación asume trabajo que antes hacía el núcleo: control de congestión, temporizadores y cifrado de cada paquete. Eso consume más CPU y exige más cuidado en la implementación.

## Preguntas frecuentes

### ¿HTTP/3 es menos fiable por ir sobre UDP?

No. UDP no garantiza nada, pero QUIC añade encima acuses, reenvíos, orden dentro de cada flujo y control de congestión. A la aplicación le llega la misma entrega fiable que con TCP. Lo que cambia es que el orden se garantiza por flujo y no para toda la conexión.

### ¿QUIC y HTTP/3 son lo mismo?

No. QUIC es un protocolo de transporte de uso general (RFC 9000). HTTP/3 es la forma de llevar HTTP encima de QUIC (RFC 9114). QUIC transporta también otros protocolos, como DNS sobre QUIC (RFC 9250).

### ¿Por qué no se mejoró TCP en lugar de crear algo nuevo?

Se intentó. TCP Fast Open, por ejemplo, permite enviar datos en el primer paquete. Pero su despliegue se quedó corto por las interferencias de aparatos intermedios y por la lentitud con que se actualizan los sistemas operativos (Langley *et al.*, 2017, sección 8). Además, TCP Fast Open solo cabe en un paquete, mientras que el 0-RTT de QUIC no tiene ese límite (RFC 9308, sección 2).

### ¿Puede mi operador ver lo que hago si uso HTTP/3?

Ve menos de la cabecera de transporte que con TCP, pero sigue viendo direcciones IP, tamaños y tiempos. Además, los primeros paquetes del saludo se pueden descifrar con datos públicos (RFC 9001, sección 5.2). El detalle está en [¿Qué puede ver tu operador de internet de lo que haces aunque la web use HTTPS?](../11_PrivacidadYHuella/02-QueVeTuOperadorAunqueUsesHTTPS.md).

## Fuentes

- [RFC 9000 — QUIC: A UDP-Based Multiplexed and Secure Transport, IETF (mayo de 2021)](https://www.rfc-editor.org/rfc/rfc9000.html). Flujos (2, 4), saludo (7), antiamplificación y validación de camino (8), migración (9), números de paquete (12.3), retransmisión de tramas (13.3), tamaño de datagrama (14) y formato de paquetes (17).
- [RFC 9001 — Using TLS to Secure QUIC, IETF (mayo de 2021)](https://www.rfc-editor.org/rfc/rfc9001.html). Tramas CRYPTO (4.1.3), TLS 1.3 como mínimo (4.2), 0-RTT y repetición (2.1, 4.6), claves de los paquetes *Initial* (5.2) y protección de cabecera (5.4).
- [RFC 9002 — QUIC Loss Detection and Congestion Control, IETF (mayo de 2021)](https://www.rfc-editor.org/rfc/rfc9002.html). Diferencias con TCP (4), umbrales de pérdida y RTT inicial (6), control de congestión y ventana inicial (7).
- [RFC 9114 — HTTP/3, IETF (junio de 2022)](https://www.rfc-editor.org/rfc/rfc9114.html). Bloqueo de HTTP/2 sobre TCP (1.1), qué aporta QUIC (1.2), descubrimiento y vuelta a TCP (3.1), QPACK (4.2.1) y flujos por petición (6.1).
- [RFC 9308 — Applicability of the QUIC Transport Protocol, IETF (septiembre de 2022)](https://www.rfc-editor.org/rfc/rfc9308.html). Bloqueo de UDP y vuelta a TCP (2), 0-RTT (3.1), caducidad en NAT (3.2), flujos (4), puertos (8) y migración (9).
- [RFC 9460 — Service Binding and Parameter Specification via the DNS (SVCB and HTTPS RRs), IETF (noviembre de 2023)](https://www.rfc-editor.org/rfc/rfc9460.html). Registro DNS HTTPS y parámetro `alpn` (7.1, 10.4.1).
- [RFC 8446 — The Transport Layer Security (TLS) Protocol Version 1.3, IETF (agosto de 2018)](https://www.rfc-editor.org/rfc/rfc8446.html). Saludo de un RTT y datos 0-RTT sin garantía frente a repetición (2, 2.3).
- [RFC 9293 — Transmission Control Protocol (TCP), IETF (agosto de 2022)](https://www.rfc-editor.org/rfc/rfc9293.html). Saludo en tres pasos.
- [RFC 768 — User Datagram Protocol, IETF (agosto de 1980)](https://www.rfc-editor.org/rfc/rfc768.html). Formato de la cabecera UDP.
- [RFC 9250 — DNS over Dedicated QUIC Connections, IETF (mayo de 2022)](https://www.rfc-editor.org/rfc/rfc9250.html). Ejemplo de otro protocolo sobre QUIC.
- A. Langley *et al.* "The QUIC Transport Protocol: Design and Internet-Scale Deployment". *ACM SIGCOMM 2017*, Los Ángeles. [PDF](https://storage.googleapis.com/gweb-research2023-media/pubtools/4102.pdf). Motivación (1, 2), coste de CPU (6.7), bloqueo de UDP (7.2), TCP Fast Open (8) y mejoras medidas (tablas 1 y 2).
