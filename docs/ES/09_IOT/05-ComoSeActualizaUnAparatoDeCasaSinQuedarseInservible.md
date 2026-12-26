---
title: "¿Cómo actualiza su firmware un aparato de casa inteligente sin quedarse inservible si algo falla a mitad?"
section: "09_IOT"
language: "es"
status: "published"
order: 5
depth: "intermediate"
summary: "El aparato nunca escribe la versión nueva encima de la que está usando. La descarga entera en una zona aparte de su memoria, comprueba que la firma es de su fabricante y que el número de versión es mayor, y solo entonces reinicia en ella. El cargador de arranque la deja a prueba: si la nueva versión no se confirma a sí misma, en el siguiente reinicio vuelve a la anterior. Un corte de luz en cualquier punto deja siempre una versión válida con la que arrancar."
prerequisites:
  - "Qué es Matter y cómo se une un aparato a tu casa (artículo 09·03)"
  - "Qué es una firma digital y un certificado (artículo 10·02)"
  - "Qué es el firmware y la memoria flash (lo necesario se explica en el artículo)"
translation: "../../EN/09_IOT/05-HowASmartHomeDeviceUpdatesWithoutBricking.md"
---

# ¿Cómo actualiza su firmware un aparato de casa inteligente sin quedarse inservible si algo falla a mitad?

## Pregunta y encuadre

Una bombilla, un enchufe o un sensor de puerta llevan dentro un pequeño programa, el firmware. El fabricante lo corrige y lo mejora durante años. El aparato tiene que cambiarlo solo, sin pantalla y sin nadie delante. Y puede pasar de todo a mitad: un corte de luz, un apagado del interruptor, una radio que pierde la conexión. La pregunta es cómo se cambia ese programa sin que el aparato acabe convertido en un objeto que ya no arranca.

El artículo explica el recorrido completo en un aparato Matter: quién decide que hay una versión nueva, cómo llega por la red, cómo se comprueba que es auténtica y cómo se instala. Usa como ejemplo de cargador de arranque MCUboot, un proyecto abierto muy extendido en este tipo de chips.

- **Profundidad:** intermedia. Hay mensajes de protocolo, zonas de memoria y algunas cuentas.
- **Conocimientos previos:** conviene saber cómo entra un aparato en tu casa Matter, explicado en [¿Cómo se une un aparato Matter a tu casa con solo escanear su código QR?](03-ComoSeUneUnAparatoMatterATuCasa.md). Para la firma digital, ayuda [¿Cómo sabe el móvil que la web a la que se conecta es de verdad quien dice ser?](../10_SeguridadYCriptografia/02-ComoSabeElMovilQueUnaWebEsAutentica.md). Qué es la flash se explica aquí lo justo.
- **Fuera de alcance:** las actualizaciones del móvil o del ordenador; los sistemas propietarios de cada marca fuera de Matter; Zigbee; y cómo publicar una actualización como fabricante.

## Respuesta corta

El aparato nunca sobrescribe la versión con la que funciona: descarga la nueva en una zona aparte, comprueba que la ha firmado su fabricante y que es más reciente, arranca en ella a prueba y vuelve a la anterior si la nueva no confirma que funciona.

### Resumen de 60 segundos

Un aparato Matter pregunta cada cierto tiempo a un equipo de casa, normalmente el altavoz o el hub, si hay una versión nueva. En los ejemplos de Silicon Labs lo hace cada 24 horas.

Ese equipo, el proveedor, consulta un registro público de la Connectivity Standards Alliance. Allí el fabricante ha anotado cada versión con la dirección de descarga y la huella SHA-256 del archivo. El proveedor descarga el archivo y se lo pasa al aparato por la red de casa, por WiFi o por Thread.

El aparato guarda la versión nueva en una segunda zona de su memoria. La que está usando no se toca. Si la descarga se corta, no pasa nada: sigue funcionando con la versión de siempre.

Con la descarga completa, el proveedor da permiso para instalar y el aparato se reinicia. Al arrancar, el cargador de arranque comprueba la huella y la firma digital del fabricante. Si algo no cuadra, no la ejecuta.

Si cuadra, arranca la versión nueva, pero a prueba. La nueva versión tiene que marcarse a sí misma como buena. Si no lo hace, en el siguiente reinicio el cargador vuelve a la versión anterior. Además, solo se aceptan números de versión mayores, para que nadie pueda colarle una versión antigua con fallos conocidos.

## Modelo mental

Piensa en una cocina que hay que reformar sin dejar a la familia sin comer. En lugar de tirar la cocina vieja, se monta la nueva entera en el garaje. Un inspector comprueba que los muebles llevan el sello del fabricante. Solo entonces se cambian de sitio. Durante la primera semana se guarda la vieja en el garaje. Si la nueva da problemas, se vuelve a poner la vieja.

El garaje es la segunda zona de memoria. El sello es la firma digital. La semana de prueba es el arranque a prueba que tiene que confirmarse.

**Dónde se rompe la analogía.** El inspector de una cocina juzga si está bien hecha. El cargador de arranque no juzga nada: solo comprueba que el archivo es exactamente el que firmó el fabricante. Una versión firmada con un fallo de programación pasa la comprobación igual. Además, en la memoria no hay garaje libre de sobra: la segunda zona ocupa casi tanto como el propio programa, y el «cambio de sitio» es una copia sector a sector que puede quedar interrumpida a medias. El sistema está diseñado para retomar esa copia donde se quedó.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

Matter llama a este proceso actualización de software por el aire (OTA). Hay dos papeles. El aparato que se actualiza es el *OTA Requestor*. El equipo que le sirve la imagen es el *OTA Provider*, normalmente un hub o un altavoz inteligente (Nordic, *Matter OTA*). Un hub de Google, por ejemplo, hace de proveedor (Google Home Developers, *Overview of OTA*).

1. **Preguntar.** El aparato manda periódicamente al proveedor un comando `QueryImage`. Incluye su identificador de fabricante (Vendor ID), su identificador de producto (Product ID), su versión actual y los métodos de descarga que admite (Project CHIP, `OTAProvider.xml`). En producción, el aparato recibe la dirección del proveedor del controlador y pregunta cada 24 horas (Silicon Labs, *OTA Software Update*).
2. **Buscar.** El proveedor busca en el registro de la Connectivity Standards Alliance, el *Distributed Compliance Ledger* (DCL), si existe una versión más reciente para ese producto. El fabricante también puede publicarla en la consola de un ecosistema concreto (Google Home Developers, *Overview of OTA*).
3. **Responder.** El proveedor contesta con `QueryImageResponse`. Puede decir que hay actualización, que está ocupado o que no hay nada (Project CHIP, `OTAProvider.xml`). Si hay, incluye la dirección de la imagen, el número de versión y un testigo (`UpdateToken`) que identifica esta actualización.
4. **Descargar.** El proveedor obtiene la imagen del servidor del fabricante por HTTP y se la pasa al aparato con BDX (*Bulk Data Exchange*), un protocolo de transferencia de Matter inspirado en TFTP. La descarga ocurre en segundo plano (Nordic, *Matter OTA*). El aparato escribe lo que recibe en una zona de memoria distinta de la que ejecuta.
5. **Pedir permiso.** Con la imagen completa, el aparato envía `ApplyUpdateRequest`. El proveedor responde con una de tres acciones: adelante, espera o cancela (Project CHIP, `OTAProvider.xml`). Ese permiso puede depender de que el usuario lo apruebe, o el usuario puede delegarlo en el proveedor (Nordic, *Matter OTA*).
6. **Reiniciar e instalar.** El aparato se reinicia. El cargador de arranque comprueba la imagen nueva y la instala (Nordic, *Matter OTA*).
7. **Confirmar.** La nueva versión arranca a prueba, hace sus comprobaciones y se marca como buena. Después envía `NotifyUpdateApplied` al proveedor con su nuevo número de versión (Project CHIP, `OTAProvider.xml`; Nordic, *Testing and confirming application updates*).

### 2. Qué hace cada componente

**El registro de la alianza (DCL).** Para cada versión de un modelo, el fabricante puede anotar la dirección de la imagen (`otaURL`), su tamaño, su huella (`otaChecksum`) y el algoritmo de esa huella. El algoritmo se indica con un número del registro de IANA; el 1 es SHA-256. Si se da la dirección, la huella o el algoritmo, hay que dar los tres. También se anota desde qué versiones se puede aplicar (`minApplicableSoftwareVersion` y `maxApplicableSoftwareVersion`). El número de versión de una entrada no se puede cambiar después (CSA, *DCL transactions*). Así, cualquier proveedor puede comprobar que el archivo descargado es el que el fabricante registró.

**La cabecera de la imagen.** Un archivo OTA de Matter empieza por un identificador fijo, su tamaño total, el tamaño de la cabecera y una cabecera codificada en TLV. La cabecera lleva, entre otros datos, la versión, el Vendor ID y el Product ID. Detrás va la carga útil, el firmware en sí (Nordic, *Matter OTA*). El proveedor usa la cabecera para validar la imagen antes de enviarla.

**La firma del fabricante.** El fabricante firma la carga útil y el aparato debe validar esa firma antes de aplicarla. Google lo atribuye al apartado 11.19.4.2 de la especificación y aclara que su consola no hace esa comprobación por el fabricante (Google Home Developers, *Overview of OTA*). La firma la comprueba, por tanto, el propio aparato con la clave pública que lleva grabada. El proveedor solo transporta el archivo.

**BDX.** Es el protocolo con el que viajan los bytes. Está basado en TFTP, no impone formato de archivo y admite metadatos arbitrarios (Nordic, *Matter OTA*). Las direcciones tienen la forma `bdx://<id-de-nodo>/<archivo>`, donde el nodo es el propio proveedor (matter.js, *QueryImageResponse*). El modo síncrono es obligatorio. El asíncrono y HTTPS directo son opcionales (Project CHIP, `OTAProvider.xml`).

**Las dos zonas de memoria.** MCUboot divide la flash en una zona primaria, la que se ejecuta, y una secundaria, la que recibe la imagen candidata. Puede usar además una zona auxiliar de intercambio (*scratch*) (MCUboot, *Boot Loader design*). En algunos chips la secundaria vive en una flash externa: Nordic guarda ahí la imagen descargada (Nordic, *Matter OTA*). Silicon Labs, en sus binarios de ejemplo, reserva para ella un hueco de 548 864 bytes y advierte que no debe solaparse con el programa en marcha ni con la memoria de datos (Silicon Labs, *OTA Software Update*).

**El cargador de arranque.** Es lo primero que se ejecuta tras un reinicio y decide qué código arranca (RFC 9019). MCUboot comprueba la imagen candidata: un número mágico, su tabla de metadatos y que su huella SHA-256 coincide. Después verifica la firma, que puede ser RSA de 2048 o 3072 bits, ECDSA de 224 o 256 bits o Ed25519 (MCUboot, *Boot Loader design*). Silicon Labs usa otro cargador, el Gecko Bootloader, que autentica la imagen firmada del mismo modo (Silicon Labs, *OTA Software Update*).

**El arranque a prueba.** La imagen nueva se marca como pendiente en modo prueba. Tras el reinicio, MCUboot la valida y la arranca, pero como temporal. La aplicación hace sus propias comprobaciones, como conectividad, sensores y configuración. Si todo va bien, se confirma con una llamada (`boot_write_img_confirmed()`). Si no se confirma, MCUboot vuelve a la última imagen confirmada en el siguiente reinicio (Nordic, *Testing and confirming application updates*). En la cola de cada zona hay un registro, el *image trailer*, con un indicador de imagen confirmada (*image-ok*) (MCUboot, *Boot Loader design*).

### 3. Parámetros que importan

**Mensajes y campos de Matter.** Del modelo de datos del clúster de proveedor OTA (Project CHIP, `OTAProvider.xml`; matter.js, *QueryImageResponse*):

| Elemento | Valores |
|---|---|
| Estado de `QueryImageResponse` | 0 hay actualización · 1 ocupado · 2 no hay · 3 método de descarga no admitido |
| Acción de `ApplyUpdateResponse` | 0 adelante · 1 espera al menos el tiempo indicado · 2 cancela |
| Métodos de descarga | BDX síncrono (obligatorio) · BDX asíncrono · HTTPS · propio del fabricante |
| `DelayedActionTime` | Espera mínima en segundos antes de volver a preguntar o descargar |
| Dirección de la imagen | Hasta 256 caracteres |
| `UpdateToken` | De 8 a 32 bytes |

**La regla de la versión.** El aparato solo puede pasar a un número de versión mayor. Si hay varias nuevas, toma la más alta, sin pasar por las intermedias (Google Home Developers, *Overview of OTA*). En los ejemplos de Silicon Labs, la nueva imagen tiene que tener una versión mayor que la que está en marcha (Silicon Labs, *OTA Software Update*).

**El coste en memoria.** La zona secundaria tiene que caber una imagen entera. En la práctica, el aparato necesita flash para el programa en marcha y para otro de tamaño parecido. Es el precio de no sobrescribir nunca la versión buena.

**Cuánto tarda, como mínimo.** Thread transmite a 250 kbit/s en la banda de 2,4 GHz (Nordic, *nRF52840 Product Specification*). Un archivo que llenase el hueco de 548 864 bytes de Silicon Labs son 4,39 millones de bits. Con el canal entero para él y sin cabeceras ni confirmaciones, tardaría 17,6 s. Es solo un límite inferior calculado. La duración real es bastante mayor por las cabeceras, las confirmaciones, el reparto del canal con otros aparatos y los saltos entre routers; su orden de magnitud real no está verificado en las fuentes citadas. Por WiFi la tasa es mucho mayor y la descarga, más corta.

**La recuperación ante cortes durante el intercambio.** MCUboot guarda en la cola de las zonas el estado del intercambio, sector a sector. Si el aparato pierde la alimentación a mitad, al volver lo lee y retoma el intercambio donde se quedó (MCUboot, *Boot Loader design*).

### 4. Diagrama o flujo

```text
 SERVIDOR DEL      REGISTRO DCL          PROVEEDOR (hub)            APARATO (Requestor)
 FABRICANTE        (versión, URL,                                  flash: [A: v1 en uso]
                    SHA-256)                                              [B: vacía  ]
                                               ◄──── QueryImage (VID, PID, v1) ─────
                        ◄── ¿hay v2? ───────
                        ─── sí: URL+huella ►
     ◄──── HTTP GET ──────────────────────────
     ───── imagen v2 ────────────────────────► comprueba huella y cabecera
                                               ───── QueryImageResponse (hay, v2) ──►
                                               ═════ BDX: bloques de v2 ═══════════► escribe en B
                                                                                   (A sigue en uso)
                                               ◄──── ApplyUpdateRequest ────────────
                                               ───── ApplyUpdateResponse: adelante ─►
                                                                                   reinicio
                                                                                     │
                                                              CARGADOR DE ARRANQUE ◄─┘
                                                              ¿huella y firma de B correctas?
                                                                no ──► arranca A (v1)
                                                                sí ──► arranca v2 A PRUEBA
                                                                         │
                                                              ¿v2 se confirma a sí misma?
                                                                sí ──► v2 queda fija
                                                                no ──► próximo reinicio: vuelve a v1
                                               ◄──── NotifyUpdateApplied (v2) ──────
```

Qué pasa si se va la luz en cada tramo:

```text
 Durante la descarga        → B queda a medias; A intacta. El aparato arranca en v1.
 Durante el intercambio     → el estado guardado sector a sector permite retomarlo.
 Con v2 recién arrancada    → v2 aún no está confirmada; en el siguiente reinicio, v1.
 Con v2 confirmada          → v2 es ya la versión buena.
```

## Límites, excepciones y casos reales

- **La firma no garantiza que el programa funcione.** Solo garantiza que es el que firmó el fabricante. Si la versión firmada trae un fallo que no detectan sus propias comprobaciones, se confirmará igual. La vuelta atrás automática solo protege de los fallos que la nueva versión detecta o que le impiden llegar a confirmarse.
- **Colgarse no es lo mismo que reiniciarse.** La vuelta a la versión anterior ocurre «en el siguiente reinicio». Si la versión nueva se queda bloqueada sin reiniciarse, algo tiene que provocar ese reinicio, normalmente un temporizador de vigilancia (*watchdog*) del chip. Las fuentes citadas no detallan este punto; depende del diseño de cada aparato.
- **No todos los modos permiten volver.** MCUboot puede configurarse para sobrescribir directamente sin intercambio. Es más simple, pero ese modo no admite volver a la versión anterior (MCUboot, *Boot Loader design*; Nordic, *Testing and confirming application updates*).
- **No hay botón de deshacer en la red.** En la plataforma de Google no se puede retirar una versión ni volver atrás. Para revertir, el fabricante tiene que publicar el firmware antiguo con un número de versión mayor (Google Home Developers, *Overview of OTA*).
- **La protección contra versiones antiguas es un requisito.** La arquitectura de actualizaciones del IETF pide que un manifiesto y un firmware antiguos, aunque sean válidos, no puedan engañar al aparato para instalarse (RFC 9019). La regla de «solo versiones mayores» de Matter responde a eso.
- **Un aparato a pilas tarda más.** Un sensor dormido solo escucha a ratos, como se explica en [¿Cómo aguanta años con una pila de botón un sensor de casa que sigue conectado a la red?](04-ComoDuraTantoLaPilaDeUnSensorDeCasa.md). Recibir cientos de kilobytes le obliga a despertar mucho más de lo habitual. Cuánto tarda y cuánta pila gasta no está verificado en las fuentes citadas.

## Consecuencias prácticas

- **Desenchufar a mitad no suele estropear nada.** Con este diseño, un corte durante la descarga o el intercambio deja siempre una versión arrancable. El peor caso esperado es repetir la descarga.
- **Las actualizaciones llegan sin avisar y sin prisa.** Con una pregunta cada 24 horas en los ejemplos de Silicon Labs, una versión nueva puede tardar un día en empezar a bajar. Que el aparato «no se haya actualizado todavía» suele ser cuestión de calendario, no un fallo.
- **El hub de casa es parte del mecanismo.** Sin un proveedor OTA en la casa Matter, el aparato no tiene a quién preguntar por este camino.
- **El diseñador paga en memoria.** Reservar una segunda zona del tamaño del programa encarece el chip o exige flash externa.
- **La clave de firma del fabricante es crítica.** Quien la tenga puede producir firmware que los aparatos aceptarán. Su custodia es la base de la seguridad de todo el parque.

## Preguntas frecuentes

### ¿El hub puede modificar el firmware por el camino?

No sin que se note. El hub solo transporta el archivo. El aparato comprueba la firma del fabricante con la clave pública que lleva grabada. Un archivo alterado no pasa esa comprobación, aunque venga de un proveedor de la propia casa.

### ¿Es lo mismo que la actualización del móvil?

La idea de fondo es la misma: imagen firmada, zona aparte y posibilidad de volver atrás. Cambia la escala y quién inicia. En Matter, el aparato pregunta a un equipo de casa y la imagen viaja por la red local, a veces por Thread a 250 kbit/s.

### Si la imagen está cifrada, ¿hace falta la firma?

Sí. Son garantías distintas. El cifrado impide leer el contenido; la firma garantiza quién lo hizo y que no ha cambiado. La arquitectura del IETF exige autenticidad e integridad y deja la confidencialidad como opcional (RFC 9019).

### ¿Por qué no puede volver a una versión anterior si la nueva me gusta menos?

Porque aceptar versiones antiguas abriría la puerta a reinstalar una con fallos de seguridad conocidos. La vuelta atrás automática existe solo durante el arranque a prueba, antes de que la versión nueva se confirme.

## Fuentes

- Project CHIP (Connectivity Standards Alliance). Modelo de datos de Matter: `data_model/clusters/OTAProvider.xml`. Comandos, campos, estados, acciones y métodos de descarga del clúster de proveedor OTA. <https://pigweed.googlesource.com/third_party/github/project-chip/connectedhomeip/+/45f409065c18c6de2451f157bcc99350446967ee/data_model/clusters/OTAProvider.xml>
- matter.js. *QueryImageResponse* (Matter Specification v1.3, Core, § 11.20.6.5.2). Unidad de `DelayedActionTime` y formato de las direcciones `bdx://`. <https://matter-js.github.io/docs/interfaces/_project_chip_matter_js.cluster.OtaSoftwareUpdateProvider.QueryImageResponse.html>
- Nordic Semiconductor. *nRF Connect SDK Matter add-on*: «Matter OTA». Papeles, flujo, formato de la imagen, BDX y uso de MCUboot y flash externa. <https://nrfconnectdocs.nordicsemi.com/addons/ncs-matter/latest/matter/overview/dfu.html>
- Nordic Semiconductor. *nRF Connect SDK*: «Testing and confirming application updates». Arranque a prueba, confirmación y vuelta atrás. <https://nrfconnectdocs.nordicsemi.com/ncs/latest/nrf/app_dev/bootloaders_dfu/mcuboot_nsib/bootloader_dfu_testing_confirming.html>
- Google Home Developers. *Overview of OTA*. Regla de versión mayor, firma validada por el aparato y ausencia de vuelta atrás en la plataforma. <https://developers.home.google.com/matter/ota>
- Silicon Labs. *Matter OTA Software Update* (Matter 2.9.0). Pregunta cada 24 horas, imagen firmada, versión mayor y tamaño del hueco de almacenamiento. <https://docs.silabs.com/matter/2.9.0/matter-ota/02-ota-software-update>
- Connectivity Standards Alliance. *Distributed Compliance Ledger*: «Transactions» (`ADD_MODEL_VERSION`, `EDIT_MODEL_VERSION`). Campos OTA de cada versión y cuáles se pueden editar. <https://github.com/zigbee-alliance/distributed-compliance-ledger/blob/master/docs/transactions.md>
- MCUboot. *Boot Loader* (documento de diseño). Zonas, cola de imagen, tipos de intercambio, recuperación ante cortes y algoritmos de firma. <https://review.trustedfirmware.org/plugins/gitiles/mirror/mcuboot/+/f99a4c790a6b4f508938f36e811c80ae1f25c2a3/docs/design.md>
- IETF. *RFC 9019: A Firmware Update Architecture for Internet of Things* (abril de 2021). Manifiesto, verificación antes de instalar, cortes de alimentación y protección contra versiones antiguas. <https://www.rfc-editor.org/rfc/rfc9019.html>
- Nordic Semiconductor. *nRF52840 Product Specification*: características principales. Tasa de 250 kbit/s de IEEE 802.15.4. <https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/keyfeatures_html5.html>
