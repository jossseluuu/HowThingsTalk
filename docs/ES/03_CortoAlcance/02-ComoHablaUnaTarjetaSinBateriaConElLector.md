---
title: "¿Cómo habla una tarjeta contactless con el lector si no tiene batería?"
section: "03_CortoAlcance"
language: "es"
status: "published"
order: 2
depth: "intermediate"
summary: "La tarjeta no emite nada por su cuenta. El lector crea un campo magnético a 13,56 MHz que induce corriente en la bobina de la tarjeta y la alimenta. Para responder, la tarjeta conecta y desconecta una carga en su bobina, y el lector nota esos cambios en su propio campo."
prerequisites:
  - "Qué es una frecuencia, una antena y un enlace (glosario)"
  - "Por qué más frecuencia llega menos lejos (artículo 00·01), recomendable"
translation: "../../EN/03_ShortRangeRadio/02-HowAContactlessCardTalksWithoutABattery.md"
---

# ¿Cómo habla una tarjeta contactless con el lector si no tiene batería?

## Pregunta y encuadre

Una tarjeta bancaria sin contacto, un abono de transporte o la tarjeta de acceso de una oficina no llevan batería. Son un chip y una bobina de cobre sellados en plástico. Aun así, al acercarlas a un lector, el chip arranca, recibe órdenes y contesta en una fracción de segundo. La pregunta es cómo. ¿De dónde saca la tarjeta la energía, y cómo envía datos si no tiene con qué emitir una señal de radio?

Este artículo explica la capa física de las tarjetas de proximidad de la norma ISO/IEC 14443, que es la base de los pagos sin contacto y de la mayoría de los usos de NFC. Cubre el acoplamiento magnético, la alimentación de la tarjeta, la forma en que el lector le envía datos y la modulación de carga con la que la tarjeta responde.

- **Profundidad:** intermedia. Hay cifras de frecuencia, campo y tiempo, y una sola fórmula que se explica paso a paso.
- **Conocimientos previos:** saber qué es una frecuencia y una antena (están en el [glosario](../../../guides/TaxonomyAndGlossary.md)). Ayuda haber leído [¿Por qué una señal de radio de más frecuencia llega menos lejos?](../00_Fundamentos/01-PorQueMasFrecuenciaLlegaMenosLejos.md).
- **Fuera de alcance:** la criptografía del pago (la norma EMV y sus claves), el protocolo que separa varias tarjetas a la vez (anticolisión), el formato de los mensajes NFC y las etiquetas de largo alcance de los almacenes, que funcionan de otra manera.

## Respuesta corta

La tarjeta no emite: el lector crea un campo magnético que la alimenta, y ella responde alterando cuánto de ese campo absorbe, como quien tira de una cuerda que el otro sostiene.

### Resumen de 60 segundos

El lector hace circular una corriente alterna de 13,56 MHz por una bobina plana. Esa corriente crea un campo magnético que cambia de sentido 13,56 millones de veces por segundo.

La tarjeta tiene otra bobina. Cuando entra en ese campo, el campo variable induce en ella una tensión, igual que en el secundario de un transformador. Un condensador hace que la bobina resuene justo a esa frecuencia, lo que multiplica la tensión. El chip la rectifica y con ella se alimenta.

Para enviar datos, el lector deja de emitir durante instantes muy breves (tipo A) o baja un poco su campo (tipo B). La tarjeta lee esos huecos como bits.

Para responder, la tarjeta conecta y desconecta una pequeña carga en su bobina. Con la carga conectada absorbe más energía del campo. Como las dos bobinas están acopladas, el lector nota ese tirón en la corriente de su propia bobina. La tarjeta lo hace a 847,5 kHz para que su señal, muy débil, quede separada en frecuencia de la del lector.

Todo depende del campo magnético cercano, que se debilita muy rápido con la distancia. Por eso funciona a pocos centímetros, y los pagos se diseñan para un máximo de 4 cm.

## Modelo mental

Imagina dos personas unidas por una cuerda tensa. Una de ellas, el lector, la agita sin parar con un ritmo fijo. La otra, la tarjeta, no tiene fuerzas propias: se limita a sujetar su extremo. Con el movimiento que le llega puede hacer girar una pequeña dinamo, y así obtiene energía.

Para mandar un mensaje, el lector deja de agitar un instante; la tarjeta nota la pausa. Para contestar, la tarjeta no agita nada. Simplemente aprieta o afloja la mano siguiendo un patrón. Cuando aprieta, la cuerda se vuelve más pesada de mover, y el lector lo siente en su brazo.

**Dónde se rompe la analogía.** Una cuerda transmite la fuerza entera de un extremo a otro. El acoplamiento magnético no: solo una parte pequeña del campo del lector atraviesa la bobina de la tarjeta, y esa parte cae en picado al alejarla. Además, el «tirón» de la tarjeta es minúsculo comparado con la agitación del lector. El lector no lo nota como un cambio de fuerza grande, sino como una señal débil a una frecuencia distinta, que tiene que separar con filtros.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

Una transacción sin contacto sigue siempre el mismo orden. El lector manda y la tarjeta solo contesta.

1. **El lector emite un campo continuo.** Una corriente de 13,56 MHz recorre su bobina. Esa frecuencia está en una banda reservada para usos industriales, científicos y médicos (ISM). Su tolerancia es de ±7 kHz.
2. **La tarjeta despierta.** Al entrar en el campo, su bobina recoge tensión. Cuando esa tensión rectificada alcanza el nivel necesario, el chip arranca. No hay botón ni interruptor: estar dentro del campo es estar encendida.
3. **El lector pregunta.** Modula la amplitud de su propio campo para enviar una orden. El campo nunca desaparece del todo durante más de un instante, porque es también la alimentación de la tarjeta.
4. **La tarjeta contesta.** Cuando el lector termina, la tarjeta modula su carga. El lector detecta esas variaciones en su bobina y las decodifica.
5. **Se repite.** El diálogo es por turnos (semidúplex). Durante todo el intercambio el lector mantiene el campo encendido.

Todo esto ocurre en el **campo cercano**. A 13,56 MHz la longitud de onda es de unos 22,1 m. La frontera del campo cercano está aproximadamente a λ/2π, unos 3,5 m. Las tarjetas trabajan a pocos centímetros, muy dentro de esa zona. Allí la energía no viaja como una onda que se aleja: se queda almacenada en el campo magnético alrededor de la bobina del lector. Por eso una bobina próxima puede tomar parte de esa energía y, al hacerlo, el lector lo nota.

### 2. Qué hace cada componente

**La bobina del lector.** Es una espira plana de cobre, a menudo del tamaño de la palma de la mano o menor. Su corriente crea el campo. La misma bobina sirve para alimentar, para enviar y para recibir.

**El circuito de sintonía del lector.** Unos condensadores ajustan la bobina para que resuene a 13,56 MHz y para que el amplificador le entregue la máxima corriente. Un filtro elimina los armónicos. El factor de calidad (Q) mide lo afilada que es la resonancia. Un Q alto da más campo, pero alarga las transiciones y deforma los pulsos. Un Q bajo es más robusto. NXP propone valores de partida de 20 a 30 según la velocidad que haya que soportar.

**La bobina de la tarjeta.** Son unas pocas vueltas de cobre que recorren el borde de la tarjeta. Por la ley de Faraday, el campo variable que la atraviesa induce una tensión en sus extremos. Esa tensión crece con la frecuencia, con la superficie de la bobina, con el número de vueltas y con la intensidad del campo.

**El condensador de resonancia.** Con la bobina forma un circuito resonante. Cerca de la resonancia, la tensión en el chip es varias veces mayor que sin él. La frecuencia propia de la tarjeta suele quedar algo por encima de 13,56 MHz. Por ejemplo, Texas Instruments recomienda unos 13,7 MHz para uno de sus chips de etiqueta.

**El rectificador y el regulador.** Convierten la tensión alterna en continua y la estabilizan para el chip. Un condensador interno guarda algo de carga, lo justo para atravesar las pausas breves del lector.

**El modulador de carga.** Es un interruptor que conecta una resistencia o un condensador en paralelo con la bobina. Cuando se cierra, la tarjeta absorbe más energía del campo, o desplaza su resonancia. Esa variación es la respuesta.

**El receptor del lector.** Mide la corriente o la tensión de su bobina y busca en ella las bandas laterales que produce la tarjeta. Las separa del portador, mucho más fuerte, con filtros.

### 3. Parámetros que importan

**La frecuencia: 13,56 MHz ±7 kHz.** Todos los derivados se obtienen dividiéndola. Si se llama fc a esta frecuencia:

| Magnitud | Relación | Valor |
|---|---|---|
| Subportadora de la respuesta | fc/16 | 847,5 kHz |
| Velocidad básica | fc/128 | 106 kbit/s (un bit dura unos 9,4 µs) |
| Otras velocidades ISO | fc/64, fc/32, fc/16 | 212, 424 y 848 kbit/s |

A 106 kbit/s cada bit dura 8 periodos de la subportadora. Los pagos EMV se quedan en 106 kbit/s, y eso permite antenas con un Q algo más alto.

**El campo: entre 1,5 y 7,5 A/m.** La norma ISO/IEC 14443-2 exige que la tarjeta funcione con un campo de al menos 1,5 A/m. También fija que el lector no supere 7,5 A/m. El margen entre ambos es un factor de 5. De ese factor sale el alcance.

**La caída con la distancia.** En el eje de una espira circular de radio r, el campo a una distancia x es proporcional a:

```text
H(x) ∝ r² / (r² + x²)^(3/2)
```

Cerca de la bobina (x mucho menor que r) el campo es casi constante. Lejos (x mucho mayor que r) cae como 1/x³: al doblar la distancia, el campo se divide por 8. Con x = r ya vale un 35 % del máximo; con x = 2r, un 9 %; con x = 3r, un 3 %. La tensión inducida en la tarjeta es proporcional al campo, así que la potencia que puede recoger cae todavía más deprisa.

**Un ejemplo con cifras.** Supón un lector que da 7,5 A/m a 2 mm de su superficie, el máximo permitido. La tarjeta funcionará mientras el campo no baje de 1,5 A/m, es decir, mientras no caiga a la quinta parte. Con la fórmula anterior, en el eje:

- una bobina de 4 cm de diámetro (r = 2 cm) llega a unos 2,8 cm;
- una de 10 cm de diámetro (r = 5 cm) llega a unos 6,9 cm.

Son las mismas cifras que da la guía de antenas de NXP para su lector PN5180: «casi 3 cm» y «casi 7 cm». La propia guía indica que el alcance óptimo se consigue con un radio parecido a la distancia buscada. Hacer la bobina más grande no ayuda siempre: también se diluye el campo cerca de ella.

**El volumen de trabajo de los pagos: de 0 a 4 cm.** Las pruebas EMV de nivel 1 miden, con tarjetas de referencia, que el lector entregue suficiente energía en todo ese volumen. Lo comprueban midiendo la tensión continua que obtiene cada tarjeta de referencia. Los mínimos rondan entre 3,2 y 4,6 V según la tarjeta y la distancia.

**La modulación del lector hacia la tarjeta.**

- **Tipo A:** el lector apaga el campo por completo durante pausas muy cortas (modulación ASK al 100 %). La posición de cada pausa dentro del bit codifica un 0 o un 1 (código Miller modificado). La tarjeta sobrevive a la pausa con la carga de su condensador.
- **Tipo B:** el lector baja el campo alrededor de un 10 % en lugar de apagarlo (ASK al 10 %, codificación NRZ). La tarjeta nunca se queda sin alimentación, pero distinguir la señal es más difícil. EMV acepta un índice de modulación del 10 al 14 %.
- **Tipo F (FeliCa):** también usa ASK de baja profundidad (agrupada con la del tipo B), pero con codificación Manchester.

**La respuesta de la tarjeta hacia el lector.**

- La tarjeta conmuta su carga a 847,5 kHz. Eso crea dos bandas laterales alrededor del portador, en 12,7125 MHz y 14,4075 MHz.
- **Tipo A a 106 kbit/s:** la subportadora se enciende y apaga (OOK) con codificación Manchester.
- **Tipo B, y tipo A a más velocidad:** la subportadora cambia de fase (BPSK) con codificación NRZ-L.
- **Tipo F:** no usa subportadora; modula la carga directamente con codificación Manchester.

La amplitud de esta respuesta es mucho menor que la de la modulación del lector. Una nota de Analog Devices advierte de que cuesta verla en un osciloscopio. La norma fija un mínimo de amplitud que depende del campo, y el lector debe detectar ese mínimo.

**La energía disponible.** Es escasa pero no nula. ST indica que algunas de sus etiquetas NFC pueden ceder unos 3 mA a componentes externos a partir del campo.

### 4. Diagrama o flujo

```text
 LECTOR (con alimentación)                         TARJETA (sin batería)
 ─────────────────────────                         ─────────────────────

 Amplificador 13,56 MHz                            Bobina + condensador
        │                                          (resuena cerca de 13,56 MHz)
        ▼                                                 │
 Bobina del lector ═══ campo magnético cercano ═══▶  tensión inducida
        ▲            (cae ~1/x³ lejos de la bobina)       │
        │                                                 ▼
        │                                          Rectificador + regulador
        │                                                 │
        │                                                 ▼
        │                                              Chip activo
        │                                                 │
 1) ORDEN: pausas (tipo A) o caída del 10 % (tipo B) ───▶ el chip decodifica
        │                                                 │
        │                                                 ▼
 2) RESPUESTA: la corriente de la bobina          Interruptor de carga
    del lector varía ◀──── acoplamiento ──────── conmuta a 847,5 kHz
        │
        ▼
 Filtro: separa las bandas laterales
 (13,56 MHz ± 847,5 kHz) del portador
        │
        ▼
 Bits de la tarjeta
```

## Límites, excepciones y casos reales

**La orientación cuenta.** La tarjeta recoge energía del campo que atraviesa su bobina. Si la colocas paralela al lector, recibe el máximo. Si la pones de canto, el flujo que la atraviesa es casi nulo. La guía de NXP muestra además zonas junto al borde de la antena del lector donde no se puede medir campo útil. Ahí una tarjeta no arranca aunque esté muy cerca.

**El metal desafina.** Una placa metálica cerca de cualquiera de las dos bobinas absorbe parte del campo y desplaza su resonancia. Una tarjeta pegada a la funda metálica de un móvil, o un lector montado sobre una superficie de metal, pueden perder casi todo el alcance. La guía de NXP sitúa el peor caso de carga metálica a unos 2 cm.

**Dos tarjetas a la vez.** Si acercas la cartera con dos tarjetas, las dos absorben energía y se desafinan entre sí. Además las dos contestan. El protocolo de anticolisión de la norma está pensado para separar varias tarjetas, pero en un pago lo normal es que la operación falle o que se pida presentar una sola.

**El exceso de campo también molesta.** Con la tarjeta pegada al lector el campo puede ser muy alto. El chip tiene que limitar su tensión para no dañarse, y la resonancia se deforma. Por eso la norma acota el máximo en 7,5 A/m.

**El móvil como tarjeta.** Un teléfono que emula una tarjeta tiene batería, pero su antena es pequeña y está rodeada de metal. Con modulación de carga pasiva su respuesta sería demasiado débil. Muchos móviles usan entonces modulación de carga activa: en vez de limitarse a absorber, emiten ráfagas propias a la misma frecuencia. Para el lector, el resultado se parece a la respuesta de una tarjeta normal.

**Las etiquetas de mayor alcance son otra familia.** Existen etiquetas de proximidad ampliada a 13,56 MHz (ISO/IEC 15693) que llegan a unos 20 cm a costa de velocidades mucho menores, entre 6 y 53 kbit/s según ST. Las etiquetas de los almacenes, en UHF, no usan acoplamiento magnético: trabajan en campo lejano y quedan fuera de este artículo.

## Consecuencias prácticas

- **Para quien la usa.** Hay que acercar la tarjeta casi hasta tocar el lector, y ponerla plana. No es una limitación de software: es la física de un campo que cae como 1/x³. Si un pago falla, sacar la tarjeta de una funda metálica o separarla de otras suele bastar.
- **Para la batería del móvil.** Leer una tarjeta o una etiqueta exige que el móvil genere el campo, y eso consume energía. Emular una tarjeta, en cambio, consume poco, porque el campo lo pone el lector.
- **Para quien diseña lectores.** El tamaño de la bobina se elige según la distancia que se quiere cubrir. El Q de la antena se elige según la velocidad que hay que soportar. La posición del metal cercano pesa tanto como la electrónica.
- **Para quien diseña tarjetas.** Todo el chip tiene que funcionar con la energía que se recoge a unos centímetros. Eso limita la potencia de cálculo disponible y obliga a tolerar las pausas del lector sin perder el estado.

## Preguntas frecuentes

### ¿La corta distancia es una medida de seguridad?

No es su propósito. Es una consecuencia de usar el campo cercano. Ayuda a que una tarjeta en el bolsillo no se active por accidente, pero no protege los datos. La seguridad de un pago la dan la criptografía de la tarjeta y del protocolo EMV, que quedan fuera de este artículo.

### ¿Es lo mismo NFC que RFID?

RFID es el nombre general de cualquier sistema que identifica objetos por radio, en muchas bandas y con mecanismos distintos. NFC es una familia concreta a 13,56 MHz. Recoge las tecnologías de proximidad (tipos A, B y F) y les añade modos propios, como el intercambio entre dos móviles. Una tarjeta bancaria sin contacto es a la vez una tarjeta ISO/IEC 14443 y algo que un móvil con NFC puede leer.

### ¿Por qué no se usa Bluetooth para pagar?

Bluetooth trabaja en campo lejano, a 2,4 GHz, y necesita una batería en cada extremo. Su alcance, de metros, obliga a demostrar de otra forma que el aparato está presente. La tarjeta contactless resuelve a la vez la energía y la proximidad con una sola bobina.

### Si la tarjeta absorbe energía, ¿el lector la «ve» aunque no hable?

Sí, en cierta medida. Una tarjeta cercana carga la bobina del lector y cambia su sintonía. Algunos lectores aprovechan ese efecto para ahorrar energía. Por ejemplo, el modo de detección de baja potencia de los lectores de NXP apaga el campo y lo enciende solo en pulsos cortos. En cada pulso mide si el campo ha cambiado respecto a un valor de referencia. Si el cambio supera un umbral, hay algo cerca y el lector empieza a preguntar. Para leer datos, sin embargo, la tarjeta tiene que modular su carga.

## Fuentes

- ISO/IEC 14443-2:2016. *Cards and security devices for personal identification — Contactless proximity objects — Part 2: Radio frequency power and signal interface*. Vista previa con el índice: <https://webstore.ansi.org/preview-pages/ISO/preview_ISO+IEC+14443-2-2016.pdf>
- Rohde & Schwarz. *Measurements on RFID Components according to ISO/IEC 14443* (nota de aplicación 1MA113). Frecuencia, campo mínimo y máximo, modulaciones, subportadora y velocidades. <https://scdn.rohde-schwarz.com/ur/pws/dl_downloads/dl_application/application_notes/1ma113/1MA113_3e_meas_on_RFID_components.pdf>
- NXP Semiconductors. *AN11740 – PN5180 Antenna design*, rev. 1.0, apartados 3.1, 4.2 y 4.6. Acoplamiento, factor de calidad, alcances de 3 y 7 cm, zonas sin campo y carga metálica. <https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/nfc/1564/1/PN5180%20Antenna%20design%20guide.pdf>
- STMicroelectronics. *TN1216 – ST25 NFC guide*, rev. 2. Acoplamiento inductivo, modulación de carga, tipos NFC, distancias y modos. <https://www.st.com/resource/ja/technical_note/dm00190233-st25-nfc-guide-stmicroelectronics.pdf>
- Analog Devices. *Secure Microcontrollers NFC Overview*. Campo cercano y frontera en λ/2π, alimentación de la tarjeta, ASK y modulación de carga. <https://www.analog.com/en/app-notes/secure-microcontrollers-nfc-overview.html>
- Analog Devices. *MAX32560 Contactless PCD Application Note — EMV 3.0 Level 1 Analog*. Volumen de 0 a 4 cm, tensiones de las tarjetas de referencia e índice de modulación del tipo B. <https://www.analog.com/en/resources/app-notes/max32560-contactless-pcd-application-noteemv-30-level-1-analog.html>
- NXP Semiconductors. *AN11785 – PN7462AU LPCD and Standby mode*, rev. 1.0. Detección de tarjetas por el desafinado de la antena del lector. <https://www.nxp.jp/docs/en/application-note/AN11785.pdf>
- Texas Instruments. *RF430FRL15xH NFC and ISO/IEC 15693 Sensor Transponder Practical Antenna Design* (SLOA217A). Resonancia de la etiqueta, factor de calidad y distancias medidas. <https://ti.com/lit/pdf/sloa217>
