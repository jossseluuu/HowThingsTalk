---
title: "¿Cómo consigue el móvil dar toques de vibración tan cortos y precisos?"
section: "07_AudioYPerifericos"
language: "es"
status: "published"
order: 5
depth: "intermediate"
summary: "Los móviles actuales no vibran con un motor que gira, sino con una masa sujeta por muelles que una bobina empuja adelante y atrás. Ese sistema solo vibra con fuerza en una franja estrecha alrededor de su frecuencia de resonancia, cerca de 150-250 Hz. El chip que lo controla escucha la tensión que genera la propia masa al moverse para seguir esa resonancia ciclo a ciclo, arrancarla con un empujón extra y frenarla en contrafase. Así un toque puede durar unos 20 ms en lugar de cientos."
prerequisites:
  - "Qué son la frecuencia y el periodo de una oscilación"
  - "Qué es la resonancia de un sistema masa-muelle"
  - "Que una corriente dentro de un campo magnético produce una fuerza"
translation: "../../EN/07_AudioAndPeripherals/05-HowAPhoneVibratesInPreciseTaps.md"
---

# ¿Cómo consigue el móvil dar toques de vibración tan cortos y precisos?

## Pregunta y encuadre

Los móviles antiguos vibraban con un zumbido largo y blando. Los actuales dan toques secos al pulsar una tecla virtual, al llegar al final de una lista o al girar una rueda de selección. ¿Qué hay dentro que permite un golpe tan corto y tan nítido?

Este artículo explica cómo funciona el actuador de vibración de un móvil y cómo lo controla su chip. Cubre los dos tipos principales de motor, por qué uno de ellos necesita trabajar justo en su resonancia y qué hace el controlador para arrancarlo y pararlo en pocos milisegundos.

- **Profundidad:** intermedia. Hay cifras de fichas técnicas y algún cálculo propio sencillo, sin ecuaciones diferenciales.
- **Conocimientos previos:** frecuencia y periodo, la idea de resonancia y que una corriente en un campo magnético produce una fuerza. El artículo [¿Por qué el altavoz del móvil apenas da graves?](03-PorQueElAltavozDelMovilApenasDaGraves.md) explica el sistema masa-muelle de un altavoz, que es casi el mismo.
- **Fuera de alcance:** el diseño de efectos hápticos desde el punto de vista de la experiencia de usuario, las interfaces de programación de cada sistema operativo, los actuadores de las consolas y los mandos, y la comparación entre modelos comerciales.

## Respuesta corta

Un actuador lineal es una masa con muelles que vibra con fuerza solo en su resonancia, y el chip que lo gobierna lee la tensión que genera la masa al moverse para mantenerla en esa frecuencia, darle un empujón extra al arrancar y frenarla empujando en contrafase.

### Resumen de 60 segundos

Hay dos formas habituales de hacer vibrar un móvil. La antigua es un motor de continua con un peso descentrado en el eje (ERM). La actual es un actuador resonante lineal (LRA): una masa sujeta por muelles que una bobina empuja adelante y atrás.

El LRA es más eficiente, pero tiene una condición. Solo vibra con fuerza en una franja de pocos hercios alrededor de su resonancia, que suele estar entre 150 y 250 Hz. Texas Instruments indica que hay que excitarlo dentro de unos ±2 Hz. Fuera de esa franja la aceleración cae rápido.

La resonancia, además, se mueve. Cambia con la temperatura, el envejecimiento, la forma de montarlo y hasta con que el móvil esté en la mano o sobre la mesa.

Por eso el chip controlador cierra un bucle. La masa en movimiento induce una tensión en la bobina, la fuerza contraelectromotriz. El chip la mide en cada ciclo, deduce la frecuencia real y la sigue. Con esa misma medida aplica una sobretensión breve para arrancar y una señal en contrafase para frenar.

Sin freno, el actuador seguiría vibrando cientos de milisegundos. Con freno, se para en unos 20 ms. Esa es la diferencia entre un zumbido y un toque.

## Modelo mental

Piensa en un niño en un columpio. Si empujas siempre en el momento justo, al final de cada vaivén, con poco esfuerzo el columpio sube mucho. Si empujas a destiempo, casi no se mueve.

Arrancar cuesta varios empujones. Pararlo también: si sueltas, sigue balanceándose un buen rato. Para frenarlo rápido tienes que empujar en contra del movimiento, y dejar de hacerlo justo cuando se detiene. Si sigues empujando, lo vuelves a poner en marcha hacia el otro lado.

El LRA es ese columpio, pero oscila unas 175 veces por segundo. El chip controlador es quien empuja. Para hacerlo en el momento justo necesita saber en cada ciclo dónde está la masa y hacia dónde va.

**Dónde se rompe la analogía.** Quien empuja un columpio lo ve. El chip no tiene ningún sensor de posición: deduce el movimiento de la tensión que la propia masa induce en la bobina. Y para «verla» tiene que dejar de empujar unos instantes en cada ciclo, porque mientras aplica tensión no puede medir la que genera el actuador. Además, la frecuencia del columpio depende solo de la longitud de la cuerda, mientras que la del LRA se desplaza varios hercios con la temperatura o con la fuerza con que lo agarras.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

Un toque háptico sigue esta secuencia:

1. **El sistema operativo pide un efecto.** Puede ser una forma de onda guardada en el chip o una señal de amplitud enviada en tiempo real.
2. **El controlador estima el periodo de resonancia.** Parte de un valor inicial, por ejemplo 2,5 ms para medio periodo de un LRA de 200 Hz (TI, DRV2605L).
3. **Arranque con sobretensión.** Aplica durante unos ciclos una tensión mayor que la nominal para que la amplitud crezca antes.
4. **Régimen estable.** Mantiene la amplitud pedida y corrige la frecuencia de excitación ciclo a ciclo con la fuerza contraelectromotriz.
5. **Frenado.** Cuando el efecto termina, excita el actuador desfasado 180° para restarle energía. Lo detiene cuando la fuerza contraelectromotriz indica que la masa casi no se mueve.

### 2. Qué hace cada componente

**El motor de masa excéntrica (ERM).** Es un motor de corriente continua con un peso descentrado en el eje. Al girar, la fuerza centrífuga desplaza el motor y se siente como vibración (TI, SLOA194). La frecuencia de vibración es la velocidad de giro: un motor a 12 000 rpm vibraría a 200 Hz (ejemplo ilustrativo, cálculo propio). Se alimenta con continua, de 1 a 5 V, y la tensión cambia a la vez la frecuencia y la amplitud (TI, SSZB151). No puedes pedirle «más fuerte» sin pedirle también «más agudo». Tarda unos 50 ms en responder (SLOA194).

**El actuador resonante lineal (LRA).** Es un sistema masa-muelle. Una bobina y un imán interactúan, y una masa sujeta por muelles se mueve en línea recta adelante y atrás (SLOA194). Se excita con alterna, del orden de 2 V eficaces (SSZB151). Su frecuencia de resonancia la fijan la masa y la rigidez de los muelles, igual que en un altavoz. Responde en unos 30 ms y da del orden de 1 a 2 g de aceleración (SLOA194).

**La resonancia, virtud y problema.** El LRA tiene una respuesta en frecuencia de «alto Q» (TI, SLOA207): pierde poca energía en cada oscilación. Eso lo hace eficiente en su resonancia. También tiene dos costes:

- **Banda estrecha.** SLOA194 indica que debe excitarse dentro de ±2 Hz de su resonancia. Su figura muestra un 25 % menos de aceleración con una deriva de 2,5 Hz. SLOA207 dice que la respuesta cae rápido a 3-5 Hz de distancia. Sobre 175 Hz, ±2 Hz es poco más del 1 % (cálculo propio).
- **Inercia.** Lo que tarda poco en perder energía también tarda en acumularla y en soltarla. Sin frenado activo, un actuador sigue vibrando «cientos de milisegundos» hasta que su propio rozamiento lo para (SLOA207).

**La fuerza contraelectromotriz.** Cuando la masa con imán se mueve respecto a la bobina, induce en ella una tensión. Su forma sigue la velocidad de la masa: la ficha del DRV2605L habla de «la fuerza contraelectromotriz (y por tanto la velocidad del motor)». Esa tensión es el sensor gratuito que usa el controlador. Pasa por cero dos veces por ciclo, cuando la masa se detiene en cada extremo.

**El controlador háptico.** Es un chip pequeño entre el procesador y el actuador. El DRV2605L de Texas Instruments sirve de ejemplo bien documentado:

- Se alimenta entre 2 y 5,2 V, directamente de la batería.
- Su salida es diferencial (OUT+ y OUT−) y se conmuta por modulación de ancho de pulso a unos 20,5 kHz. La masa no puede seguir esa frecuencia: solo responde a la envolvente que forma.
- Su motor de autorresonancia sigue la frecuencia del LRA en tiempo real y se engancha tras medio ciclo, sin calibración previa. El rango recomendado de LRA es de 125 a 300 Hz; el DRV2625, de la misma familia, sigue de 45 a 300 Hz (TI, SLOA188).
- Para medir, en cada ciclo deja de excitar un instante, espera a que se disipe la corriente de la bobina y a que pase un tiempo de cegado, y entonces muestrea la fuerza contraelectromotriz para localizar su paso por cero.
- Si el actuador no da una señal válida, pasa solo a lazo abierto con una frecuencia fija.
- Trae bibliotecas de efectos grabados: 123 formas de onda diseñadas por Immersion (SSZB151).

**Sobretensión y frenado automáticos.** En lazo cerrado, el chip decide cuánto empujar al arrancar y cuánto frenar al parar según lo que lee (DRV2605L):

- El arranque usa más ganancia de lazo durante los transitorios. La sobretensión tiene un techo configurable (OD_CLAMP) para no dañar el actuador.
- El frenado del LRA es excitarlo desfasado 180° (SLOA207). Un factor configurable fija cuánto más fuerte frena que empuja.
- Cerca del final del frenado, el chip reduce la ganancia para no pasarse. Si siguiera empujando en contra cuando la masa ya está parada, la pondría a vibrar en sentido contrario.
- En el ERM, frenar exige invertir la polaridad del motor, y para eso hace falta una salida diferencial o un puente en H (SLOA207).

### 3. Parámetros que importan

**Frecuencia de resonancia.** Android indica que algunos LRA resuenan entre 200 y 300 Hz y otros cerca de 150 Hz, con una sensación más suave y llena (Android Developers). Las notas de TI usan ejemplos de 175 Hz (SLOA194) y 230 Hz (SLOA188). El periodo de un ciclo es 5,7 ms a 175 Hz y 4,3 ms a 230 Hz (cálculo propio).

**Duración de un toque.** Según la guía de Android, una señal de clic nítida dura normalmente entre 10 y 20 ms. A 175 Hz, 20 ms son 3,5 ciclos (cálculo propio). No hay tiempo para que el actuador llegue solo a régimen ni para que se pare solo: hace falta empujar y frenar activamente.

**Tiempos de arranque y frenado medidos** con el DRV2605L a 3,6 V de batería (SLOA207, tabla 4-1):

| Actuador | Arranque | Frenado | Aceleración máxima |
|---|---|---|---|
| ERM (NRS2571i) | 47 ms | 37 ms | 0,75 g |
| LRA (AAC1030) | 43 ms | 17 ms | 1,25 g |
| LRA (SEMCO0832) | 93 ms | 24 ms | 1,75 g |
| Motor sin escobillas (BLDC) | 400 ms | 350 ms | 0,95 g |

**Efecto del frenado.** En la prueba de SLOA188, el frenado detuvo el LRA 75 ms antes que sin él. El pulso de freno duró 4,5 ciclos de resonancia: unos 20 ms a 230 Hz (cálculo propio).

**Efecto de seguir la resonancia.** Dos mediciones de TI:

| Prueba | Sin autorresonancia | Con autorresonancia |
|---|---|---|
| Un LRA, SLOA194 (tabla 4-1) | 1,00 g a 185 Hz · 51,8 mA/g | 1,64 g a 175 Hz · 28,4 mA/g |
| Media de 21 LRA, SLOA188 | 2,2 g eficaces · 148,0 mW | 3,2 g eficaces · 117,4 mW |

En la media de SLOA188, la aceleración sube un 51,8 % y la potencia baja un 20,6 %.

**Consumo frente al ERM.** En un escenario mixto de llamadas, correo, mensajes y navegación con una batería de 1200 mAh, TI atribuye un 5 % del consumo a la vibración con ERM y un 2,5 % con LRA (SSZB151). Son cifras del fabricante del chip, sin el detalle del ensayo.

**La piel como receptor.** En la gama de frecuencias de estos actuadores, la vibración la detectan sobre todo los corpúsculos de Pacini. Makous *et al.* (1995) sitúan su rango entre 65 y 400 Hz, con la máxima sensibilidad hacia 250 Hz. Morioka *et al.* (2008) confirman que ese canal fija el umbral en la yema del dedo a 63, 125 y 250 Hz. Las resonancias de los LRA caen justo en esa zona.

### 4. Diagrama o flujo

```text
 PROCESADOR ── efecto (forma de onda o amplitud en tiempo real) ──►
 ┌──────────── CONTROLADOR HÁPTICO (2-5,2 V, PWM ≈ 20,5 kHz) ─────────────┐
 │                                                                        │
 │   excitación ──► OUT+ / OUT− ──────────────┐                           │
 │       ▲                                    ▼                           │
 │       │                      ┌──── LRA ─────────────────────┐          │
 │       │                      │ bobina + imán                │          │
 │       │                      │ masa con muelles ◄──► ±      │          │
 │       │                      │ resonancia f₀ ≈ 150-250 Hz   │          │
 │       │                      └─────────────┬────────────────┘          │
 │       │      pausa breve en cada ciclo     │ fuerza contraelectromotriz │
 │       │      (disipación + cegado)         ▼ (∝ velocidad de la masa)  │
 │   AUTORRESONANCIA ◄── paso por cero ── MUESTREO                        │
 │   ajusta periodo ciclo a ciclo                                         │
 └────────────────────────────────────────────────────────────────────────┘

 Amplitud de la masa en un toque:

        sobretensión     régimen      freno (180°)
        ┌──────────┐┌──────────────┐┌──────────┐
   ~0 ──┘ /\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\  └── ~0      ≈ 10-20 ms (clic)
          crece rápido               decae rápido
   sin freno: la masa seguiría oscilando cientos de ms
```

## Límites, excepciones y casos reales

- **La resonancia se desplaza.** SLOA194 cita tolerancias de fabricación, envejecimiento, temperatura, montaje mecánico, posición del aparato y si está agarrado o sobre una mesa. SLOA207 añade que muchos LRA se desplazan «varios hercios» a tensión máxima. Un valor fijo de fábrica no basta.
- **Medir obliga a callar.** El chip solo puede leer la fuerza contraelectromotriz cuando deja de excitar. Esa pausa resta un poco de energía en cada ciclo. Con efectos muy débiles, la señal puede ser demasiado pequeña: entonces el chip cae a lazo abierto y pierde el seguimiento (DRV2605L).
- **Las bibliotecas de efectos son genéricas.** Una forma de onda diseñada para un actuador no da el mismo resultado en otro con distinta resonancia. Android recomienda conocer la respuesta en frecuencia del actuador concreto: su curva de aceleración máxima frente a frecuencia.
- **Los cambios bruscos producen sobreoscilación.** La guía de Android muestra que un salto de amplitud provoca un rebote. Al bajar a cero, el LRA sigue oscilando al menos 50 ms en su ejemplo. Rampas suaves reducen ambos efectos.
- **El ERM no ha desaparecido.** Sigue en aparatos baratos y en algunos mandos. Su zumbido largo se debe a la inercia del rotor: tarda unos 50 ms en arrancar y casi 40 ms en frenar incluso con frenado activo (SLOA207).
- **Los piezoeléctricos son otra familia.** Se deforman al aplicarles tensión y responden en unos 0,5 ms. A cambio, piden tensiones altas: el DRV2667 llega a 200 V pico a pico (SLOA194). Son poco habituales en móviles.

## Consecuencias prácticas

- **Por eso el teclado virtual «hace clic».** Un toque de 10-20 ms solo es posible si el chip arranca y frena la masa activamente. Con un ERM, el mismo efecto sería un zumbido corto y emborronado.
- **La vibración puede notarse distinta sobre la mesa que en la mano.** La resonancia cambia con la sujeción. Si el controlador la sigue bien, la fuerza se mantiene. Si no, cae.
- **Vibrar cuesta batería, pero no mucho.** Las cifras de TI sitúan la vibración en un 2,5-5 % del consumo en uso mixto. Seguir la resonancia es lo que más ayuda: hasta un 20 % menos de potencia por la misma tarea (SLOA188).
- **Para quien diseña.** El actuador, su montaje y el controlador son un sistema. La forma de sujetarlo cambia su resonancia. Elegir una resonancia hacia 200-250 Hz aprovecha la zona de mayor sensibilidad de la piel. Y los efectos deben diseñarse para el actuador real, no para uno genérico.

## Preguntas frecuentes

### ¿El motor de vibración es lo mismo que un altavoz?

Se parecen mucho. Los dos son un sistema masa-muelle movido por una bobina en un campo magnético. La diferencia es el objetivo. El altavoz quiere una respuesta plana en muchas frecuencias para mover aire. El LRA quiere mover una masa con la máxima fuerza en una sola frecuencia, la de su resonancia, para mover el móvil entero.

### ¿Más tensión significa vibración más grave en un LRA?

No. En un ERM sí ocurre, porque la tensión cambia la velocidad del motor. En un LRA, la frecuencia la impone la resonancia mecánica y el controlador la sigue. La tensión cambia sobre todo la amplitud. Por eso el LRA permite modular la fuerza con facilidad (SSZB151).

### ¿Por qué no basta con fijar la frecuencia en fábrica?

Porque la resonancia se mueve varios hercios con la temperatura, el envejecimiento, el montaje y la forma de agarrar el móvil (SLOA194, SLOA207). Con una banda útil de unos ±2 Hz, un error de 2,5 Hz ya cuesta en torno a un 25 % de aceleración.

### ¿El chip sabe dónde está la masa?

No exactamente. No tiene sensor de posición. Lo que mide es la tensión inducida en la bobina, que sigue a la velocidad de la masa. Con sus pasos por cero sabe cuándo la masa cambia de sentido. Eso basta para empujar en el momento justo y para saber cuándo dejar de frenar.

## Fuentes

- Texas Instruments. *DRV2605L 2- to 5.2-V Haptic Driver for LRA and ERM With Effect Library and Smart-Loop Architecture* (SLOS854D), hoja de datos, revisión de marzo de 2018. <https://ti.com/lit/gpn/drv2605l>
- Texas Instruments. *SLOA194A: Haptic Energy Consumption*. Nota de aplicación, mayo de 2014, revisada en enero de 2022. <https://ti.com/lit/SLOA194>
- Texas Instruments. *SLOA207A: Haptic Implementation Considerations for Mobile and Wearable Devices*. Nota de aplicación, noviembre de 2014, revisada en noviembre de 2021. <https://ti.com/lit/pdf/sloa207>
- Texas Instruments. *SLOA188A: Benefits of Auto-Resonance Tracking*. Nota de aplicación, octubre de 2013, revisada en noviembre de 2021. <https://ti.com/lit/SLOA188>
- Texas Instruments. *SSZB151: Haptics: Solutions for ERM and LRA Actuators*. Folleto técnico, 2013. <https://ti.com/lit/pdf/sszb151>
- Android Developers. «Analyze vibration waveforms» (actuadores hápticos). <https://developer.android.com/develop/ui/views/haptics/actuators>
- J. C. Makous, R. M. Friedman y C. J. Vierck Jr. «A critical band filter in touch». *Journal of Neuroscience*, vol. 15, n.º 4, pp. 2808-2818, 1995. DOI: [10.1523/JNEUROSCI.15-04-02808.1995](https://doi.org/10.1523/JNEUROSCI.15-04-02808.1995). <https://pmc.ncbi.nlm.nih.gov/articles/PMC6577777>
- M. Morioka, D. J. Whitehouse y M. J. Griffin. «Vibrotactile thresholds at the fingertip, volar forearm, large toe and heel». *Somatosensory & Motor Research*, vol. 25, n.º 2, pp. 101-112, 2008. <https://eprints.soton.ac.uk/58637/1/14594_DJW_MM_MJG_2008_Vibrotactile_thresholds_at_finger_forearm_toe_and_heel.pdf>
