---
title: "¿Qué protege a la batería del móvil si el cargador falla o hay un cortocircuito?"
section: "08_EnergiaYBaterias"
language: "es"
status: "published"
order: 8
depth: "intermediate"
summary: "Además del cargador, una celda de ion-litio lleva un guardián independiente: un chip de protección pequeño y dos transistores en serie con la celda. El chip vigila sin parar la tensión de la celda y la corriente que pasa. Si la tensión sube demasiado corta la carga; si baja demasiado corta la descarga; y si la corriente se dispara corta en menos de un milisegundo. Los dos transistores van enfrentados para poder bloquear cada sentido de la corriente por separado."
prerequisites:
  - "Corriente, tensión y la ley de Ohm (V = I · R)"
  - "Cómo carga el móvil su batería en dos fases (artículo 02 de esta sección)"
translation: "../../EN/08_PowerAndBatteries/08-WhatProtectsABatteryIfTheChargerFails.md"
---

# ¿Qué protege a la batería del móvil si el cargador falla o hay un cortocircuito?

## Pregunta y encuadre

El chip cargador del móvil sabe cuándo parar: sube la tensión hasta su límite y deja caer la corriente, como cuenta el [artículo 02](02-PorQueLaCargaRapidaSeFrenaAlFinal.md). Pero ese chip puede fallar. También puede haber un cable defectuoso, un cortocircuito en una placa dañada o una batería olvidada en un cajón hasta vaciarse. La pregunta de este artículo es concreta: ¿qué corta la corriente de la celda cuando todo lo demás falla, y cómo sabe cuándo hacerlo?

El recorrido va de los límites de la química a un circuito de seis patas. Pasa por los tres fallos que hay que vigilar, por cómo se mide la corriente sin una resistencia dedicada y por qué hacen falta dos transistores y no uno. Las cifras salen de las hojas de datos de dos chips de protección de una celda, el BQ2970 de Texas Instruments y el S-8261 de ABLIC, de la norma de seguridad IEC 62133-2 y de dos artículos revisados por pares sobre sobrecarga y sobredescarga. Quedan fuera el algoritmo de carga normal, que explica el [artículo 02](02-PorQueLaCargaRapidaSeFrenaAlFinal.md), y la estimación del porcentaje, que explica el [artículo 01](01-ComoSabeElMovilCuantaBateriaLeQueda.md).

La profundidad es intermedia. Basta con la ley de Ohm y con saber qué es un transistor usado como interruptor.

## Respuesta corta

Entre la celda y el resto del móvil hay un chip de protección con dos transistores enfrentados en serie: el chip compara sin parar la tensión de la celda y la caída de tensión en esos transistores con unos umbrales fijados en fábrica, y abre el transistor de carga o el de descarga en cuanto se cruza uno de ellos, en segundos para la sobrecarga y en fracciones de milisegundo para un cortocircuito.

### Resumen de 60 segundos

1. **La celda tiene una ventana segura.** Por encima de su tensión máxima, el litio se deposita como metal y el cátodo se vuelve inestable. Muy por debajo de su mínimo, el cobre del ánodo empieza a disolverse. Y una corriente enorme la calienta por dentro.
2. **El cargador no basta.** La norma IEC 62133-2 exige protección de tensión, corriente y temperatura, y aclara que la tensión nominal de carga no cuenta como protección contra sobrecarga.
3. **Hay un guardián aparte.** Un chip pequeño, independiente del cargador, vigila la celda. Consume unos 4 µA, así que puede estar despierto siempre.
4. **Dos interruptores, dos sentidos.** Dos transistores MOSFET van en serie con la celda. Uno corta la carga y el otro la descarga. Van enfrentados porque cada uno, por dentro, tiene un diodo que deja pasar corriente en un sentido aunque esté apagado.
5. **La corriente se mide sin resistencia extra.** El chip lee la pequeña caída de tensión en los propios transistores. Con unos 15 mΩ en total, 7 A producen unos 0,1 V.
6. **Cada fallo tiene su umbral y su espera.** Sobrecarga: entre 3,85 y 4,6 V según la variante, durante alrededor de 1 s. Sobredescarga: entre 2,0 y 3,0 V, durante unos 0,1 s. Cortocircuito: de 0,3 a 0,6 V en los transistores, durante unos 0,25 ms.

## Modelo mental

Piensa en el diferencial del cuadro eléctrico de casa. Cada aparato tiene sus propias protecciones, pero el diferencial está ahí por si fallan. No sabe qué aparato se ha estropeado ni le importa. Solo mide una magnitud, y si se sale de rango, corta. Después hay que rearmarlo.

La analogía se rompe en tres puntos. Primero, el diferencial corta en los dos sentidos a la vez; el chip de protección puede cortar solo la carga y dejar que la celda siga alimentando el móvil, o al revés. Segundo, el diferencial mide fugas de corriente a tierra; el chip mide la tensión de la celda y la corriente total. Tercero, nadie tiene que rearmarlo: se recupera solo cuando desaparece la causa, por ejemplo al retirar el cortocircuito o al conectar un cargador.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

En funcionamiento normal, la secuencia es esta:

1. **Los dos transistores están cerrados.** La corriente pasa libre entre la celda y el móvil en los dos sentidos.
2. **El chip mide dos cosas.** La tensión de la celda, entre sus patas de alimentación, y la tensión en una pata de vigilancia (V− o VM) conectada al lado exterior de los transistores.
3. **Compara con los umbrales.** Cada umbral y cada retardo se fijan en fábrica al elegir la variante del chip.
4. **Arranca un temporizador.** Cruzar un umbral no basta: la condición tiene que durar un tiempo mínimo. Así se ignoran picos breves y ruido.
5. **Abre el transistor que toca.** Si el problema está al cargar, abre el de carga. Si está al descargar, abre el de descarga.
6. **Espera a que desaparezca la causa.** El chip sigue midiendo y vuelve a cerrar el transistor cuando la tensión o la corriente regresan a la zona segura, o cuando detecta que se ha retirado la carga o se ha conectado un cargador.

### 2. Qué hace cada componente

**La celda y su ventana.** La norma IEC 62133-2 define la tensión límite superior de carga como la más alta de la región de funcionamiento que fija el fabricante de la celda (apartado 3.19). Fuera de esa región empiezan los daños. Por arriba, el litio se deposita como metal en el ánodo y forma dendritas que pueden causar microcortocircuitos internos (Zhang et al., 2024). Por abajo, el ánodo sube de potencial hasta que su colector de cobre se disuelve (Guo et al., 2016).

**El chip de protección.** Es un circuito de seis patas en un encapsulado de pocos milímetros. Se alimenta directamente de la celda. En el BQ2970, consume 4 µA típicos en funcionamiento normal (hoja de datos, BQ2970). En el S-8261, 3,5 µA típicos (ABLIC, S-8261). No tiene procesador ni software: son comparadores, una referencia de tensión y temporizadores.

**Los dos transistores MOSFET.** Van en el lado negativo de la celda, en serie y enfrentados. Los dos son de canal N. El chip maneja la puerta de cada uno con una pata propia: CO o COUT para el de carga, DO o DOUT para el de descarga (ABLIC, S-8261; TI, BQ2970).

**El diodo que lleva cada transistor.** Un MOSFET de potencia tiene, por cómo está construido, un diodo interno entre sus extremos. Aunque el transistor esté apagado, ese diodo deja pasar corriente en un sentido. Con un solo transistor no se podría cortar la corriente en los dos sentidos. Con dos enfrentados, cada uno bloquea un sentido. Y el diodo del otro tiene una ventaja: tras una sobrecarga, con el transistor de carga abierto, la descarga sigue pasando por su diodo. El móvil puede seguir funcionando y bajar la tensión de la celda (ABLIC, S-8261).

**La medida de corriente.** No hay una resistencia de medida. El chip lee la tensión entre su pata V− y el negativo de la celda, que es la caída en los dos transistores: corriente por resistencia. La resistencia de los transistores encendidos hace de sensor. En el ejemplo de diseño del BQ2970, un umbral de 100 mV para cortar a 7 A exige unos 14,3 mΩ en total. El ejemplo usa dos transistores de 7,5 mΩ cada uno (TI, BQ2970).

**Los componentes pasivos.** Una resistencia de 470 Ω y un condensador de 0,1 µF filtran la alimentación del chip. Otra resistencia, de unos 2 kΩ, protege la pata de vigilancia si se conecta un cargador al revés (ABLIC, S-8261; TI, BQ2970).

**Dónde va todo esto.** Las hojas de datos presentan estos chips para paquetes de batería de una celda (ABLIC, S-8261). La IEC 62133-2 admite que la protección vaya dentro de la batería o fuera, en el cargador o en el aparato, siempre que el fabricante de la batería pase la información de seguridad (apartado 5.6.1). Qué solución usa cada modelo de móvil no está verificado en este artículo.

### 3. Parámetros que importan

**Sobrecarga.** El BQ2970 se fabrica con umbrales entre 3,85 V y 4,60 V, en pasos de 50 mV y con ±10 mV de precisión a 25 °C. Espera 0,25, 1, 1,25 o 4,5 s según la variante. Se libera cuando la tensión baja 100 mV (TI, BQ2970). El S-8261 ofrece de 3,9 V a 4,5 V, con ±25 mV a 25 °C, y un retardo típico de 1,2 s (ABLIC, S-8261). El umbral se elige por encima de la tensión de fin de carga, para que el chip solo actúe si el cargador falla.

**Sobredescarga.** El BQ2970 ofrece de 2,00 V a 2,80 V, con ±50 mV, y espera de 20 a 144 ms (TI, BQ2970). El S-8261 ofrece de 2,0 V a 3,0 V, con un retardo típico de 144 ms (ABLIC, S-8261). El móvil suele apagarse antes por software, a una tensión mayor, como cuenta el [artículo 07](07-PorQueLaBateriaSeDesplomaConElFrio.md). Este umbral es la red de seguridad por si el consumo sigue con el móvil apagado.

**Sobrecorriente.** Se mide como tensión en los transistores. En descarga, el BQ2970 corta entre 90 y 200 mV durante 8 a 48 ms. En carga, entre 45 y 155 mV durante 4 a 16 ms (TI, BQ2970). El S-8261 tiene dos escalones de descarga: de 0,05 a 0,3 V con unos 9 ms, y 0,5 V fijos con unos 2,24 ms (ABLIC, S-8261).

**Cortocircuito.** El BQ2970 corta a 300, 400, 500 o 600 mV en 250 µs (TI, BQ2970). El S-8261, en unos 320 µs (ABLIC, S-8261). Con los 15 mΩ del ejemplo, 300 mV equivalen a unos 20 A y 600 mV, a unos 40 A. El cálculo es de este artículo e ignora las tolerancias. La resistencia de un MOSFET sube con la temperatura, así que el umbral real en amperios se desplaza.

**El coste de tener el guardián.** Con 4 µA, el chip necesitaría 1 000 000 horas, más de un siglo, para vaciar una celda de 4000 mAh (cálculo de este artículo). Los transistores sí cuestan algo: con 15 mΩ y 2 A de consumo, disipan I² · R = 60 mW.

**El modo de reposo.** Tras una sobredescarga, el chip apaga el transistor de descarga y entra en un modo de bajo consumo: 0,1 µA en los dos chips. Despierta cuando detecta un cargador (TI, BQ2970; ABLIC, S-8261). A 0,1 µA, 1 mAh de carga restante dura unas 10 000 horas, más de un año (cálculo de este artículo).

**Cargar una celda a cero.** Algunas variantes permiten cargar una celda casi vacía y otras lo impiden. El BQ2970 bloquea la carga si la celda está a 0,75 V o menos. El S-8261, con la opción desactivada, a 0,5 V o menos. Las dos hojas de datos advierten que algunos fabricantes de celdas no recomiendan cargar celdas muy descargadas (TI, BQ2970; ABLIC, S-8261).

| Fallo | Umbral | Retardo | Escenario y fuente |
|---|---|---|---|
| Sobrecarga | 3,85-4,60 V (±10 mV) · 3,9-4,5 V (±25 mV) | 0,25-4,5 s · ≈ 1,2 s | BQ2970 · S-8261, según variante |
| Sobredescarga | 2,00-2,80 V · 2,0-3,0 V (±50 mV) | 20-144 ms · ≈ 144 ms | BQ2970 · S-8261 |
| Sobrecorriente de descarga | 90-200 mV · 0,05-0,3 V | 8-48 ms · ≈ 9 ms | Caída en los transistores; BQ2970 · S-8261 |
| Sobrecorriente de carga | −45 a −155 mV | 4-16 ms | BQ2970 |
| Cortocircuito | 300-600 mV (±100 mV) · no indicado | 250 µs · ≈ 320 µs | BQ2970 · S-8261 |
| Consumo del chip | 4 µA · 3,5 µA típicos | — | Funcionamiento normal |
| Consumo en reposo | 0,1 µA | — | Tras una sobredescarga |

### 4. Diagrama o flujo

```text
  celda +  ─────────────────────────────────────────────►  P+  (móvil o cargador)
    │
  [chip de protección]  mide VBAT  y  V− (caída en los transistores)
    │           │ DO                │ CO
    │           ▼                   ▼
  celda −  ──[ MOSFET descarga ]──[ MOSFET carga ]─────────►  P−
                 ◄─diodo              diodo─►
           (deja cargar aunque       (deja descargar aunque
            esté abierto)             esté abierto)

  decisión del chip:
    VBAT > umbral de sobrecarga durante ~1 s      ──► abre MOSFET de carga
    VBAT < umbral de sobredescarga durante ~0,1 s ──► abre MOSFET de descarga
                                                      y entra en reposo (0,1 µA)
    V− > umbral de sobrecorriente durante ms      ──► abre MOSFET de descarga
    V− > umbral de cortocircuito durante ~0,25 ms ──► abre MOSFET de descarga
    causa desaparecida o cargador conectado       ──► vuelve a cerrar
```

## Límites, excepciones y casos reales

**No protege de todo.** El chip vigila tensión y corriente en los bornes. Un cortocircuito interno de la celda, por ejemplo por una dendrita o un golpe, no pasa por los transistores. El chip no lo ve ni puede cortarlo. Por eso la IEC 62133-2 prueba las celdas también con cortocircuito interno forzado, aplastamiento y calor (apartados 7.3.4, 7.3.5 y 7.3.9).

**Un segundo nivel, no siempre.** En paquetes de varias celdas en serie, como los de un portátil, es habitual añadir un segundo chip que, si una celda supera su tensión máxima, funde un fusible y corta la batería para siempre. El BQ2947 de Texas Instruments hace eso con umbrales de 3,85 a 4,6 V y un retardo de unos 1,5 s (TI, BQ2947). Si un móvil de una celda lleva un segundo nivel no está verificado en este artículo.

**Los umbrales son una elección del fabricante.** Las cifras de la tabla son los rangos de las variantes, no las de un móvil concreto. El fabricante del paquete elige la variante según la química de su celda y su tensión máxima de carga.

**La medida de corriente depende de la temperatura.** Como el sensor es la resistencia de los transistores, y esa resistencia cambia con el calor, el umbral en amperios no es exacto. El BQ2970 declara ±10 mV de precisión en el umbral de sobrecorriente a 25 °C y ±100 mV en el de cortocircuito (TI, BQ2970). Basta para distinguir un cortocircuito del consumo normal, no para medir el consumo con precisión; eso lo hace el indicador de carga del [artículo 01](01-ComoSabeElMovilCuantaBateriaLeQueda.md).

**Cuánto daño evita la sobredescarga.** Guo y coautores llevaron celdas de 25 Ah, de formato bolsa y química NCM, por debajo del 0 %. El cobre empezó a disolverse cuando el potencial del ánodo subió a unos 3,4-3,5 V. Las celdas que pararon antes de un −12 % de estado de carga se recargaron sin problema. Por debajo de ese punto, el cobre depositado abrió cortocircuitos internos, y las celdas por debajo de −14,5 % ya no llegaban a 4,2 V (Guo et al., 2016). Son celdas grandes de automoción, no de móvil, pero ilustran por qué hay que cortar antes.

**Cuánto daño evita la sobrecarga.** Zhang y coautores sometieron celdas 18650 de química NCA a ciclos con una ligera sobrecarga, hasta 4,3 V. En celdas nuevas, el calorímetro registró el inicio del autocalentamiento a unos 107 °C y la fuga térmica a unos 175 °C. En las celdas ya degradadas, el autocalentamiento empezó a unos 56 °C (Zhang et al., 2024). Citan además que la estabilidad térmica cae mucho por encima de 4,4 V.

## Consecuencias prácticas

**Para quien usa el móvil.** Un móvil que no enciende tras meses en un cajón puede tener la celda en reposo protegido. El chip ha cortado la descarga para que no siga bajando. Al conectar el cargador, el chip lo detecta y deja pasar la carga. Si la celda ha caído por debajo del umbral de carga a cero, la variante puede impedir la carga: es una decisión de seguridad, no una avería del cargador.

**Por qué dejarlo enchufado toda la noche no sobrecarga la celda.** La primera barrera es el cargador. La segunda es este chip, que corta la carga si la tensión cruza su umbral durante más de un segundo. El chip no tiene software: son comparadores y temporizadores, así que un fallo del sistema operativo no lo desactiva.

**Para quien diseña el aparato.** Los transistores se eligen por su resistencia, porque fijan a la vez la pérdida de energía y el umbral de corriente en amperios. Bajar la resistencia reduce el calor, pero obliga a bajar los umbrales en milivoltios para cortar a la misma corriente. El ejemplo de TI parte justo de esa cuenta: 100 mV entre 7 A da el presupuesto de 14,3 mΩ (TI, BQ2970). Y el umbral de sobrecarga se elige con margen sobre la tensión de fin de carga, porque la IEC 62133-2 no acepta la tensión nominal del cargador como protección (apartado 5.6.2).

## Preguntas frecuentes

### ¿Es lo mismo que el chip cargador?

No. El cargador regula: decide cuánta corriente entra y cuándo parar, como cuenta el [artículo 02](02-PorQueLaCargaRapidaSeFrenaAlFinal.md). El chip de protección no regula nada. Solo abre o cierra dos interruptores cuando una medida se sale de rango. Es independiente a propósito: si el cargador falla, el guardián sigue ahí.

### ¿Es lo mismo que el indicador de carga?

No. El indicador de carga del [artículo 01](01-ComoSabeElMovilCuantaBateriaLeQueda.md) cuenta culombios con precisión y estima el porcentaje. El chip de protección no cuenta nada ni guarda historia. Compara con umbrales fijos y actúa.

### ¿Por qué no usar un fusible en lugar de transistores?

Porque un fusible solo sirve una vez y no distingue sentidos. Los transistores cortan y vuelven a cerrar tantas veces como haga falta, y cortan carga y descarga por separado. Donde se quiere un corte definitivo, como en el segundo nivel de los paquetes de varias celdas, sí se usa un fusible (TI, BQ2947).

### ¿Por qué el móvil se apaga antes de que actúe la protección de sobredescarga?

Porque el sistema fija su propio mínimo, más alto, para que los componentes funcionen y para dejar margen a la celda. La protección del chip está más abajo, hacia 2,0-3,0 V, y solo actúa si algo sigue consumiendo con el móvil apagado o si el apagado por software falla.

## Fuentes

- [Texas Instruments — BQ2970, BQ2971, BQ2972, BQ2973: protector de baterías de ion-litio y polímero de litio de una celda. Hoja de datos SLUSBU9I, agosto de 2024](https://www.ti.com/lit/gpn/bq2970). Umbrales y retardos de sobrecarga, sobredescarga, sobrecorriente y cortocircuito; medida de corriente en los transistores; consumo normal y en reposo; carga de celdas a cero; ejemplo de diseño con 7 A y 14,3 mΩ.
- [ABLIC — S-8261 Series: chip de protección de baterías de ion-litio de una celda. Hoja de datos, septiembre de 2023](https://www.ablic.com/en/doc/datasheet/battery_protection/S8261_E.pdf). Circuito estándar con dos transistores de canal N, retardos típicos, diodo interno tras una sobrecarga, opciones de carga a cero y consumo. [Página del producto](https://www.ablic.com/en/semicon/datasheets/power-management-ic/lithium-ion-battery-protection-ic/s-8261/).
- [Texas Instruments — BQ2947: protección de sobretensión de segundo nivel para paquetes de 2 a 4 celdas en serie. Hoja de datos SLUSB15J, mayo de 2021](https://ti.com/lit/gpn/bq2947). Protección de segundo nivel que funde un fusible en paquetes de varias celdas.
- [IEC 62133-2:2017 — Requisitos de seguridad para celdas y baterías secundarias de litio selladas y portátiles. Parte 2: sistemas de litio. Muestra del texto](https://cdn.standards.iteh.ai/samples/21479/64165776fdae47ef8668043df988b073/IEC-62133-2-2017.pdf). Definición de tensión límite superior de carga, requisitos de protección de tensión, corriente y temperatura, y lista de ensayos. [Ficha en IECEE](https://www.iecee.org/certification/iec-standards/iec-62133-22017).
- [Guo, R. et al. *Mechanism of the entire overdischarge process and overdischarge-induced internal short circuit in lithium-ion batteries*. Scientific Reports 6, 30248 (2016). Acceso abierto](https://www.nature.com/articles/srep30248). Disolución del cobre del ánodo, depósito en los electrodos y cortocircuito interno según la profundidad de la sobredescarga.
- [Zhang, Z., Ji, C. y Wang, Y. *Failure Mechanism and Thermal Runaway in Batteries during Micro-Overcharge Aging at Different Temperatures*. Materials 17 (9), 2125 (2024). DOI: 10.3390/ma17092125. Acceso abierto](https://pmc.ncbi.nlm.nih.gov/articles/PMC11084451). Depósito de litio y dendritas con sobrecarga ligera, y temperaturas de inicio de la fuga térmica en celdas nuevas y degradadas.
