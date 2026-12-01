---
title: "¿Cómo sigue conectado al WiFi el móvil con la pantalla apagada sin gastar la batería?"
section: "01_RedesWiFi"
language: "es"
status: "published"
order: 2
depth: "intermediate"
summary: "Con la pantalla apagada, la radio WiFi del móvil pasa casi todo el tiempo dormida. Antes de dormirse se lo dice al punto de acceso con un bit en la cabecera de una trama. Desde ese momento, el punto de acceso guarda lo que llegue para el móvil y lo anuncia en sus balizas, que salen cada 102,4 ms. El móvil se despierta solo para leer esas balizas, y pide sus datos si ve su número marcado. El precio es latencia: un mensaje puede esperar en el punto de acceso hasta la siguiente vez que el móvil escucha."
prerequisites:
  - "Cómo se turnan los aparatos de una red WiFi para transmitir (artículo 01·01)"
  - "Qué es una trama y qué es un acuse de recibo (glosario)"
translation: "../../EN/01_WiFiNetworks/02-HowPhonesSleepWithoutDroppingWiFi.md"
---

# ¿Cómo sigue conectado al WiFi el móvil con la pantalla apagada sin gastar la batería?

## Pregunta y encuadre

Dejas el móvil sobre la mesa con la pantalla apagada. Sigue conectado a la red WiFi de casa: le llegan mensajes y notificaciones al momento, o casi. Sin embargo, una radio que escucha el canal sin parar consume casi tanto como una que recibe datos. ¿Cómo puede el móvil seguir «conectado» sin tener la radio encendida todo el rato?

Este artículo explica el ahorro de energía de la familia IEEE 802.11 en el lado del cliente: el modo de ahorro clásico con balizas, TIM, DTIM y PS-Poll, su variante para tráfico periódico (U-APSD) y el reparto de citas de 802.11ax (TWT).

- **Profundidad:** intermedia. Hay cuentas sencillas con milisegundos y milivatios.
- **Conocimientos previos:** ayuda saber cómo compiten los aparatos por el canal, explicado en [¿Cómo se turnan los aparatos de una red WiFi para no transmitir a la vez?](01-ComoSeTurnanLosAparatosDeUnaRedWiFi.md).
- **Fuera de alcance:** el consumo del procesador y del sistema operativo con la pantalla apagada, cómo el sistema decide qué apps pueden usar la red, la búsqueda de redes y la conexión inicial. Tampoco se trata el ahorro de energía del propio punto de acceso.

## Respuesta corta

El móvil avisa al punto de acceso de que va a dormir, el punto de acceso le guarda las tramas y las anuncia en sus balizas periódicas, y el móvil solo despierta la radio para leer esas balizas y recoger lo que le corresponde.

### Resumen de 60 segundos

Cada trama WiFi lleva en su cabecera un bit de gestión de energía. Cuando el móvil envía una trama con ese bit a 1, el punto de acceso sabe que va a dormir. A partir de ahí no le envía nada directamente: lo guarda en una cola.

El punto de acceso emite una baliza más o menos cada 102,4 ms. Dentro va una lista de bits llamada TIM, con un bit por cada aparato conectado. Si hay algo guardado para un aparato, su bit está a 1.

El móvil sincroniza su reloj con las balizas y se despierta justo antes de cada una que le toque leer. Si su bit está a 0, vuelve a dormir enseguida. Si está a 1, pide sus tramas con una trama corta llamada PS-Poll, las recibe y vuelve a dormir.

Lo que va dirigido a todos (difusión y multidifusión) se guarda aparte. Sale solo justo después de unas balizas especiales, las DTIM, que se repiten cada cierto número de balizas.

Así la radio pasa la mayor parte del tiempo dormida. A cambio, un mensaje entrante puede esperar en el punto de acceso hasta la siguiente baliza que el móvil escuche.

## Modelo mental

Piensa en un apartado de correos con un tablón en la puerta. No estás en casa esperando al cartero: avisas en la oficina de que estarás fuera, y te guardan las cartas. Cada cierto tiempo la oficina cuelga en el tablón la lista de números de apartado con correo. Pasas a horas fijas, miras si tu número está en la lista y, solo si está, entras a recoger. Las circulares para todo el barrio se reparten a una hora concreta, anunciada de antemano.

El aviso en la oficina es el bit de gestión de energía. El tablón es la baliza con su TIM. Tu número de apartado es el identificador de asociación. Entrar a recoger es el PS-Poll. La hora de las circulares es la DTIM.

**Dónde se rompe la analogía.** La oficina no guarda las cartas para siempre. Si tardas más de lo prometido al conectarte, el punto de acceso puede tirarlas. Además, el tablón no se cuelga a una hora exacta: la baliza también tiene que ganar el canal, como cualquier trama, y puede salir algo tarde. Y lo caro no es el paseo hasta la oficina, sino mirar el tablón: escuchar con la radio encendida gasta casi lo mismo que recibir datos.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

Secuencia del modo de ahorro clásico (IEEE 802.11-2024; Jain, diapositivas 5-23 y 5-26; documentación de Linux):

1. **Asociación.** Al conectarse, el móvil recibe un identificador de asociación (AID), un número pequeño que lo identifica dentro de esa red. También declara su intervalo de escucha: cada cuántas balizas promete despertarse como mínimo (Linux).
2. **Aviso de que se duerme.** El móvil envía una trama con el bit de gestión de energía (PM) a 1. Si no tiene datos que mandar, usa una trama de datos vacía (*null data*). El punto de acceso confirma la trama con un ACK y desde ese momento marca al móvil como dormido (Jain, 5-23 y 5-26; TI, apartado 3.6.2.1).
3. **Almacenamiento.** Todo lo que llega al punto de acceso para ese móvil se queda en una cola (Jain, 5-26).
4. **Anuncio en la baliza.** En cada baliza, el punto de acceso incluye el elemento TIM. El bit número AID de su mapa vale 1 si hay tramas guardadas para ese aparato (Jain, 5-26; Linux).
5. **Despertar.** El móvil enciende la radio justo antes de la hora prevista de la baliza, la recibe y lee su bit.
6. **Recogida.** Si el bit está a 1, el móvil envía una trama PS-Poll con su AID. El punto de acceso responde con una trama. Si esa trama lleva el bit *More Data* a 1, quedan más, y el móvil envía otro PS-Poll (Jain, 5-26; TI, apartado 2.10.2.1).
7. **Vuelta a dormir.** Cuando llega una trama con *More Data* a 0, o si su bit estaba a 0 desde el principio, el móvil apaga la radio hasta la siguiente baliza que le toque.
8. **Difusión y multidifusión.** Si cualquier aparato de la red está dormido, el punto de acceso guarda también las tramas dirigidas a todos. Las envía justo después de cada baliza DTIM, y lo anuncia con el bit correspondiente al AID 0 (Linux).

Para volver al modo activo, el móvil envía una trama con el bit PM a 0. El punto de acceso deja entonces de guardarle tramas y se las envía directamente.

### 2. Qué hace cada componente

**La baliza.** Es una trama de gestión que el punto de acceso emite de forma periódica. El periodo se mide en unidades de tiempo (TU) de 1024 µs. El valor típico es 100 TU, es decir, 102,4 ms (Linux). La baliza lleva una marca de tiempo con la que los aparatos ajustan su reloj al del punto de acceso (IEEE 802.11-2024). Ese reloj común es lo que permite dormir y despertar justo a tiempo.

**El bit de gestión de energía (PM).** Es un bit del campo de control de cada trama. A 1 significa «a partir de ahora estoy en ahorro». A 0, «estoy activo» (Jain, 5-23). El cambio de modo lo indica siempre el cliente; el punto de acceso no puede dormirlo.

**El AID.** Es el índice del aparato en el mapa de la TIM. El mapa completo tiene 2008 bits, 251 bytes: el bit 0 para el tráfico a todos y el resto para los aparatos asociados (Linux).

**La TIM y su mapa parcial.** Enviar 251 bytes en cada baliza sería un desperdicio. Por eso la TIM lleva un mapa parcial: solo el tramo de bytes que contiene algún 1, más un desplazamiento que dice dónde empieza. Si no hay nada guardado, el mapa ocupa un único byte a cero (Linux).

**La DTIM.** Es una TIM con un significado extra: justo después de esa baliza, el punto de acceso enviará todo el tráfico a todos que tenga guardado. La TIM incluye dos contadores. El periodo DTIM dice cada cuántas balizas hay una DTIM. La cuenta DTIM dice cuántas balizas faltan para la próxima, y vale 0 en la propia DTIM (Linux). Un aparato dormido tiene que despertarse en las DTIM si quiere recibir ese tráfico.

**El intervalo de escucha.** Es el compromiso del cliente, en balizas, declarado al asociarse. El punto de acceso solo garantiza guardar las tramas durante ese intervalo. Pasado ese tiempo, puede descartarlas (Linux). Un punto de acceso puede incluso rechazar la asociación si el intervalo pedido es demasiado largo para sus búferes.

**PS-Poll y *More Data*.** PS-Poll es una trama de control corta que dice «soy el AID tal; envíame una trama». Cada PS-Poll libera una trama. El bit *More Data* le dice al móvil si le queda algo más en la cola (Jain, 5-26). El método gasta una trama de petición por cada trama recibida. TI lo recomienda solo para tráfico muy escaso (TI, apartado 2.10.2.1).

**U-APSD (WMM Power Save).** Es una mejora pensada para tráfico corto, periódico y en los dos sentidos, como una llamada de voz que envía un paquete cada 20 ms. En lugar de un PS-Poll por trama, cualquier trama que el móvil envíe estando en ahorro hace de disparador. El punto de acceso responde liberando las tramas guardadas de la misma categoría de tráfico; cuántas, se acuerda al conectarse. Si el móvil no tiene nada que enviar y la baliza indica que tiene datos, manda una trama de datos vacía para disparar la entrega. Solo funciona si los dos extremos admiten WMM (TI, apartado 3.6.1.1; Jain, 5-26).

**TWT (Target Wake Time).** Llega con 802.11ax y procede de 802.11ah. El cliente y el punto de acceso pactan citas: una hora de despertar, un intervalo entre citas y una duración mínima del periodo despierto. Fuera de esas citas, el cliente no necesita escuchar ni siquiera las balizas. Cada cliente puede tener hasta 8 acuerdos. Existe también una variante colectiva, en la que el punto de acceso fija las citas de un grupo y las anuncia en sus balizas (Nurchis y Bellalta).

**El modo de ahorro automático.** Los chips no se quedan en ahorro mientras hay tráfico. En el TI CC33xx, al haber actividad, el cliente envía una trama vacía con PM a 0 y pasa a activo. Tras un tiempo configurado sin tráfico, envía otra con PM a 1 y vuelve a dormir (TI, apartado 3.6.2.1). La guía no da el valor de ese tiempo.

### 3. Parámetros que importan

**Tiempos.** A partir del valor típico de la baliza (100 TU = 102,4 ms; Linux), la espera máxima de una trama guardada depende de cada cuántas balizas escuche el cliente (calculado):

| El cliente escucha… | Periodo | Espera máxima de una trama | Espera media (llegadas al azar) |
|---|---|---|---|
| Cada baliza | 102,4 ms | 102,4 ms | 51,2 ms |
| Cada 3 balizas (p. ej., DTIM 3) | 307,2 ms | 307,2 ms | 153,6 ms |
| Cada 10 balizas | 1024 ms | 1024 ms | 512 ms |

A esa espera se suma el tiempo de ganar el canal para el PS-Poll y la respuesta, explicado en el [artículo 01·01](01-ComoSeTurnanLosAparatosDeUnaRedWiFi.md).

**Potencia de los estados de la radio.** Halperin *et al.* midieron una tarjeta Intel WiFi Link 5300 (802.11n, 3×3) sobre su alimentación de 3,3 V:

| Estado | Potencia medida |
|---|---|
| Dormida (temporizador para las balizas activo) | 100 mW |
| Escuchando un canal vacío, 1 antena | 820 mW |
| Escuchando un canal vacío, 3 antenas | 1,45 W |
| Recibiendo, 1 antena | 0,94 W |
| Transmitiendo, 1 cadena | 1,28 W |

Fuente: Halperin *et al.*, HotPower 2010, tablas 2 y 3. La conclusión clave: escuchar un canal en el que no pasa nada cuesta unas 8 veces más que dormir, y casi lo mismo que recibir. Es una tarjeta de portátil de 2010; un chip de móvil actual consume mucho menos en cada estado, pero la relación entre dormir y escuchar es la que explica el diseño.

**Cuánto se ahorra.** Supuesto ilustrativo, no medido: con los valores de esa tarjeta, la radio despierta 2 ms en cada baliza que lee y no hay tráfico (calculado):

| Comportamiento | Potencia media |
|---|---|
| Escuchando siempre | 820 mW |
| Despierta en cada baliza (2 ms cada 102,4 ms) | ≈ 114 mW |
| Despierta cada 3 balizas (2 ms cada 307,2 ms) | ≈ 105 mW |

Pasar de escuchar siempre a escuchar cada baliza divide el consumo por siete. Saltarse balizas ahorra mucho menos, porque el suelo lo pone el estado dormido. Por eso, en este ejemplo, reducir la potencia en sueño importa tanto como espaciar los despertares.

**Mantener viva la asociación.** Un cliente dormido sin tráfico sigue enviando algo de vez en cuando para que el punto de acceso no lo dé por desaparecido. El chip de TI envía una trama vacía si lleva 55 s sin transmitir nada al punto de acceso (TI, apartado 2.4.1).

### 4. Diagrama o flujo

```text
MODO DE AHORRO CLÁSICO (baliza cada 102,4 ms, periodo DTIM = 3; el móvil tiene AID 5)

Móvil ──trama con PM=1──→ AP          "a partir de ahora, duermo"
Móvil ←──────ACK──────── AP           AP: guarda todo lo que llegue para el AID 5

 t (ms):   0           102,4          204,8          307,2
 AP:      [B DTIM]     [B]            [B]            [B DTIM]
           TIM: —      TIM: AID 5     TIM: —         TIM: AID 0 → tráfico a todos
                       └ llega un
                         mensaje
 Móvil:   despierta    despierta      despierta      despierta
          bit 5 = 0    bit 5 = 1      bit 5 = 0      bit 0 = 1 → se queda escuchando
          → duerme     │              → duerme       → recibe la difusión → duerme
                       ├─ PS-Poll (AID 5) ─────→ AP
                       ├←─ trama (More Data = 1) ─ AP
                       ├─ PS-Poll (AID 5) ─────→ AP
                       ├←─ trama (More Data = 0) ─ AP
                       └→ duerme

U-APSD (llamada de voz, paquete cada 20 ms)
 Móvil ──trama de voz (disparador)──→ AP
 Móvil ←── tramas de voz guardadas ── AP   → duerme hasta el siguiente paquete

TWT (802.11ax)
 Móvil ⇄ AP: acuerdo {hora de despertar, intervalo, duración mínima}
 Móvil:  [despierto]──────dormido, sin leer balizas──────[despierto]──────…
```

## Límites, excepciones y casos reales

- **El ahorro se paga en latencia.** Un mensaje que llega justo después de una baliza espera hasta la siguiente que el móvil lea. Con escucha cada 102,4 ms la espera es corta para un chat. Para un juego en red o una videollamada es demasiado, y el móvil pasa a modo activo mientras dura ese tráfico.
- **El tráfico a todos despierta a todos.** Las peticiones ARP, los anuncios de descubrimiento de aparatos y otros paquetes de difusión salen tras cada DTIM. En una red con mucho tráfico de este tipo, el móvil se queda escuchando después de cada DTIM aunque nada sea para él.
- **Saltarse DTIM tiene un coste.** El chip de TI ofrece un modo que despierta solo cada n DTIM. La propia guía advierte de que en ese modo se pueden perder tramas de difusión y multidifusión enviadas entre DTIM (TI, apartado 3.6.2.2). Si se pierde una petición ARP, el aparato puede tardar más en responder a quien lo busca.
- **La baliza no es puntual al microsegundo.** El punto de acceso tiene que ganar el canal para emitirla, como cualquier otra trama. En un canal ocupado puede salir algo tarde, y el móvil tiene que seguir escuchando hasta que llegue (IEEE 802.11-2024).
- **El periodo DTIM lo fija el punto de acceso.** El cliente no lo elige. Un periodo DTIM corto da menos latencia al tráfico a todos y gasta más batería en los clientes; uno largo, al revés. El intervalo de escucha del cliente solo tiene sentido dentro de lo que el punto de acceso acepta guardar.
- **TWT necesita que los dos extremos lo admitan.** Es una función de 802.11ax. Con un punto de acceso antiguo, el móvil vuelve al modo de ahorro clásico. En las simulaciones de Nurchis y Bellalta, el retardo medio con TWT es aproximadamente la mitad del intervalo entre citas: el ahorro vuelve a pagarse en latencia.

## Consecuencias prácticas

- **Las notificaciones llegan «casi» al instante.** La espera añadida por el ahorro de energía es de décimas de segundo, menor que la que añaden internet y el servidor de la app.
- **Una red «ruidosa» gasta batería aunque no la uses.** Si en tu red hay muchos aparatos que emiten difusión, el móvil despierta la radio más rato en cada DTIM.
- **La configuración del punto de acceso cuenta.** El periodo de baliza, el periodo DTIM y el soporte de U-APSD y TWT los decide el punto de acceso, y afectan a la batería de todos los clientes conectados.
- **Para quien diseña:** el objetivo no es transmitir menos, sino escuchar menos. Escuchar un canal vacío cuesta casi lo mismo que recibir. Cada mecanismo de este artículo sirve para que la radio sepa exactamente cuándo tiene que estar despierta.

## Preguntas frecuentes

### ¿Es lo mismo que el modo de reposo del móvil en la red de telefonía?

La idea es la misma, el mecanismo no. En la red móvil, un teléfono en reposo despierta en instantes calculados a partir de su identidad para escuchar avisos, y la red no sabe en qué antena está, como se explica en [¿Cómo encuentra la red a tu móvil para avisarle de una llamada si está en reposo?](../02_RedesMoviles/03-ComoEncuentraLaRedATuMovilEnReposo.md). En WiFi, el móvil sigue asociado a un punto de acceso concreto, que le guarda las tramas y las anuncia en su TIM.

### Si la radio duerme, ¿sigue conectado de verdad?

Sí. La asociación, las claves de cifrado y la dirección IP siguen vigentes. Dormir es un estado de la radio, no una desconexión. El punto de acceso sabe que el móvil está ahí y le guarda las tramas.

### ¿Lo decide el móvil o el router?

Cada uno decide una parte. El móvil decide cuándo dormir, con el bit PM, y declara su intervalo de escucha. El punto de acceso fija el periodo de baliza, el periodo DTIM y si acepta U-APSD o TWT.

### ¿Qué pasa si el móvil no se despierta a tiempo?

Las tramas siguen en la cola mientras el punto de acceso tenga sitio y no se haya superado el intervalo de escucha pactado. Pasado ese plazo, puede descartarlas. Entonces les toca a capas superiores, como TCP, retransmitir lo perdido.

## Fuentes

- IEEE. *IEEE Std 802.11-2024: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications*. Aprobado el 2024-09-26, publicado el 2025-04-28. <https://standards.ieee.org/standard/802_11-2024.html>
- Linux Wireless. *Power Savings on IEEE-802.11*. Documentación del subsistema inalámbrico del núcleo Linux. <https://wireless.docs.kernel.org/en/latest/_sources/en/developers/documentation/ieee80211/power-savings.rst.txt>
- R. Jain. *IEEE 802.11 Wireless LANs, Part I: Basics*. Washington University in St. Louis, curso CSE574, 2022. Diapositivas 5-23 y 5-26. <https://research.engineering.wustl.edu/~jain/cse574-22/ftp/j_05lan.pdf>
- Texas Instruments. *CC33xx WLAN Features Guide* (SWRU616B), 2023-2024. Apartados 2.4.1 (<https://www.ti.com/document-viewer/lit/html/SWRU616B/GUID-1FEA10D2-1A8D-47CE-B3CD-4B8F9ACFC182>), 2.10.2.1 (<https://www.ti.com/document-viewer/lit/html/SWRU616B/GUID-2D7A8C2A-9B8D-4C1B-B738-FC6226678A15>), 3.6.1.1 (<https://www.ti.com/document-viewer/lit/html/SWRU616B/GUID-956F9DDD-1457-4B2D-B4ED-656E7C900D02>), 3.6.2.1 (<https://www.ti.com/document-viewer/lit/html/SWRU616B/GUID-FBD00686-D7A1-4E2D-9510-A4A60806B6D7>) y 3.6.2.2 (<https://www.ti.com/document-viewer/lit/html/SWRU616B/GUID-0F4FB8C4-023B-40EA-9A15-30EA17F6DE42>).
- D. Halperin, B. Greenstein, A. Sheth, D. Wetherall. «Demystifying 802.11n Power Consumption». *USENIX HotPower 2010*, tablas 2 y 3. <https://www.usenix.org/event/hotpower10/tech/full_papers/Halperin.pdf>
- M. Nurchis, B. Bellalta. «Target Wake Time: Scheduled access in IEEE 802.11ax WLANs». arXiv:1804.07717, 2018. <https://arxiv.org/abs/1804.07717>
