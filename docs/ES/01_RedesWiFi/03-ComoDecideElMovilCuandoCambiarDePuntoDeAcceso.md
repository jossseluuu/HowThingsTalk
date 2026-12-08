---
title: "¿Cómo decide el móvil cuándo cambiar de un punto de acceso WiFi a otro?"
section: "01_RedesWiFi"
language: "es"
status: "published"
order: 3
depth: "intermediate"
summary: "En WiFi es el móvil, no la red, quien decide cuándo cambiar de punto de acceso. Aguanta con el actual hasta que la señal cae por debajo de un umbral, de unos −70 dBm en un iPhone. Entonces busca otros puntos de acceso de la misma red y solo salta a uno que sea claramente mejor, entre 8 y 12 dB más fuerte. Buscar es la parte lenta del cambio. Las extensiones 802.11k, 802.11v y 802.11r acortan la búsqueda, permiten a la red sugerir un destino y reducen el saludo con el nuevo punto de acceso a cuatro tramas."
prerequisites:
  - "Cómo se turnan los aparatos de una red WiFi para transmitir (artículo 01·01)"
  - "Qué es una baliza WiFi (artículo 01·02)"
  - "Qué son el decibelio, el dBm y el BSSID (glosario)"
translation: "../../EN/01_WiFiNetworks/03-HowPhonesDecideWhenToSwitchAccessPoints.md"
---

# ¿Cómo decide el móvil cuándo cambiar de un punto de acceso WiFi a otro?

## Pregunta y encuadre

En una casa con un sistema mesh, en una oficina o en una universidad, la misma red WiFi la emiten varios puntos de acceso. Caminas con el móvil de un extremo a otro y, en algún momento, deja de hablar con el punto de acceso que tenía cerca y pasa a otro. A veces el cambio no se nota. Otras veces el móvil se queda «pegado» a un punto de acceso lejano aunque tengas otro al lado. ¿Quién decide ese cambio, con qué criterio y por qué a veces tarda?

Este artículo explica la itinerancia (*roaming*) entre puntos de acceso de una misma red IEEE 802.11: cuándo se dispara, cómo se buscan candidatos, cómo se elige uno y qué aportan las extensiones 802.11k, 802.11v y 802.11r.

- **Profundidad:** intermedia. Hay cifras en dBm y en milisegundos, y cuentas sencillas.
- **Conocimientos previos:** ayuda saber cómo compiten los aparatos por el canal, explicado en [¿Cómo se turnan los aparatos de una red WiFi para no transmitir a la vez?](01-ComoSeTurnanLosAparatosDeUnaRedWiFi.md), y qué es una baliza, explicado en [¿Cómo sigue conectado al WiFi el móvil con la pantalla apagada sin gastar la batería?](02-ComoDuermeElMovilSinSoltarElWiFi.md).
- **Fuera de alcance:** la elección de red (qué SSID usar) al llegar a un sitio nuevo, el paso del WiFi a la red móvil, cómo se configura un sistema mesh y los detalles criptográficos del intercambio de claves. Tampoco se trata cómo mueven los puntos de acceso el tráfico entre ellos por cable o por radio.

## Respuesta corta

El móvil se queda con su punto de acceso mientras la señal sea aceptable; cuando baja de un umbral, busca otros de la misma red, salta solo si encuentra uno claramente mejor y vuelve a autenticarse con él.

### Resumen de 60 segundos

En una red de telefonía móvil, la red ordena el cambio de antena. En WiFi no: cada aparato decide por su cuenta cuándo y a dónde cambiar.

El móvil vigila la potencia con la que recibe a su punto de acceso. Mientras esté por encima de un umbral, no hace nada. Apple publica el suyo: −70 dBm en iPhone y iPad, −75 dBm en Mac.

Al cruzar el umbral, el móvil busca otros puntos de acceso con el mismo nombre de red. Para eso tiene que recorrer canales y escuchar en cada uno. Esa búsqueda es lo que más tiempo consume del cambio.

No salta al primero que encuentra. Exige un margen: en un iPhone, el candidato tiene que oírse 8 dB más fuerte si está transmitiendo datos y 12 dB si está en reposo. Ese margen evita que el móvil rebote entre dos puntos de acceso parecidos.

Al elegir uno, el móvil se asocia con él y renueva las claves de cifrado. Sin ayudas, eso puede costar desde unas décimas de segundo hasta varios segundos.

Tres extensiones lo aceleran. Con 802.11k, el punto de acceso le da una lista de vecinos, y el móvil solo mira esos canales. Con 802.11v, la red puede sugerirle un destino. Con 802.11r, las claves se preparan antes del salto, y el cambio se reduce a cuatro tramas.

## Modelo mental

Piensa en la radio del coche en un viaje largo. Escuchas una emisora. Mientras se oye bien, no tocas nada. Cuando empieza a sonar con ruido, buscas en el dial otra frecuencia que emita lo mismo. No cambias por una que suene apenas igual de mal: esperas a una que se oiga claramente mejor. Algunas emisoras envían, junto al sonido, la lista de sus frecuencias en otras zonas; así la radio prueba solo esas y no recorre todo el dial.

La emisora es la red (el SSID). Cada frecuencia que la emite es un punto de acceso. Recorrer el dial es el escaneo. La lista de frecuencias alternativas es el informe de vecinos de 802.11k.

**Dónde se rompe la analogía.** La radio del coche solo escucha. El móvil, en cambio, tiene que presentarse al nuevo punto de acceso, asociarse y acordar claves nuevas antes de poder enviar un solo byte. Esa parte no existe en la radio, y es la que 802.11r acelera. Además, en WiFi el «transmisor» puede hablar con el receptor: con 802.11v, la red puede sugerir al móvil a qué punto de acceso ir. Una emisora de radio no sabe quién la escucha.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

Secuencia de una itinerancia típica entre dos puntos de acceso de la misma red:

1. **Vigilancia.** Mientras está conectado, el móvil mide la potencia con la que recibe las tramas y balizas de su punto de acceso. Android, con la pantalla encendida, consulta la potencia y las estadísticas del enlace cada 3 s (Android, *Wi-Fi network selection*).
2. **Disparo.** La potencia cae por debajo del umbral de itinerancia. En los aparatos de Apple, el umbral es −70 dBm en iPhone y iPad y −75 dBm en Mac (Apple, *Wi-Fi roaming support*). Otros disparos posibles son perder el punto de acceso por completo o recibir una sugerencia de la red por 802.11v (Microsoft, *Roaming operations*; Microsoft, *Fast Roaming*).
3. **Búsqueda.** El móvil escanea en busca de otros puntos de acceso (otros BSSID) con el mismo SSID. Si tiene un informe de vecinos de 802.11k, empieza por esos canales (Apple).
4. **Elección.** Compara los candidatos con el actual. Solo acepta uno que supere al actual en un margen fijo y lo puntúa también por la ocupación del canal, el número de clientes y la generación de WiFi (Apple).
5. **Autenticación y reasociación.** El móvil se presenta al nuevo punto de acceso con una trama de autenticación y otra de reasociación. Cada una recibe respuesta.
6. **Claves nuevas.** Cada enlace entre un aparato y un punto de acceso usa sus propias claves de cifrado. Sin 802.11r, tras reasociarse hay que repetir el saludo de cuatro mensajes con el que se derivan esas claves y, en redes de empresa, a veces también la autenticación 802.1X completa con el servidor (Cisco, *802.11r/k/v fast roams*).
7. **Tráfico.** Con las claves instaladas, el móvil vuelve a enviar y recibir datos a través del nuevo punto de acceso.

El cambio lo inicia el aparato cliente. En Windows, por ejemplo, la itinerancia la ejecuta el controlador de la tarjeta cuando pierde el punto de acceso o detecta otro que ofrece mejor conexión (Microsoft, *Roaming operations*). Es lo contrario que en la red móvil, donde decide la estación base, como se explica en [¿Cómo pasa el móvil de una antena a otra sin cortar la conexión?](../02_RedesMoviles/02-ComoPasaElMovilDeUnaAntenaAOtra.md).

### 2. Qué hace cada componente

**El umbral de itinerancia.** Es el nivel de señal por debajo del cual el cliente empieza a buscar. No lo fija el estándar: lo elige cada fabricante. Un umbral alto, como −65 dBm, hace que el aparato busque antes y cambie más a menudo. Uno bajo, como −75 dBm, lo mantiene más tiempo con el punto de acceso actual. Apple usa −70 dBm en iPhone y iPad y −75 dBm en Mac (Apple). Android no publica un umbral de itinerancia como tal. Sí publica el nivel que considera «bueno» para la conexión actual: −73 dBm en 2,4 GHz y −70 dBm en 5 y 6 GHz (Android).

**El margen de histéresis.** Es lo que el candidato tiene que superar al actual. Sin margen, un móvil quieto entre dos puntos de acceso parecidos saltaría de uno a otro con cada fluctuación de la señal, que ya varía mucho en pocos centímetros (ver [¿Por qué la señal cambia tanto al mover el móvil unos centímetros?](../00_Fundamentos/03-PorQueLaCoberturaCambiaEnPocosCentimetros.md)). En iPhone y iPad el margen es de 8 dB si el aparato está transmitiendo datos y de 12 dB si está en reposo. En Mac es de 12 dB en ambos casos (Apple).

**El escaneo.** Hay dos formas de buscar puntos de acceso en un canal. En el escaneo pasivo, el cliente escucha en el canal hasta oír una baliza; como las balizas salen típicamente cada 102,4 ms, tiene que quedarse al menos ese tiempo para estar seguro. En el escaneo activo, el cliente envía una trama de sondeo (*probe request*) y espera respuestas. El estándar define dos temporizadores para esa espera: *MinChannelTime*, lo mínimo que espera en un canal, y *MaxChannelTime*, lo máximo si hay actividad. Mishra, Shin y Arbaugh midieron en una tarjeta Cisco unos 17 ms por canal sin respuestas y unos 38 ms con respuestas (Mishra *et al.*, 2003). Mientras escanea otro canal, el móvil no puede recibir datos en el suyo.

**El informe de vecinos (802.11k).** 802.11k añade a WiFi mediciones de radio. Una de ellas es el informe de vecinos: el cliente lo pide al punto de acceso y recibe una lista de puntos de acceso cercanos de la misma red, con su canal. Windows la usa para acortar la lista de canales que escanea (Microsoft, *Fast Roaming*). Los aparatos de Apple usan las seis primeras entradas para decidir qué canales escanear primero (Apple). Un cliente solo pide el informe a puntos de acceso que anuncian esa capacidad en sus balizas (Cisco).

**La gestión de transición (802.11v).** 802.11v permite que el punto de acceso envíe al cliente una petición de transición (*BSS Transition Management request*) con puntos de acceso candidatos. Puede hacerlo porque el cliente lo pregunta, para repartir carga o porque ve que el cliente estaría mejor en otro sitio. La petición puede avisar de que el punto de acceso va a desasociar al cliente pronto (Cisco). Es una sugerencia: el cliente responde y decide. Windows acepta y responde a esas tramas (Microsoft, *Fast Roaming*).

**La transición rápida (802.11r).** En una red normal, cada punto de acceso nuevo implica derivar claves nuevas desde cero, y en redes de empresa puede implicar repetir la autenticación con el servidor. 802.11r (*Fast BSS Transition*, FT) agrupa los puntos de acceso en un dominio de movilidad. Dentro de él, la clave maestra obtenida en la primera conexión sirve para derivar claves para cada punto de acceso del dominio (IEEE 802.11-2024). Así, cliente y punto de acceso calculan la clave de la sesión antes del salto o durante el propio intercambio de autenticación (Cisco, *802.11r design guide*). El cambio queda en cuatro tramas: petición y respuesta de autenticación FT, y petición y respuesta de reasociación (H3C). Hay dos variantes. En la variante «por el aire» (*over-the-air*), el cliente habla directamente con el punto de acceso de destino. En la variante «por la red de distribución» (*over-the-DS*), hace la primera parte a través del punto de acceso actual (H3C; Cisco).

**Las cachés de claves.** Sin 802.11r existen atajos más limitados. Con la caché de PMK, un cliente que vuelve a un punto de acceso en el que ya estuvo reutiliza la clave maestra de entonces y se ahorra la autenticación con el servidor (Apple). La caché oportunista (OKC) extiende esa clave a otros puntos de acceso de la misma red; Windows la usa cuando 802.11r no está disponible (Microsoft, *Fast Roaming*). En los dos casos sigue haciendo falta el saludo de cuatro mensajes.

### 3. Parámetros que importan

**Umbrales y márgenes publicados.**

| Aparato | Umbral para empezar a buscar | Margen exigido al candidato | Fuente |
|---|---|---|---|
| iPhone, iPad | −70 dBm | 8 dB transmitiendo, 12 dB en reposo | Apple |
| Mac | −75 dBm | 12 dB | Apple |
| Android (pantalla encendida) | No publicado; nivel «bueno»: −73 dBm (2,4 GHz), −70 dBm (5/6 GHz) | No publicado | Android |

Ejemplo de Apple: un iPhone en una llamada por WiFi con −75 dBm solo acepta candidatos de −67 dBm o mejores. Un Mac con −75 dBm solo acepta candidatos de −63 dBm o mejores (Apple).

**Cuánto es 12 dB.** Según el glosario, +10 dB es diez veces más potencia. 12 dB son unas 16 veces más potencia recibida (calculado: 10^1,2 ≈ 15,8). El candidato no tiene que ser «algo mejor», sino mucho mejor.

**Cuánto tarda buscar.** Mishra *et al.* midieron la itinerancia de tres tarjetas WiFi de la época en tres redes reales. En las nueve combinaciones, la búsqueda supuso más del 90 % del tiempo total del cambio. La tarjeta Cisco tardó de media 399,8 ms solo en buscar (Mishra *et al.*, 2003). Son tarjetas de 2003, sin cifrado moderno, pero la proporción explica por qué 802.11k existe.

**Lo que ahorra el informe de vecinos.** Supuesto ilustrativo, no medido: con los tiempos por canal de la tarjeta Cisco de Mishra *et al.* (calculado):

| Búsqueda | Canales | Tiempo de búsqueda |
|---|---|---|
| Todos los canales, ninguno con respuesta | 30 | 30 × 17 ms ≈ 510 ms |
| Todos los canales, todos con respuesta | 30 | 30 × 38 ms ≈ 1140 ms |
| Solo los canales del informe de vecinos | 3 | 3 × 38 ms ≈ 114 ms |

El número de canales disponibles depende del país y de las bandas que admita el aparato; 30 es solo un valor redondo para el ejemplo. Apple resume el efecto: sin 802.11k, escanear todos los canales de cada banda «puede añadir varios segundos» (Apple).

**Tramas necesarias para cambiar.** Contando solo las tramas del cambio, sin la búsqueda:

| Tipo de red | Intercambio tras elegir el destino | Tramas |
|---|---|---|
| WPA2 personal (contraseña), sin 802.11r | Autenticación (2) + reasociación (2) + saludo de cuatro mensajes (4) | 8 |
| Empresa (802.1X), sin 802.11r ni caché | Lo anterior + autenticación EAP completa con el servidor | 8 + decenas, según el método EAP |
| Cualquiera, con 802.11r por el aire | Autenticación FT (2) + reasociación (2) | 4 |

Fuentes: IEEE 802.11-2024; H3C; Cisco. En un registro de ejemplo de Cisco, la autenticación EAP completa más el saludo de cuatro mensajes ocupó unos 240 ms entre la primera y la última línea (calculado a partir de las marcas de tiempo del registro: de 21:44:47,425 a 21:44:47,666). Apple advierte de que, con 802.1X, ese intercambio completo «puede tardar varios segundos» (Apple).

**Qué significa un corte para una llamada.** Una llamada de voz envía un paquete cada 20 ms. Una búsqueda de 400 ms equivale a unos 20 paquetes de voz que no pueden recibirse en el canal propio (calculado), salvo que el aparato intercale la búsqueda con el tráfico.

### 4. Diagrama o flujo

```text
ITINERANCIA DE UN iPHONE ENTRE DOS PUNTOS DE ACCESO DE LA MISMA RED

Potencia recibida del AP1 (dBm), caminando de AP1 hacia AP2
  −55 ─●
  −62 ──●
  −70 ─────●─────────── umbral de itinerancia (iPhone) → empieza a buscar
  −75 ──────────●
                │
                ├─ 1. (con 802.11k) pide al AP1 el informe de vecinos
                │      AP1 → lista: AP2 (canal 36), AP3 (canal 100), AP4 (canal 6)
                ├─ 2. escanea solo esos canales
                │      AP2: −64 dBm   AP3: −81 dBm   AP4: −78 dBm
                ├─ 3. elige: AP2 supera al AP1 (−75) en 11 dB
                │      transmitiendo → hace falta +8 dB → vale
                │      en reposo     → haría falta +12 dB → esperaría
                │
                ├─ 4a. SIN 802.11r                     4b. CON 802.11r (por el aire)
                │   Móvil ⇄ AP2  autenticación (2)       Móvil ⇄ AP2  autenticación FT (2)
                │   Móvil ⇄ AP2  reasociación (2)        Móvil ⇄ AP2  reasociación (2)
                │   Móvil ⇄ AP2  saludo de 4 mensajes    → claves ya derivadas
                │   [802.1X: + EAP con el servidor]
                │
                └─ 5. datos por el AP2

802.11v (sugerencia de la red)
 AP1 ──petición de transición: "prueba con AP2"──→ Móvil
 Móvil ──respuesta (acepta o rechaza)──→ AP1      → el móvil sigue decidiendo
```

## Límites, excepciones y casos reales

- **El cliente «pegajoso».** Como el umbral lo pone el cliente, un aparato puede quedarse con un punto de acceso lejano a −68 dBm aunque tenga otro al lado a −45 dBm. Por encima de su umbral, simplemente no busca. Para la red es un problema: un cliente lejano transmite a menos velocidad y ocupa más tiempo de canal.
- **Cada fabricante decide distinto.** Los umbrales y márgenes de Apple son públicos; los de la mayoría de chips y sistemas no. Dos móviles en el mismo punto de la misma casa pueden comportarse de forma muy diferente.
- **802.11r no está en todas partes.** Windows 10 solo usa 802.11r en redes 802.1X, no en redes con contraseña ni abiertas (Microsoft, *Fast Roaming*). Intel indica que sus tarjetas no admiten 802.11r ni 802.11v en redes personales (Intel). Apple lo admite en redes con contraseña y 802.1X según el fabricante de la red, aunque los Mac con procesador Intel no lo admiten (Apple). En una casa con mesh y contraseña, muchos portátiles hacen la itinerancia completa.
- **Todo depende de que la red lo active.** Las tres extensiones necesitan soporte en los puntos de acceso y en el controlador del cliente. Si no están activadas en la red, no funcionan (Microsoft, *Fast Roaming*).
- **La red puede insistir, no obligar.** Una petición de 802.11v es una sugerencia. Para forzar el cambio, el punto de acceso tiene que desasociar al cliente, que entonces pierde la conexión y busca desde cero. Algunos controladores también rechazan la asociación de un cliente con el código «punto de acceso ocupado» para repartir carga (Cisco).
- **Límites de seguridad.** 802.11r permite preparar claves con varios puntos de acceso. Los controladores de Cisco limitan a tres los intercambios FT con puntos de acceso distintos para evitar ataques de denegación de servicio (Cisco, *802.11r design guide*).
- **La pantalla apagada cambia quién decide.** En Android, con la pantalla apagada, es el firmware del chip WiFi quien hace los escaneos de itinerancia; el sistema operativo no lanza escaneos (Android).

## Consecuencias prácticas

- **El móvil no cambia «en cuanto hay otro mejor».** Cambia cuando el actual es malo y el otro es mucho mejor. Por eso puede tardar en pasar al punto de acceso de la habitación en la que acabas de entrar.
- **Las llamadas por WiFi notan la itinerancia.** Un cambio sin 802.11k ni 802.11r puede cortar el audio durante décimas de segundo o más. Con las dos extensiones, el corte suele ser imperceptible.
- **Un mesh con más puntos de acceso no siempre ayuda.** Si los puntos de acceso están muy cerca, el móvil casi nunca cruza el umbral y el margen, y se queda con el primero al que se conectó.
- **Para quien diseña la red:** la potencia de emisión de cada punto de acceso influye en dónde cruzan los clientes sus umbrales. Bajarla un poco hace que cada cliente busque antes y elija el punto de acceso más cercano.
- **Para quien diseña el cliente:** el umbral es un compromiso. Si es alto, el aparato busca a menudo y gasta batería y tiempo de canal. Si es bajo, aguanta enlaces lentos.

## Preguntas frecuentes

### ¿Es lo mismo que el traspaso entre antenas de la red móvil?

No. En la red móvil, la estación base pide mediciones al teléfono, prepara la antena de destino y le da la orden de cambiar. En WiFi, el cliente decide cuándo y a dónde ir y se asocia por su cuenta. 802.11v acerca un poco los dos modelos, porque la red puede sugerir, pero la última palabra sigue siendo del cliente.

### ¿Por qué el móvil no se cambia solo al punto de acceso más fuerte?

Porque cambiar tiene un coste: búsqueda, reasociación y claves nuevas, con un posible corte. Además, la señal fluctúa varios decibelios al mover el móvil unos centímetros. Sin umbral ni margen, el móvil cambiaría continuamente.

### ¿La itinerancia cambia mi dirección IP?

Normalmente no. Si los puntos de acceso forman una misma red local, con el mismo SSID y la misma subred, el móvil conserva su dirección IP y las conexiones abiertas siguen vivas. La itinerancia ocurre por debajo, en la capa de enlace.

### ¿802.11r hace más rápida la búsqueda?

No. 802.11r acelera lo que pasa después de elegir destino: el intercambio de claves. Lo que acorta la búsqueda es 802.11k, con su lista de vecinos. Por eso suelen activarse juntos.

## Fuentes

- IEEE. *IEEE Std 802.11-2024: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications*. Aprobado el 2024-09-26, publicado el 2025-04-28. Incluye las enmiendas 802.11k, 802.11r y 802.11v. <https://standards.ieee.org/standard/802_11-2024.html>
- Apple. *Wi-Fi roaming support in Apple devices*. Guía de implantación de plataformas de Apple. <https://support.apple.com/en-gb/guide/deployment/dep98f116c0f>
- Microsoft. *Fast Roaming with 802.11k, 802.11v, and 802.11r*. Documentación de controladores de Windows. <https://learn.microsoft.com/en-us/windows-hardware/drivers/network/fast-roaming-with-802-11k--802-11v--and-802-11r>
- Microsoft. *Roaming Operations*. Documentación de controladores de Windows. <https://learn.microsoft.com/windows-hardware/drivers/network/roaming-operations>
- Android Open Source Project. *Wi-Fi network selection*. <https://source.android.com/docs/core/connect/wifi-network-selection>
- Cisco. *Understand 802.11r/11k/11v Fast Roams on 9800 WLCs*. Documento técnico 221671. <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/221671-understand-802-11r-11k-11v-fast-roams-on.html>
- Cisco. Guía de implantación de 802.11r (*BSS Fast Transition*) para controladores inalámbricos. <https://www.cisco.com/c/en/us/td/docs/wireless/controller/technotes/80211r-ft/b-80211r-dg.html>
- H3C. *WLAN Roaming Configuration Guide*, apartado sobre 802.11r (FT). <https://www.h3c.com/en/d_202104/1399907_294551_0.htm>
- Intel. Artículo de soporte 000102258 sobre la itinerancia rápida (802.11k, 802.11v y 802.11r) en sus tarjetas inalámbricas. <https://www.intel.com/content/www/us/en/support/articles/000102258.html>
- A. Mishra, M. Shin, W. Arbaugh. «An Empirical Analysis of the IEEE 802.11 MAC Layer Handoff Process». *ACM SIGCOMM Computer Communication Review*, vol. 33, n.º 2, págs. 93-102, 2003. <https://cs.uwaterloo.ca/~brecht/courses/856/readings/handoff/empirical-analysis-of-handoff.pdf>
