---
title: "¿Cómo acuerdan el cargador USB-C y el móvil a qué tensión cargar?"
section: "08_EnergiaYBaterias"
language: "es"
status: "published"
order: 3
depth: "intermediate"
summary: "Un cargador USB-C no da más de 5 V hasta que el móvil lo pide. Primero, dos resistencias en el pin CC detectan la conexión y anuncian cuánta corriente admite el cargador a 5 V. Después, si los dos hablan USB Power Delivery, el cargador envía por ese mismo pin una lista de tensiones y corrientes, el móvil elige una, el cargador la acepta y avisa cuando la tensión nueva está lista. Subir la tensión permite más potencia con la misma corriente por el cable."
prerequisites:
  - "Corriente, tensión, potencia y la ley de Ohm (P = V · I, V = I · R)"
  - "Por qué la carga rápida se frena al final (artículo 02 de esta sección)"
translation: "../../EN/08_PowerAndBatteries/03-HowAChargerAndPhoneAgreeOnVoltage.md"
---

# ¿Cómo acuerdan el cargador USB-C y el móvil a qué tensión cargar?

## Pregunta y encuadre

El mismo cargador USB-C de 65 W puede cargar un portátil a 20 V, un móvil a 9 V y unos auriculares a 5 V. Si diera 20 V a los auriculares, los dañaría. Algo tiene que decidir la tensión antes de que pase la energía. La pregunta de este artículo es concreta: ¿cómo se ponen de acuerdo el cargador y el móvil sobre la tensión y la corriente, y quién decide?

El recorrido va de la detección eléctrica en el pin CC del conector a los mensajes del protocolo USB Power Delivery (USB PD), incluida su variante de tensión ajustable (PPS). Las cifras salen de notas de aplicación de STMicroelectronics, Texas Instruments y Power Integrations, que resumen las especificaciones del USB-IF. La especificación vigente de USB PD es la revisión 3.2, versión 1.1 (octubre de 2024), publicada también como norma IEC 62680-1-2, edición 8.0. Quedan fuera los protocolos propietarios de carga rápida, la detección de cargadores USB anteriores a USB-C, la transmisión de datos por el cable y la carga inalámbrica. Tampoco se recomiendan cargadores ni cables.

La profundidad es intermedia. Basta con saber que la potencia es tensión por corriente y que una resistencia disipa I² · R. El [artículo 02](02-PorQueLaCargaRapidaSeFrenaAlFinal.md) explica lo que pasa después, dentro del móvil, entre el chip cargador y la celda.

## Respuesta corta

El cargador arranca siempre en 5 V y solo cambia de tensión cuando el móvil elige una de las opciones que el cargador le ha ofrecido por el pin CC; el cargador ofrece, el móvil escoge y nada cambia hasta que los dos confirman.

### Resumen de 60 segundos

Un conector USB-C tiene, además de los pines de energía (VBUS y tierra), dos pines de configuración: CC1 y CC2. El cable conecta solo uno de ellos de extremo a extremo. Por ese hilo ocurre todo el acuerdo.

1. **Detección.** El cargador pone una resistencia hacia arriba (Rp) en CC. El móvil pone una hacia abajo (Rd). Juntas forman un divisor de tensión. El cargador nota que la tensión de CC baja y sabe que hay algo conectado. Solo entonces da 5 V.
2. **Anuncio de corriente.** El valor de Rp fija la tensión de ese divisor. El móvil la mide y sabe si puede tomar la corriente USB por defecto, 1,5 A o 3 A a 5 V. Esto funciona sin ningún mensaje.
3. **Negociación PD.** Si los dos hablan USB PD, el cargador envía por CC un mensaje con su lista de ofertas: por ejemplo, 5 V, 9 V, 15 V y 20 V, cada una con su corriente máxima. El móvil elige una y la pide. El cargador la acepta, cambia la tensión y avisa cuando está estable. Cada mensaje se confirma con un acuse de recibo.

¿Por qué subir la tensión? El cable y el conector limitan la corriente, normalmente a 3 A. Con 3 A, a 5 V solo pasan 15 W; a 20 V pasan 60 W. Además, las pérdidas en el cable dependen de la corriente, no de la tensión.

## Modelo mental

Piensa en un restaurante con menú cerrado. Al sentarte, el camarero te sirve agua: siempre, a todos. Después te trae la carta con los platos que la cocina puede preparar hoy. Tú eliges uno. El camarero confirma el pedido, la cocina lo prepara y te avisa cuando está en la mesa. No puedes pedir algo que no esté en la carta, y la cocina no te sirve nada que no hayas pedido.

El agua son los 5 V. La carta es la lista de ofertas del cargador. Tu pedido es la petición del móvil.

La analogía se rompe en tres puntos. Primero, la mesa existe antes que el camarero: en USB-C, el «darse cuenta de que hay alguien» es eléctrico, con dos resistencias, no una conversación. Segundo, cada frase del diálogo se confirma con un acuse automático; si falta, el mensaje se repite o se descarta. Tercero, el cable también opina: si no declara que soporta más de 3 A, el cargador no puede ofrecer más, aunque la «cocina» pudiera.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

En términos de USB PD, el cargador es la fuente (*source*) y el móvil es el sumidero (*sink*). La secuencia completa, desde que enchufas el cable, es esta:

1. **Sin conexión, sin tensión.** El cargador no pone tensión en VBUS. Solo vigila sus pines CC1 y CC2, cada uno con su Rp hacia arriba (AN5225, apartado 4).
2. **Conexión.** El móvil tiene Rd hacia tierra en sus dos pines CC. El cable une uno de los CC del cargador con uno del móvil. Ese CC baja de tensión. El cargador detecta la conexión y por qué pin ha llegado, lo que le dice la orientación del conector (SLYY109B; AN5225, apartado 4.1).
3. **5 V.** El cargador pone 5 V en VBUS (TN1536, apartado 1.2).
4. **Lectura de la corriente anunciada.** El móvil mide la tensión de su CC y deduce cuánta corriente puede tomar a 5 V sin hablar nada más (AN5225, tabla 7).
5. **Oferta.** Si el cargador habla USB PD, envía un mensaje *Source_Capabilities* con sus ofertas de energía (TN1536, apartado 1.2; SLVA842, apartado 4).
6. **Petición.** El móvil responde con un mensaje *Request* que indica cuál de las ofertas quiere y cuánta corriente piensa usar (SLVA842, apartado 2.2).
7. **Aceptación.** El cargador contesta *Accept*. Mientras la tensión cambia, el móvil reduce su consumo a menos de 500 mA (SLVA842, apartado 4).
8. **Listo.** Cuando la tensión nueva es estable, el cargador envía *PS_RDY*. Desde ese momento rige el acuerdo nuevo.

Cada uno de los mensajes de los pasos 5 a 8 recibe un *GoodCRC* del otro lado, que confirma que ha llegado intacto. La negociación básica son, por tanto, ocho mensajes (SLVA842, apartados 4.1 y 4.2).

### 2. Qué hace cada componente

**Rp y Rd: detección sin software.** Rp va del pin CC del cargador a una tensión fija. Rd va del pin CC del móvil a tierra y vale 5,1 kΩ (AN5225, tabla 6). La tensión en CC es la de un divisor:

```text
V_CC = V_pull-up · Rd / (Rp + Rd)
```

El cargador elige Rp según la corriente que quiere anunciar. Con una tensión de pull-up de 5 V, los valores son 56 kΩ (corriente USB por defecto), 22 kΩ (1,5 A) y 10 kΩ (3 A) (AN5225, tabla 5). Haciendo la cuenta con Rd = 5,1 kΩ:

- 56 kΩ da 5 · 5,1 / 61,1 ≈ 0,42 V;
- 22 kΩ da 5 · 5,1 / 27,1 ≈ 0,94 V;
- 10 kΩ da 5 · 5,1 / 15,1 ≈ 1,69 V.

El móvil compara esa tensión con tres franjas: de 0,25 a 0,61 V es la corriente por defecto; de 0,70 a 1,16 V, 1,5 A; de 1,31 a 2,04 V, 3 A (AN5225, tabla 7). Los tres resultados caen cada uno en su franja. Las cuentas son propias; los valores de partida son los de la nota de ST. Un chip de Texas Instruments que usa fuentes de corriente en lugar de resistencias deja CC en 0,918 V o 1,68 V para anunciar 1,5 A o 3 A (TPS25741, apartado 8.3.3), dentro de las mismas franjas.

Esta parte ya da hasta 15 W (5 V · 3 A) sin ningún protocolo (SLVA842, apartado 1).

**El pin CC como línea de datos.** Una vez conectados, el mismo hilo CC lleva los mensajes de USB PD. La comunicación es semidúplex, a 300 kbit/s (AN5225, apartado 6.1). Los bits se codifican en marca bifase (BMC): siempre hay un cambio de nivel al final de cada bit, y un «1» añade otro en mitad del bit (TPS25741, apartado 8.3.3). Así el receptor recupera el reloj de la propia señal. Antes de codificarse, cada grupo de 4 bits se convierte en un símbolo de 5 bits (codificación 4b5b). Cada paquete empieza con un preámbulo de 64 bits alternos, sigue con un marcador de inicio (SOP), una cabecera, los datos, un código de comprobación CRC y un marcador de fin (AN5225, apartado 6.1). La especificación usa un CRC de 32 bits (IEC 62680-1-2, apartado 5.6.2).

Durante la comunicación, el pin CC mantiene una tensión continua de entre 0,9 y 1,7 V, según la corriente anunciada (TPS25741, apartado 8.3.3). Los mensajes viajan sobre ese nivel y no tocan VBUS.

**La oferta: objetos de datos de potencia (PDO).** *Source_Capabilities* lleva una lista de PDO de 32 bits. Los dos bits más altos dicen el tipo: alimentación fija, batería o variable (SLVA842, tabla 1). Un PDO fijo codifica la tensión en unidades de 50 mV y la corriente máxima en unidades de 10 mA (SLVA842, tabla 2). Por ejemplo, 9 V son 180 unidades de 50 mV y 3 A son 300 unidades de 10 mA. El primer PDO es siempre el de 5 V (SLVA842, apartado 2.2).

**La petición: objeto de datos de petición (RDO).** El *Request* del móvil lleva un RDO. Indica la posición de la oferta elegida en la lista (1 es la de 5 V), la corriente con la que piensa trabajar y la máxima, ambas en unidades de 10 mA (SLVA842, tablas 8 y 9). Un bit de «desajuste de capacidad» permite al móvil decir que ninguna oferta le basta del todo (SLVA842, apartado 2.2). Quien decide la tensión, por tanto, es el móvil, pero solo entre las que el cargador ha ofrecido.

**El cable con marcador electrónico.** Un cable no es un simple par de hilos para el protocolo. Hasta 60 W (20 V y 3 A) basta cualquier cable USB-C. Por encima de 3 A o de 20 V hace falta un cable con marcador electrónico (*e-marker*): un pequeño chip que declara la corriente que soporta (TN1536, apartado 1.1). Ese chip se alimenta del otro pin CC, que el cargador convierte en una salida de 5 V llamada VCONN (SLYY109B). El cargador puede hablar con el chip del cable con marcadores de inicio propios (SOP' y SOP''), distintos del SOP que usa con el móvil (AN5225, apartado 6.1). Si el cable no confirma 5 A, el cargador se queda en 3 A.

**PPS: tensión ajustable.** Además de las tensiones fijas, el cargador puede ofrecer una franja ajustable, llamada fuente de alimentación programable (PPS). El móvil pide entonces una tensión concreta dentro de la franja, en pasos de 20 mV, y una corriente límite en pasos de 50 mA (Power Integrations, «How to Design Small USB-C PD and PPS Adapters»). Las franjas típicas son, por ejemplo, de 3,3 a 11 V o de 3,3 a 21 V (AN5225, tabla 8).

PPS existe para que el cargador haga parte del trabajo del cargador interno. Con un convertidor de condensadores conmutados 2:1 dentro del móvil, la tensión de la batería es la mitad de la de entrada y su corriente, el doble. Así se pueden meter 6 A en la batería con solo 3 A en el cable. Texas Instruments mide una eficiencia de hasta el 97 % a 6 A y menos de 800 mW disipados en el móvil, frente a más de 2 W con un cargador interno convencional (SLYT743). Para que eso funcione, el móvil va ajustando la tensión del cargador en pasos de 20 mV mientras carga (SLYT743). Es decir: la negociación no ocurre una vez, sino durante toda la carga.

### 3. Parámetros que importan

| Parámetro | Valor | Escenario y fuente |
|---|---|---|
| Tensión inicial | 5 V, solo tras detectar la conexión | TN1536, apartado 1.2 |
| Rd en el móvil | 5,1 kΩ | AN5225, tabla 6 |
| Rp con pull-up de 5 V | 56 kΩ (por defecto) · 22 kΩ (1,5 A) · 10 kΩ (3 A) | AN5225, tabla 5 |
| Franjas de V_CC en el móvil | 0,25–0,61 V · 0,70–1,16 V · 1,31–2,04 V | AN5225, tabla 7 |
| Potencia sin USB PD | hasta 15 W (5 V · 3 A) | SLVA842, apartado 1 |
| Velocidad de los mensajes | 300 kbit/s, semidúplex, BMC con 4b5b | AN5225, apartado 6.1 |
| Preámbulo | 64 bits alternos | AN5225, apartado 6.1 |
| Resolución de un PDO fijo | 50 mV y 10 mA | SLVA842, tabla 2 |
| Tensiones fijas (SPR) | 5, 9, 15 y 20 V; hasta 5 A y 100 W | TN1536, apartado 1.1 |
| Tensiones fijas (EPR) | 28, 36 y 48 V; hasta 240 W | TN1536, apartado 1.1 |
| Tensión máxima en VBUS | 22 V (SPR) · 55 V (EPR), con tolerancia | TN1536, apartado 1.3.2 |
| Cable sin marcador | hasta 3 A y 20 V (60 W) | TN1536, apartado 1.1 |
| Pasos de PPS | 20 mV de tensión · 50 mA de corriente | Power Integrations; SLYT743 |
| Consumo del móvil durante el cambio | menos de 500 mA | SLVA842, apartado 4 |
| Descarga de VBUS al desconectar | en 650 ms | SLYY109B |

### 4. Diagrama o flujo

El divisor del pin CC, con el cable conectado:

```text
   CARGADOR (fuente)                         MÓVIL (sumidero)
   5 V ──┐
         Rp  (56 k / 22 k / 10 k)
         │
   CC ───┴──────────── hilo CC del cable ───────────┬─── CC
                                                     Rd  5,1 k
                                                     │
   GND ──────────────── tierra del cable ────────────┴─── GND

   V_CC ≈ 0,42 V → corriente por defecto
   V_CC ≈ 0,94 V → 1,5 A a 5 V
   V_CC ≈ 1,69 V → 3 A a 5 V
```

La negociación USB PD, en orden (el tiempo corre hacia abajo):

```text
 CARGADOR                                        MÓVIL
    │  detecta Rd en CC, pone 5 V en VBUS          │
    │ ───────────────────────────────────────────► │
    │  Source_Capabilities [5 V 3 A | 9 V 3 A |    │
    │                       15 V 3 A | 20 V 3 A]   │
    │ ───────────────────────────────────────────► │
    │                                     GoodCRC  │
    │ ◄─────────────────────────────────────────── │
    │                 Request [oferta 2: 9 V, 3 A] │
    │ ◄─────────────────────────────────────────── │
    │  GoodCRC                                     │
    │ ───────────────────────────────────────────► │
    │  Accept                                      │
    │ ───────────────────────────────────────────► │
    │                     GoodCRC · baja a <500 mA │
    │ ◄─────────────────────────────────────────── │
    │  VBUS sube de 5 V a 9 V                      │
    │  PS_RDY                                      │
    │ ───────────────────────────────────────────► │
    │                                     GoodCRC  │
    │ ◄─────────────────────────────────────────── │
    │  contrato: 9 V, hasta 3 A (27 W)             │
```

La lista de ofertas es un ejemplo inventado para el diagrama, no la de un cargador concreto.

## Límites, excepciones y casos reales

**Si uno de los dos no habla USB PD, se queda en 5 V.** El acuerdo por resistencias sigue funcionando y da hasta 3 A. Un accesorio que no necesita más potencia puede prescindir del protocolo.

**El móvil puede pedir menos de lo que se ofrece.** La lista del cargador es un techo. El móvil elige según lo que su cargador interno y su batería admiten en ese momento: temperatura, estado de carga y fase de carga (véase el [artículo 02](02-PorQueLaCargaRapidaSeFrenaAlFinal.md)). Un cargador de 100 W conectado a un móvil que pide 9 V y 2 A entrega 18 W.

**El cable puede ser el cuello de botella.** Sin marcador electrónico, el límite es 3 A. Un cargador capaz de dar 100 W (20 V y 5 A) se queda en 60 W con un cable sin marcador (TN1536, apartado 1.1).

**Las pérdidas del cable mandan.** Un ejemplo con números redondos, que no corresponde a ningún cable medido: supón 0,2 Ω de resistencia total entre ida y vuelta. Para entregar 27 W:

- a 9 V hacen falta 3 A; el cable disipa 3² · 0,2 = 1,8 W y la tensión cae 0,6 V;
- a 5 V harían falta 5,4 A, más de lo que permite un cable sin marcador; aun con un cable de 5 A, se superaría su límite.

Con 20 V, los mismos 27 W necesitan solo 1,35 A, y el cable disipa unos 0,36 W. Por eso las potencias altas llegan con tensiones altas.

**Los errores se recuperan.** Si un mensaje no recibe su *GoodCRC*, se reintenta un número limitado de veces (IEC 62680-1-2, apartado 6.7.2). Si la conversación se rompe del todo, existe una señal de reinicio duro (*Hard Reset*), codificada con símbolos especiales (AN5225, apartado 6.1.2; IEC 62680-1-2, apartados 5.6.4 y 6.8.3). Qué hace exactamente la tensión durante ese reinicio no se ha verificado en las fuentes de este artículo.

**Los protocolos propietarios existen.** Algunos fabricantes usan además sus propios métodos de carga rápida. Este artículo no los cubre. Lo descrito aquí es el mecanismo común del estándar.

## Consecuencias prácticas

**Para quien usa el móvil.** Enchufar un cargador potente a un aparato pequeño no es peligroso por sí mismo: el cargador no sube de 5 V hasta que el aparato lo pide. La potencia real la fija el menor de tres límites: lo que ofrece el cargador, lo que admite el cable y lo que pide el móvil. Si un portátil carga despacio con un cargador potente, el cable sin marcador electrónico es un sospechoso razonable.

**Para la vida de la batería.** Con PPS, parte de la conversión de tensión sale del móvil y pasa al cargador. Menos calor dentro del móvil ayuda, porque el calor acelera el envejecimiento de la celda (véase el [artículo 02](02-PorQueLaCargaRapidaSeFrenaAlFinal.md)).

**Para quien diseña el aparato.** Un mismo puerto sirve para cualquier potencia hasta 240 W, pero el diseño tiene que soportar la tensión máxima que pueda acordar, no solo la habitual. La especificación prevé hasta 22 V en VBUS en el rango estándar y 55 V en el extendido, tolerancia incluida (TN1536, apartado 1.3.2).

## Preguntas frecuentes

### ¿Es lo mismo USB-C que USB Power Delivery?

No. USB-C es el conector y su cable, con la detección por resistencias que da hasta 3 A a 5 V. USB PD es el protocolo de mensajes que viaja por el pin CC y permite otras tensiones. Un aparato puede tener conector USB-C y no implementar USB PD.

### ¿Quién manda, el cargador o el móvil?

Los dos, por turnos. El cargador decide qué ofrece y el cable limita la corriente. El móvil decide qué pide dentro de esa oferta. Ninguno puede imponer al otro una tensión fuera del acuerdo.

### ¿PPS es lo mismo que la carga rápida «normal» de USB PD?

No. Con tensiones fijas, el móvil pide 9 V, por ejemplo, y su cargador interno convierte esa tensión a la de la batería. Con PPS, el móvil ajusta la tensión del cargador en pasos de 20 mV y puede usar un convertidor interno más simple y eficiente. La negociación es la misma; cambia lo que se pide y cada cuánto.

### ¿Por qué no se sube la corriente en lugar de la tensión?

Porque el calor en el cable y en el conector crece con el cuadrado de la corriente. Doblar la tensión dobla la potencia con las mismas pérdidas. Doblar la corriente dobla la potencia y cuadruplica las pérdidas.

## Fuentes

- USB Implementers Forum. *USB Power Delivery Specification*, revisión 3.2, versión 1.1, octubre de 2024. Publicada como IEC 62680-1-2, edición 8.0 (febrero de 2026); vista previa con índice y estructura: apartados 5.3, 5.6.2, 5.6.4, 5.8, 6.3.1, 6.7.2 y 6.8.3. <https://assets.vde-verlag.de/iec-normen/preview-pdf/info_iec62680-1-2%7Bed8.0%7Den.pdf>
- STMicroelectronics. *USB Type-C and Power Delivery using STM32 MCUs and MPUs* (AN5225), nota de aplicación, revisión 7, junio de 2023. Apartados 4.1, 4.2, 5 y 6.1; tablas 5 a 8. <https://www.st.com/resource/en/application_note/an5225-usb-typec-power-delivery-using-stm32-mcus-and-mpus-stmicroelectronics.pdf>
- STMicroelectronics. *The basics of USB Type-C Power Delivery* (TN1536), nota técnica, revisión 1, julio de 2024. Apartados 1.1, 1.2 y 1.3.2. <https://www.st.com/resource/en/technical_note/tn1536-the-basics-of-usb-typec-power-delivery-stmicroelectronics.pdf>
- Texas Instruments. *USB PD Power Negotiations* (SLVA842), informe de aplicación, noviembre de 2016. Apartados 1, 2, 4 y 6; tablas 1, 2, 8 y 9. <https://ti.com/lit/pdf/slva842>
- Texas Instruments. *A Primer on USB Type-C and USB Power Delivery Applications and Requirements* (SLYY109B), marzo de 2022. <https://ti.com/lit/SLYY109>
- Texas Instruments. *TPS25741, TPS25741A USB Type-C and USB PD Source Controller* (SLVSDJ5D), hoja de datos, enero de 2018. Apartado 8.3.3. <https://ti.com/document-viewer/TPS25741A/datasheet/usb-power-delivery-bmc-transmission-cc1-cc2-vtx-slvsdg87724>
- S. Schnier, Y. Cui (Texas Instruments). «The architecture of a switched-capacitor charger with fast charging and high efficiency» (SLYT743). *Analog Design Journal*, segundo trimestre de 2018. <https://ti.com/lit/an/slyt743/slyt743.pdf>
- A. Kulkarni (Power Integrations). *How to Design Small USB-C PD and PPS Adapters*, 2022. <https://www.power.com/sites/default/files/documents/How_to_Design_Small_USB-C_PD_and_PPS_Adapters_A1221-13.pdf>
