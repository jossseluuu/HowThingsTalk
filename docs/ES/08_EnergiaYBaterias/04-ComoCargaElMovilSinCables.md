---
title: "¿Cómo carga el cargador inalámbrico el móvil sin ningún contacto eléctrico?"
section: "08_EnergiaYBaterias"
language: "es"
status: "published"
order: 4
depth: "intermediate"
summary: "Un cargador inalámbrico Qi es medio transformador: una bobina en la base crea un campo magnético que cambia unas cien mil veces por segundo, y ese campo induce corriente en otra bobina dentro del móvil. Las dos bobinas forman circuitos resonantes para que pase más energía con un acoplamiento débil. El móvil manda: cada pocos cientos de milisegundos envía un mensaje, modulando su propio consumo, que pide más o menos potencia. Y la base compara lo que emite con lo que el móvil dice recibir para detectar metales que se calentarían."
prerequisites:
  - "Corriente, tensión, potencia y la ley de Ohm (P = V · I, V = I · R)"
  - "Por qué la carga rápida se frena al final (artículo 02 de esta sección)"
translation: "../../EN/08_PowerAndBatteries/04-HowAWirelessChargerPowersAPhone.md"
---

# ¿Cómo carga el cargador inalámbrico el móvil sin ningún contacto eléctrico?

## Pregunta y encuadre

Dejas el móvil sobre una base y empieza a cargar. No hay conector ni contactos metálicos: entre la base y la batería hay plástico, vidrio y a veces una funda. Aun así pasan varios vatios. Y si dejas una moneda en lugar del móvil, la base no la calienta. La pregunta de este artículo es concreta: ¿cómo pasa la energía sin contacto, y cómo sabe la base cuánta dar y a quién?

El recorrido va de la física de la inducción a los mensajes que el móvil envía a la base. Las cifras salen de la especificación Qi del Wireless Power Consortium (WPC), en su versión 1.3 pública, y de hojas de datos y notas de aplicación de Texas Instruments para un receptor y un transmisor Qi. De la versión 2 de Qi solo se describe lo que publica el propio WPC: los perfiles nuevos y sus fechas. Quedan fuera la carga inalámbrica de coches eléctricos, la carga a distancia por radiofrecuencia y los detalles de autenticación. Tampoco se comparan cargadores ni se recomienda ninguno.

Profundidad intermedia. Basta con saber qué son la tensión, la corriente y la potencia. Lo que pasa después, dentro de la batería, es el perfil de carga del [artículo 02](02-PorQueLaCargaRapidaSeFrenaAlFinal.md).

## Respuesta corta

La base y el móvil forman un transformador partido en dos: la base crea un campo magnético alterno, el móvil lo convierte en corriente y le dice a la base, mensaje a mensaje, si quiere más o menos.

### Resumen de 60 segundos

Una corriente que cambia en una bobina crea un campo magnético que cambia. Si otra bobina está dentro de ese campo, aparece en ella una tensión. Es la inducción, el mismo principio de un transformador. La diferencia es que aquí las dos bobinas están separadas por milímetros de plástico y vidrio. Solo una parte del campo de la base atraviesa la bobina del móvil.

Para compensar ese acoplamiento débil, cada bobina va con un condensador y forma un circuito resonante. En Qi la base trabaja normalmente entre 87 y 205 kHz. El circuito del móvil está sintonizado a 100 kHz.

La base no decide la potencia. El móvil mide la tensión que recibe y envía mensajes de control unas cuatro veces por segundo. Para hablar, conecta y desconecta una pequeña carga junto a su bobina. La base ve esos cambios en su propia corriente y los descodifica a 2 kbit/s. Si el mensaje pide menos potencia, la base se aleja de la resonancia subiendo su frecuencia. Si pide más, se acerca.

Antes de dar potencia, la base envía pulsos cortos y espera respuesta. Una moneda no responde, así que no hay carga. Durante la carga, el móvil informa de cuánta potencia recibe. Si la base emite bastante más, unos 500 mW de diferencia, supone que hay un metal absorbiendo energía y corta.

## Modelo mental

Piensa en empujar a un niño en un columpio. Si empujas al ritmo natural del columpio, cada empujón suma y con poca fuerza consigues mucha amplitud. Si empujas más deprisa que ese ritmo, los empujones llegan a destiempo y el columpio apenas se mueve. Cambiando el ritmo controlas cuánta energía pasa.

Así funcionan las dos bobinas resonantes. El circuito del móvil tiene su «ritmo natural» en 100 kHz. La base empuja con un campo magnético a una frecuencia algo mayor. Cuanto más se acerca a la resonancia, más energía pasa. Cuanto más se aleja, menos.

La analogía se rompe en dos puntos. Primero, el columpio no habla. En Qi, el receptor manda: dice en todo momento cuánta energía quiere, y la base obedece. Segundo, el columpio solo responde a quien empuja. El campo magnético, en cambio, calienta cualquier metal que encuentre, aunque no tenga bobina ni circuito. Por eso la base tiene que comprobar continuamente que la energía llega a donde debe.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

La especificación Qi divide la conexión en fases (Qi v1.2.3, partes 1 y 2, apartado 5.1.1; Qi v1.3, *Introduction*, apartado 5):

1. **Selección.** La base vigila su superficie con poco consumo. El transmisor de Texas Instruments bq500511A anuncia menos de 30 mW en espera.
2. **Ping.** La base activa su bobina con un pulso de potencia, el *ping digital*, que basta para encender la electrónica del receptor. La especificación le da una ventana de 65 a 70 ms para responder (Qi v1.2.3, apartado 5.1.2.2 y tabla 8). Si nada responde, la base vuelve a esperar.
3. **Identificación y configuración.** El receptor responde con paquetes: cuánta señal le llega, quién es, qué versión habla y qué potencia máxima necesita.
4. **Negociación.** Solo en el perfil extendido (EPP). Receptor y transmisor acuerdan una potencia garantizada y calibran la detección de metales.
5. **Transferencia de potencia.** El receptor envía mensajes de error de control y de potencia recibida. La base ajusta su salida. La carga sigue hasta que el receptor envía un paquete de fin de transferencia, por ejemplo con el código «carga completa». Si la base deja de recibir mensajes de error de control durante un máximo de 1,8 s, debe cortar la potencia (apartado 5.1.2.6 y tabla 14).

### 2. Qué hace cada componente

**La bobina de la base y su condensador.** La base alimenta una bobina plana a través de un condensador en serie. El conjunto forma un circuito resonante. En el bq500511A el condensador son cuatro de 100 nF en paralelo, y la entrada es un USB fijo de 5 V (hoja de datos SLUSCN3A, apartados 8.2.2.1 y 8.2.2.7). Un puente de transistores convierte esos 5 V continuos en una tensión alterna.

**El acoplamiento.** En un transformador convencional casi todo el campo de una bobina atraviesa la otra: el coeficiente de acoplamiento se acerca a 1. En Qi suele ser de 0,5 o menos (Qi v1.3, *Introduction*, apartado 4.4). Las bobinas de referencia miden unos 50 mm de diámetro en la base y 40 mm en el móvil. Un desalineamiento de unos pocos milímetros no debería ser un problema (apartado 4.3). La bobina del móvil no puede quedar a más de 2,5 mm de su superficie exterior (Qi v1.3, *Mechanical, Thermal, and User Interface*, apartado 2). Una lámina de ferrita detrás de cada bobina guía el campo y mejora el acoplamiento.

**La resonancia del receptor.** El móvil pone un condensador en serie con su bobina, sintonizado a 100 kHz, y otro en paralelo que crea una segunda resonancia hacia 1 MHz. La bobina debe tener un factor de calidad Q mayor que 77 (hoja de datos del bq51013A, SLUSAY6B, apartado de selección de condensadores resonantes). Un Q alto significa pocas pérdidas en la propia bobina.

**El control por frecuencia.** La base trabaja por encima de la resonancia. Ahí, una frecuencia más baja acerca el circuito a su resonancia, la impedancia baja y pasa más corriente. Una frecuencia más alta hace lo contrario. La especificación lo resume: menos frecuencia, más potencia (Qi v1.3, *Introduction*, apartado 4.2). El bq500511A regula moviéndose entre 110 y 205 kHz con un ciclo de trabajo del 50 %. Solo cuando llega a 205 kHz y aún sobra potencia empieza a recortar el ciclo de trabajo (SLUSCN3A, apartado 7.4.1).

**El rectificador y el regulador del móvil.** La tensión alterna de la bobina del móvil pasa por un rectificador síncrono, que la convierte en continua (VRECT). Después, un regulador lineal la baja a 5 V para el cargador de la batería. En el receptor bq51013A, la salida es de 5 V con hasta 1,5 A recomendados, y la eficiencia máxima de alterna a continua es del 93 % (SLUSAY6B).

**El canal de vuelta: del móvil a la base.** El móvil no tiene transmisor de radio para esto. Usa la propia potencia. Conecta y desconecta, al ritmo de los bits, una resistencia de 12 a 24 Ω o un condensador de unos 22 nF junto a su bobina (SLUSAY6B, apartado del modulador de comunicaciones). Cada conexión cambia lo que la base «ve» al otro lado del campo. La base lo nota como un cambio en la corriente o la tensión de su bobina. La especificación exige que el cambio sea de al menos 15 mA o 200 mV con un transmisor de referencia bien alineado (Qi v1.3, *Communications Physical Layer*, apartado 2.1). Es modulación de amplitud por variación de carga.

**El canal de ida: de la base al móvil.** En el perfil extendido, la base también puede hablar. Lo hace alternando su frecuencia de trabajo entre dos valores cercanos, una modulación por desplazamiento de frecuencia (FSK). Cada bit dura 512 ciclos de la señal de potencia (apartado 3.2).

**El controlador de la base.** Recibe los paquetes, calcula la nueva corriente de su bobina y ajusta la frecuencia. También vigila la diferencia entre la potencia que emite y la que el móvil dice recibir.

### 3. Parámetros que importan

| Parámetro | Valor | Fuente |
|---|---|---|
| Frecuencia de trabajo (perfiles 1.x) | típicamente 87–205 kHz | Qi v1.3, *Introduction*, 4.2 |
| Frecuencia en un transmisor real | 110–205 kHz, regulada por frecuencia | TI bq500511A, 7.4.1 |
| Frecuencia del perfil magnético (Qi 2.0) | 360 kHz | WPC, historia de las especificaciones |
| Resonancia del receptor | 100 kHz (serie) y ~1 MHz (paralelo); Q > 77 | TI bq51013A |
| Acoplamiento | 0,5 o menos (≈1 en un transformador) | Qi v1.3, *Introduction*, 4.4 |
| Potencia por perfil | BPP hasta 5 W · EPP hasta 15 W · Qi 2.2 hasta 25 W | Qi v1.3, *Introduction*, 4.1; WPC |
| Velocidad del móvil a la base | 2 kbit/s (reloj de 2 kHz ±4 %) | Qi v1.3, *Comms Physical Layer*, 2.2 |
| Formato de byte | 11 bits: inicio, 8 de datos, paridad impar, parada | ídem, 2.3 |
| Preámbulo | de 11 a 25 bits a «1» | ídem, 2.4 |
| Profundidad mínima de la modulación | ≥ 15 mA o ≥ 200 mV en la bobina de la base | ídem, 2.1 |
| Base al móvil (FSK) | 512 ciclos de potencia por bit | ídem, 3.2 |
| Mensajes de error de control | cada 250 ms; cada 32 ms en cambios bruscos | TI bq51013A |
| Silencio máximo antes de cortar | 1,8 s sin errores de control | Qi v1.2.3, tabla 14 |
| Informe de potencia recibida | como máximo cada 2 s por encima de 5 W | Qi v1.2.3, 5.1.3.6.1 |
| Umbral de detección de metales | ≈ 500 mW de potencia perdida | Qi v1.3, *FOD*, 5.1 |
| Calentamiento máximo en el ensayo térmico | 12 °C sobre el ambiente (recomendado 5 °C en la superficie) | Qi v1.3, *Mech. Thermal*, 4 |

Dos cuentas para dar escala. Son de este artículo, hechas con esas cifras. Un byte del móvil a la base son 11 bits de 0,5 ms: 5,5 ms. Un bit de la base al móvil, con la base trabajando a 128 kHz, son 512 ciclos de 7,8 µs: 4 ms, unos 250 bit/s. El canal de vuelta es lento, pero solo transporta mensajes de pocos bytes.

**El bucle de control.** Cada mensaje de error de control lleva un número con signo, c, entre −128 y +127 (Qi v1.2.3, apartado 5.2.3.3). Si es positivo, el receptor pide más corriente en la bobina de la base. Si es negativo, menos (Qi v1.3, *Power Delivery*, apartado 10). La base calcula su nueva corriente objetivo con una regla proporcional: la corriente anterior multiplicada por (1 + c/128) (apartado 5.2). Un c de 64 pide un 50 % más; uno de −32, un 25 % menos. Después la base llega a ese objetivo con un regulador PID cuyas constantes están en los diseños de referencia, no en ese documento.

**Qué tensión busca el móvil.** El receptor bq51013A no pide siempre lo mismo. Con poco consumo busca 7 V a la salida del rectificador. Por encima del 40 % de su corriente máxima busca 5,1 V (SLUSAY6B, figura 30). La cuenta de pérdidas lo explica en parte. El regulador lineal pierde (VRECT − 5 V) × I. Con 1 A, eso son 2 W a 7 V y 0,1 W a 5,1 V. Con poco consumo, esos 7 V dejan margen si la carga sube de golpe. Esta última lectura es del autor, no está escrita en la hoja de datos.

### 4. Diagrama o flujo

Las piezas y el sentido de la energía y de los mensajes:

```text
        BASE (transmisor)                          MÓVIL (receptor)
  5 V ─► puente ─► C serie ─► bobina      ≈≈≈≈≈►  bobina ─► C serie ─► rectificador ─► regulador ─► cargador ─► batería
                     110–205 kHz          campo         (resonante a 100 kHz)   VRECT     5 V      (artículo 02)
                                         magnético
            ▲                                                                       │
            │  la base ve cambios de ≥15 mA o ≥200 mV                               │
            └────────────── el móvil conmuta una R o una C junto a su bobina ◄─────┘
                             (paquetes a 2 kbit/s)
```

El bucle de control durante la carga (el tiempo corre hacia abajo):

```text
 BASE                                                   MÓVIL
  │  emite a f = 150 kHz                                   │
  │ ─────────────── potencia ────────────────────────────► │  mide VRECT = 6,0 V; objetivo 7,0 V
  │                                                        │
  │ ◄────────── error de control: c = +20 ──────────────── │  (pide más)
  │  objetivo de corriente × (1 + 20/128)                  │
  │  baja f hacia la resonancia                            │
  │ ─────────────── más potencia ────────────────────────► │  VRECT sube hacia 7,0 V
  │                                                        │
  │ ◄────────── potencia recibida: 2,9 W ───────────────── │
  │  emite 3,1 W → pérdida 0,2 W < 0,5 W → sigue           │
  │                                                        │
  │ ◄────────── fin de transferencia: carga completa ───── │
  │  apaga la bobina, vuelve a esperar                     │
```

La frecuencia, las tensiones, el valor de c y las potencias de este segundo diagrama son un ejemplo inventado para ilustrar el orden de los mensajes. No corresponden a un aparato concreto.

## Límites, excepciones y casos reales

**Los metales en medio.** Un metal dentro de un campo magnético alterno se calienta por inducción: se forman en él corrientes que disipan energía. La especificación pone a prueba la base con cuatro objetos de referencia: un disco de acero de 15 mm, un anillo de aluminio, una lámina de aluminio de 0,1 mm y un disco de aluminio de 22 mm. Ninguno puede pasar de 60 °C, salvo la lámina, que puede llegar a 80 °C (Qi v1.3, *Foreign Object Detection*, tabla 4).

**Cómo se detectan.** Hay dos métodos. Durante la carga, la base calcula la diferencia entre la potencia que emite y la que el móvil dice recibir. Si supera unos 500 mW, debe actuar (apartado 5.1). La estimación tiene márgenes: la potencia recibida puede tener un error de 350 mW hasta 5 W, de 500 mW entre 5 y 10 W y de 750 mW por encima (tabla 6). En el bq500511A el umbral por defecto es de 400 mW y se puede ajustar entre 0 y 1000 mW (SLUSCN3A, apartado 7.3.4). Antes de la carga, en el perfil extendido, la base puede medir el factor de calidad y la frecuencia de resonancia de su bobina a 100 kHz. Un metal ajeno baja el Q por debajo del valor de referencia que declara el móvil (apartado 4.1).

**Un objeto pequeño puede escapar.** La detección por pérdida de potencia compara dos estimaciones con errores de cientos de milivatios. A 15 W, un error de solo 10 mW en la calibración puede mover el umbral efectivo 100 mW (FOD, tabla 8). Por eso existe la calibración del perfil extendido y, desde Qi 2.2, una comprobación adicional del Q con el móvil ya colocado (WPC, historia de las especificaciones).

**La alineación.** Con el móvil descentrado baja el acoplamiento. Para dar la misma potencia, la base tiene que acercarse a la resonancia y mover más corriente por su bobina, con más pérdidas. La hoja de datos del bq51013A recomienda repetir sus cálculos de diseño con varios desalineamientos por esa razón. Qi 2.0 (abril de 2023) introdujo el perfil magnético (MPP), con imanes que fijan y alinean el móvil, y Qi 2.1 (septiembre de 2024) añadió bases que se alinean solas (WPC).

**El calor sale de los dos lados.** La energía que no llega a la batería se convierte en calor en las bobinas, en los transistores de la base, en el rectificador y en el regulador del móvil. TI anuncia diseños de transmisor de más del 75 % de eficiencia con su bq500511A, pero la página no aclara entre qué dos puntos se mide. Esa cifra y el 93 % del receptor no se pueden multiplicar para obtener una eficiencia de enchufe a batería: no verificado. Además, el cargador de la batería frena la corriente con calor, igual que con cable (véase el [artículo 02](02-PorQueLaCargaRapidaSeFrenaAlFinal.md)).

**No todo es compatible con todo.** La versión 2.0 no exige compatibilidad completa con las 1.x. También limitó la comunicación del receptor a la modulación con resistencia, y Qi 2.2 volvió a admitir la de condensador (WPC, historia de las especificaciones). Un móvil EPP sobre una base BPP debe negociar una potencia garantizada menor y seguir funcionando con ella (Qi v1.3, *Power Delivery*, apartado 7).

## Consecuencias prácticas

**Para quien usa el móvil.** La base no «empuja» potencia: el móvil la pide y puede pedir poca. Que cargue despacio con el móvil caliente, lleno o mal centrado es el sistema funcionando como está diseñado. Una moneda o una llave entre la base y el móvil son justo lo que la detección de metales intenta evitar. Una tarjeta con chip o una funda con metal pueden también absorber energía o cortar la carga.

**Por qué calienta más que con cable.** Con cable, la energía pasa por cobre casi sin pérdidas hasta el cargador interno. Sin cable hay dos etapas más: la conversión a campo magnético y la vuelta a corriente continua. Las pérdidas de esas etapas aparecen como calor justo pegado a la batería.

**Para quien diseña el aparato.** La bobina del receptor tiene que estar cerca de la superficie, a 2,5 mm como máximo, y con ferrita detrás. Cualquier metal cercano en el propio móvil afecta al Q y al acoplamiento. Además, el receptor no solo recibe energía: tiene que medir bien la potencia que recibe, porque la seguridad de la base depende de ese dato.

## Preguntas frecuentes

### ¿Es lo mismo que un transformador?

El principio es el mismo: inducción entre dos bobinas. La diferencia es el acoplamiento. En un transformador las bobinas comparten un núcleo y casi todo el campo pasa de una a otra. En Qi hay aire, plástico y vidrio, y el acoplamiento es de 0,5 o menos. Por eso hacen falta circuitos resonantes y un bucle de control.

### ¿Quién decide la potencia, la base o el móvil?

El móvil. La base ofrece un techo según su perfil. Dentro de ese techo, el móvil envía errores de control que suben o bajan la potencia. Si el móvil deja de hablar más de 1,8 s, la base corta.

### ¿La carga inalámbrica usa USB Power Delivery?

No entre la base y el móvil. Ahí la conversación va por el propio campo magnético. USB PD puede intervenir antes, entre el adaptador de pared y la base, si la base se alimenta por USB-C (véase el [artículo 03](03-ComoAcuerdanElCargadorYElMovilLaTension.md)). Qi 2.2 añadió modos de potencia para adaptadores USB-C (WPC, historia de las especificaciones).

### ¿Es lo mismo que el NFC de una tarjeta contactless?

Comparten la idea de inducción y de hablar variando la carga. Pero NFC trabaja a 13,56 MHz y transporta sobre todo datos, con la energía justa para un chip. Qi trabaja por debajo de 205 kHz, o a 360 kHz en el perfil magnético, y su objetivo es mover vatios. El mecanismo de la tarjeta está en el artículo [¿Cómo habla una tarjeta contactless con el lector si no tiene batería?](../03_CortoAlcance/02-ComoHablaUnaTarjetaSinBateriaConElLector.md).

## Fuentes

- Wireless Power Consortium. *Qi Specification, Introduction*, versión 1.3, enero de 2021. Apartados 3.1, 4.1 a 4.5 y 5. <https://www.wirelesspowerconsortium.com/media/cd4ljryt/qi-v13-introduction.pdf>
- Wireless Power Consortium. *Qi Specification, Communications Physical Layer*, versión 1.3, enero de 2021. Apartados 2.1 a 2.4 y 3.1 a 3.3. <https://www.wirelesspowerconsortium.com/media/mxdjdezs/qi-v13-comms-physical.pdf>
- Wireless Power Consortium. *Qi Specification, Power Delivery*, versión 1.3, enero de 2021. Apartados 1, 5.2, 7, 10 y 12. <https://www.wirelesspowerconsortium.com/media/o3wi4bug/qi-v13-power-delivery.pdf>
- Wireless Power Consortium. *Qi Specification, Foreign Object Detection*, versión 1.3, enero de 2021. Apartados 4.1, 5.1 y 5.2; tablas 4, 6 y 8. <https://www.wirelesspowerconsortium.com/media/klfjiwfh/qi-v13-fod.pdf>
- Wireless Power Consortium. *Qi Specification, Mechanical, Thermal, and User Interface*, versión 1.3, enero de 2021. Apartados 2 y 4. <https://www.wirelesspowerconsortium.com/media/mulpwedm/qi-v13-mech-therm.pdf>
- Wireless Power Consortium. *The Qi Wireless Power Transfer System, Power Class 0 Specification, Parts 1 and 2*, versión 1.2.3, febrero de 2017. Apartados 1.3, 3.1.1, 5.1.1, 5.1.2, 5.1.3.6 y 5.2.3.3; tablas 8 y 14. Copia alojada por la Milwaukee School of Engineering: <https://faculty-web.msoe.edu/johnsontimoj/EE4980/files4980/Qi-PC0-part1&2-v1.2.3a.pdf>
- Wireless Power Consortium. *History of the Qi Specifications* (base de conocimiento): versiones 1.0 a 2.3, con fechas y novedades. <https://www.wirelesspowerconsortium.com/knowledge-base/specifications/history-of-the-qi-specifications/>
- Texas Instruments. *bq51013A, bq51014 Integrated Wireless Power Supply Receiver, Qi (WPC) Compliant* (SLUSAY6B), hoja de datos, marzo de 2012, revisada en octubre de 2013. <https://www.ti.com/lit/pdf/slusay6>
- Texas Instruments. *bq500511A Low Cost 5-V Wireless Power Transmitter Controller for WPC v1.2 A11 Transmitters* (SLUSCN3A), hoja de datos, agosto de 2016. Apartados 7.3.4, 7.4.1, 7.4.2, 8.2.2.1 y 8.2.2.7. <https://www.ti.com/lit/gpn/bq500511a>
