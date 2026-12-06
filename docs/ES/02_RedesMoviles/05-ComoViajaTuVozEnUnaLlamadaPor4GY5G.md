---
title: "¿Cómo viaja tu voz en una llamada por 4G o 5G si esas redes solo transportan datos?"
section: "02_RedesMoviles"
language: "es"
status: "published"
order: 5
depth: "intermediate"
summary: "En 4G y 5G la voz es un flujo de paquetes IP. El códec corta tu voz en tramas de 20 ms y cada trama viaja en un paquete RTP sobre UDP. Antes de que suene el otro teléfono, la señalización SIP negocia el códec y la red abre un canal reservado para voz, con caudal garantizado y un presupuesto de retardo de 100 ms. En la radio, las cabeceras se comprimen, la antena reserva un hueco cada 20 ms y el receptor iguala los retrasos con un búfer."
prerequisites:
  - "Cómo reparte una antena su capacidad: planificador, canal de control y HARQ (artículo 02·01)"
  - "Cómo encuentra la red a un móvil en reposo (artículo 02·03)"
  - "Qué hace TCP y por qué no todo el tráfico lo usa (artículo 04·01)"
translation: "../../EN/02_CellularNetworks/05-HowYourVoiceTravelsInA4GAnd5GCall.md"
---

# ¿Cómo viaja tu voz en una llamada por 4G o 5G si esas redes solo transportan datos?

## Pregunta y encuadre

En 2G y 3G, una llamada ocupaba un circuito: un camino reservado de punta a punta mientras durara la conversación. El 4G (LTE) se diseñó sin esa parte. Su red solo mueve paquetes IP, igual que la conexión a internet. El 5G sigue la misma idea. Aun así, llamas a un número, el otro teléfono suena y la conversación fluye sin cortes. La pregunta es cómo se convierte una red de datos en una red de voz.

La respuesta tiene un nombre comercial: VoLTE en 4G y VoNR en 5G. Las dos usan el mismo sistema de llamadas, el IMS (*IP Multimedia Subsystem*) de 3GPP. Este artículo explica qué pasa desde que marcas hasta que tu voz suena en el otro teléfono.

- **Profundidad:** intermedia. Hay una cuenta sencilla de bytes y de retardos.
- **Conocimientos previos:** qué es el planificador de la estación base y qué es HARQ, explicados en [¿Cómo reparte una antena de telefonía móvil su capacidad entre todos los móviles conectados a la vez?](01-ComoReparteUnaAntenaSuCapacidad.md). Ayuda haber leído [¿Cómo encuentra la red a tu móvil para avisarle de una llamada si está en reposo?](03-ComoEncuentraLaRedATuMovilEnReposo.md) y [¿Cómo entrega TCP los datos en orden si los paquetes llegan desordenados?](../04_TransferenciaDeDatos/01-ComoEntregaTCPLosDatosEnOrden.md).
- **Fuera de alcance:** las llamadas por WiFi, las llamadas de emergencia, el cifrado de la llamada, el funcionamiento interno de los códecs y la facturación.

## Respuesta corta

Tu voz viaja en paquetes IP de 20 ms cada uno, pero no como un dato cualquiera: antes de que suene el otro teléfono, la red abre un canal reservado para voz, con caudal garantizado y un límite de retardo, y la antena le guarda un hueco cada 20 ms.

### Resumen de 60 segundos

Al encenderse, el móvil abre un canal de datos hacia el IMS, el sistema de llamadas del operador, y se registra en él. Ese canal transporta la señalización, en un protocolo de texto llamado SIP.

Cuando marcas, el móvil envía una invitación SIP. Dentro va la lista de códecs que sabe usar. El otro teléfono contesta con los suyos y los dos se quedan con uno común.

Con esa información, la red abre un segundo canal solo para la voz. Tiene caudal garantizado y un presupuesto de retardo de 100 ms. Los dos teléfonos esperan a tener ese canal listo. Solo entonces suena el teléfono de destino.

Durante la conversación, el códec produce una trama cada 20 ms. Cada trama viaja en un paquete RTP sobre UDP y sobre IP. En la radio, las cabeceras de esos paquetes se comprimen a muy pocos bytes. La antena puede reservar al móvil un hueco fijo cada 20 ms. En el otro extremo, un búfer iguala los retrasos y el decodificador rellena los paquetes que falten. Cuando te callas, el móvil casi deja de enviar.

## Modelo mental

Piensa en enviar una conversación por mensajería urgente. Cada 20 ms metes un trozo de tu voz en un sobre y lo entregas. Si los sobres viajaran con el correo normal, unos llegarían rápido y otros tarde. La conversación sería imposible. Por eso, antes de empezar, contratas un servicio especial: una furgoneta que pasa por tu puerta cada 20 ms con un hueco reservado para ti. Los sobres llevan una etiqueta de dirección muy corta, porque el repartidor ya conoce la ruta. En destino, alguien guarda unos cuantos sobres antes de abrirlos, para leerlos a ritmo constante aunque lleguen a tirones.

El sobre es el paquete RTP. El contrato es el canal reservado para voz. La furgoneta puntual es el hueco que reserva la antena. La etiqueta corta es la compresión de cabeceras. Quien guarda los sobres es el búfer de recepción.

**Dónde se rompe la analogía.** Un sobre perdido en mensajería se reclama y se reenvía. Aquí no. Un paquete de voz que llega tarde ya no sirve, así que no se pide de nuevo de extremo a extremo. El receptor inventa un sustituto creíble a partir de los anteriores. Además, el contrato no es una línea exclusiva como en 2G: es una prioridad dentro de una red compartida. Si la celda se satura, la red puede rechazar el contrato antes de que la llamada empiece.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

El ejemplo usa la terminología de 4G (VoLTE). Al final del apartado se indica qué cambia en 5G.

1. **Registro previo.** El móvil abre un canal por defecto (*default bearer*) hacia el IMS. La norma de GSMA exige que ese canal use la clase de calidad QCI 5 (IR.92 V24.0, apartado 4.4.1). Por él viaja toda la señalización SIP. El móvil se registra en el IMS a través de su primer punto de contacto, el P-CSCF.
2. **Invitación.** Al marcar, el móvil envía un mensaje SIP INVITE por ese canal. Lleva una descripción de la sesión en formato SDP con los códecs que ofrece. Si ofrece banda ancha, debe incluir al menos AMR-WB y AMR (IR.92 V24.0, apartado 2.4.3.2). Si el otro móvil está en reposo, su red lo busca primero con un aviso.
3. **Respuesta con códec.** El otro extremo contesta con su propia descripción. Los dos se quedan con un códec y unos parámetros comunes (oferta y respuesta, RFC 3264).
4. **Canal de voz.** El P-CSCF informa a la función de políticas de la red (PCRF en 4G) de qué flujo de medios se ha acordado. La red crea entonces un canal dedicado (*dedicated bearer*) para la voz. Lo inicia la red, no el móvil (IR.92 V24.0, apartado 4.4.2). Ese canal usa la clase QCI 1, con caudal garantizado (GBR). Ocurre en los dos extremos de la llamada.
5. **Condiciones previas.** Cada móvil considera que no tiene recursos hasta que existe el canal dedicado (IR.92 V24.0, apartado 2.4.3.1). Cuando lo tiene, lo comunica con un mensaje SIP UPDATE (IR.92 V24.0, apartado 2.4.1; mecanismo de RFC 3312). Así se evita que el teléfono suene y luego no haya forma de transportar la voz.
6. **Timbre y respuesta.** El teléfono de destino suena y lo indica con un 180 Ringing. Al descolgar, responde con un 200 OK y el que llama confirma con un ACK.
7. **Conversación.** Cada 20 ms, el códec produce una trama. Se empaqueta en RTP, UDP e IP y baja hacia la radio por el canal dedicado.
8. **Fin.** Al colgar, un mensaje SIP BYE cierra la sesión y la red libera el canal dedicado.

**Qué cambia en 5G.** En 5G autónomo (VoNR), el canal dedicado se llama flujo de calidad de servicio (*QoS flow*) y su clase es el 5QI 1, con los mismos valores de retardo y pérdidas (TS 23.501, tabla 5.7.4-1). La función de políticas se llama PCF. La señalización SIP y los códecs son los mismos.

### 2. Qué hace cada componente

**SIP y SDP: la señalización.** SIP es el protocolo de texto que inicia, modifica y termina la llamada (RFC 3261). SDP describe qué se va a enviar: códec, puertos y direcciones. Los mensajes SIP no llevan voz, solo el acuerdo.

**El códec: de voz a tramas.** El códec convierte la voz digitalizada en tramas comprimidas de 20 ms (TS 26.171, apartado 4). Las normas de terminales exigen soportar AMR, con sus 8 modos. Si el móvil ofrece banda ancha, también AMR-WB, con sus 9 modos. Si ofrece superbanda ancha o banda completa, también EVS (TS 26.114 V18.9.0, apartado 5.2.1.1).

| Códec | Muestreo o ancho de banda | Tasas de bits | Fuente |
|---|---|---|---|
| AMR-WB | 16 000 muestras/s | 6,60 a 23,85 kbit/s, 9 modos | TS 26.171, apartados 4 y 5 |
| EVS | Hasta 20 kHz de ancho de banda de audio | 5,9 a 128 kbit/s | 3GPP, nota sobre EVS |

El códec puede cambiar de modo en cada trama de 20 ms si se le ordena (TS 26.171, apartado 4). Eso permite bajar la tasa cuando la radio empeora.

**RTP y UDP: el transporte.** Cada trama viaja en un paquete RTP (RFC 3550). RTP añade un número de secuencia y una marca de tiempo. Con ellos, el receptor sabe en qué orden y en qué instante reproducir cada trama. Debajo va UDP, no TCP. TCP retransmite lo que se pierde y entrega en orden, pero una retransmisión de extremo a extremo llegaría demasiado tarde para una conversación. Por defecto se pide una trama por paquete: el SDP lleva `ptime` igual a 20 (IR.92 V24.0, apartado 3.2.5). A la vez, RTCP envía informes de calidad, como pérdidas y retrasos, al menos cada 5 segundos (IR.92 V24.0, apartado 3.2.4).

**ROHC: la compresión de cabeceras.** Las cabeceras IPv4, UDP y RTP suman 40 bytes; con IPv6, 60 bytes (RFC 3095, apartado 1). La carga útil de un paquete de voz puede ser de solo 15 a 20 bytes (RFC 3095, apartado 1). Por eso la radio comprime las cabeceras con ROHC, que es obligatorio en VoLTE (IR.92 V24.0, apartado 4.2). Los dos extremos del enlace de radio recuerdan los campos que no cambian. Después solo envían lo que varía, como el número de secuencia. El formato más pequeño, UO-0, ocupa 1 byte: 1 bit de tipo, 4 bits de número de secuencia y 3 bits de comprobación (RFC 3095, apartado 5.7.1).

**La radio: un canal sin retransmisión de capa 2, con HARQ.** La voz va por un canal de radio en modo sin acuse (RLC UM) (IR.92 V24.0, apartado 4.3.3). La capa RLC no pide repeticiones, que añadirían retraso. Las retransmisiones rápidas de HARQ, en la capa MAC, sí siguen actuando. Corrigen errores de radio en pocos milisegundos, dentro del presupuesto de retardo.

**La planificación semipersistente.** La voz es muy regular: un paquete pequeño cada 20 ms. En lugar de pedir permiso para cada uno, la estación base puede configurar una asignación que se repite sola con un intervalo fijo. En LTE, la n-ésima asignación cae en la subtrama que resulta de sumar n veces ese intervalo al instante inicial (TS 36.321 V15.9.0, apartados 5.10.1 y 5.10.2). Si el móvil deja de usar la asignación de subida durante un número configurado de ocasiones, se libera sola (TS 36.321 V15.9.0, apartado 5.10.2). Así se ahorra señalización en el canal de control. En 5G existe el equivalente: la recepción y la transmisión sin planificación dinámica (TS 38.321 V16.8.0, apartado 5.8).

**La recepción discontinua.** Entre paquete y paquete, el móvil puede apagar parte de la radio. VoLTE exige soportar esa recepción discontinua (DRX) para ahorrar batería (IR.92 V24.0, apartado 4.3.2).

**El búfer de recepción.** Los paquetes no llegan a intervalos exactos de 20 ms. El búfer de recepción (*jitter buffer*) retiene algunos antes de reproducirlos y absorbe esas variaciones. Las normas fijan requisitos mínimos de rendimiento para ese búfer (TS 26.114, apartado 8.2; IR.92 V24.0, apartado 3.2.6). Si una trama no llega, el decodificador la sustituye por una estimación a partir de las anteriores (ocultación de errores, TS 26.191).

**El silencio.** Mientras no hablas, el códec no envía tramas de voz. Envía de vez en cuando una trama pequeña, SID, que describe el ruido de fondo. El receptor genera con ella un ruido de confort, para que el silencio no parezca un corte (TS 26.171, apartados 8 a 10). En EVS, el intervalo entre tramas SID puede ser fijo, de 3 a 100 tramas, o adaptativo (TS 26.114 V18.9.0, apartado 5.2.1.4).

### 3. Parámetros que importan

**Clases de calidad.** Los valores son los mismos en 4G y en 5G:

| Clase | Tipo | Prioridad (4G · 5G) | Presupuesto de retardo | Tasa de pérdida de paquetes | Uso |
|---|---|---|---|---|---|
| QCI 1 · 5QI 1 | Caudal garantizado | 2 · 20 | 100 ms | 10⁻² | Voz conversacional |
| QCI 5 · 5QI 5 | Sin caudal garantizado | 1 · 10 | 100 ms | 10⁻⁶ | Señalización IMS |

Fuentes: TS 23.203 V16.2.0, tabla 6.1.7-A; TS 23.501, tabla 5.7.4-1. En cada norma, un número de prioridad más bajo significa más prioridad.

Dos detalles de esta tabla explican el diseño:

- **La voz tolera perder un paquete de cada cien.** La señalización, uno de cada millón. Una trama de voz perdida se disimula. Un mensaje SIP perdido puede tirar la llamada.
- **Los 100 ms no son todos de la radio.** La norma resta 20 ms para el tramo entre la pasarela de la red y la estación base. Quedan unos 80 ms para la interfaz de radio. Esos 20 ms son una media entre un caso cercano, unos 10 ms, y uno lejano, unos 50 ms, como la itinerancia con tráfico enrutado por la red de origen (TS 23.203 V16.2.0, nota 1 de la tabla 6.1.7-A).

**El objetivo de retardo total.** La UIT considera que, por debajo de 150 ms en un sentido, la mayoría de las aplicaciones de voz tienen una interactividad prácticamente transparente. Para planificar redes recomienda no superar 400 ms (UIT-T G.114, apartado 4). Ese retardo suma el códec, el empaquetado, la radio de los dos extremos, la red y el búfer de recepción.

**Una cuenta de bytes.** Ejemplo con EVS a 13,2 kbit/s sobre IPv6. Es una estimación propia que no cuenta las cabeceras de las capas de radio ni la pequeña cabecera del formato de carga RTP:

```text
Carga de voz por trama:   13 200 bit/s × 0,020 s = 264 bits = 33 bytes
Cabeceras IPv6+UDP+RTP:   60 bytes
Paquete sin comprimir:    93 bytes  → 65 % son cabeceras
Ritmo:                    1 paquete / 20 ms = 50 paquetes/s
Sin ROHC:  93 bytes × 8 × 50 = 37,2 kbit/s
Con ROHC (cabecera de 1 byte, formato UO-0):
           34 bytes × 8 × 50 = 13,6 kbit/s
```

Sin compresión, la radio gastaría casi el triple de capacidad en cada llamada.

**El ritmo de la planificación.** En LTE, la planificación semipersistente cuenta en subtramas (TS 36.321 V15.9.0, apartados 5.10.1 y 5.10.2). Cada subtrama dura 1 ms (TS 36.211 V15.12.0, apartado 4.1). Con un paquete cada 20 ms, el móvil solo necesita transmitir voz en 1 de cada 20 subtramas.

### 4. Diagrama o flujo

```text
 Móvil A          Red de A (IMS + núcleo)        Red de B          Móvil B
    │  [canal por defecto, QCI 5: señalización SIP]                   │
    │── INVITE (SDP: EVS, AMR-WB, AMR) ──►│──────────►│── aviso + INVITE ──►│
    │◄── 183 Session Progress (SDP: códec elegido) ───┼─────────────────────│
    │                                     │           │                     │
    │   P-CSCF ──► PCRF ──► pasarela: crear canal dedicado QCI 1 (GBR)       │
    │◄═ canal dedicado QCI 1 ═════════════│           │═════ QCI 1 ════════►│
    │── UPDATE (recursos listos) ────────►│──────────►│────────────────────►│
    │                                     │           │        [suena B]    │
    │◄── 180 Ringing ─────────────────────┼───────────┼─────────────────────│
    │◄── 200 OK (B descuelga) ────────────┼───────────┼─────────────────────│
    │── ACK ─────────────────────────────►│──────────►│────────────────────►│
    │                                                                       │
    │  Cada 20 ms:  voz → códec → RTP/UDP/IP → ROHC → radio (SPS, HARQ)     │
    │  ═══════════════ paquetes RTP por el canal QCI 1 ══════════════════►  │
    │                     en B: búfer de recepción → decodificador → altavoz │
    │  Silencio: tramas SID de vez en cuando  ·  RTCP: informes ≥ cada 5 s  │
    │                                                                       │
    │── BYE ─────────────────────────────►│──────────►│────────────────────►│
    │        la red libera los canales dedicados de los dos extremos       │
```

## Límites, excepciones y casos reales

- **No todos los móviles ni todas las redes tienen VoLTE.** Si no hay voz por IMS, el móvil puede saltar a 3G o 2G para hacer la llamada por circuitos. Ese salto se llama CSFB y la norma de GSMA lo contempla en redes con cobertura de circuitos (IR.92 V24.0, anexo A.2). Añade tiempo al establecimiento.
- **Salir de la cobertura 4G en mitad de la llamada.** Si el móvil pasa a una zona sin LTE pero con 3G o 2G, la red puede trasladar la llamada al dominio de circuitos. El procedimiento se llama SRVCC. Lo decide la estación base a partir de las medidas del móvil, y un servidor de la red transfiere la sesión (TS 23.216 V16.6.0, apartados 4.2.2 y 5.3.2).
- **5G sin VoNR.** En 5G no autónomo, el núcleo de red es el de 4G, así que la llamada sigue el camino de VoLTE. En 5G autónomo, si la red no soporta VoNR, puede rechazar el flujo de voz y pasar el móvil a 4G para la llamada. Se llama EPS fallback y se hace por traspaso o por redirección (TS 23.502, apartado 4.13.6.1).
- **El canal garantizado se puede negar.** Con la celda saturada, la red puede no crear el canal dedicado. Cada móvil considera entonces que no tiene recursos y la llamada no progresa (IR.92 V24.0, apartados 2.4.2.3 y 2.4.3.1). Cómo decide cada red cuándo negarlo no lo fija la norma.
- **El códec lo deciden los dos extremos.** Si el otro teléfono solo admite banda estrecha, o la llamada sale a una red fija, la conversación baja al códec común. Hacia redes de circuitos, una pasarela de medios convierte el formato y puede limitar el empaquetado a un máximo de 80 ms por paquete (IR.92 V24.0, apartado 3.2.5).
- **El presupuesto de retardo es un objetivo.** La red lo usa para planificar. No es una garantía absoluta: con mala cobertura, las retransmisiones HARQ y la congestión pueden hacer que algunos paquetes lleguen tarde. El búfer los descarta y el decodificador los disimula.

## Consecuencias prácticas

- **La llamada empieza antes de que suene.** Entre que marcas y el otro teléfono suena hay varios intercambios SIP y la creación de dos canales dedicados. Si el destino está en reposo, se añade el aviso.
- **Puedes navegar mientras hablas.** Los datos de las apps viajan por otros canales, con otras clases de calidad. El planificador da prioridad a la voz.
- **Mejor sonido cuando los dos extremos lo permiten.** Con AMR-WB o EVS en los dos teléfonos, la voz conserva frecuencias que la banda estrecha de 2G recortaba.
- **Batería en llamada.** El móvil transmite y recibe en ráfagas cortas y puede dormir entre ellas. En silencio casi no transmite.
- **Para quien diseña la red, la voz es tráfico pequeño pero exigente.** Pocos bits, pero con un plazo fijo. Por eso compensa reservar recursos, comprimir cabeceras y evitar señalización por paquete.

## Preguntas frecuentes

### ¿Es lo mismo que una llamada con una app de mensajería?

No del todo. Una app de llamadas por internet también envía la voz en paquetes. Pero viaja por el canal de datos normal, sin caudal garantizado ni presupuesto de retardo. VoLTE y VoNR usan el IMS del operador, que abre un canal reservado antes de que suene el teléfono y usa tu número de teléfono como identidad.

### ¿Por qué no se usa TCP, si es más fiable?

Porque para la voz es peor recibir tarde que no recibir. TCP retransmite lo perdido y retiene lo que llega después hasta recuperarlo. Una trama de 20 ms que llega con 200 ms de retraso ya no sirve. Es mejor descartarla y que el decodificador disimule el hueco. Las retransmisiones útiles son las de HARQ en la radio, que tardan pocos milisegundos.

### ¿Por qué ahora se oye mejor que antes?

Por el códec, no por la red en sí. AMR-WB muestrea la voz a 16 000 muestras por segundo y EVS llega a 20 kHz de ancho de banda de audio. La red de paquetes permite usarlos cuando los dos teléfonos y las dos redes los soportan.

## Fuentes

- GSMA. *IR.92: IMS Profile for Voice and SMS* (V24.0). Apartados 2.4.1, 2.4.2.3, 2.4.3.1, 2.4.3.2, 3.2.4, 3.2.5, 3.2.6, 4.2, 4.3.2, 4.3.3, 4.4.1, 4.4.2 y anexo A. <https://www.gsma.com/newsroom/wp-content/uploads/IR.92-v24.0.pdf>
- ETSI / 3GPP. *TS 23.203: Policy and charging control architecture* (V16.2.0, Rel-16). Tabla 6.1.7-A y su nota 1. <https://www.etsi.org/deliver/etsi_ts/123200_123299/123203/16.02.00_60/ts_123203v160200p.pdf>
- ETSI / 3GPP. *TS 23.501: System architecture for the 5G System (5GS)* (V16.12.0, Rel-16). Apartado 5.7.4, tabla 5.7.4-1. <https://etsi.org/deliver/etsi_TS/123500_123599/123501/16.12.00_60/ts_123501v161200p.pdf>
- 3GPP. *TS 23.502: Procedures for the 5G System (5GS)*, apartado 4.13.6.1 (EPS fallback), texto de Rel-18 consultado en una copia de la norma. <https://itecspec.com/spec/3gpp-23-502-4-13-6-support-of-ims-voice>
- ETSI / 3GPP. *TS 23.216: Single Radio Voice Call Continuity (SRVCC); Stage 2* (V16.6.0, Rel-16). Apartados 3.1, 4.2.2 y 5.3.2. <https://etsi.org/deliver/etsi_TS/123200_123299/123216/16.06.00_60/ts_123216v160600p.pdf>
- ETSI / 3GPP. *TS 26.114: IP Multimedia Subsystem (IMS); Multimedia telephony; Media handling and interaction* (V18.9.0, Rel-18). Apartados 5.2.1.1, 5.2.1.4, 6.2.2.1 y 8.2. <https://etsi.org/deliver/etsi_TS/126100_126199/126114/18.09.00_60/ts_126114v180900p.pdf>
- ETSI / 3GPP. *TS 26.171: Speech codec speech processing functions; AMR Wideband speech codec; General description* (V18.0.0, Rel-18). Apartados 4, 5 y 8 a 10. <https://www.etsi.org/deliver/etsi_ts/126100_126199/126171/18.00.00_60/ts_126171v180000p.pdf>
- ETSI / 3GPP. *TS 26.191: AMR Wideband speech codec; Error concealment of erroneous or lost frames* (V18.0.0, Rel-18). <https://www.etsi.org/deliver/etsi_TS/126100_126199/126191/18.00.00_60/ts_126191v180000p.pdf>
- 3GPP. *Enhanced Voice Services Codec for LTE*. Tasas de bits y ancho de banda de EVS. <https://www.3gpp.org/news-events/3gpp-news/evs-news>
- ETSI / 3GPP. *TS 36.321: E-UTRA; Medium Access Control (MAC) protocol specification* (V15.9.0, Rel-15). Apartados 5.10.1 y 5.10.2. <https://etsi.org/deliver/etsi_TS/136300_136399/136321/15.09.00_60/ts_136321v150900p.pdf>
- ETSI / 3GPP. *TS 36.211: E-UTRA; Physical channels and modulation* (V15.12.0, Rel-15). Apartado 4.1. <https://www.etsi.org/deliver/etsi_ts/136200_136299/136211/15.12.00_60/ts_136211v151200p.pdf>
- ETSI / 3GPP. *TS 38.321: NR; Medium Access Control (MAC) protocol specification* (V16.8.0, Rel-16). Apartado 5.8. <https://www.etsi.org/deliver/etsi_ts/138300_138399/138321/16.08.00_60/ts_138321v160800p.pdf>
- IETF. *RFC 3095: RObust Header Compression (ROHC): Framework and four profiles*. Apartados 1 y 5.7.1. <https://www.rfc-editor.org/rfc/rfc3095.html>
- IETF. *RFC 3261: SIP: Session Initiation Protocol*. <https://www.rfc-editor.org/rfc/rfc3261.html>
- IETF. *RFC 3264: An Offer/Answer Model with the Session Description Protocol (SDP)*. <https://www.rfc-editor.org/rfc/rfc3264.html>
- IETF. *RFC 3312: Integration of Resource Management and Session Initiation Protocol (SIP)*. <https://www.rfc-editor.org/rfc/rfc3312.html>
- IETF. *RFC 3550: RTP: A Transport Protocol for Real-Time Applications*. <https://www.rfc-editor.org/rfc/rfc3550.html>
- UIT-T. *Recomendación G.114: One-way transmission time* (05/2003). Apartado 4. <https://www.itu.int/rec/T-REC-G.114-200305-I/en>
