---
title: "¿Cómo se une un aparato Matter a tu casa con solo escanear su código QR?"
section: "09_IOT"
language: "es"
status: "published"
order: 3
depth: "intermediate"
summary: "El QR de un aparato Matter guarda un código secreto de 8 cifras. El móvil lo usa para abrir un canal cifrado con el aparato sin enviar nunca ese código, comprueba con certificados que el aparato es un producto certificado y le entrega un certificado propio de tu casa y la clave de tu red. A partir de ahí, el aparato se identifica con ese certificado y el QR ya no interviene."
prerequisites:
  - "Cómo acuerdan dos aparatos una clave secreta por un canal abierto (artículo 10·01)"
  - "Qué es un certificado y una cadena de confianza (artículo 10·02)"
translation: "../../EN/09_IOT/03-HowAMatterDeviceJoinsYourHome.md"
---

# ¿Cómo se une un aparato Matter a tu casa con solo escanear su código QR?

## Pregunta y encuadre

Sacas un enchufe inteligente de la caja. Tiene una pegatina con un código QR. Lo escaneas con el móvil y, medio minuto después, el enchufe está en tu red, aparece en la app y responde a tus órdenes. No has escrito la contraseña del WiFi en ningún sitio. Nadie ha creado una cuenta para el enchufe. La pregunta es qué ocurre en ese rato y por qué un código impreso basta para hacerlo de forma segura.

Este artículo explica el alta, o *comisionado*, de un aparato Matter. Cubre qué lleva el QR, cómo se establece la primera conexión cifrada, cómo se comprueba que el aparato es auténtico y qué credenciales recibe.

- **Profundidad:** intermedia. Hay campos de bits, una secuencia de mensajes y algo de criptografía, explicada en la medida necesaria.
- **Conocimientos previos:** ayuda saber cómo dos aparatos acuerdan una clave por un canal que todos oyen, explicado en [¿Cómo acuerdan dos aparatos una clave secreta hablando por un canal que cualquiera puede escuchar?](../10_SeguridadYCriptografia/01-ComoAcuerdanDosAparatosUnaClaveSecreta.md). También qué es una cadena de certificados, en [¿Cómo sabe el móvil que la web a la que se conecta es de verdad quien dice ser?](../10_SeguridadYCriptografia/02-ComoSabeElMovilQueUnaWebEsAutentica.md). Por qué el control local necesita todo esto se cuenta en [¿Por qué una bombilla inteligente pasa por un servidor lejano para encenderse desde la misma habitación?](01-PorQueLaBombillaInteligentePasaPorLaNube.md).
- **Fuera de alcance:** cómo se encaminan los mensajes dentro de una red Thread (está en [¿Cómo llega un mensaje de aparato en aparato en una red Thread de casa, y qué pasa si desenchufas uno?](02-ComoSaltanLosMensajesEnUnaRedThread.md)), el modelo de datos de Matter, el acceso remoto por la nube y la comparación entre marcas.
- **Versión de referencia:** las cifras salen de la especificación Matter 1.0 (2022). Las versiones posteriores añaden funciones; si alguna de estas cifras ha cambiado no se ha comprobado aquí.

## Respuesta corta

El QR lleva un código secreto de 8 cifras que el móvil usa para negociar una clave con el aparato sin enviar nunca ese código, y por ese canal cifrado comprueba los certificados de fábrica del aparato y le entrega un certificado de tu casa y la clave de tu red; desde ese momento el aparato se identifica con ese certificado y el QR deja de usarse.

### Resumen de 60 segundos

El QR contiene 88 bits: identificadores del fabricante y del producto, un número de 12 bits para distinguir este aparato de otros cercanos y un código de 27 bits, que en decimal tiene 8 cifras.

El aparato recién encendido se anuncia por Bluetooth Low Energy, o por la red si va por cable o ya está en el WiFi. El móvil busca el anuncio con el mismo número de 12 bits que leyó en el QR.

Después ejecutan un protocolo llamado PASE. Los dos demuestran que conocen el código y derivan de él una clave de sesión. El código no viaja por el aire, ni siquiera cifrado. Quien escuche no puede probar contraseñas en su ordenador a partir de lo que oye.

Por ese canal cifrado, el móvil pide al aparato su certificado de fábrica y le hace firmar un número aleatorio. Así comprueba que es un producto certificado de ese fabricante. Luego el aparato genera un par de claves propio. El móvil le entrega un certificado de tu casa para esa clave, que en Matter se llama *fabric*. Si hace falta, le pasa también la clave del WiFi o de la red Thread.

El aparato se une a la red, el móvil lo encuentra y abren una sesión nueva, esta vez autenticada con los certificados. Un último mensaje cierra el alta. Si algo falla antes, un temporizador deshace todos los cambios.

## Modelo mental

Imagina que contratas a alguien para la portería de tu edificio. La agencia te manda, en un sobre aparte, una palabra clave que solo conocéis tú y el candidato. Cuando llega, no os decís la palabra en voz alta. Hacéis un ejercicio con ella que solo sale bien si los dos la conocéis, y que no sirve de nada a quien escuche detrás de la puerta.

Una vez seguro de que es la persona del sobre, le pides su carné profesional, firmado por el colegio de porteros. Le pides que firme delante de ti una frase que te acabas de inventar, para ver que el carné es suyo. Entonces le das una tarjeta de acceso del edificio, a su nombre, y le dices dónde está la puerta de servicio. Desde ese día entra con la tarjeta. La palabra del sobre ya no se usa.

La palabra del sobre es el código del QR. El ejercicio es PASE. El carné es el certificado de fábrica. La tarjeta de acceso es el certificado de tu fabric. La puerta de servicio son las credenciales de la red.

**Dónde se rompe la analogía.** El carné de portero dice algo de la persona. El certificado de fábrica solo dice que el aparato es un modelo certificado de un fabricante concreto. No dice que su software sea bueno ni que sea seguro. Además, la tarjeta del edificio la emite tu propio móvil o tu controlador, no una oficina central. Y la palabra del sobre no caduca: va impresa en la pegatina y sirve otra vez si el aparato se restablece de fábrica.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

La especificación ordena el alta en 15 pasos (Matter 1.0, apartado 5.5). Agrupados:

1. **Descubrimiento.** El aparato anuncia que está listo para darse de alta. El móvil, que en Matter hace de *comisionador*, lo encuentra (apartado 5.4).
2. **Canal cifrado con el código (PASE).** Los dos derivan claves de sesión a partir del código del QR (apartado 4.13.1).
3. **Red de seguridad.** Al terminar PASE, el aparato arma por su cuenta un temporizador de seguridad (*fail-safe*) de 60 s. El comisionador lo amplía con la orden `ArmFailSafe` (apartado 5.5, pasos 3 y 4).
4. **Datos básicos.** El comisionador lee fabricante, producto y tipo de aparato, y configura datos regulatorios como el país (Google, *Commissioning*).
5. **Atestación.** El comisionador comprueba que el aparato es un producto Matter certificado (apartado 5.5, paso 6; capítulo 6).
6. **Credenciales del fabric.** El aparato genera un par de claves y envía una petición de certificado (CSR). El comisionador obtiene un certificado operativo (NOC) y lo instala con `AddTrustedRootCertificate` y `AddNOC` (pasos 7 a 9).
7. **Red.** Si el aparato es WiFi o Thread, el comisionador le pasa las credenciales con `AddOrUpdateWiFiNetwork` o `AddOrUpdateThreadNetwork`, y le pide unirse con `ConnectNetwork` (pasos 11 y 12).
8. **Reencuentro.** El comisionador busca el aparato en la red por DNS-SD y abre con él una sesión CASE, autenticada con certificados (pasos 13 y 14).
9. **Cierre.** El comisionador envía `CommissioningComplete`. El alta termina y el temporizador se desarma (paso 15).

### 2. Qué hace cada componente

**El código QR.** Empieza por el prefijo `MT:` y sigue con los datos codificados en base 38 (apartado 5.1.3). Los campos son estos (SDK de Matter, `SetupPayload.h`):

| Campo | Bits | Para qué sirve |
|---|---|---|
| Versión | 3 | Formato del código |
| Vendor ID | 16 | Fabricante |
| Product ID | 16 | Modelo |
| Flujo de alta | 2 | Si basta con encender o hay que hacer algo más |
| Capacidades de descubrimiento | 8 | Si se anuncia por BLE, por WiFi (punto de acceso propio) o por la red IP |
| Discriminador | 12 | Distingue este aparato de otros que se anuncian a la vez |
| Código de configuración | 27 | El secreto compartido |
| Relleno | 4 | Completa los 11 octetos |

En total son 88 bits, 11 octetos. En base 38 quedan 19 caracteres tras el prefijo, como en el ejemplo `MT:Y.K9042C00KA0648G00` de Silicon Labs.

**El código manual.** Es la alternativa al QR para teclear: 11 o 21 cifras decimales. La última es un dígito de control calculado con el algoritmo de Verhoeff, que detecta erratas al teclear (apartado 5.1.4). La versión corta lleva el código de configuración, pero solo 4 de los 12 bits del discriminador (SDK de Matter, `SetupPayload.h`).

**El código de configuración.** Es un entero de 27 bits, entre 00000001 y 99999998 (apartado 5.1.1.6). Están prohibidos los valores triviales: las ocho cifras repetidas, como 11111111, y también 12345678 y 87654321 (apartado 5.1.7.1). No puede derivarse de datos públicos como el número de serie o la fecha de fabricación (apartado 5.1.7). Quedan unos 100 millones de valores, unos 26,6 bits de entropía.

**El anuncio por BLE.** El aparato emite datos de servicio con el identificador de 16 bits 0xFFF6, asignado a Matter por el Bluetooth SIG. Dentro van el discriminador de 12 bits y, de forma opcional, Vendor ID y Product ID (apartado 5.4.2.5.6). El móvil compara el discriminador con el del QR para saber a cuál de los aparatos cercanos dirigirse. Matter usa BLE solo como transporte para el alta (apartado 4.17).

**PASE: el canal cifrado sin enviar el código.** PASE usa SPAKE2+, un intercambio de claves autenticado con contraseña (apartado 3.10; RFC 9383). Funciona así:

1. A partir del código, el comisionador calcula dos números, w0 y w1, con PBKDF2. Usa una sal de 16 a 32 octetos propia del aparato y entre 1000 y 100 000 iteraciones (apartado 3.9).
2. El aparato no guarda el código. Guarda w0 y un valor derivado de w1, llamado L. La especificación prohíbe que guarde w1 (apartado 3.10).
3. Los mensajes son `PBKDFParamRequest`, `PBKDFParamResponse`, `Pake1`, `Pake2` y `Pake3`. El aparato envía la sal y las iteraciones si el comisionador no las tiene (apartado 4.13.1).
4. Cada lado envía un punto de una curva elíptica (NIST P-256) mezclado con su parte del secreto. Luego cada uno envía una confirmación que solo puede calcular quien conoce el código.
5. Si las confirmaciones cuadran, los dos derivan tres valores: una clave para cada sentido y un *AttestationChallenge* que se usará en la atestación (apartado 4.13.1).

Los mensajes posteriores se cifran con AES-CCM y claves de 128 bits (apartado 3.6).

La idea es la misma que en el acuerdo de claves Diffie-Hellman, con una diferencia: el código entra en el cálculo. Quien escucha ve puntos de la curva, pero no puede comprobar en su ordenador si un código candidato es el bueno. Para probar un código tiene que participar en el protocolo, y cada intento fallido se nota. El aparato sale del modo de alta tras 20 intentos fallidos (capítulo 5).

**La atestación: comprobar que el aparato es auténtico.** Cada aparato sale de fábrica con un certificado de atestación (DAC) y su clave privada, únicos para ese aparato (capítulo 6). La cadena tiene tres niveles. El DAC lo firma un certificado intermedio del producto (PAI). El PAI lo firma un certificado raíz (PAA). Todo usa ECDSA con SHA-256 sobre la curva P-256 (capítulo 6).

El comisionador genera un número aleatorio de 32 octetos y se lo envía. El aparato firma con la clave del DAC ese número, unos datos de atestación y el *AttestationChallenge* de la sesión PASE (capítulo 6). Firmar el valor de la sesión impide reutilizar una firma grabada en otra conexión.

Entre los datos va la *Certification Declaration*. Es un documento firmado por la Connectivity Standards Alliance (CSA) que dice qué Vendor ID, Product ID y tipo de aparato se han certificado (capítulo 6). El comisionador comprueba la cadena hasta un PAA de su almacén de confianza. La especificación recomienda que ese almacén incluya al menos los PAA de confianza global, publicados en el registro de la CSA llamado DCL (capítulo 6; Silicon Labs, *Matter Commissioning*). Si el PAA no está aprobado o algún certificado está revocado, el alta se detiene (apartado 5.5).

**El certificado operativo (NOC).** El aparato genera un par de claves nuevo, distinto del de fábrica, y envía la parte pública en una CSR. El comisionador consigue que la autoridad de tu fabric la firme. El NOC lleva un Fabric ID y un Node ID, de 64 bits cada uno (capítulo 6). El comisionador instala también el certificado raíz de tu fabric, para que el aparato reconozca a los demás miembros (Google, *Commissioning*).

**Las credenciales de la red.** Para WiFi, el nombre de la red y su contraseña. Para Thread, el identificador de red, la clave de red y otros parámetros (Silicon Labs, *Matter Commissioning*). Viajan por la sesión PASE, ya cifrada.

**CASE: la sesión definitiva.** Ya en la red, el comisionador encuentra el aparato por DNS-SD. Los aparatos WiFi usan mDNS y los Thread se registran con SRP (Google, *Commissioning*; Silicon Labs, *Matter Commissioning*). Después abren una sesión CASE. CASE sigue el esquema SIGMA: los dos intercambian claves efímeras y certificados NOC, y firman para demostrar que poseen la clave de su certificado. Necesita dos idas y vueltas (apartado 4.13.2). Desde aquí, el aparato habla con los miembros de tu fabric siempre por CASE. PASE solo se usa durante el alta (apartado 4.13.1).

**El temporizador de seguridad.** Mientras está armado, los cambios del alta son provisionales. Si vence antes de `CommissioningComplete`, el aparato deshace credenciales y configuración y vuelve a su estado anterior (Google, *Commissioning*). Así un alta interrumpida no deja el aparato a medias.

### 3. Parámetros que importan

| Parámetro | Valor | Fuente |
|---|---|---|
| Tamaño del contenido del QR | 88 bits (11 octetos) | SDK de Matter, `SetupPayload.h` |
| Código de configuración | 27 bits; 00000001 a 99999998, sin valores triviales | Matter 1.0, 5.1.1.6 y 5.1.7.1 |
| Discriminador | 12 bits | Matter 1.0, 5.1.1.5 |
| Código manual | 11 o 21 cifras, con dígito de control Verhoeff | Matter 1.0, 5.1.4 |
| Sal de PBKDF2 | 16 a 32 octetos, por aparato | Matter 1.0, 3.9 |
| Iteraciones de PBKDF2 | 1000 a 100 000 | Matter 1.0, 3.9 |
| Curva y firma | NIST P-256; ECDSA con SHA-256 | Matter 1.0, 3.10 y capítulo 6 |
| Cifrado de sesión | AES-CCM, clave de 128 bits | Matter 1.0, 3.6 |
| Número aleatorio de la atestación | 32 octetos | Matter 1.0, capítulo 6 |
| Duración del anuncio | Mínimo 3 min, máximo 15 min | Matter 1.0, 5.4.2.3 |
| Intervalo del anuncio BLE | 20 a 60 ms los primeros 30 s; luego 150 a 1200 ms (recomendado) | Matter 1.0, 5.4.2.5.3 |
| Intentos fallidos de PASE | Sale del modo de alta tras 20 | Matter 1.0, capítulo 5 |
| Temporizador de seguridad inicial | 60 s tras PASE, ampliable | Matter 1.0, 5.5 |
| Fabric ID y Node ID | 64 bits cada uno | Matter 1.0, capítulo 6 |

Con unos 100 millones de códigos y 20 intentos por ventana, un atacante cercano que pruebe códigos al azar acierta con una probabilidad de 2 entre 10 millones en cada ventana. Ese cálculo supone que el aparato aplica el límite de 20 intentos. Ver los límites, más abajo.

### 4. Diagrama o flujo

```text
 MÓVIL (comisionador)                         APARATO NUEVO
        |                                            |
        |   lee el QR: VID, PID, discriminador,      |
        |   código de 8 cifras                       |
        |                                            |
        |<======= anuncio BLE 0xFFF6 ================| discriminador, VID, PID
        |         (20-60 ms los primeros 30 s)       |
        |                                            |
        |---- PBKDFParamRequest -------------------->|
        |<--- PBKDFParamResponse (sal, iteraciones) -|
        |---- Pake1 (punto pA) --------------------->|
        |<--- Pake2 (punto pB + confirmación cB) ----|
        |---- Pake3 (confirmación cA) -------------->|
        |   claves de sesión + AttestationChallenge  |
        |                                            |  fail-safe: 60 s
        |==== a partir de aquí, todo cifrado (AES-CCM)
        |---- ArmFailSafe ------------------------->|  amplía el plazo
        |---- petición de atestación (32 octetos) ->|
        |<--- DAC + PAI + firma + Cert. Declaration -|
        |   verifica DAC -> PAI -> PAA (almacén / DCL)
        |---- CSRRequest -------------------------->|  genera clave operativa
        |<--- CSR ----------------------------------|
        |---- AddTrustedRootCertificate + AddNOC -->|
        |---- AddOrUpdateWiFi/ThreadNetwork ------->|
        |---- ConnectNetwork ---------------------->|
        |                                            |  se une al WiFi / Thread
        |~~~~ DNS-SD: busca al aparato en la red ~~~~|
        |<=== CASE (Sigma1, Sigma2, Sigma3) =========>|  certificados NOC
        |---- CommissioningComplete --------------->|  fail-safe desarmado
        |                                            |
   en adelante: solo CASE. El código del QR ya no interviene.
```

## Límites, excepciones y casos reales

- **El código es corto a propósito.** Ocho cifras caben en una pegatina y se teclean a mano. A cambio, la seguridad frente a quien prueba códigos depende de que el aparato limite los intentos. Un análisis académico de 2025 señala la baja entropía del código, la sal fija por aparato y unos parámetros de PBKDF2 débiles. También encontró que una implementación certificada no aplicaba el límite de intentos fallidos. Los fallos se comunicaron y se corrigieron (Duttagupta y otros, IACR ePrint 2025/1268). Es una prepublicación: si ha pasado revisión por pares no se ha comprobado aquí.
- **El código no caduca.** Va impreso y es fijo. Tras un restablecimiento de fábrica, el mismo QR vuelve a servir. Quien tenga una foto de la pegatina y esté al alcance del Bluetooth mientras el aparato está en modo de alta puede intentar darlo de alta antes que tú.
- **La ventana de alta es corta.** El aparato no se anuncia más de 15 minutos ni menos de 3 (apartado 5.4.2.3). Si se pasa el plazo, hay que volver a activar el modo de alta, a menudo apagando y encendiendo.
- **La atestación no prueba que el aparato sea seguro.** Prueba que el hardware lleva una clave de un fabricante y que ese modelo se certificó. Un aparato certificado puede tener fallos de software.
- **Si el comisionador consulta el DCL en línea depende de la implementación.** La especificación pide un almacén de confianza con los PAA globales, pero no cómo se mantiene al día. Cuándo actualiza cada plataforma su almacén no se ha comprobado aquí: **no verificado**.
- **Un aparato, varios fabrics.** Para añadir el aparato a un segundo sistema no se usa el QR. Un administrador que ya lo controla le ordena, por CASE, abrir una ventana de alta. Elige un código nuevo al azar y envía al aparato solo su verificador, nunca el código. Luego muestra ese código temporal en su app para que lo escanee el segundo sistema (apartado 5.6.3).
- **Thread exige BLE.** Un aparato Thread recién sacado de la caja no tiene red IP a la que anunciarse. Por eso los aparatos Thread deben admitir BLE para el alta (Silicon Labs, *Matter Commissioning*).
- **No todo va por BLE.** Un aparato con cable de red se anuncia por DNS-SD con el servicio `_matterc._udp`. Uno WiFi puede crear un punto de acceso abierto propio, con un nombre del tipo `MATTER-ddd-vvvv-pppp` (apartados 5.3.1 y 5.4.2.6).

## Consecuencias prácticas

- **Guarda la pegatina o la caja.** Tras un restablecimiento hace falta el mismo código. Sin él, el aparato no se puede volver a dar de alta.
- **No publiques el QR.** Una foto del aparato con la pegatina visible entrega el código. El riesgo es pequeño fuera del modo de alta, pero la pegatina no se puede cambiar.
- **La contraseña del WiFi no viaja en claro por la radio.** Va del comisionador al aparato dentro de la sesión PASE, ya cifrada. Qué haga después el firmware del aparato con ella es otra cuestión.
- **Un alta que falla no deja restos.** El temporizador deshace los cambios. Por eso repetir el proceso suele funcionar sin más.
- **Para quien diseña el aparato,** el reto es fabricar millones de unidades con un código distinto, una sal distinta y un DAC distinto en cada una, sin que el código pueda deducirse del número de serie.

## Preguntas frecuentes

### ¿El QR contiene la contraseña de mi WiFi?

No. El QR lo imprime el fabricante y no sabe nada de tu red. Contiene identificadores del producto, el discriminador y el código de configuración. La contraseña del WiFi la envía tu móvil más tarde, dentro del canal cifrado.

### ¿Es lo mismo que emparejar un aparato por Bluetooth?

No. El emparejamiento Bluetooth crea una relación entre dos aparatos para hablar por Bluetooth. Matter usa BLE solo como cable provisional durante el alta. La seguridad la ponen PASE y los certificados de Matter. Al terminar, el aparato habla por WiFi, Thread o Ethernet.

### Si alguien graba todo el intercambio por radio, ¿puede sacar el código?

No a partir de la grabación. SPAKE2+ está diseñado para que lo que viaja no permita probar códigos sin conexión. Para probar un código hay que participar en el protocolo con el aparato, y cada intento fallido cuenta.

### ¿Por qué hay dos sesiones, PASE y CASE?

Porque responden a preguntas distintas. PASE dice «los dos conocemos este código». Sirve una vez, cuando el aparato aún no tiene identidad en tu casa. CASE dice «los dos tenemos certificados de este fabric». Sirve para siempre y no depende de un código que alguien pudo fotografiar.

## Fuentes

- Connectivity Standards Alliance. *Matter Specification, Version 1.0: Core Specification*, documento 22-27349 (2022). Apartados 3.6, 3.9, 3.10, 4.13, 4.17, 5.1, 5.3, 5.4, 5.5, 5.6 y capítulo 6. Copia pública consultada: <https://cdn.sparkfun.com/assets/home_page_posts/6/2/4/6/Matter-1.0-Core-Specification.pdf>
- Project CHIP (SDK de Matter). `src/setup_payload/SetupPayload.h`. <https://pigweed.googlesource.com/third_party/github/project-chip/connectedhomeip/+/d92034510438baf1d94d47458e97ef3f6a5ce634/src/setup_payload/SetupPayload.h>
- Project CHIP (SDK de Matter). *SPAKE2+ Python Tool* (`scripts/tools/spake2p`). <https://pigweed.googlesource.com/third_party/github/project-chip/connectedhomeip/+/HEAD/scripts/tools/spake2p>
- Google Home Developers. *Matter Primer*: «Commissioning». <https://developers.home.google.com/matter/primer/commissioning>
- Silicon Labs. *Matter Commissioning* (Matter 2.7.0). <https://docs.silabs.com/matter/2.7.0/matter-overview-guides/matter-commissioning>
- Taubert y Wood. *RFC 9383: SPAKE2+, an Augmented Password-Authenticated Key Exchange (PAKE) Protocol* (septiembre de 2023). <https://www.rfc-editor.org/rfc/rfc9383.html>
- Duttagupta, Kolozyan, Nicolas, Preneel y Singelée. *What's the Matter? An In-Depth Security Analysis of the Matter Protocol*. IACR Cryptology ePrint Archive, 2025/1268. <https://eprint.iacr.org/2025/1268>
