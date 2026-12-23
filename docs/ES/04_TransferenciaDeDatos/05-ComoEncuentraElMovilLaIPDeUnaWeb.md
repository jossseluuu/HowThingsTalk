---
title: "¿Cómo encuentra el móvil la dirección IP de una web a partir de su nombre?"
section: "04_TransferenciaDeDatos"
language: "es"
status: "published"
order: 5
depth: "intermediate"
summary: "El móvil no conoce la IP de las webs: pregunta a un resolutor DNS. Si el resolutor no tiene la respuesta guardada, baja por el árbol de nombres desde la raíz, siguiendo derivaciones (raíz, luego .org, luego el servidor del dominio). Cada respuesta se guarda durante el tiempo que marca su TTL, así que casi todas las consultas se contestan desde una caché, en un solo viaje corto."
prerequisites:
  - "Qué es una dirección IP y un puerto"
  - "Diferencia entre TCP y UDP (artículos 04·01 y 04·04)"
translation: "../../EN/04_DataTransfer/05-HowYourPhoneFindsAWebsitesIPAddress.md"
---

# ¿Cómo encuentra el móvil la dirección IP de una web a partir de su nombre?

## Pregunta y encuadre

Escribes `www.example.org` en el navegador. Para abrir una conexión, el móvil necesita una dirección IP, no un nombre. Nadie le ha dado una lista con las IP de todas las webs del mundo. Aun así, la conexión suele empezar en una fracción de segundo. ¿De dónde saca el móvil esa dirección?

Este artículo explica el sistema de nombres de dominio (DNS): quién pregunta a quién, cómo se recorre el árbol de nombres y por qué la caché hace que casi nunca haya que recorrerlo entero.

- **Profundidad:** intermedia. Hay algunos campos de mensaje, tamaños en bytes y temporizadores.
- **Conocimientos previos:** saber qué es una dirección IP y un puerto. Ayuda conocer la diferencia entre TCP y UDP, que aparece en [¿Cómo entrega TCP los datos en orden si los paquetes llegan desordenados?](01-ComoEntregaTCPLosDatosEnOrden.md) y en [¿Por qué HTTP/3 deja TCP y viaja sobre UDP?](04-PorQueHTTP3DejaTCPYViajaSobreUDP.md).
- **Fuera de alcance:** qué ve un observador de las consultas y cómo se cifran, que trata [¿Qué puede ver tu operador de internet de lo que haces aunque la web use HTTPS?](../11_PrivacidadYHuella/02-QueVeTuOperadorAunqueUsesHTTPS.md). Tampoco se cubren las firmas DNSSEC, el registro de dominios ni cómo configurar un servidor. No se comparan servicios de DNS.

## Respuesta corta

El móvil pregunta a un único resolutor, y ese resolutor baja por el árbol de nombres desde la raíz siguiendo derivaciones, pero guarda cada respuesta durante su TTL, así que casi siempre contesta de memoria en un solo viaje.

### Resumen de 60 segundos

Los nombres de internet forman un árbol. Arriba está la raíz. Debajo están los dominios de primer nivel, como `.org` o `.es`. Debajo de cada uno, los dominios que registra la gente, como `example.org`. Ningún servidor conoce el árbol entero. Cada uno conoce su trozo y sabe a quién delegó el resto.

El móvil no recorre ese árbol. Su sistema operativo lleva un cliente mínimo, el *stub resolver*, que manda la pregunta a un **resolutor recursivo**. Suele ser del operador, del router o de un servicio público. El móvil recibe su dirección al conectarse a la red.

Si el resolutor no tiene la respuesta, empieza por la raíz. La raíz no sabe la IP de `www.example.org`, pero sí qué servidores llevan `.org`. Esa respuesta parcial se llama **derivación**. Los servidores de `.org` derivan a su vez a los de `example.org`. Estos son los **autoritativos**: tienen el dato y responden con la IP.

Cada respuesta lleva un **TTL**: los segundos que se puede guardar. El resolutor lo guarda todo, también las derivaciones. La siguiente persona que pregunte por cualquier `.org` se ahorra la raíz. Quien pregunte por `www.example.org` antes de que caduque el TTL recibe la IP sin que el resolutor salga a buscarla.

Las consultas viajan normalmente en un solo datagrama UDP al puerto 53. Si la respuesta no cabe, se repite por TCP.

## Modelo mental

Piensa en el mostrador de información de una biblioteca enorme. Preguntas por un libro concreto. La persona del mostrador no se sabe todos los libros. Mira primero el plano general, que le dice en qué planta está la sección. En esa planta, un cartel le dice en qué estantería está el tema. En la estantería encuentra el libro y te da su ubicación exacta. Lo apunta todo en una libreta. Si mañana alguien pregunta por otro libro de esa planta, ya no mira el plano general.

El mostrador es el resolutor recursivo. El plano general es la raíz. El cartel de la planta es el dominio de primer nivel. La estantería es el servidor autoritativo. La libreta es la caché.

La analogía se rompe en dos puntos. Primero, en la biblioteca quien decide cuánto vale una nota de la libreta es la persona del mostrador. En el DNS lo decide quien da el dato: cada respuesta trae su propio TTL, y el resolutor debe tirarla cuando caduca. Segundo, el plano general no está en un solo sitio. La raíz son miles de copias idénticas repartidas por el mundo, y la pregunta llega a una cercana.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

Caso de partida: el móvil acaba de encenderse y el resolutor no tiene nada guardado sobre `example.org`.

1. **La aplicación pide el nombre.** El navegador llama al sistema operativo para resolver `www.example.org`. El *stub resolver* mira primero su propia caché. No hay nada.
2. **El stub pregunta al resolutor.** Envía una consulta con el bit RD (*recursion desired*) activo. Ese bit pide al servidor que haga todo el recorrido por su cuenta (RFC 1035, apartado 4.1.1). Pide a la vez dos tipos de registro: AAAA para la dirección IPv6 y A para la IPv4. RFC 8305 (apartado 3) recomienda enviar primero la AAAA y justo detrás la A.
3. **El resolutor pregunta a la raíz.** Tiene preconfigurada la lista de servidores raíz. Con la minimización de consultas (RFC 9156) no envía el nombre completo, solo lo necesario: «¿quién lleva `org`?». La raíz responde con una derivación: los nombres de los servidores de `.org` (registros NS) y, para no dar vueltas, sus direcciones IP (registros de pegamento o *glue*).
4. **El resolutor pregunta a `.org`.** Pregunta por `example.org`. Recibe otra derivación: los servidores autoritativos de `example.org` y sus direcciones.
5. **El resolutor pregunta al autoritativo.** Ahora sí pregunta por `www.example.org`, tipo AAAA y tipo A. El autoritativo tiene el dato y contesta con las direcciones y el TTL de cada registro.
6. **El resolutor guarda y contesta.** Guarda en su caché las dos derivaciones y la respuesta final, cada una con su TTL. Envía al móvil la respuesta con el bit RA (*recursion available*) activo.
7. **El móvil conecta.** El stub también guarda la respuesta. El navegador intenta conectar, con preferencia por IPv6 si la tiene (se explica en las preguntas frecuentes).

Si cinco minutos después otro móvil del mismo operador pide `www.example.org`, el resolutor contesta en el paso 6 sin hacer los pasos 3 a 5. Si alguien pide `otra.example.org`, salta directamente al paso 5, porque ya sabe quiénes son los autoritativos.

### 2. Qué hace cada componente

**El *stub resolver*.** Es la parte del sistema operativo que hace las preguntas. No sabe recorrer el árbol. Según RFC 1034 (apartado 5.3.1), traslada ese trabajo a un servidor que admite consultas recursivas. Guarda una caché pequeña propia.

**El resolutor recursivo.** Hace el trabajo de verdad. Recibe una pregunta y devuelve una respuesta o un error, nunca una derivación (RFC 1034, apartado 4.3.1). Tiene la caché que más trabajo ahorra, porque la comparten todos sus clientes. El móvil conoce su dirección porque se la entrega la red al conectarse: en IPv4, por DHCP (opción 6 de RFC 2132); en IPv6, en los anuncios del router (RFC 8106).

**Los servidores raíz.** Son el punto de partida conocido. Hay 13 identidades de servidor raíz, nombradas de la A a la M, que gestionan 12 organizaciones independientes. Cada identidad tiene muchas copias que comparten dirección (*anycast*), y la red lleva cada consulta a una cercana. A 22 de diciembre de 2026, root-servers.org contaba 2060 instancias en funcionamiento. La raíz solo sabe una cosa de cada dominio de primer nivel: qué servidores lo llevan.

**Los servidores de primer nivel (TLD).** Llevan `.org`, `.es`, `.com` y el resto. Tampoco conocen las IP de las webs. Saben qué servidores autoritativos tiene cada dominio registrado debajo.

**Los servidores autoritativos.** Guardan la zona de un dominio: sus nombres, sus direcciones y el TTL de cada registro. Son la fuente del dato. El dueño del dominio decide qué publican.

**El mensaje DNS.** Todas estas preguntas usan el mismo formato (RFC 1035, apartado 4.1). Una cabecera de 12 bytes con un identificador de 16 bits, unos bits de control (QR para distinguir pregunta y respuesta, RD, RA, TC) y cuatro contadores. Detrás van la pregunta y, en la respuesta, los registros.

**La comprobación de la respuesta.** El resolutor solo acepta una respuesta si coincide con su consulta: la misma pregunta, el mismo identificador, la dirección a la que preguntó y el puerto desde el que preguntó (RFC 5452, apartado 3). El identificador y el puerto de origen deben ser impredecibles (apartado 9.2). Así, a quien no ve la consulta le cuesta mucho colar una respuesta falsa. Con un identificador de 16 bits y unos 64 512 puertos posibles, hay que acertar a ciegas una combinación entre miles de millones.

### 3. Parámetros que importan

| Parámetro | Valor | Fuente |
|---|---|---|
| Puerto | 53, en UDP y en TCP | RFC 1035, apartado 4.2 |
| Tamaño máximo de un mensaje UDP clásico | 512 bytes, sin contar cabeceras IP y UDP | RFC 1035, apartados 2.3.4 y 4.2.1 |
| Tamaño máximo recomendado hoy con EDNS(0) | 1400 bytes por datagrama | RFC 9715, recomendaciones R3 y R5 |
| Si la respuesta no cabe | Se trunca, se activa el bit TC y el cliente repite por TCP | RFC 1035, apartado 4.2.1; RFC 7766, apartado 5 |
| Soporte de TCP | Obligatorio en toda implementación de uso general | RFC 7766, apartado 5 |
| Longitud de una etiqueta (`www`, `example`) | 63 bytes como máximo | RFC 1035, apartado 2.3.4 |
| Longitud de un nombre completo | 255 bytes como máximo | RFC 1035, apartado 2.3.4 |
| Identificador de la consulta | 16 bits, aleatorio | RFC 1035, apartado 4.1.1; RFC 5452, apartado 9.2 |
| TTL de cada registro | Entero de 32 bits, en segundos; 0 significa «no guardar» | RFC 1035, apartado 2.3.4; RFC 1034, apartado 3.6 |
| TTL de una respuesta negativa (el nombre no existe) | El menor entre el TTL del registro SOA y su campo MINIMUM. De 1 a 3 horas funciona bien; más de un día da problemas | RFC 2308, apartado 5 |
| Retardo antes de usar solo la IPv4 si la AAAA no llega | 50 ms | RFC 8305, apartado 3 |
| Retardo entre intentos de conexión a direcciones distintas | 250 ms por defecto | RFC 8305, apartado 5 |
| Respuesta caducada como último recurso | Se entrega con TTL de 30 s, si el autoritativo no contesta; se guarda de 1 a 3 días como máximo | RFC 8767, apartados 4 y 5 |

Una cuenta orientativa ayuda a ver el efecto de la caché. Supón un resolutor a 10 ms de ida y vuelta del móvil. Supón también que cada servidor del árbol está a 30 ms del resolutor. Estas cifras son un ejemplo, no una medida. Con la caché vacía, la resolución cuesta 10 + 30 + 30 + 30 = 100 ms. Con la respuesta en la caché del resolutor, cuesta 10 ms. Con la respuesta en la caché del propio móvil, casi nada. Casi todo el tiempo de una resolución en frío está en los viajes, no en el cálculo.

### 4. Diagrama o flujo

```text
Móvil                 Resolutor recursivo         Raíz        .org        Autoritativo
(stub)                (caché compartida)                                  de example.org
  │                          │                     │            │                │
  │── AAAA y A?  www.example.org (RD=1) ──►        │            │                │
  │                          │── ¿quién lleva org? ►            │                │
  │                          │◄── derivación: NS de .org + IP ──│                │
  │                          │── ¿quién lleva example.org? ────►│                │
  │                          │◄── derivación: NS de example.org + IP ────────────│
  │                          │── AAAA y A? www.example.org ─────────────────────►│
  │                          │◄── respuesta: direcciones + TTL ──────────────────│
  │                          │   [guarda las tres respuestas, cada una con su TTL]
  │◄── respuesta (RA=1) ─────│
  │   [guarda la respuesta]
  ▼
conecta a la dirección IPv6 (o a la IPv4 si la IPv6 falla)

Segunda consulta a www.example.org antes de que caduque el TTL:
  │── AAAA y A? ──►│ (caché)
  │◄── respuesta ──│        un solo viaje, sin tocar el árbol
```

## Límites, excepciones y casos reales

**Un cambio de dirección no llega a todos a la vez.** Si el dueño de un dominio cambia la IP de su web, cada resolutor sigue entregando la antigua hasta que caduca el TTL que guardó. Por eso se dice que el DNS «tarda en propagarse». En realidad nada se propaga: cada caché olvida el dato viejo a su ritmo. Quien planea un cambio suele bajar el TTL unos días antes, para que las cachés olviden antes.

**También se guarda que algo no existe.** Si preguntas por un nombre que todavía no se ha creado, la respuesta negativa también se guarda (RFC 2308). Si el nombre se crea un minuto después, ese resolutor seguirá diciendo que no existe hasta que caduque el TTL negativo.

**Dos resolutores pueden dar respuestas distintas, y las dos son correctas.** Muchas webs grandes sirven su contenido desde muchos centros de datos. Su servidor autoritativo puede responder con una IP distinta según dónde esté el resolutor que pregunta. Para afinar más, algunos resolutores añaden a la consulta una parte de la dirección del cliente (opción EDNS Client Subnet, RFC 7871). Por eso un resolutor lejano puede llevar al móvil a un servidor peor situado.

**Las respuestas grandes complican el transporte.** Una respuesta con muchas direcciones o con firmas puede superar el tamaño de un datagrama. Si el paquete IP se fragmenta, se pierde con más facilidad y es más fácil de manipular. RFC 9715 recomienda no pasar de 1400 bytes por datagrama y descartar las respuestas fragmentadas. Cuando la respuesta no cabe, se trunca y el cliente repite por TCP, con el coste de abrir una conexión.

**Si el autoritativo cae, la caché da un margen.** Con RFC 8767, un resolutor puede seguir entregando una respuesta ya caducada si no consigue contactar con los autoritativos. La entrega con un TTL corto, de 30 s, y lo hace como último recurso. Es opcional, y cada resolutor decide si lo aplica.

**El sistema confía en el resolutor.** El móvil acepta lo que su resolutor le dice. Las comprobaciones de identificador y puerto dificultan colar respuestas desde fuera del camino, pero no protegen contra un resolutor que mienta ni contra quien está en el camino. Para eso existen las firmas DNSSEC, que quedan fuera de este artículo. El cifrado de la consulta protege otra cosa: quién la ve por el camino, no si la respuesta es verdadera.

**La minimización de consultas no está en todas partes.** RFC 9156 es un estándar desde noviembre de 2021. Cuántos resolutores la aplican hoy no está medido en este artículo (no verificado).

## Consecuencias prácticas

- **La primera visita a un sitio puede tardar algo más.** Si nadie que use tu resolutor lo ha visitado hace poco, hay que recorrer parte del árbol. Las visitas siguientes salen de la caché.
- **El resolutor importa para la velocidad y para la ubicación.** Un resolutor cercano contesta antes. Además, las webs que reparten su contenido por regiones eligen el servidor a partir de lo que saben del resolutor.
- **«No se encuentra el servidor» no siempre significa que la web haya caído.** Puede fallar la resolución, no la web. Si el resolutor no responde, el navegador no tiene a qué IP conectarse.
- **Los cambios de dominio necesitan planificación.** El TTL es un compromiso: alto ahorra consultas y aguanta caídas; bajo permite cambiar rápido.
- **Para quien diseña aplicaciones.** No conviene guardar una IP para siempre, porque el TTL existe para que el dato pueda cambiar. Tampoco conviene resolver en cada petición: la caché del sistema ya hace ese trabajo.

## Preguntas frecuentes

### ¿El DNS es lo mismo que la dirección web (URL)?

No. Una URL como `https://www.example.org/fotos` incluye el protocolo, el nombre y la ruta. El DNS solo traduce el nombre, `www.example.org`, en direcciones IP. La ruta `/fotos` viaja después dentro de la conexión con la web y el DNS no la ve.

### Si cifro el DNS, ¿cambia cómo se resuelve un nombre?

No. El DNS cifrado (DNS sobre TLS, HTTPS o QUIC) protege el tramo entre el móvil y su resolutor. El resolutor sigue recorriendo el árbol del mismo modo, con las mismas derivaciones y la misma caché. Qué cambia para la privacidad lo explica [¿Qué puede ver tu operador de internet de lo que haces aunque la web use HTTPS?](../11_PrivacidadYHuella/02-QueVeTuOperadorAunqueUsesHTTPS.md).

### ¿Por qué el móvil pide dos direcciones, AAAA y A?

Porque muchas webs tienen dirección IPv6 (registro AAAA) e IPv4 (registro A), y el móvil no sabe de antemano cuál funcionará mejor en la red en la que está. RFC 8305 pide lanzar las dos consultas casi a la vez. Si la AAAA tarda más de 50 ms en llegar después de la A, el móvil puede empezar a conectar por IPv4 para no esperar.

### ¿Si cae la raíz, se cae internet?

No de inmediato. La raíz son más de dos mil copias repartidas por el mundo, gestionadas por doce organizaciones. Además, las derivaciones hacia los dominios de primer nivel se guardan en caché, así que los resolutores apenas necesitan preguntar a la raíz durante el funcionamiento normal.

## Fuentes

- [RFC 1034 — Domain Names: Concepts and Facilities, IETF (noviembre de 1987)](https://www.rfc-editor.org/rfc/rfc1034.html). TTL y caché (3.6), servicio recursivo y derivaciones (4.3.1), *stub resolver* (5.3.1) y algoritmo del resolutor (5.3.3).
- [RFC 1035 — Domain Names: Implementation and Specification, IETF (noviembre de 1987)](https://www.rfc-editor.org/rfc/rfc1035.html). Límites de tamaño (2.3.4), formato del mensaje y bits QR, RD, RA y TC (4.1.1), transporte y puerto 53 (4.2, 4.2.1).
- [RFC 2308 — Negative Caching of DNS Queries (DNS NCACHE), IETF (marzo de 1998)](https://www.rfc-editor.org/rfc/rfc2308.html). NXDOMAIN y NODATA (1) y TTL de las respuestas negativas (5).
- [RFC 5452 — Measures for Making DNS More Resilient against Forged Answers, IETF (enero de 2009)](https://www.rfc-editor.org/rfc/rfc5452.html). Condiciones para aceptar una respuesta (3) e identificador y puerto aleatorios (9.2).
- [RFC 7766 — DNS Transport over TCP - Implementation Requirements, IETF (marzo de 2016)](https://www.rfc-editor.org/rfc/rfc7766.html). Soporte obligatorio de TCP (5).
- [RFC 7871 — Client Subnet in DNS Queries, IETF (mayo de 2016)](https://www.rfc-editor.org/rfc/rfc7871.html). Opción EDNS Client Subnet.
- [RFC 8305 — Happy Eyeballs Version 2: Better Connectivity Using Concurrency, IETF (diciembre de 2017)](https://www.rfc-editor.org/rfc/rfc8305.html). Consultas AAAA y A y retardo de resolución (3) y retardo entre intentos de conexión (5).
- [RFC 8767 — Serving Stale Data to Improve DNS Resiliency, IETF (marzo de 2020)](https://www.rfc-editor.org/rfc/rfc8767.html). TTL de 30 s para respuestas caducadas (4) y temporizadores (5).
- [RFC 9156 — DNS Query Name Minimisation to Improve Privacy, IETF (noviembre de 2021)](https://www.rfc-editor.org/rfc/rfc9156.html). Minimización de consultas.
- [RFC 9715 — IP Fragmentation Avoidance in DNS over UDP, IETF (enero de 2025)](https://www.rfc-editor.org/rfc/rfc9715.html). Tamaño máximo recomendado de 1400 bytes y descarte de respuestas fragmentadas (R3, R5, R6, apéndice A).
- [RFC 2132 — DHCP Options and BOOTP Vendor Extensions, IETF (marzo de 1997)](https://www.rfc-editor.org/rfc/rfc2132.html). Opción 6, servidores de nombres.
- [RFC 8106 — IPv6 Router Advertisement Options for DNS Configuration, IETF (marzo de 2017)](https://www.rfc-editor.org/rfc/rfc8106.html). Servidores DNS anunciados por el router.
- [Root Server Technical Operations Association — root-servers.org](https://root-servers.org/). Identidades A a M, 12 operadores e instancias en funcionamiento (2060 a 22 de diciembre de 2026).
