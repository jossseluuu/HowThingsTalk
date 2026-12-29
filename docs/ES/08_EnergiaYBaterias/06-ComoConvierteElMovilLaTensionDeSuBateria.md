---
title: "¿Cómo convierte el móvil la tensión de su batería en la que necesita cada chip?"
section: "08_EnergiaYBaterias"
language: "es"
status: "published"
order: 6
depth: "intermediate"
summary: "La batería da entre unos 4,2 V y 3,2 V según su carga, pero el procesador quiere menos de 1 V y otros chips piden 1,8 V o 3,3 V. Un chip de gestión de energía con muchos reguladores fabrica cada tensión. Los conversores conmutados abren y cierran un interruptor millones de veces por segundo y alisan el resultado con una bobina y un condensador, así que apenas pierden energía. Los reguladores lineales, más simples y silenciosos, queman la diferencia en calor. Bajar la tensión del procesador cuando trabaja poco ahorra energía con el cuadrado de esa tensión."
prerequisites:
  - "Corriente, tensión, potencia y la ley de Ohm (P = V · I, V = I · R)"
  - "Cómo estima el móvil su porcentaje de batería (artículo 01 de esta sección)"
translation: "../../EN/08_PowerAndBatteries/06-HowAPhoneConvertsItsBatteryVoltage.md"
---

# ¿Cómo convierte el móvil la tensión de su batería en la que necesita cada chip?

## Pregunta y encuadre

La batería de un móvil no da una tensión fija. Llena ronda los 4,2 V y baja a medida que se vacía. Mientras tanto, el núcleo del procesador funciona con menos de 1 V, la memoria y los sensores con otros valores, y cada uno exige una tensión estable al milivoltio. La pregunta de este artículo es concreta: ¿cómo saca el móvil de una sola batería, cuya tensión cambia, todas esas tensiones distintas y estables, y por qué no se pierde por el camino buena parte de la energía?

El recorrido va de la batería a los chips. Pasa por el chip de gestión de energía (PMIC), por los dos tipos de regulador que lleva dentro y por el ajuste dinámico de la tensión del procesador. Las cifras salen de notas de aplicación y hojas de datos de Texas Instruments y de la documentación del núcleo de Linux. Quedan fuera la carga de la batería, que cubren los artículos [02](02-PorQueLaCargaRapidaSeFrenaAlFinal.md) y [03](03-ComoAcuerdanElCargadorYElMovilLaTension.md), el diseño detallado de un conversor y la pantalla, que tiene sus propias fuentes de alta tensión. No se comparan chips ni modelos de móvil.

La profundidad es intermedia. Basta con saber que la potencia es tensión por corriente y que una resistencia disipa I² · R. El [artículo 01](01-ComoSabeElMovilCuantaBateriaLeQueda.md) explica por qué la tensión de la batería cae con la carga y con el consumo.

## Respuesta corta

Un chip de gestión de energía fabrica cada tensión con su propio regulador: los conmutados trocean la tensión de la batería a millones de veces por segundo y la alisan con una bobina, casi sin perder energía, y los lineales, más limpios pero menos eficientes, se reservan para los circuitos que necesitan una alimentación sin rizado.

### Resumen de 60 segundos

1. **La batería no sirve tal cual.** Su tensión va de unos 4,2 V llena a unos 3,2 V cuando el indicador de carga la da por vacía. Ningún chip digital moderno funciona directamente en ese rango tan amplio.
2. **Un PMIC con muchas salidas.** El móvil lleva uno o varios chips de gestión de energía. Cada uno contiene muchos reguladores, uno por cada tensión o grupo de chips.
3. **El regulador conmutado (*buck*).** Un interruptor conecta y desconecta la batería millones de veces por segundo. Una bobina y un condensador promedian esos pulsos. Si el interruptor está cerrado una quinta parte del tiempo, sale aproximadamente una quinta parte de la tensión. Como un interruptor ideal no disipa energía, la eficiencia puede pasar del 90 %.
4. **El regulador lineal (LDO).** Es una resistencia variable que «se come» la diferencia de tensión. La corriente que entra es la misma que sale, así que su eficiencia es como mucho la tensión de salida dividida entre la de entrada. A cambio, no mete rizado. Se usa en circuitos sensibles al ruido o de poco consumo.
5. **Tensión a la medida.** El procesador pide al PMIC menos tensión cuando baja de frecuencia. La potencia de conmutación de un chip CMOS crece con el cuadrado de la tensión, así que el ahorro es grande.

## Modelo mental

Imagina que tienes que llenar un vaso a un ritmo exacto con un grifo que siempre sale a chorro. Una forma es estrangular la manguera con una pinza: sale menos agua, pero la presión que sobra se pierde en la pinza. Otra es abrir y cerrar el grifo muy deprisa sobre un embudo. El embudo acumula el agua y la deja caer a un ritmo uniforme. Abriendo el grifo más o menos tiempo de cada segundo, eliges el caudal medio sin desperdiciar presión.

La pinza es el regulador lineal. El grifo intermitente con embudo es el regulador conmutado. El embudo es la bobina con el condensador.

La analogía se rompe en dos puntos. Primero, en el circuito lo que se conserva es la energía, no la cantidad de agua. Un conversor conmutado que baja la tensión entrega a su salida **más corriente** de la que toma de la batería; un embudo no puede sacar más agua de la que entra. Segundo, la bobina no es un depósito pasivo. Se opone a cualquier cambio brusco de corriente, y es esa inercia la que mantiene la corriente circulando cuando el interruptor se abre.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

La energía recorre siempre el mismo camino:

1. **La batería** entrega su tensión, que varía con la carga, la temperatura y el consumo del momento.
2. **El PMIC** recibe esa tensión. Dentro hay varios conversores conmutados y varios reguladores lineales. La documentación del núcleo de Linux define el PMIC justo así: un circuito integrado que contiene numerosos reguladores y a menudo otros subsistemas.
3. **Cada regulador** alimenta un dominio de alimentación: un grupo de circuitos que comparten tensión. Algunos reguladores alimentan a otros. Es habitual que un lineal cuelgue de la salida de un conmutado.
4. **El sistema operativo** enciende, apaga y ajusta esos reguladores según lo que esté en uso. Linux lo hace a través de su marco de reguladores, que existe, según su propia documentación, para controlar la salida de los reguladores de forma dinámica, ahorrar energía y alargar la batería.

### 2. Qué hace cada componente

**El conversor reductor (*buck*).** Tiene cuatro piezas: un interruptor alto, un interruptor bajo, una bobina y un condensador de salida. Los interruptores son transistores MOSFET integrados en el chip. Cada ciclo tiene dos fases (Texas Instruments, SLVA057, apartado 2.1):

- **Interruptor alto cerrado.** La batería empuja corriente por la bobina hacia la salida. La bobina tiene en sus extremos la tensión de entrada menos la de salida, y su corriente sube en rampa.
- **Interruptor alto abierto.** La bobina no deja que su corriente se corte de golpe. La corriente sigue fluyendo, ahora a través del interruptor bajo desde tierra. La bobina tiene en sus extremos menos la tensión de salida, y su corriente baja en rampa.

En régimen estable, lo que sube la corriente en una fase tiene que bajar en la otra. La nota de Texas Instruments lo llama equilibrio voltio-segundo de la bobina y lo califica de necesidad física. De ese equilibrio sale la relación ideal:

```text
Vsalida = D · Ventrada
D = fracción del ciclo con el interruptor alto cerrado (ciclo de trabajo)
```

Con pérdidas, el ciclo de trabajo real es algo mayor. La nota SLVA477 lo estima dividiendo entre la eficiencia: D = Vsalida / (Ventrada · η).

El condensador de salida absorbe el vaivén de la corriente de la bobina. Lo que queda es un pequeño rizado de tensión a la frecuencia de conmutación.

En los primeros conversores, la fase de interruptor abierto pasaba por un diodo. Los conversores *síncronos* lo sustituyen por un segundo transistor, cuya caída de tensión es menor que la de un diodo. Eso sube la eficiencia. Hace falta un breve tiempo muerto entre las dos conmutaciones: si los dos transistores conducen a la vez, cortocircuitan la entrada a tierra (SLVA057, apartado 4.1).

**Por qué apenas pierde energía.** Un interruptor ideal no disipa nada. Cerrado, tiene corriente pero ninguna tensión. Abierto, tiene tensión pero ninguna corriente. Una bobina y un condensador ideales almacenan energía y la devuelven, sin quemarla. Las pérdidas reales vienen de las imperfecciones. La nota SLVA057 las enumera (apartado 5): la resistencia de los transistores cuando conducen, la energía perdida en cada transición, la resistencia del hilo y del núcleo de la bobina y el calentamiento del condensador por el rizado.

**El regulador lineal (LDO).** Es un transistor en serie, controlado para que la salida sea constante. Toda la diferencia de tensión cae en él. La corriente de entrada es la de salida más una pequeña corriente propia (Iq). Su eficiencia es (Texas Instruments, SLVA079):

```text
η = (Isalida · Vsalida) / ((Isalida + Iq) · Ventrada)
```

Si Iq es despreciable, η ≈ Vsalida / Ventrada. Además, necesita que la entrada supere a la salida en un margen mínimo, la tensión de caída (*dropout*). Por debajo de ese margen deja de regular.

Su ventaja es que no conmuta y no añade rizado. También atenúa el rizado que le llega por la entrada. Esa capacidad se mide con el PSRR, la relación entre el rizado de entrada y el que sobrevive a la salida. La nota SLVA079 señala que el PSRR importa sobre todo cuando un LDO se alimenta de la salida de un conversor conmutado, cuyo rizado suele estar entre 100 kHz y 1 MHz.

**El ajuste dinámico de tensión (DVFS).** Un circuito CMOS gasta energía cada vez que carga y descarga sus capacidades internas. Texas Instruments expresa esa potencia así (SCAA035B, ecuación 4, para un solo bit que conmuta):

```text
P = Cpd · V² · f
```

Cpd es la capacidad equivalente del circuito, V la tensión de alimentación y f la frecuencia de conmutación. La potencia crece con el cuadrado de la tensión. Pero un transistor alimentado con menos tensión conmuta más despacio, así que cada frecuencia exige una tensión mínima. Linux llama a cada pareja admitida punto de funcionamiento (OPP). Su documentación pone un ejemplo: 300 MHz con al menos 1,0 V, 800 MHz con 1,2 V y 1 GHz con 1,3 V. Cuando el sistema cambia de OPP, pide la tensión nueva al regulador correspondiente del PMIC.

### 3. Parámetros que importan

| Parámetro | Valor | Contexto y fuente |
|---|---|---|
| Tensión de la batería | ≈ 4,2 V llena · 3,2 V de corte por defecto | 4,2 V típicos de carga máxima en una celda de ion-litio (SLYT365); tensión de corte por defecto del indicador BQ27427, ajustable de 2,5 a 3,7 V (SLUUCD5) |
| Entrada de un *buck* para móviles | 2,4 a 5,5 V | TPS62088, que lista los smartphones entre sus aplicaciones (SLVSD94F) |
| Salida de ese *buck* | 0,6 a 4,0 V · hasta 3 A | versiones ajustables del TPS62088 (SLVSD94F) |
| Frecuencia de conmutación | 4 MHz | TPS62088 en modo PWM (SLVSD94F) |
| Bobina | 0,24 µH, tamaño 0603 (1,6 × 0,8 mm) | recomendada para el TPS62088 (SLVSD94F) |
| Tamaño del chip | 0,8 × 1,2 mm, 6 bolas | encapsulado DSBGA del TPS62088 (SLVSD94F) |
| Eficiencia del *buck* | hasta 95 % | dato de portada del TPS62088 (SLVSD94F) |
| Corriente propia en vacío | 4 µA típicos | TPS62088 sin carga y sin conmutar (SLVSD94F) |
| Rizado de corriente de diseño | 20 a 40 % de la corriente máxima | estimación habitual para elegir la bobina (SLVA477) |
| Eficiencia de un LDO | ≈ Vsalida / Ventrada | si la corriente propia es despreciable (SLVA079) |
| Pareja tensión-frecuencia | 300 MHz a 1,0 V · 1 GHz a 1,3 V | ejemplo de la documentación de OPP de Linux |

**Un cálculo con esos números.** El ejemplo es de este artículo y usa fórmulas ideales. Para sacar 0,8 V de una batería a 3,8 V, el ciclo de trabajo es D = 0,8 / 3,8 ≈ 0,21. A 4 MHz cada ciclo dura 250 ns, así que el interruptor alto está cerrado unos 53 ns. Con la bobina de 0,24 µH, la corriente sube y baja en cada ciclo unos 0,66 A, según ΔI = (Ventrada − Vsalida) · D / (L · f) de la nota SLVA477. Cuando la batería pasa de 4,2 V a 3,2 V, el control sube D de 0,19 a 0,25 para mantener los 0,8 V.

**Conmutado frente a lineal, con números.** También es un ejemplo de este artículo. Supón un procesador que pide 2 A a 0,8 V, es decir, 1,6 W, desde una batería a 3,8 V:

- Con un *buck* al 90 % de eficiencia, la batería entrega 1,6 / 0,9 ≈ 1,78 W. Eso son unos 0,47 A. Se pierden unos 0,18 W.
- Con un LDO, la batería entrega los mismos 2 A, es decir, 7,6 W. Se pierden 6 W en calor. La eficiencia es del 21 %.

**El ahorro del DVFS.** Con la fórmula P = Cpd · V² · f y las parejas del ejemplo de Linux, bajar de 1 GHz a 1,3 V a 300 MHz a 1,0 V reduce la potencia dinámica a (1,0 / 1,3)² · 0,3 ≈ 0,18, menos de una quinta parte. Cada ciclo de reloj cuesta además un 41 % menos energía, porque (1,0 / 1,3)² ≈ 0,59. El cálculo es de este artículo e ignora las fugas.

### 4. Diagrama o flujo

```text
                         ┌──────────────── PMIC ─────────────────┐
                         │                                       │
 Batería                 │  Buck 1 ──► ~0,6-1,3 V ──► núcleos CPU (tensión variable, DVFS)
 4,2 V ─► 3,2 V ─────────┼─► Buck 2 ──► ~0,8 V ─────► GPU, módem
 (cambia con carga,      │  Buck 3 ──► 1,8 V ───┬──► memoria, E/S
  temperatura y consumo) │                      └──► LDO ──► 1,2 V limpio ──► radio, audio
                         │  LDO ────► 3,3 V ─────────► sensores, poco consumo
                         └───────────────────────────────────────┘
                                         ▲
                     sistema operativo: enciende, apaga y ajusta cada salida

 Un ciclo del buck (≈ 250 ns a 4 MHz):

  interruptor alto  ┌──┐              ┌──┐
                    │  │              │  │
                  ──┘  └──────────────┘  └──────   cerrado D · T  ≈ 53 ns (0,8 V desde 3,8 V)
  corriente bobina   ╱╲              ╱╲
                    ╱  ╲            ╱  ╲          sube con (Ve − Vs) / L
                   ╱    ╲__________╱    ╲         baja con Vs / L  · ΔI ≈ 0,66 A
  tensión de salida ─────────────────────────     0,8 V con un rizado pequeño
```

Las tensiones de los raíles del diagrama son ilustrativas: cada fabricante reparte los suyos de forma distinta y no las publica en detalle. Las cifras del ciclo son las del cálculo anterior.

## Límites, excepciones y casos reales

**Con poca carga, conmutar sale caro.** Las pérdidas de conmutación se pagan en cada ciclo, consuma o no la salida. Con el móvil en reposo, muchas salidas apenas dan corriente, y a 4 MHz esas pérdidas dominarían. Por eso los conversores cambian de modo. Cuando la corriente de la bobina llega a cero dentro del ciclo, el TPS62088 pasa a un modo de ahorro con tiempo de encendido fijo y baja la frecuencia de conmutación. A cambio, la tensión de salida sube un poco. Las versiones de PWM forzado no entran en ese modo y mantienen la frecuencia fija (SLVSD94F). La frecuencia fija es más fácil de filtrar, algo útil cerca de circuitos de radio.

**La corriente puede dejar de ser continua.** En los conversores que no dejan que la corriente de la bobina se invierta, si la carga baja de la mitad del rizado de la bobina, la corriente toca cero en parte del ciclo. Es el modo discontinuo. En él, la salida ya no depende solo de D y de la entrada. También depende de la bobina, del periodo y de la carga, así que el control tiene que compensarlo (SLVA057, apartados 2.2 y 2.3).

**Un *buck* solo baja la tensión.** Cuando la batería se acerca a la tensión que hay que producir, el ciclo de trabajo llega al 100 %: el interruptor alto queda cerrado y la salida sigue a la entrada menos las caídas internas. El TPS62088 no puede entrar en su modo de ahorro en esa situación, cuando la entrada supera a la salida en menos de un 10 % aproximadamente (SLVSD94F). Un raíl de 3,3 V con la batería a 3,2 V ya no se puede sacar con un reductor. Hacen falta un conversor elevador o uno reductor-elevador, o aceptar que ese raíl caiga un poco.

**Los picos de consumo.** La demanda de un procesador puede cambiar mucho y muy deprisa. El conversor tarda unos ciclos en reaccionar, y mientras tanto el condensador de salida aporta la diferencia. Si la batería está fría o envejecida, su propia tensión cae bajo el pico, como explica el [artículo 01](01-ComoSabeElMovilCuantaBateriaLeQueda.md). Si cae por debajo de lo que el PMIC necesita, el sistema se apaga para proteger los componentes.

**El tamaño manda.** Subir la frecuencia permite bobinas y condensadores más pequeños, porque el rizado es proporcional a 1 / (L · f). Pero cada ciclo cuesta energía de conmutación. El TPS62088, a 4 MHz, usa una bobina de 0,24 µH que cabe en 1,6 × 0,8 mm (SLVSD94F). El punto de equilibrio que elige cada fabricante de móviles no se publica y queda **no verificado**.

**DVFS no es gratis.** Cambiar de tensión lleva tiempo, y el procesador debe esperar a que la tensión nueva sea estable antes de subir la frecuencia. Además, la fórmula P = C · V² · f solo cubre la potencia de conmutación. Las fugas de los transistores consumen aunque no conmuten, y por eso a veces conviene terminar rápido a frecuencia alta y apagar el dominio entero.

## Consecuencias prácticas

**El calor en la mano es la eficiencia que falta.** Con un 90 % de eficiencia, uno de cada diez vatios que salen de la batería se convierte en calor en el PMIC y sus bobinas. Por eso la zona del procesador se calienta en un juego exigente aunque el procesador sea eficiente.

**La batería entrega menos corriente de la que gasta el procesador.** Un conversor reductor entrega más corriente de la que toma: en el ejemplo, 2 A a 0,8 V cuestan unos 0,47 A de batería. Comparar amperios de distintos puntos del circuito sin tener en cuenta la tensión lleva a errores. La magnitud que se conserva, salvo pérdidas, es la potencia.

**La autonomía en reposo depende de microamperios.** Un conversor que consume 4 µA en vacío, con decenas de raíles, suma poco. Uno que consumiera miliamperios vaciaría la batería en reposo. Los modos de ahorro a baja carga y el apagado de dominios enteros son los que hacen posibles los días de reposo.

**El sistema operativo es parte de la fuente de alimentación.** La tensión del procesador no la fija un componente: la elige el software según la carga de trabajo de cada momento. Por eso una actualización puede cambiar la autonomía sin tocar el hardware.

**Para quien diseña.** Los circuitos sensibles, como el oscilador de referencia o la cadena de radio, se suelen alimentar con un LDO detrás de un *buck*. El *buck* hace casi toda la bajada con buena eficiencia y el LDO limpia el rizado. Es un compromiso habitual entre eficiencia y ruido.

## Preguntas frecuentes

### ¿Es lo mismo que el chip cargador?

No. El cargador, que describe el [artículo 02](02-PorQueLaCargaRapidaSeFrenaAlFinal.md), lleva energía del conector USB a la batería y controla su corriente y su tensión. Los reguladores de este artículo hacen el camino contrario: llevan la energía de la batería a los chips. A menudo conviven en el mismo PMIC o en chips vecinos, pero cumplen funciones distintas.

### ¿Por qué no fabrican la batería directamente a 1 V?

Porque la tensión de una celda la fija su química, no el diseño del aparato. Una celda de ion-litio trabaja en torno a 3 o 4 V. Además, cada chip necesita una tensión distinta, y la del procesador cambia a cada momento. Hace falta un regulador en cualquier caso.

### ¿Es lo mismo que el indicador de carga?

No. El indicador de carga del [artículo 01](01-ComoSabeElMovilCuantaBateriaLeQueda.md) solo mide: tensión, corriente y temperatura de la batería, para estimar el porcentaje. No convierte energía. Los reguladores del PMIC sí la convierten, y su consumo es una de las corrientes que el indicador cuenta.

### ¿Un LDO es siempre peor?

No. Cuando la entrada está cerca de la salida, su eficiencia se acerca a la de un conmutado: 1,2 V desde 1,8 V da un 67 %, y 3,3 V desde 3,5 V, un 94 %. Para consumos de microamperios, la sencillez y la falta de rizado pesan más que la eficiencia. Las cifras salen de η ≈ Vsalida / Ventrada.

## Fuentes

- [Texas Instruments — E. Rogers, *Understanding Buck Power Stages in Switchmode Power Supplies*. Informe de aplicación SLVA057, marzo de 1999](https://www.ti.com/jp/lit/an/slva057/slva057.pdf). Funcionamiento del *buck*, equilibrio voltio-segundo, Vsalida = D · Ventrada, modos continuo y discontinuo, rectificación síncrona y fuentes de pérdidas.
- [Texas Instruments — B. Hauke, *Basic Calculation of a Buck Converter's Power Stage*. Informe de aplicación SLVA477, revisión C](https://ti.com/lit/pdf/SLVA477). Ciclo de trabajo con eficiencia, rizado de corriente de la bobina y criterio del 20 al 40 %.
- [Texas Instruments — B. S. Lee, *Understanding the Terms and Definitions of LDO Voltage Regulators*. Informe de aplicación SLVA079, octubre de 1999](https://edgeworker.ti.com/lit/pdf/slva079). Tensión de caída, eficiencia de un LDO y PSRR.
- [Texas Instruments — *TPS62088, TPS62088A, TPS62089A*. Hoja de datos SLVSD94F, noviembre de 2024](https://ti.com/lit/pdf/SLVSD94). Rango de entrada y salida, 4 MHz, bobina de 0,24 µH, encapsulado, corriente en vacío y modo de ahorro.
- [Texas Instruments — A. Sarwar, *CMOS Power Consumption and Cpd Calculation*. Informe de aplicación SCAA035B, junio de 1997](https://www.ti.com/jp/lit/an/scaa035b/scaa035b.pdf). Potencia dinámica proporcional a Cpd · V² · f.
- [Texas Instruments — *BQ27427 Technical Reference Manual*. Guía de usuario SLUUCD5B](https://ti.com/document-viewer/lit/html/SLUUCD5/GUID-8570DDFC-CB0F-4279-BFDA-EB6CBA4645B7). Tensión de corte por defecto de 3200 mV, ajustable de 2500 a 3700 mV.
- [Texas Instruments — J. Qian, *Li-ion battery-charger solutions for JEITA compliance* (SLYT365). Analog Applications Journal, primer trimestre de 2010](https://ti.com/lit/pdf/slyt365). Tensión típica de 4,2 V al final de la carga.
- [Documentación del núcleo de Linux — *Linux voltage and current regulator framework*](https://docs.kernel.org/power/regulator/overview.html). Definiciones de regulador, PMIC, consumidor y dominio de alimentación, y propósito del control dinámico.
- [Documentación del núcleo de Linux — *Operating Performance Points (OPP) Library*](https://docs.kernel.org/power/opp.html). Parejas de frecuencia y tensión y ejemplo de 300 MHz a 1 GHz.
