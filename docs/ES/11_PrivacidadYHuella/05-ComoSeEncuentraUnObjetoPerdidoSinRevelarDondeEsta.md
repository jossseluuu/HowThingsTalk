---
title: "¿Cómo encuentran los móviles de desconocidos tu objeto perdido sin que nadie más sepa dónde está?"
section: "11_PrivacidadYHuella"
language: "es"
status: "published"
order: 5
depth: "intermediate"
summary: "Un localizador o un móvil perdido emite por Bluetooth una clave pública que cambia cada cierto tiempo. Cualquier móvil cercano de la red cifra su propia posición con esa clave y la sube al servidor, indexada por un resumen de la clave. Solo el dueño, que guarda la clave privada de la que se derivan todas, puede calcular qué resúmenes pedir y descifrar los informes. El servidor guarda datos que no puede leer. El límite está en los metadatos y en el equilibrio con la detección de localizadores usados para seguir a alguien."
prerequisites:
  - "Criptografía de clave pública e intercambio de claves con curvas elípticas (artículo 10·01)"
  - "Identificadores que rotan para evitar el rastreo (artículo 11·01)"
  - "Qué es un anuncio de Bluetooth Low Energy"
translation: "../../EN/11_PrivacyAndFootprint/05-HowFindingNetworksLocateLostItemsPrivately.md"
---

# ¿Cómo encuentran los móviles de desconocidos tu objeto perdido sin que nadie más sepa dónde está?

## Pregunta y encuadre

Te dejas las llaves con un localizador en una cafetería. El localizador no tiene GPS ni conexión a internet. Aun así, horas después, la app te enseña en el mapa dónde están. Esa posición la ha enviado el móvil de algún desconocido que pasó cerca. La pregunta de este artículo es cómo funciona eso sin que se convierta en un sistema de vigilancia. ¿Cómo puede el móvil de un extraño informar de dónde está tu objeto sin saber de quién es? ¿Y cómo puede el servidor guardar ese dato sin poder leerlo?

El artículo explica el diseño de las redes de búsqueda colaborativas. El caso mejor documentado es la búsqueda sin conexión de la red Find My de Apple, que Apple describe en su guía de seguridad y que un equipo de la TU Darmstadt analizó en detalle. También se usan la red Find Hub de Google y el borrador del IETF sobre localizadores no deseados (DULT), que Apple y Google impulsan para los accesorios compatibles. No es una guía de uso ni compara productos. No explica cómo burlar estas protecciones.

La profundidad es intermedia. Ayuda saber qué es un par de claves pública y privada y cómo dos aparatos acuerdan un secreto con curvas elípticas, que explica el [artículo 10·01](../10_SeguridadYCriptografia/01-ComoAcuerdanDosAparatosUnaClaveSecreta.md). La idea de cambiar un identificador para que no se pueda seguir aparece en el [artículo 11·01](01-PorQueElMovilCambiaSuDireccionMAC.md), aplicada a la dirección MAC del WiFi.

## Respuesta corta

El objeto anuncia una clave pública que cambia a menudo; los móviles cercanos cifran su posición con ella y solo el dueño, que puede recalcular todas esas claves, sabe qué informes pedir y cómo descifrarlos.

### Resumen de 60 segundos

Al configurar el objeto, el móvil del dueño genera un par de claves de curva elíptica y un secreto. De ahí sale una cadena de claves derivadas, una por intervalo de tiempo. El objeto emite por Bluetooth la clave pública del intervalo actual. En los dispositivos de Apple, esa clave cambia aproximadamente cada 15 minutos.

Un móvil de la red que capta el anuncio no sabe de quién es el objeto. Solo tiene una clave pública. Con ella cifra su propia posición y la sube al servidor. Como etiqueta del informe usa un resumen SHA-256 de esa clave.

El dueño conoce la clave privada original y el secreto. Puede recalcular todas las claves de los últimos días, sus resúmenes y sus claves privadas. Pide al servidor los informes con esos resúmenes y los descifra en su propio móvil. El servidor guarda informes que no puede descifrar y etiquetas que no puede relacionar entre sí.

La privacidad tiene un precio. Si la clave cambia muy a menudo, los móviles cercanos tampoco pueden detectar que un localizador ajeno viaja contigo. Por eso el borrador del IETF hace que un localizador lejos de su dueño cambie de identificador solo una vez cada 24 horas y que emita sonido.

## Modelo mental

Imagina que dejas en la cafetería una pila de sobres con candado abierto. Cada sobre lleva un número escrito. Quien encuentra tus llaves mete en un sobre una nota con el sitio y la hora, cierra el candado y lo deja en un buzón público. El buzón clasifica los sobres por su número. Tú tienes la única llave que abre esos candados, y una lista de los números que te interesan. Pasas por el buzón, recoges los sobres de tu lista y los abres en casa. El cartero ha visto sobres cerrados con números que no le dicen nada.

La analogía se rompe en tres puntos. Primero, no hay pila de sobres: el «candado» es una clave pública que el objeto difunde por radio, y cualquiera puede cerrar con ella tantos sobres como quiera. Segundo, el número del sobre no es arbitrario. Es un resumen criptográfico de la propia clave, y el número y el candado cambian juntos cada pocos minutos según una regla que solo tú puedes reproducir. Tercero, el buzón no es tan ciego como un cartero. Sabe cuándo llegan los sobres, desde qué conexión, y qué cuenta pide qué números. Esos metadatos son la parte débil del diseño.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

El proceso tiene cinco fases. Se describe con los detalles de Apple, que son los mejor documentados.

1. **Preparación.** Al activar la búsqueda, el aparato del dueño genera un par de claves {d, P} en la curva elíptica P-224 y un secreto SK₀ de 256 bits. Un contador *i* empieza en cero. Apple indica que ni el par de claves ni el secreto se envían a Apple. Se sincronizan entre los aparatos del dueño por el llavero de iCloud, cifrado de extremo a extremo (guía de seguridad de Apple).
2. **Anuncio.** En cada intervalo, el objeto calcula una clave pública derivada Pᵢ y la emite por Bluetooth Low Energy. Según Apple, la clave se sustituye «aproximadamente cada 15 minutos». Según la TU Darmstadt, un aparato de Apple sin conexión emite un anuncio cada 2 s (Heinrich et al., apartado 6.2).
3. **Detección y cifrado.** Un aparato de la red capta el anuncio y lee Pᵢ. Genera un par de claves efímero, nuevo para ese anuncio. Con él y con Pᵢ calcula un secreto compartido por Diffie-Hellman de curva elíptica. De ese secreto saca una clave AES y cifra su propia posición. Este esquema se llama ECIES (Heinrich et al., apartado 6.1).
4. **Subida.** El aparato que encontró el objeto sube el informe cifrado. El índice es SHA-256(Pᵢ). Los informes se agrupan antes de enviarse. En el estudio, la mediana entre la creación y la subida fue de unos 26 minutos (Heinrich et al., apartado 6.3).
5. **Recuperación.** La app del dueño recalcula las claves del periodo que quiere consultar, obtiene los resúmenes SHA-256(Pᵢ) y los pide al servidor. Descifra cada informe con la clave privada dᵢ correspondiente. Si hay varios informes, combina sus posiciones (guía de seguridad de Apple). En el estudio, el servidor guardaba los informes durante siete días (Heinrich et al., apartado 6.4).

### 2. Qué hace cada componente

**La cadena de claves.** Todo depende de que el dueño pueda reproducir una secuencia de claves que nadie más puede relacionar. En el análisis de la TU Darmstadt, el secreto avanza en cada paso con una función de derivación de claves (KDF): SKᵢ = KDF(SKᵢ₋₁, "update"). De cada SKᵢ salen dos números, uᵢ y vᵢ. La clave privada del intervalo es dᵢ = d·uᵢ + vᵢ, y la pública es Pᵢ = dᵢ·G, donde G es el punto generador de la curva (Heinrich et al., apartado 6.1). La KDF es la de ANSI X9.63 con SHA-256. Sin SK₀ no se puede pasar de una clave pública a la siguiente. Apple lo resume así: la derivación está diseñada para que las distintas Pᵢ no se puedan vincular al mismo aparato.

**El anuncio Bluetooth.** Un anuncio BLE clásico es corto. Apple explica que eligió la curva P-224 porque así la clave pública cabe en un solo anuncio. La clave ocupa 28 bytes, la coordenada X del punto. Los primeros 6 bytes se usan como dirección Bluetooth del anuncio, y el resto va en los datos del fabricante (Heinrich et al., tabla 2). Así, al cambiar la clave también cambia la dirección de radio. No queda un identificador fijo que se pueda seguir.

**El informe cifrado.** En el formato que describe la TU Darmstadt, cada informe ocupa 88 bytes:

| Campo | Tamaño |
|---|---|
| Marca de tiempo (segundos desde el 1 de enero de 2001) | 4 bytes |
| Confianza | 1 byte |
| Clave pública efímera del que encuentra | 57 bytes |
| Posición cifrada (latitud, longitud, precisión, estado) | 10 bytes |
| Etiqueta de autenticación AES-GCM | 16 bytes |

La marca de tiempo y la clave efímera van sin cifrar. La posición va cifrada, y la etiqueta impide modificarla sin que se note.

**El servidor.** Guarda informes indexados por SHA-256(Pᵢ). No tiene dᵢ, así que no puede descifrarlos. Apple lo dice así: «Apple nunca tiene la clave de descifrado». Tampoco puede calcular la siguiente clave a partir de una, porque no tiene SK₀.

**El aparato que encuentra el objeto.** No sabe a quién pertenece el objeto ni recibe nada a cambio. Apple afirma que no sabe quién lo encontró ni de quién es el aparato encontrado, y que el tráfico de quien lo encuentra no lleva información de autenticación.

**El dueño.** Es el único que puede convertir el contador *i* en claves y resúmenes. Por eso solo él sabe qué pedir. Para consultar siete días con claves de 15 minutos hacen falta 4 × 24 × 7 = 672 claves (Heinrich et al., apartado 10.1).

### 3. Parámetros que importan

| Parámetro | Valor | Escenario y fuente |
|---|---|---|
| Curva y tamaño de la clave anunciada | P-224, 28 bytes | Find My de Apple (guía de seguridad; Heinrich et al., 6.2) |
| Secreto inicial | 256 bits | Find My de Apple (guía de seguridad) |
| Rotación de la clave | ~15 min | Find My de Apple (guía de seguridad) |
| Rotación en modo «cerca del dueño» | cada 15 min | accesorios según el borrador DULT, apartado 3.5.1 |
| Rotación en modo «separado» | cada 24 h | ídem |
| Paso a modo «separado» | >30 min lejos del dueño | ídem, apartado 3.4.4 |
| Intervalo entre anuncios | 2 s | aparato de Apple sin conexión (Heinrich et al., 6.2) |
| Tamaño del informe | 88 bytes | Find My de Apple (Heinrich et al., 6.3) |
| Retraso mediano de subida | ~26 min | medido en 2020-2021 (Heinrich et al., 6.3) |
| Conservación de informes | 7 días | ídem, 6.4 |
| Error de localización en ciudad | del orden de 10 m | lugares frecuentes de un usuario, 2021 (Heinrich et al., 7) |

Las cifras de la TU Darmstadt proceden de ingeniería inversa de 2020-2021. Apple no publica todos esos valores, y alguno puede haber cambiado. El intervalo de anuncio de los localizadores tipo etiqueta no está verificado en las fuentes consultadas.

### 4. Diagrama o flujo

```text
 Dueño                Objeto perdido          Móvil cercano             Servidor
   │ genera d, SK0        │                         │                        │
   │─────────────────────>│ (al configurarlo)       │                        │
   │                      │                         │                        │
   │                      │ anuncio BLE: Pi ───────>│                        │
   │                      │  (cambia cada ~15 min)  │ par efímero (e, E)     │
   │                      │                         │ ECDH(e, Pi) -> clave   │
   │                      │                         │ AES-GCM(posición)      │
   │                      │                         │── {SHA-256(Pi): ───────>│
   │                      │                         │    hora, E, cifrado}   │ guarda sin poder leer
   │                      │                         │                        │
   │ recalcula di, Pi para el periodo               │                        │
   │── pide SHA-256(P1..Pn) ──────────────────────────────────────────────────>│
   │<─────────────────────────────────────────────────── informes cifrados ──│
   │ ECDH(di, E) -> clave -> descifra posición       │                        │
```

## Límites, excepciones y casos reales

**Los metadatos no van cifrados.** La TU Darmstadt encontró en 2021 dos fallos de diseño e implementación. Las subidas de quien encuentra el objeto incluían un identificador del aparato en las cabeceras. Las consultas del dueño iban autenticadas con su cuenta. Con eso, el operador del servidor podría relacionar a dueños que piden la posición de sus aparatos desde el mismo sitio (Heinrich et al., apartado 9). Los autores propusieron eliminar la autenticación en las descargas. Según el resumen del artículo, Apple corrigió los problemas en parte. El estado actual no está verificado en las fuentes consultadas.

**La clave privada lo abre todo.** Quien obtenga la clave privada inicial y el secreto puede calcular todas las claves y descargar el historial disponible. Los autores encontraron un fallo de implementación que permitía acceder sin autorización a los últimos siete días de posiciones (resumen de Heinrich et al.). Por eso esas claves solo viajan por el llavero cifrado de extremo a extremo.

**Privacidad frente a seguridad física.** Una clave que cambia cada 15 minutos protege al dueño, pero también al que esconde un localizador en el bolso de otra persona. Los móviles cercanos verían un objeto nuevo cada cuarto de hora y no podrían detectar que viaja con la víctima. El borrador DULT resuelve la tensión con dos modos. Cerca del dueño, el identificador cambia cada 15 minutos. Tras más de 30 minutos lejos de él, pasa a modo «separado» y cambia solo cada 24 horas. Así, un móvil ajeno puede ver el mismo identificador moviéndose con él durante horas y avisar.

**El sonido como segunda defensa.** En modo separado, tras un plazo aleatorio de 8 a 24 horas, el accesorio activa su detector de movimiento. Si se mueve, emite un sonido de al menos 60 fonios (borrador DULT, apartado 3.13). Un móvil que no es el del dueño puede pedirle que suene durante 5 a 30 segundos. El algoritmo con el que los móviles deciden que un localizador te sigue no está estandarizado: en el borrador consultado, el apartado de requisitos de las plataformas está vacío.

**Sin gente, no hay posición.** El sistema depende de que pase alguien con un aparato de la red. En un lugar vacío no llegan informes. Además, la posición es la del móvil que encontró el objeto, con su precisión, no la del objeto. La distancia entre los dos añade algo más de incertidumbre.

**Agregación y límites en Google.** La red de Google cifra las posiciones con una clave a la que solo accede el dueño, protegida por el PIN, patrón o contraseña de su móvil. Por defecto, espera a que varios aparatos Android detecten el objeto antes de mostrar una posición, lo que dificulta que un solo móvil señale una casa concreta. También limita cuántas veces un mismo móvil puede informar de un objeto y cuántas veces el dueño puede pedir una posición. Google no publica esas cifras.

**Que sea un borrador.** El protocolo DULT es un borrador del IETF (versión 01, octubre de 2026), no una norma cerrada. Sus valores pueden cambiar antes de publicarse como RFC.

## Consecuencias prácticas

Para quien pierde algo, la posición que ve en el mapa llega con retraso. Es la última vez que un móvil de la red pasó cerca y subió el informe, no un seguimiento en directo. En el estudio, la mediana de ese retraso fue de unos 26 minutos.

Para quien presta su móvil a la red, el coste es pequeño pero real. Su aparato escucha anuncios, cifra su posición y la sube agrupada. No sabe de quién es lo que ha encontrado, y el dueño recibe una posición y una hora, no quién la envió.

Para el dueño, la seguridad del sistema es la seguridad de su cuenta y de su llavero. Quien acceda a las claves ve el historial de posiciones de los últimos días.

Para quien diseña un localizador, el intervalo de rotación no es un detalle. Cambiar el identificador muy deprisa protege al dueño y esconde al acosador. Cambiarlo despacio facilita la detección y expone un poco más al dueño. Por eso el borrador DULT liga la frecuencia de rotación a si el objeto está cerca de su dueño o no.

## Preguntas frecuentes

### ¿El localizador lleva GPS?

No. Un localizador de este tipo solo emite anuncios Bluetooth. La posición la aporta el móvil que lo detecta, con su propio GNSS, WiFi o red móvil.

### ¿Puede el fabricante ver dónde está mi objeto?

Según el diseño publicado, no puede leer la posición, porque está cifrada con una clave que solo tiene el dueño. Sí ve metadatos, como cuándo llegan los informes y qué cuenta los pide. El estudio de la TU Darmstadt mostró que esos metadatos bastaban, en teoría, para relacionar a dueños situados en el mismo sitio.

### ¿Es lo mismo que la dirección MAC aleatoria del WiFi?

Comparten la idea de cambiar de identificador para que no te sigan, como explica el [artículo 11·01](01-PorQueElMovilCambiaSuDireccionMAC.md). La diferencia es que aquí el identificador es una clave pública útil. Cualquiera puede cifrar con ella, y solo el dueño puede recorrer la secuencia completa de identificadores.

### ¿Sabe el dueño quién encontró su objeto?

No. Un informe contiene la hora, un valor de confianza, la clave pública efímera y la posición cifrada. La clave efímera se genera nueva para cada anuncio, así que tampoco sirve para reconocer al mismo aparato en otro informe.

## Fuentes

- [Apple — Guía de seguridad de las plataformas: Find My, búsqueda sin conexión](https://support.apple.com/guide/security/sec6cbc80fd0/web). Par de claves P-224 y secreto de 256 bits generados en el aparato y nunca enviados a Apple, sincronización por el llavero de iCloud, rotación aproximada cada 15 minutos, clave que cabe en un solo anuncio Bluetooth, claves no vinculables y tráfico sin autenticación de quien encuentra el objeto.
- [Apple — Guía de seguridad de las plataformas: localizar aparatos perdidos](https://support.apple.com/guide/security/sece994d0126/web). Cifrado ECIES de la posición con la clave del anuncio, índice SHA-256 de la clave pública, reconstrucción de las claves por el dueño y la frase «Apple nunca tiene la clave de descifrado».
- [Heinrich, A., Stute, M., Kornhuber, T., Hollick, M. — Who Can Find My Devices? Security and Privacy of Apple's Crowd-Sourced Bluetooth Location Tracking System. Proceedings on Privacy Enhancing Technologies, 2021(3)](https://petsymposium.org/popets/2021/popets-2021-0045.php) ([versión en arXiv](https://arxiv.org/abs/2103.02282)). Derivación de claves (6.1), formato del anuncio y 2 s entre anuncios (6.2), informe de 88 bytes y retraso de subida (6.3), conservación de siete días (6.4), precisión (7), ataque de correlación de posiciones (9) y 672 claves por semana (10.1).
- [IETF — Detecting Unwanted Location Trackers Accessory Protocol, draft-ietf-dult-accessory-protocol-01 (octubre de 2026)](https://datatracker.ietf.org/doc/draft-ietf-dult-accessory-protocol). Modos «cerca del dueño» y «separado», rotación cada 15 minutos o cada 24 horas, paso a modo separado tras 30 minutos, detector de movimiento tras 8 a 24 horas y sonido de al menos 60 fonios durante 5 a 30 segundos. Borrador en curso.
- [Google — How Find Hub protects your data](https://support.google.com/android/answer/14796936). Cifrado de las posiciones con una clave ligada al bloqueo de pantalla, ajustes de participación y agregación de detecciones de varios aparatos.
- [Google Security Blog — Find My Device network: security and privacy protections (8 de abril de 2024)](https://security.googleblog.com/2024/04/find-my-device-network-security-privacy-protections.html). Cifrado de extremo a extremo, agregación por defecto, límites de informes y de consultas, y alertas de localizadores desconocidos basadas en el borrador del IETF.
