---
title: "¿Cómo consigue un cristal de cuarzo que el reloj y la radio de un aparato vayan al ritmo exacto?"
section: "00_Fundamentos"
language: "es"
status: "published"
order: 7
depth: "intermediate"
summary: "Una lámina de cuarzo vibra mecánicamente a una frecuencia fijada por su tamaño y su corte. Por ser piezoeléctrica, esa vibración se convierte en una señal eléctrica, y un amplificador la mantiene viva. Su resonancia es tan estrecha (Q de 10⁴ a 10⁶) que el oscilador solo puede funcionar en una ventana diminuta de frecuencias. Así se obtiene una referencia con errores de decenas de partes por millón, que se multiplica hasta los gigahercios de la radio. Lo que el cuarzo no consigue solo, las décimas de ppm que exige el 5G, lo logra el móvil corrigiéndose con la señal de la estación base."
prerequisites:
  - "Qué es la frecuencia de una onda (glosario)"
  - "Oscilador local y sintetizador PLL (artículo 00·06)"
translation: "../../EN/00_Foundations/07-HowAQuartzCrystalKeepsDevicesOnTime.md"
---

# ¿Cómo consigue un cristal de cuarzo que el reloj y la radio de un aparato vayan al ritmo exacto?

## Pregunta y encuadre

Todo aparato digital necesita un ritmo. El procesador ejecuta instrucciones a golpe de reloj. El reloj de la pantalla cuenta segundos. La radio necesita algo más exigente: generar una portadora de 2,4 o 5 GHz que caiga en el canal correcto con un error de unas pocas partes por millón. Casi siempre, ese ritmo sale de una pieza diminuta de cuarzo. La pregunta es por qué un trozo de mineral marca el tiempo mejor que cualquier circuito hecho solo con transistores, resistencias y condensadores.

Este artículo explica el efecto piezoeléctrico y la resonancia mecánica de la lámina. Después, cómo un amplificador convierte esa resonancia en un oscilador y de qué depende la frecuencia exacta. Por último, cómo se lleva esa referencia de megahercios a gigahercios, qué no puede hacer el cuarzo solo y cómo lo compensa el móvil.

- **Profundidad:** intermedia. Hay multiplicaciones con partes por millón y un circuito equivalente sencillo. No hace falta saber diseñar osciladores.
- **Conocimientos previos:** qué es la frecuencia, en el [glosario](../../../guides/TaxonomyAndGlossary.md#frecuencia--frequency). Qué es el oscilador local y cómo lo genera un sintetizador PLL, en [¿Cómo sintoniza un receptor de radio un solo canal entre todas las señales que llegan a su antena?](06-ComoAislaElReceptorUnSoloCanalDeRadio.md).
- **Fuera de alcance:** el diseño detallado del circuito oscilador, el ruido de fase, los relojes atómicos por dentro y la sincronización horaria por internet.

## Respuesta corta

El cuarzo es un resonador mecánico que, gracias al efecto piezoeléctrico, el circuito ve como un componente eléctrico con una resonancia muchísimo más estrecha que la de una bobina y un condensador: el oscilador que lo rodea solo puede funcionar en esa frecuencia.

### Resumen de 60 segundos

El cuarzo es piezoeléctrico: si se le aplica una tensión se deforma, y si se deforma genera una tensión. Una lámina de cuarzo con dos electrodos se puede hacer vibrar eléctricamente, y su vibración se lee también de forma eléctrica.

Como cualquier objeto rígido, la lámina tiene una frecuencia propia. En el corte más usado (AT), depende sobre todo del grosor: unos 0,166 mm dan 10 MHz. Las pérdidas internas del cuarzo son tan bajas que la resonancia es muy aguda. Su factor de calidad Q va de 10⁴ a 10⁶.

Un amplificador conectado al cristal forma un bucle que arranca con ruido y crece. Solo crece la componente que vuelve en fase, y eso ocurre solo en una franja estrechísima alrededor de la resonancia. El resultado es una onda estable.

La frecuencia exacta se desvía con la fabricación, la temperatura y los años: típicamente decenas de partes por millón (ppm). Un sintetizador PLL multiplica la referencia hasta gigahercios y conserva ese error relativo. El WiFi tolera ±20 ppm. El 5G pide al móvil ±0,1 ppm, y ningún cuarzo barato lo cumple solo en todo el rango de temperaturas. El móvil lo consigue midiendo la portadora de la estación base y corrigiéndose con ella.

## Modelo mental

Piensa en una copa de cristal. Si le das un golpe suave, suena siempre con la misma nota, porque la nota la decide su forma y no la fuerza del golpe. Si mojas un dedo y lo pasas por el borde, la copa canta de forma continua: el dedo le da en cada vuelta un poco de energía en el momento justo, y la copa decide el tono.

El cristal de cuarzo es la copa. El amplificador es el dedo. La nota es la frecuencia de referencia.

**Dónde se rompe la analogía.** Una copa suena unos segundos y su tono cambia mucho con el agua que tenga dentro. El cuarzo resuena con una pureza mucho mayor: a 10 MHz, una resonancia con Q de 100 000 solo abarca unos 100 Hz, una diezmilésima de la frecuencia. Además, en la copa el sonido es el producto final. En el cuarzo nadie oye la vibración. Lo que se aprovecha es su efecto eléctrico: por el efecto piezoeléctrico, el circuito ve la lámina como un componente electrónico de resonancia aguda, no como un objeto que suena.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

Este es el camino desde una lámina de cuarzo hasta la portadora de una radio:

1. **Se corta una lámina con un ángulo preciso.** El cuarzo es sintético, crecido en autoclave. De la barra se corta una lámina con un ángulo respecto a los ejes del cristal; el corte AT, de 1934, es el más común. Se le depositan electrodos metálicos en las dos caras y se cierra en una cápsula hermética.
2. **El efecto piezoeléctrico acopla lo mecánico y lo eléctrico.** Una tensión entre los electrodos deforma la lámina. En el corte AT, la deformación es un cizallamiento en el grosor: las dos caras se deslizan en sentidos opuestos.
3. **La lámina tiene una frecuencia propia.** Una onda mecánica rebota entre las dos caras. La frecuencia a la que encaja una media onda en el grosor es la resonancia.
4. **Un amplificador forma un bucle con el cristal.** Al encenderlo solo hay ruido. La componente que da la vuelta al bucle con la fase correcta se amplifica en cada pasada y las demás no.
5. **La amplitud crece hasta que el amplificador se satura.** En ese momento la ganancia de la vuelta completa es exactamente 1 y la oscilación queda estable.
6. **Un sintetizador PLL multiplica la referencia.** Un oscilador de gigahercios se divide y se compara con el cuarzo sin parar, como se explica en el [artículo 00·06](06-ComoAislaElReceptorUnSoloCanalDeRadio.md). La portadora hereda la precisión relativa del cuarzo.
7. **Si hace falta, el aparato corrige el cuarzo con una señal externa.** Un móvil mide la portadora de la estación base y ajusta su referencia hasta igualarla.

### 2. Qué hace cada componente

**La lámina y su grosor.** En el corte AT, la frecuencia fundamental es inversamente proporcional al grosor. La constante es de unos 1660 kHz·mm: para 10 MHz hacen falta unos 0,166 mm, y para 20 MHz unos 0,083 mm (Corning/Tele Quarz). Para frecuencias más altas, la lámina sería demasiado frágil. Entonces se usa un sobretono: la misma lámina vibra en un múltiplo impar de su fundamental (3.º, 5.º…). Una lámina de 10 MHz trabaja a 30 MHz en el tercer sobretono (CTS).

**El diapasón de 32 768 Hz.** Los relojes y los modos de bajo consumo usan otra forma: un diapasón diminuto de cuarzo que vibra en flexión. Su frecuencia es 32 768 Hz = 2¹⁵. Un contador de 15 etapas que divide por dos en cada una entrega exactamente 1 Hz, el pulso que mueve el motor paso a paso de un reloj de pulsera (Vig). Una frecuencia tan baja también gasta poca energía al contarla.

**El circuito equivalente.** Visto desde los electrodos, el cristal se comporta como una rama en serie de una bobina L₁, un condensador C₁ y una resistencia R₁, que representan la masa, la elasticidad y las pérdidas de la lámina. En paralelo hay un condensador C₀, el de los electrodos con el cuarzo entre ellos. Los valores son extraños para un circuito normal: C₁ es de 5 a 30 fF y L₁ va de milihenrios a varios henrios, mientras C₀ es de 1 a 7 pF (CTS). Esa combinación de bobina enorme y condensador mínimo es la que da una resonancia tan aguda.

**El factor de calidad Q.** Mide cuántos ciclos aguanta la vibración antes de perder su energía. También mide lo estrecha que es la resonancia: su anchura es aproximadamente f/Q. En cristales de cuarzo, Q va de decenas de miles a cientos de miles en las cápsulas habituales (CTS), y hasta más de un millón en sobretonos de alta calidad (Corning/Tele Quarz). En el corte AT, el producto Q·f ronda 1,6 × 10¹³ Hz: unos 3,2 millones a 5 MHz (Vig). Como comparación, un circuito de bobina y condensador integrado en un chip tiene un Q de unas decenas (no verificado en una fuente primaria para este artículo).

**El oscilador.** El montaje más habitual en los chips es el de Pierce: un inversor con el cristal entre su entrada y su salida y dos condensadores a masa, uno en cada extremo. Cerca de la resonancia, el cristal se comporta como una bobina y, junto a esos condensadores, da la vuelta de fase que el bucle necesita. Vig resume la condición: la fase total del bucle debe ser un múltiplo de 2π, y la ganancia debe ser mayor que 1 al arrancar e igual a 1 en régimen estable. Como la fase del cristal cambia muy deprisa con la frecuencia, cualquier deriva del amplificador apenas mueve el punto de oscilación.

**La capacidad de carga.** Los condensadores que ve el cristal (la «capacidad de carga», C_L, típicamente 18 o 20 pF) desplazan ligeramente la frecuencia. En el ejemplo de Vig, con C₀ = 5 pF, C₁ = 14 fF y C_L = 20 pF, un cambio de 10 fF en la carga mueve la frecuencia 0,1 ppm. La sensibilidad crece cuanto menor es la carga: CTS da 48 ppm/pF con 10 pF y 16 ppm/pF con 20 pF. Es un defecto si los condensadores derivan, y una herramienta si se controlan. Los chips de radio integran bancos de condensadores conmutables para ajustar la frecuencia del cuarzo hasta ±20 ppm (Nordic).

**La temperatura.** El cuarzo cambia de dimensiones y de rigidez con la temperatura, y la frecuencia se mueve. El ángulo de corte decide cuánto:

- El corte AT tiene una curva cúbica con un punto de inflexión entre 25 y 35 °C (Corning/Tele Quarz). Un oscilador sin compensar (XO) varía unos ±10 ppm entre −45 y +100 °C (Vig).
- El diapasón de 32 768 Hz tiene una curva parabólica con el máximo hacia 25 °C y un coeficiente de unos −0,035 ppm/°C² (Microchip, Vig). Siempre va más lento lejos de 25 °C, tanto en frío como en calor.
- Un oscilador compensado en temperatura (TCXO) mide la temperatura y corrige la frecuencia. Mejora la curva del cristal unas 20 veces y queda en torno a ±1 ppm (Vig).
- Un oscilador en horno (OCXO) mantiene el cristal a temperatura constante. Mejora la curva más de 1000 veces, pero gasta mucho y abulta (Vig).

**El envejecimiento.** La frecuencia deriva despacio durante años. Las causas son la contaminación que se deposita sobre la lámina (alrededor de 1 ppm por cada capa de una molécula de espesor, según Vig), la relajación de tensiones en el montaje y los electrodos, y los cambios dentro de la cápsula. Lo normal es menos de 2 ppm al año en cápsula metálica (Corning/Tele Quarz). La deriva es logarítmica: ±1 ppm el primer año se convierten en unos ±3 ppm a los diez años (CTS).

### 3. Parámetros que importan

Una parte por millón (1 ppm) es un error relativo de 10⁻⁶. A 10 MHz son 10 Hz. A 5 GHz son 5 kHz. En un día de 86 400 s son 0,086 s.

| Cristal u oscilador | Frecuencia típica | Estabilidad típica | Fuente |
|---|---|---|---|
| Diapasón de reloj | 32 768 Hz | −0,035 ppm/°C² alrededor de 25 °C | Microchip, Vig |
| Cristal AT, tolerancia de fábrica a 25 °C | 1 a decenas de MHz | ±10 a ±100 ppm (±5 ppm posible) | CTS |
| XO (sin compensar) | MHz | ±10 ppm entre −45 y +100 °C | Vig |
| TCXO | MHz | ~±1 ppm | Vig |
| OCXO | MHz | ~10⁻⁸ | Vig |
| Envejecimiento de un cristal en cápsula metálica | — | < 2 ppm/año | Corning/Tele Quarz |

Y estas son las exigencias de algunas radios. Las cifras de error en hercios son cálculos ilustrativos (ppm × frecuencia):

| Sistema | Exigencia | Qué significa |
|---|---|---|
| WiFi en 5 GHz | Portadora a ±20 ppm (IEEE 802.11, citado por Nordic) | Hasta ±100 kHz a 5 GHz |
| Bluetooth LE | Portadora a ±40 ppm; reloj de reposo a ±500 ppm (TI) | ±98 kHz a 2,44 GHz |
| Móvil 5G | ±0,1 ppm respecto a la portadora recibida de la estación base, medido en 1 ms (TS 38.101-1, 6.4.1) | ±350 Hz a 3,5 GHz |
| Estación base 5G de área amplia | ±0,05 ppm, medido en 1 ms (TS 38.104, 6.5.1) | ±175 Hz a 3,5 GHz |

Para ver por qué importan: en 802.11ax las subportadoras están separadas 78,125 kHz, y en 5G a menudo 30 kHz ([artículo 00·05](05-PorQueWiFiY5GRepartenLaSenalEnSubportadoras.md)). Un error de 20 ppm en 5 GHz equivale a más de una separación de subportadora del WiFi 6. Un cuarzo con 10 ppm de error a 3,5 GHz se desviaría 35 kHz, más que la separación de 30 kHz del 5G. Por eso los receptores estiman y corrigen el desfase de frecuencia, y por eso el móvil no puede fiarse de su cuarzo sin más.

Para un reloj, la cuenta es directa. Un error de 20 ppm son 1,7 s al día, unos 52 s al mes. Un diapasón a 0 °C se aleja 25 °C de su punto óptimo: −0,035 × 25² ≈ −22 ppm, unos 1,9 s al día de retraso (cálculo ilustrativo).

### 4. Diagrama o flujo

```text
                 ┌──────── bucle del oscilador (fase total = 2π·n) ────────┐
                 │                                                          │
   ruido ──► [amplificador] ──► [cristal: L₁ C₁ R₁ ∥ C₀] ──► [C_L] ──────────┘
                 │                 Q ≈ 10⁴…10⁶
                 ▼
     referencia de cuarzo, p. ej. 26 MHz (error de decenas de ppm)
                 │
                 ▼
     [PLL: VCO de GHz ÷ N, comparado con la referencia]
                 │   el error relativo se conserva: 10 ppm en 26 MHz = 10 ppm en 3,5 GHz
                 ▼
     portadora de radio (WiFi, Bluetooth, 5G)
                 ▲
                 │ corrección de frecuencia
     [el móvil mide la portadora de la estación base (±0,05 ppm)]
                 └─► ajusta la carga del cristal o compensa en digital ─► ±0,1 ppm
```

## Límites, excepciones y casos reales

- **El cuarzo es estable, no exacto.** Su virtud es la estabilidad a corto plazo y la repetibilidad. La frecuencia absoluta sale de fábrica con decenas de ppm de tolerancia (CTS) y luego cambia con la temperatura y los años. Para tener exactitud hace falta una referencia externa: la estación base, los satélites GPS o un servidor de hora.
- **El móvil corrige el cuarzo con la red.** La exigencia de ±0,1 ppm del 5G está definida respecto a la portadora que recibe de la estación base (TS 38.101-1). El móvil no necesita un cuarzo de 0,1 ppm. Necesita medir bien la frecuencia que le llega y ajustar la suya. La estación base, a su vez, tiene una referencia de ±0,05 ppm (TS 38.104).
- **El GPS trata el cuarzo como una incógnita.** El receptor no se fía de su reloj de cuarzo: resuelve su desfase junto con la posición, como se explica en [¿Cómo calcula un receptor GPS su posición?](../05_Geolocalizacion/01-ComoCalculaElGPSTuPosicion.md).
- **El reloj de reposo es poco preciso a propósito.** El diapasón de 32 768 Hz consume muy poco, pero lejos de 25 °C deriva decenas de ppm. Bluetooth LE admite hasta ±500 ppm en ese reloj. A cambio, un aparato con un reloj de reposo peor tiene que despertarse antes para no perderse un mensaje, y eso cuesta energía (TI).
- **El circuito también cuenta.** La capacidad de las pistas de la placa forma parte de la carga del cristal. Una carga distinta de la especificada desplaza la frecuencia varias ppm (CTS, Vig). Excitar el cristal con demasiada potencia lo vuelve no lineal y empeora su ruido (Vig).
- **Golpes y vibración.** El cuarzo es sensible a la aceleración: un golpe o una vibración modulan levemente su frecuencia (Vig). En un móvil no suele importar, pero en equipos de navegación sí.
- **Hay alternativas.** Existen resonadores MEMS de silicio con compensación electrónica y, en el extremo contrario, relojes atómicos de rubidio o cesio con Q de 10⁷ a 10⁸ (Vig). Este artículo no los compara: el cuarzo sigue siendo la referencia más común en los aparatos de consumo, aunque esa afirmación no se ha verificado con datos de mercado.

## Consecuencias prácticas

- **Un reloj de cuarzo adelanta o atrasa unos segundos al mes.** Con 20 ppm son unos 52 s al mes. Por eso el reloj del móvil se pone en hora con la red o con internet, y el de un horno no.
- **El frío y el calor desajustan los relojes de diapasón.** Siempre los retrasan, porque la parábola cae hacia los dos lados. Un reloj que vive cerca de 25 °C va mejor que uno al aire libre en invierno.
- **El WiFi y el Bluetooth funcionan entre aparatos con cuarzos distintos.** Las normas dejan un margen de decenas de ppm y los receptores corrigen el desfase de frecuencia en cada trama. Sin esa corrección, las subportadoras de 78,125 kHz o 30 kHz se mezclarían.
- **Un móvil recién encendido tarda más en conectarse en condiciones extremas.** Si su referencia está lejos de la frecuencia nominal, tiene que buscar la señal de la estación base en una franja más ancha. Esta relación es una consecuencia del mecanismo; no se ha medido en una fuente primaria para este artículo.
- **Los diseñadores eligen la referencia por la exigencia de la radio.** Un sensor Bluetooth puede usar un cristal barato y un diapasón. Una radio 5G necesita una referencia ajustable, compensada en temperatura o corregida digitalmente, y la corrección continua con la red.

## Preguntas frecuentes

### ¿Precisión y estabilidad son lo mismo?

No. La precisión (o tolerancia) dice lo cerca que está la frecuencia del valor nominal, por ejemplo ±20 ppm a 25 °C. La estabilidad dice cuánto cambia con la temperatura, el tiempo o la tensión. Un cuarzo puede estar desviado 15 ppm y mantener esa desviación casi constante durante horas. Para muchas tareas eso es más útil que una precisión alta que fluctúa, porque un desvío constante se puede medir y corregir.

### ¿Qué es un TCXO y por qué lo usan algunos aparatos?

Es un oscilador de cuarzo con un sensor de temperatura y un circuito que corrige la frecuencia según la curva del cristal. Deja la variación en torno a ±1 ppm (Vig), frente a unos ±10 ppm sin compensar. Algunos chips logran algo parecido con un cristal normal: miden la temperatura y ajustan en digital los condensadores de carga.

### ¿Un reloj atómico funciona igual?

La idea es la misma: un resonador muy estrecho que obliga al oscilador a quedarse en una frecuencia. Cambia el resonador. En lugar de una lámina mecánica se usa una transición de energía de átomos de rubidio o cesio. Su Q es mucho mayor, de 10⁷ a 10⁸ en los modelos comerciales (Vig). Su frecuencia la fija la física del átomo, no el tallado de una pieza. Aun así, esos relojes usan un oscilador de cuarzo que se corrige con el átomo.

### ¿Por qué 32 768 Hz y no un número redondo?

Porque es una potencia de dos: 2¹⁵. Un contador binario la divide por dos quince veces y obtiene exactamente un pulso por segundo (Vig). Además, una frecuencia baja consume poco al contarla, y un diapasón de ese tamaño cabe en una cápsula de pocos milímetros.

## Fuentes

- J. R. Vig. *Quartz Crystal Resonators and Oscillators for Frequency Control and Timing Applications: A Tutorial*. IEEE Ultrasonics, Ferroelectrics, and Frequency Control Society. Diapositivas 2-2, 2-6 a 2-8, 2-12, 3-28, 3-35 a 3-37, 4-6, 4-40, 5-19, 6-2 y 7-1. Copia consultada: <https://www.pletronics.com/wp-content/uploads/2025/08/Vig_tutorial.pdf> · Ficha: <https://iol.unh.edu/knowledge/quartz-crystal-resonators-and-oscillators-frequency-control-and-timing-applications>
- Corning Frequency Control y Tele Quarz. *Technical Introduction: Crystals*. Worldwide Data Book, 2001. <https://oliverbetz.de/cms/files/Artikel/Quarzoszillator/technicalintro_crystals_e.pdf>
- CTS. *Crystal Basics*. Nota de aplicación. <https://www.mouser.com/pdfDocs/ctsappnote-crystal-basics.pdf>
- Microchip. *32.768 kHz Crystal Oscillator Temperature Drift*. <https://onlinedocs.microchip.com/pr/GUID-7084EBB9-C955-4749-8739-6C52B858DEEB-en-US-3/GUID-99D73706-A33D-4F55-80C9-BBEA97A1FA4D.html>
- Texas Instruments. *Crystal Oscillator and Crystal Selection for the CC13xx, CC26xx, CC23xx, and CC27xx Family of Wireless MCUs* (SWRA495), apartados 3.2.1 y 3.2.2. <https://www.ti.com/document-viewer/lit/html/SWRA495K/GUID-5E702B0C-9F78-4D7A-8B7B-22D5C86CAEBC>
- Nordic Semiconductor. *nRF7002 Product Specification: Clock accuracy considerations*. <https://docs.nordicsemi.com/r/bundle/ps_nrf7002/page/chapters/functional/doc/clock_accuracy.html>
- 3GPP. *TS 38.101-1: NR; User Equipment (UE) radio transmission and reception; Part 1: Range 1 Standalone*. Apartado 6.4.1 (error de frecuencia). <https://www.3gpp.org/ftp/specs/PDF/2026-09/Rel-15/38_series/38101-1-fv0.pdf> · Copia de consulta: <https://itecspec.com/spec/3gpp-38-101-1-6-4-transmit-signal-quality>
- 3GPP / ETSI. *TS 38.104: NR; Base Station (BS) radio transmission and reception*, V18.5.0. Apartado 6.5.1, tabla 6.5.1.2-1. <https://www.etsi.org/deliver/etsi_TS/138100_138199/138104/18.05.00_60/ts_138104v180500p.pdf>
