---
title: "¿Cómo llega un mensaje de aparato en aparato en una red Thread de casa, y qué pasa si desenchufas uno?"
section: "09_IOT"
language: "es"
status: "published"
order: 2
depth: "intermediate"
summary: "En una red Thread, los aparatos enchufados hacen de routers y se cuentan entre ellos, cada pocos segundos, lo caro que es llegar a cada uno de los demás. Con esas cuentas cada router sabe a qué vecino pasar cada mensaje. Si desenchufas uno, sus vecinos dejan de oírlo y el tráfico sigue por la siguiente mejor ruta que ya conocían, sin que nadie tenga que configurar nada."
prerequisites:
  - "Por qué la señal de radio varía de un sitio a otro (artículo 00·03)"
  - "Qué es una dirección IP y un router de casa (lo necesario se explica en el artículo)"
translation: "../../EN/09_IOT/02-HowMessagesHopThroughAThreadMesh.md"
---

# ¿Cómo llega un mensaje de aparato en aparato en una red Thread de casa, y qué pasa si desenchufas uno?

## Pregunta y encuadre

Un sensor de puerta, una bombilla y un enchufe inteligente hablan Thread. El sensor está en el garaje y el aparato que conecta la red con el WiFi de casa está en el salón. Su radio no llega tan lejos. Aun así, el aviso de «puerta abierta» llega: va saltando de aparato en aparato. La pregunta es cómo sabe cada aparato a quién pasar el mensaje y qué ocurre cuando uno de los que reenvían desaparece.

Este artículo explica el encaminamiento dentro de una red Thread: quién reenvía, cómo se eligen las rutas y cómo se recupera la red cuando falta un aparato.

- **Profundidad:** intermedia. Hay direcciones en hexadecimal, una suma de costes y un diagrama.
- **Conocimientos previos:** ayuda saber por qué la calidad de la radio cambia de un sitio a otro, explicado en [¿Por qué la señal cambia tanto al mover el móvil unos centímetros?](../00_Fundamentos/03-PorQueLaCoberturaCambiaEnPocosCentimetros.md). Lo necesario sobre direcciones IP se explica aquí. El papel del router de borde frente a la nube se trata en [¿Por qué una bombilla inteligente pasa por un servidor lejano para encenderse desde la misma habitación?](01-PorQueLaBombillaInteligentePasaPorLaNube.md).
- **Fuera de alcance:** cómo añadir un aparato a la red (el comisionado), el cifrado, la capa de aplicación de Matter, Zigbee y la comparación entre marcas.

## Respuesta corta

Los aparatos que siempre están encendidos hacen de routers, se anuncian unos a otros cada pocos segundos cuánto cuesta llegar a cada router de la red, y cada uno pasa el mensaje al vecino que ofrece el camino más barato; si uno desaparece, los demás dejan de contarlo y usan la siguiente ruta que ya tenían calculada.

### Resumen de 60 segundos

Thread es una red IPv6 de baja potencia que usa la radio IEEE 802.15.4, a 250 kbit/s en la banda de 2,4 GHz. No hay un punto central por el que pase todo. Los aparatos con corriente fija, como bombillas y enchufes, pueden hacer de routers y reenviar mensajes. Los que van a pilas, como los sensores, se cuelgan de un router cercano, su «padre», y le entregan todo a él.

Cada router mide la calidad de la radio con cada vecino y la convierte en un coste: 1 si el enlace es muy bueno, 2 o 4 si es peor. Cada pocos segundos se anuncia a sus vecinos con una lista de lo que le cuesta llegar a cada router de la red. Sumando costes, cada router sabe qué vecino es el mejor siguiente salto hacia cualquier destino.

La dirección corta de cada aparato dice a qué router está colgado. Por eso basta con saber llegar a 32 routers como mucho, no a cada aparato.

Si desenchufas un router, sus vecinos dejan de recibir sus anuncios y lo borran de sus cuentas. Las rutas que pasaban por él se sustituyen por la siguiente mejor, que ya conocían. Si faltan routers, otro aparato capaz asciende. Si el que desaparece era el coordinador de la red, otro router toma su papel.

## Modelo mental

Imagina un pueblo con cruces de caminos. En cada cruce hay un poste con una tabla: «al cruce A, por aquí, cuesta 3; al cruce B, por allá, cuesta 5». Cada cierto tiempo, un mensajero de cada cruce visita los cruces vecinos y les enseña su tabla. Con eso, cada cruce actualiza la suya: «si mi vecino llega a B por 2 y llegar a mi vecino me cuesta 1, yo llego a B por 3». Las casas no tienen poste: cada casa está apuntada a un cruce, y su dirección dice a qué cruce pertenece.

Si un cruce queda cortado, sus vecinos dejan de ver a su mensajero. Al cabo de un rato lo tachan de sus tablas y mandan el tráfico por otro camino que ya conocían.

Los cruces son los routers Thread. Las casas son los aparatos que no reenvían, como los sensores a pilas. Las tablas son las tablas de rutas, y los mensajeros, los anuncios periódicos.

**Dónde se rompe la analogía.** En un pueblo, el coste de un camino depende de su longitud y no cambia. En Thread, el coste de cada enlace sale de la calidad de la radio en ese momento: una puerta que se cierra o una persona que pasa puede cambiarlo. Además, en el pueblo cabe cualquier número de cruces. En Thread hay como mucho 32 routers activos, porque la tabla completa tiene que caber en una trama de radio muy pequeña.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

**La radio.** Thread funciona sobre IEEE 802.15.4 a 250 kbit/s en 2,4 GHz (Silicon Labs, *Thread Technology Overview*). Una trama de esta radio tiene como mucho 127 octetos en la capa física (RFC 4944, apartado 4). Enviar esos 127 octetos a 250 kbit/s ocupa unos 4,1 ms de aire, sin contar el preámbulo ni la confirmación.

**Paquetes IPv6 en tramas pequeñas.** IPv6 exige que un enlace transporte paquetes de 1280 octetos. Eso no cabe en 127. La capa de adaptación 6LoWPAN comprime las cabeceras y trocea los paquetes grandes en fragmentos (RFC 4944, apartados 4 y 5.3; RFC 6282).

**Al unirse.** Todo aparato entra primero como hijo de un router. Envía una petición de padre por multidifusión. Los routers cercanos responden con, entre otras cosas, el margen de enlace con el que lo oyen. El aparato elige un padre y le pide un identificador de hijo (OpenThread, *Network Discovery and Formation*).

**El reparto de roles.** Hay un Leader por cada partición de la red. Es un router elegido de forma automática que reparte los identificadores de router y la configuración común (OpenThread, *Node Roles and Types*). Si la red tiene menos de 16 routers, un aparato capaz de serlo pide un identificador al Leader y asciende. Si hay 24 o más, los routers sin hijos pueden volver a ser hijos (OpenThread, *Node Roles and Types* y *Router Selection*).

**El envío de un mensaje.** Cuando el sensor del garaje envía su aviso:

1. El sensor entrega la trama a su padre. Un aparato mínimo envía todo a su padre (OpenThread, *Node Roles and Types*).
2. El padre mira la dirección corta del destino. Sus 6 bits altos dicen a qué router pertenece.
3. Busca en su tabla qué vecino es el siguiente salto más barato hacia ese router.
4. Le pasa la trama. Cada salto confirma la recepción en la capa de enlace y, si no llega la confirmación, se reintenta (Silicon Labs, *Routing and Network Connectivity*).
5. Cada router intermedio repite los pasos 2 a 4 y resta uno al contador de saltos de la cabecera de malla (RFC 4944, apartado 5.2).
6. El router del destino entrega la trama a su hijo o, si el destino es él mismo, la procesa.

### 2. Qué hace cada componente

**Router (en la documentación actual de OpenThread, *Mesh Extender*).** Mantiene la radio siempre encendida, reenvía tráfico y atiende a sus hijos (OpenThread, *Node Roles and Types*).

**Aparato capaz de ser router (REED; en la documentación actual, *Extender-Capable Device*).** Funciona como hijo, pero puede ascender a router cuando la red lo necesita.

**Hijos que no reenvían.** Un hijo completo (FED) tiene la radio encendida. Un hijo mínimo (MED) también, pero lo delega todo a su padre. Un hijo dormido (SED) apaga la radio casi todo el tiempo y pregunta a su padre de vez en cuando si hay algo para él (OpenThread, *Node Roles and Types*). Un router puede tener hasta 511 hijos según la tabla de OpenThread. Cuántos admite de verdad cada aparato depende de su memoria y de su firmware.

**Leader.** Asigna identificadores de router y reparte los datos de la red. Su información también la tienen los demás routers. Si el Leader falla, otro router lo sustituye sin intervención del usuario (Silicon Labs, *Thread Technology Overview*).

**Router de borde (Border Router).** Une la red Thread con otras redes IP, como el WiFi o el Ethernet de casa. Puede haber varios (OpenThread, *Node Roles and Types*). Anuncia sus prefijos al Leader, que los incluye en los datos de la red (Silicon Labs, *Routing and Network Connectivity*).

**La dirección corta (RLOC16).** Son 16 bits. Los 6 bits altos son el identificador de router, y los 9 bajos, el de hijo; el bit que queda entre ellos va a 0 (OpenThread, `mle_types.hpp`: desplazamiento del identificador de router de 10 bits; hijos del 1 al 511). Un router usa el identificador de hijo 0. Un ejemplo:

```text
Router 5            → 000101 0 000000000 → 0x1400
Hijo 3 del router 5 → 000101 0 000000011 → 0x1403
```

La dirección corta cambia si el aparato cambia de padre. Por eso las aplicaciones usan otra dirección IPv6 estable, la ML-EID, que no depende de la topología (OpenThread, *IPv6 Addressing*). Los routers mantienen la correspondencia entre las dos.

### 3. Parámetros que importan

**Del margen de enlace al coste.** El margen de enlace es lo que la señal recibida supera al ruido de fondo. OpenThread lo convierte en una calidad de 0 a 3, con 2 dB de histéresis, y cada calidad en un coste (OpenThread, `link_quality.hpp` y `mle_constants.hpp`):

| Margen de enlace | Calidad | Coste del enlace |
|---|---|---|
| > 20 dB | 3 | 1 |
| > 10 dB | 2 | 2 |
| > 2 dB | 1 | 4 |
| ≤ 2 dB | 0 | máximo (inservible) |

El coste de una ruta es la suma de los costes de sus enlaces. El coste máximo es 16 en la configuración normal de OpenThread (`MAX_ROUTE_COST`). Una ruta que lo alcanza no sirve. El coste de cada enlace tiene en cuenta la calidad en los dos sentidos (Silicon Labs, *Routing and Network Connectivity*).

**Encaminamiento por vector de distancias.** Cada router conoce el coste hacia todos los demás routers, no el mapa entero. Lo aprende de los anuncios de sus vecinos, de forma parecida a RIP (OpenThread, *Network Discovery and Formation*). Los anuncios son mensajes MLE de un solo salto (Silicon Labs, *Routing and Network Connectivity*).

**Límite de routers.** Hay 63 identificadores válidos, del 0 al 62 (OpenThread, `mle_types.hpp`). Solo puede haber 32 routers activos a la vez: es lo que cabe de la información de rutas y costes en una trama 802.15.4 (Silicon Labs, *Routing and Network Connectivity*). El hueco entre 63 y 32 deja tiempo para que un identificador liberado no se reutilice enseguida (Silicon Labs, *Network Topology*). OpenThread fija ese retraso en 100 s (`ID_REUSE_DELAY`).

**Ritmo de los anuncios.** Los anuncios siguen un temporizador Trickle: el intervalo empieza en 1 s y se va duplicando mientras todo es coherente, hasta un máximo. En la constante de la especificación que recoge OpenThread, ese máximo es 32 s (`ADVERTISEMENT_I_MAX`). Las versiones recientes de OpenThread lo ajustan entre 12 s y 32 s según cuántos routers vecinos con buen enlace tenga el aparato (commit #9307 de OpenThread).

**Tiempos de reacción.** Constantes de la especificación tal como las define OpenThread (`mle_constants.hpp`):

| Constante | Valor | Para qué sirve |
|---|---|---|
| `MAX_NEIGHBOR_AGE` | 100 s | Edad máxima de un vecino del que no se oye nada |
| `ROUTER_SELECTION_JITTER` | 120 s | Espera aleatoria máxima antes de subir o bajar de rol |
| `NETWORK_ID_TIMEOUT` | 120 s | Tiempo sin noticias del Leader |
| `ROUTER_UPGRADE_THRESHOLD` | 16 routers | Por debajo, un aparato capaz asciende |
| `ROUTER_DOWNGRADE_THRESHOLD` | 23 routers | Por encima, un router sin hijos puede descender |

La espera aleatoria evita que varios aparatos asciendan a la vez. OpenThread la sortea en segundos, con ese valor como tope (`mle_router.cpp`).

**Saltos.** El contador de saltos de la cabecera de malla tiene 4 bits. El valor 0xF indica que sigue un contador ampliado de 8 bits (RFC 4944, apartado 5.2).

### 4. Diagrama o flujo

```text
 RED DE EJEMPLO (costes por enlace entre corchetes)

   Sensor ·· R2 ──[1]── R3 ──[1]── BR ══ WiFi de casa
   (hijo)    │                     │
             └──[2]── R4 ──[2]─────┘

 TABLA DE R2 HACIA BR
   vía R3: 1 + 1 = 2   ← elegida
   vía R4: 2 + 2 = 4   (conocida, de reserva)

 ENVÍO NORMAL
   Sensor ─► R2 ─► R3 ─► BR ─► WiFi

 SE DESENCHUFA R3
   t = 0         R3 deja de transmitir
   después       R2 y BR dejan de oír los anuncios de R3
   ≤ 100 s       R3 supera MAX_NEIGHBOR_AGE: se borra como vecino
   enseguida     R2 ya conoce la ruta vía R4 (coste 4): la usa
   Sensor ─► R2 ─► R4 ─► BR ─► WiFi
   si hay < 16 routers: un REED puede ascender tras esperar al azar hasta ~120 s
```

## Límites, excepciones y casos reales

- **El cambio de ruta no es instantáneo.** Mientras R3 no se da por perdido, los mensajes que se le envían fallan y la capa de enlace los reintenta. Si las implementaciones detectan antes la pérdida de un vecino por la falta de confirmaciones es algo que este artículo no ha comprobado: **no verificado**.
- **No hay búsqueda de rutas bajo demanda.** Si una ruta deja de servir, los routers eligen la siguiente más adecuada de las que ya conocen (Silicon Labs, *Routing and Network Connectivity*). La recuperación no requiere preguntar a toda la red.
- **Si cae el Leader.** Otro router toma el relevo sin intervención (Silicon Labs, *Thread Technology Overview*). Que la espera para darlo por perdido sea exactamente `NETWORK_ID_TIMEOUT`, 120 s, no se ha comprobado aquí en la especificación: **no verificado**.
- **Si cae un padre.** Un hijo dormido puede elegir otro padre si el suyo deja de estar disponible (Silicon Labs, *Thread Technology Overview*). Su dirección corta cambia; la ML-EID, no.
- **Particiones.** Si la red se parte en dos grupos sin radio entre ellos, cada grupo sigue funcionando con su propio Leader. Cuando vuelven a oírse, se fusionan solos (OpenThread, *Node Roles and Types*).
- **Un único router de borde es un punto débil hacia fuera.** Dentro de la malla no hay un punto único de fallo, pero con un solo router de borde no hay respaldo para salir a la red de casa (Silicon Labs, *Thread Technology Overview*).
- **El interruptor de pared.** Una bombilla Thread apagada desde el interruptor deja de existir para la red. Si hacía de router, la malla pierde un nodo, y si era el padre de un sensor, el sensor tiene que buscar otro.
- **Ampliaciones.** OpenThread tiene una opción de rutas largas que sube el coste máximo a 127 y fija el intervalo máximo de anuncio en 5 s. Es una propuesta, no la configuración normal (OpenThread, `mle_constants.hpp`).

## Consecuencias prácticas

- **Lo que va enchufado sostiene la red.** Bombillas, enchufes y aparatos con corriente fija pueden ser routers. Los sensores a pilas no reenvían. Una casa con solo aparatos a pilas no forma una malla.
- **Añadir aparatos enchufados suele ampliar el alcance.** Cada router nuevo es un camino más. Por encima de unos 23 routers, la propia red empieza a bajar de rol a los que sobran.
- **Desenchufar un aparato no rompe la red, pero se nota un rato.** Durante decenas de segundos, hasta los 100 s de `MAX_NEIGHBOR_AGE`, algunos mensajes pueden tardar más o reintentarse.
- **No hay que configurar rutas.** Los costes salen de la radio y se recalculan solos. Por eso mover un aparato de sitio también cambia las rutas.
- **Para quien diseña el aparato,** las cifras de 32 routers, 127 octetos y 250 kbit/s marcan el presupuesto: mensajes cortos, pocos saltos y anuncios espaciados.

## Preguntas frecuentes

### ¿Es lo mismo que una red WiFi en malla?

No. En un WiFi en malla, unos pocos puntos de acceso dedicados se reenvían el tráfico, y los móviles y portátiles no reenvían nada. En Thread, cualquier aparato enchufado y capaz puede hacer de router, y la red decide sola cuáles lo hacen.

### ¿Cada aparato conoce el camino a todos los demás?

No. Cada router conoce el coste hacia los demás routers, como mucho 32, y el siguiente salto hacia cada uno. Los hijos no aparecen en la tabla: su dirección corta ya dice a qué router pertenecen.

### ¿El Leader es un punto central por el que pasa el tráfico?

No. El Leader reparte identificadores de router y la configuración común, pero el tráfico va por las rutas de menor coste. Si falla, otro router asume su papel.

### ¿Es lo mismo Thread que Matter?

No. Thread es la red: cómo viajan los paquetes IPv6 por radio de aparato en aparato. Matter es una capa de aplicación que puede ir sobre Thread, WiFi o Ethernet. Matter queda fuera de este artículo.

## Fuentes

- OpenThread (Google). *Thread Primer*: «Node Roles and Types», «Router Selection», «IPv6 Addressing» y «Network Discovery and Formation». <https://openthread.io/guides/thread-primer/node-roles-and-types> · <https://openthread.io/guides/thread-primer/router-selection> · <https://openthread.io/guides/thread-primer/ipv6-addressing> · <https://openthread.io/guides/thread-primer/network-discovery>
- OpenThread. Código fuente: `src/core/thread/mle_types.hpp` y `src/core/thread/link_quality.hpp` (rama main); `src/core/thread/mle_constants.hpp` y `src/core/thread/mle_router.cpp` (versiones anteriores, con las constantes de la especificación). <https://github.com/openthread/openthread/blob/main/src/core/thread/mle_types.hpp> · <https://github.com/openthread/openthread/blob/main/src/core/thread/link_quality.hpp> · <https://fuchsia.googlesource.com/third_party/openthread/+/1626cc4013ae272e962b163aaa46cbf1fd4833e7/src/core/thread/mle_constants.hpp> · <https://android.googlesource.com/platform/external/openthread/+/4dc58da92/src/core/thread/mle_router.cpp>
- OpenThread. Commit «[mle] update Avd trickle timer interval based on router neighbor count (#9307)». <https://android.googlesource.com/platform/external/openthread/+/650e30f81%5E%21/>
- Silicon Labs. *Thread Fundamentals* (OpenThread 2.7.1): «Thread Technology Overview», «IP Stack Fundamentals», «Network Topology» y «Routing and Network Connectivity». <https://docs.silabs.com/openthread/2.7.1/thread-fundamentals/02-thread-technology-overview> · <https://docs.silabs.com/openthread/2.7.1/thread-fundamentals/03-ip-stack-fundamentals> · <https://docs.silabs.com/openthread/2.7.1/thread-fundamentals/04-network-topology> · <https://docs.silabs.com/openthread/2.7.1/thread-fundamentals/05-routing-and-network-connectivity>
- IETF. Montenegro, Kushalnagar, Hui y Culler. *RFC 4944: Transmission of IPv6 Packets over IEEE 802.15.4 Networks* (septiembre de 2007). Apartados 4, 5.2 y 5.3. <https://www.rfc-editor.org/rfc/rfc4944>
- IETF. Hui y Thubert. *RFC 6282: Compression Format for IPv6 Datagrams over IEEE 802.15.4-Based Networks* (septiembre de 2011). <https://www.rfc-editor.org/rfc/rfc6282>
