---
title: "¿Por qué el móvil se queda sin batería de golpe con el frío y la recupera al calentarse?"
section: "08_EnergiaYBaterias"
language: "es"
status: "published"
order: 7
depth: "intermediate"
summary: "El frío no vacía la batería: frena las reacciones que sacan la carga de ella. La resistencia interna de la celda se multiplica, cada pico de consumo hunde más la tensión y el móvil llega antes a la tensión mínima con la que puede funcionar. Con poca carga el margen es pequeño, así que el porcentaje se desploma o el móvil se apaga. La carga sigue dentro y vuelve a estar disponible cuando la celda se calienta."
prerequisites:
  - "Corriente, tensión y la ley de Ohm (V = I · R)"
  - "Cómo estima el móvil su porcentaje de batería (artículo 01 de esta sección)"
translation: "../../EN/08_PowerAndBatteries/07-WhyPhoneBatteriesCollapseInTheCold.md"
---

# ¿Por qué el móvil se queda sin batería de golpe con el frío y la recupera al calentarse?

## Pregunta y encuadre

Un día de invierno, a varios grados bajo cero, el móvil marca un 30 %. Haces una foto y el número cae al 10 %, o el móvil se apaga sin aviso. Al llegar a casa lo enciendes y vuelve a marcar un 25 %. Nadie lo ha cargado. La pregunta de este artículo es concreta: ¿qué ocurre dentro de la celda de ion-litio para que el frío le quite la carga, y por qué se la devuelve al calentarse?

El recorrido va de la química de la celda al número de la pantalla. Pasa por los procesos que frenan el frío, por la caída de tensión que provocan y por la forma en que el indicador de carga traduce esa caída en un porcentaje. Las cifras salen de dos informes de Sandia National Laboratories sobre celdas comerciales, de dos revisiones revisadas por pares, de notas técnicas de Texas Instruments y Analog Devices, y de la documentación de Apple. Quedan fuera la carga con frío, que explica el [artículo 02](02-PorQueLaCargaRapidaSeFrenaAlFinal.md), y el desgaste permanente, que explica el [artículo 05](05-PorQueLaBateriaPierdeCapacidadConLosAnos.md).

La profundidad es intermedia. Basta con la ley de Ohm y con saber que el porcentaje es una estimación, como cuenta el [artículo 01](01-ComoSabeElMovilCuantaBateriaLeQueda.md).

## Respuesta corta

El frío no gasta la carga, sino que frena los procesos que la sacan de la celda: su resistencia interna se multiplica, cada pico de consumo hunde la tensión por debajo del mínimo que necesita el móvil, y la carga que queda dentro solo vuelve a ser útil cuando la celda se calienta.

### Resumen de 60 segundos

1. **Descargar es mover iones.** Para entregar corriente, los iones de litio salen del grafito del ánodo, cruzan el electrolito líquido y entran en el óxido del cátodo. Cada tramo de ese viaje tiene su propia resistencia.
2. **El frío frena todos los tramos.** El electrolito se vuelve más viscoso. Sobre todo, el paso del ion a través de la superficie de cada electrodo se vuelve mucho más lento. En una celda comercial medida por Sandia, la caída de tensión ante el mismo pulso de corriente fue 16 veces mayor a −20 °C que a 25 °C.
3. **La tensión cae más bajo carga.** La tensión que ve el móvil es la de la celda en reposo menos la corriente por la resistencia. Si la resistencia se multiplica, un pico de consumo de la cámara o de la radio hunde la tensión mucho más que antes.
4. **El móvil tiene un mínimo.** Por debajo de cierta tensión, típicamente entre 3,0 V y 3,4 V, los componentes dejan de funcionar. El indicador declara el 0 % al llegar ahí, y el sistema apaga el móvil para protegerlos.
5. **Con poca carga no hay margen.** La tensión en reposo es más baja cuando queda poca carga, y la resistencia es más alta. Por eso el desplome llega con un 20 o 30 % y no con un 80 %.
6. **La carga no se ha ido.** El litio sigue en el grafito. Al calentarse la celda, la resistencia baja, la tensión aguanta y el indicador vuelve a encontrar esa carga.

## Modelo mental

Piensa en una botella de miel llena. Si la pones boca abajo en una cocina templada, la miel sale con un chorro decente. Si la sacas al balcón en enero, sigue llena, pero la miel apenas sale. Si necesitas una cucharada rápida, no la consigues. No falta miel: falta el ritmo al que puede salir. Al volver a la cocina, la misma botella vuelve a servir.

La analogía se rompe en dos puntos. Primero, en la celda lo que más se frena no es el líquido. El electrolito pierde fluidez, pero el freno principal está en la frontera entre el líquido y cada electrodo, donde el ion tiene que soltar las moléculas que lo rodean y entrar en el sólido. Segundo, la botella no se apaga. El móvil sí: no espera a que salga la miel despacio, sino que mira la tensión, y si cae por debajo de su mínimo se desconecta aunque dentro quede mucha carga.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

La secuencia, de la química a la pantalla, es esta:

1. **La celda se enfría.** La temperatura que importa es la de la celda, no la del aire. Un móvil en un bolsillo interior se enfría más despacio que uno en la mano.
2. **Sube la resistencia interna.** Cada proceso que mueve los iones necesita energía para activarse. Con menos energía térmica disponible, todos se frenan, unos mucho más que otros.
3. **Llega un pico de consumo.** La cámara, el flash, el procesador o la radio piden corriente durante milisegundos o segundos.
4. **La tensión se hunde.** La tensión en los bornes es la tensión en reposo (OCV) menos la corriente por la resistencia: V = OCV − I · R. Con R multiplicada, la caída I · R se multiplica igual.
5. **Se cruza el mínimo.** Si V baja de la tensión mínima del sistema, el indicador de carga calcula que ya no queda carga útil y el gestor de energía apaga el móvil para proteger los componentes.
6. **Al calentarse, todo se invierte.** La resistencia baja, la caída I · R se reduce y el indicador recalcula. El litio que no salió sigue en el ánodo.

### 2. Qué hace cada componente

**El electrolito.** Es un disolvente orgánico con una sal de litio disuelta. El disolvente habitual mezcla carbonato de etileno (EC) con carbonatos lineales. El EC puro funde a 36 °C, así que solo se mantiene líquido gracias a la mezcla (Shanbedi et al., apartado 4.2.1.1). Con el frío, la viscosidad sube y los iones se mueven peor (apartado 3.1). Aun así, este tramo no suele ser el que más se frena. En celdas comerciales, Sandia midió que la resistencia del electrolito se mantenía casi constante entre 35 °C y −20 °C, y solo se multiplicaba por 2 o 3 a −40 °C (SAND98-2844C).

**La capa superficial del ánodo (SEI).** Es una película fina que se forma sobre el grafito en los primeros ciclos. El ion la atraviesa en cada carga y descarga. En electrolitos con EC, su resistencia puede dominar entre −15 °C y 25 °C (Shanbedi et al., apartado 3.4).

**La transferencia de carga.** En la frontera entre el electrolito y el electrodo, el ion se desprende de las moléculas de disolvente que lo rodean y entra en el sólido. Ese paso, la desolvatación, tiene una energía de activación de unos 50 kJ/mol en electrolitos de carbonatos, frente a unos 20 kJ/mol para el paso por la SEI (Shanbedi et al., apartado 3.2, citando a Xu y coautores). Por debajo de −20 °C, esta resistencia llega a ser casi toda la resistencia de la celda.

**La difusión dentro de los electrodos.** Una vez dentro, el litio tiene que moverse por el interior de cada partícula. También se frena con el frío. La revisión de Luo y coautores señala que la cinética de entrada y salida del litio en el ánodo gobierna buena parte del comportamiento a baja temperatura (Luo et al.).

**El indicador de carga.** Es el chip del [artículo 01](01-ComoSabeElMovilCuantaBateriaLeQueda.md). No mide la carga química, sino la que se puede sacar antes de llegar a la tensión mínima con el consumo y la temperatura actuales. Texas Instruments lo dice de forma explícita: la capacidad útil es menor con corrientes altas y con temperaturas bajas por la caída I · R, que hace que se alcance antes la tensión de corte (SLUA364, apartado 1).

**El gestor de energía.** Vigila la tensión. Apple explica que los componentes electrónicos necesitan una tensión mínima para funcionar. Cuando el sistema ya no puede sostenerla, apaga el aparato para protegerlos (Apple, 101575).

### 3. Parámetros que importan

**Cuánto se multiplica la resistencia.** Sandia aplicó pulsos de 1 s y 100 mA a una celda cilíndrica comercial de Panasonic de formato 17500 y 780 mAh (SAND98-2844C, tabla 1). La caída de tensión fue de 16 mV a 25 °C, de 258 mV a −20 °C y de 674 mV a −40 °C. Dividiendo entre la corriente, la resistencia aparente pasa de 0,16 Ω a 2,58 Ω y a 6,74 Ω: unas 16 y 42 veces más (cálculo de este artículo). En las mismas celdas, la resistencia de la interfaz entre el ánodo y el electrolito se multiplicó por diez entre la temperatura ambiente y −20 °C.

**Por qué crece tan deprisa.** Un proceso con energía de activación se frena según la ley de Arrhenius. Con 50 kJ/mol, la de la desolvatación, el proceso va unas 6 veces más lento a 0 °C que a 25 °C y unas 36 veces más lento a −20 °C. Con 20 kJ/mol, la del paso por la SEI, las cifras son unas 2 y 4 veces. El cálculo es de este artículo y es ideal: una celda real suma varios procesos con energías distintas. Pero explica por qué el frío no resta resistencia de forma lineal, sino que la multiplica, y por qué el tramo con más energía de activación acaba mandando.

**La tensión mínima del sistema.** Analog Devices recomienda fijar la tensión de vacío en el valor al que dejan de funcionar los componentes del sistema. El rango típico va de 3,0 V a 3,4 V. Añade que las curvas de descarga del litio caen bruscamente cerca del vacío, así que bajar de 3,0 V aporta poco (Analog Devices, «How should I choose VEmpty»). El indicador MAX17055 arranca con 3,3 V por defecto (guía de usuario, apartado 1.9.1.1).

**El margen depende de la carga.** Apple indica que la impedancia sube de forma temporal con poca carga y con frío, y que los apagados inesperados son más probables en esas condiciones (Apple, 101575). Las dos cosas se suman: con poca carga, la OCV está más cerca del mínimo y la resistencia es mayor.

**Un ejemplo con números redondos.** El ejemplo es de este artículo, no una medida de ningún móvil. Supón que a 25 °C un pico de consumo hace caer la tensión 0,1 V y que el frío multiplica esa caída por 6 a 0 °C, como en el cálculo de Arrhenius anterior. Con la celda bastante llena, OCV = 4,0 V, la tensión baja a 3,4 V y supera el mínimo de 3,3 V. Con la celda baja, OCV = 3,7 V, la tensión cae a 3,1 V y el móvil se apaga. La celda baja todavía tenía carga. Lo que no tenía era margen de tensión.

| Parámetro | Valor | Escenario y fuente |
|---|---|---|
| Caída ante un pulso de 100 mA | 16 mV a 25 °C · 258 mV a −20 °C · 674 mV a −40 °C | Celda Panasonic 17500 de 780 mAh, pulsos de 1 s (Sandia, SAND98-2844C) |
| Resistencia del electrolito | casi constante de 35 a −20 °C · ×2 a ×3 a −40 °C | Celdas comerciales pequeñas (Sandia, SAND98-2844C) |
| Resistencia de la interfaz del ánodo | ×10 entre temperatura ambiente y −20 °C | Mismo estudio (Sandia, SAND98-2844C) |
| Energía de activación | ≈ 50 kJ/mol desolvatación · ≈ 20 kJ/mol paso por la SEI | Electrolitos binarios de carbonatos (Shanbedi et al., apartado 3.2) |
| Punto de fusión del EC | 36 °C | Disolvente puro (Shanbedi et al., apartado 4.2.1.1) |
| Tensión de vacío | típica 3,0-3,4 V · 3,3 V por defecto en MAX17055 | Analog Devices, nota sobre VEmpty y guía de usuario del MAX17055 |
| Temperatura ambiente de uso | 0 a 35 °C · almacenamiento de −20 a 45 °C | iPhone y iPad (Apple, 118431) |

### 4. Diagrama o flujo

```text
  frío en la celda
        │
        ▼
  electrolito más viscoso ─┐
  paso por la SEI más lento ├──► resistencia interna R se multiplica
  desolvatación más lenta  ─┤
  difusión en los electrodos┘
        │
        ▼
  pico de consumo I  ──►  V = OCV − I · R  cae mucho más
        │
        ├── OCV alta (mucha carga):  V sigue por encima del mínimo ──► funciona
        │
        └── OCV baja (poca carga):   V cruza el mínimo (≈ 3,0-3,4 V)
                    │
                    ▼
        indicador: carga útil ≈ 0 %   ──►  gestor de energía apaga el móvil
                    │
                    ▼
        la celda se calienta ──► R baja ──► V aguanta ──► vuelve el porcentaje
        (el litio no salió del ánodo: la carga seguía dentro)
```

## Límites, excepciones y casos reales

**La temperatura de la celda no es la del aire.** El rango de 0 a 35 °C que da Apple es de temperatura ambiente (Apple, 118431). La celda tarda en enfriarse, y al descargar se calienta un poco sola, porque la corriente disipa I² · R dentro de ella. Un móvil en uso dentro de un bolsillo puede estar bastante por encima del ambiente. Uno olvidado en el coche toda la noche, no.

**No hay un único culpable.** Los estudios no coinciden en qué interfaz manda. El informe de Sandia de 1998 atribuye el aumento sobre todo a la interfaz del ánodo y a su SEI (SAND98-2844C). Otro informe de Sandia de 1999, con celdas 18650 de tres fabricantes, concluye que la causa principal era la impedancia entre el cátodo y el electrolito (SAND99-2048J). La revisión de 2025 sitúa a la SEI como dominante por encima de unos −20 °C y a la transferencia de carga por debajo (Shanbedi et al., apartado 3.4). Depende de la química, del electrolito y del diseño de cada celda.

**Las cifras de Sandia no son de un móvil.** Son de celdas cilíndricas de finales de los noventa. Una celda de móvil actual tiene otra química, otro electrolito y más capacidad, así que su resistencia en valor absoluto es distinta. Lo que se mantiene es el orden de magnitud del efecto: la resistencia interfacial se multiplica, no se suma.

**El indicador se equivoca más con frío.** Texas Instruments señala que a baja temperatura la celda tarda más en relajarse tras un consumo, y que su algoritmo no actualiza la capacidad química por debajo de 10 °C (SLUA364, apartado 2.3). Además, con temperaturas muy bajas y consumo variable, los indicadores Impedance Track pueden pasar de «varios o decenas de por ciento» a cero cerca del final de la descarga, lo que apaga el sistema de golpe (Texas Instruments, SLUAA45). Es exactamente el salto que ve el usuario.

**La edad lo agrava.** Apple explica que el aumento de impedancia por frío o por poca carga es más acusado cuanto mayor es la edad química de la batería (Apple, 101575). Una batería envejecida, con más resistencia de partida (véase el [artículo 05](05-PorQueLaBateriaPierdeCapacidadConLosAnos.md)), cruza antes el mínimo con el mismo frío.

**Descargar con frío no es lo mismo que cargar con frío.** Al descargar, el litio sale del grafito y el frío solo lo frena. Al cargar, tiene que entrar en el grafito, y si no entra a tiempo puede depositarse como metal. En celdas 18650 a −2 °C ya se vio litio depositado con corrientes por encima de 0,5C (Shanbedi et al., apartado 3.3, citando a von Lüders y coautores). Por eso los cargadores recortan o cortan la corriente con frío, como cuenta el [artículo 02](02-PorQueLaCargaRapidaSeFrenaAlFinal.md).

## Consecuencias prácticas

**Para quien usa el móvil.** El porcentaje con frío es la carga que se puede sacar en esas condiciones, no la que hay dentro. Que caiga de golpe al abrir la cámara, o que el móvil se apague con un 20 %, no significa que la batería esté averiada. Apple lo describe como algo temporal: la autonomía vuelve a la normalidad al volver a temperaturas más altas (Apple, 118431). Lo que sí puede dejar daño permanente es cargar la celda fría, no usarla.

**Por qué importa cuánta carga lleves.** Con la batería alta, la tensión en reposo deja margen para absorber la caída extra. Con la batería baja, el mismo frío y el mismo pico de consumo bastan para cruzar el mínimo. El frío castiga sobre todo el último tramo de la descarga.

**Para quien diseña el aparato.** El apagado por tensión es una protección, no un fallo. Pero se puede retrasar. Reducir los picos de corriente cuando la celda está fría, por ejemplo limitando el flash o la potencia del procesador, reduce la caída I · R. El indicador también necesita un modelo de resistencia que dependa de la temperatura. Texas Instruments guarda para cada estado de descarga un coeficiente de temperatura y corrige la resistencia con una exponencial, R = Ra · exp(Rb · T) (SLUA364, apartado 2.5). Y el MAX17055 entrega una versión filtrada del porcentaje para evitar saltos por cambios bruscos de consumo o de temperatura (guía de usuario, apartado 1.9.4.8).

## Preguntas frecuentes

### ¿El frío gasta la carga de la batería?

No. La carga se queda en el ánodo. Lo que el frío reduce es la parte que se puede sacar antes de que la tensión baje del mínimo. Al calentarse la celda, esa carga vuelve a estar disponible. Por eso el porcentaje puede subir sin haber cargado el móvil.

### ¿Es lo mismo que la pérdida de capacidad por envejecimiento?

No. El envejecimiento es permanente: el litio queda atrapado en reacciones secundarias y no vuelve. El efecto del frío es temporal y desaparece al recuperar la temperatura. Los dos se parecen en que ambos suben la resistencia, y por eso se suman. La diferencia está en el [artículo 05](05-PorQueLaBateriaPierdeCapacidadConLosAnos.md).

### ¿Por qué el porcentaje cae a cero de golpe en vez de bajar poco a poco?

Porque el indicador predice cuánta carga sale antes de llegar a la tensión mínima con el consumo y la temperatura del momento. Cerca del vacío, la tensión en reposo cae deprisa y la resistencia es alta. Un pico de consumo con frío puede llevar la predicción de golpe a cero. Texas Instruments documenta saltos de varias decenas de por ciento a cero en esas condiciones (SLUAA45).

### Si el frío es malo, ¿el calor es bueno?

Solo a corto plazo. Con calor, la resistencia baja y la celda entrega su carga con facilidad. Pero el calor acelera las reacciones secundarias que envejecen la celda, y ese daño no se recupera. Apple sitúa el uso por encima de 35 °C como capaz de dañar la batería de forma permanente, como recoge el [artículo 05](05-PorQueLaBateriaPierdeCapacidadConLosAnos.md).

## Fuentes

- [Nagasubramanian, G., Roth, E. P. e Ingersoll, D. *Electrical and Electrochemical Performance Characteristics of Small Commercial Li-ion Cells*. Sandia National Laboratories, SAND98-2844C, diciembre de 1998](https://www.osti.gov/biblio/2821). Caída de tensión ante pulsos de 100 mA a 25, −20 y −40 °C, resistencia del electrolito frente a la temperatura y aumento de la resistencia de la interfaz del ánodo. [Texto completo en la biblioteca de la Universidad del Norte de Texas](https://digital.library.unt.edu/ark:/67531/metadc673367/m2/1/high_res_d/2821.pdf).
- [Sandia National Laboratories. *Electrical Characteristics of 18650 Li-Ion Cells at Low Temperatures*. SAND99-2048J, agosto de 1999](https://www.osti.gov/biblio/9500-electrical-characteristics-li-ion-cells-low-temperatures). Celdas 18650 de tres fabricantes entre 25 y −40 °C; atribuye la causa principal a la impedancia entre cátodo y electrolito.
- [Shanbedi, M., Shahali, H., Polycarpou, A. A. y Amiri, A. *Advances and future prospects of low-temperature electrolytes for lithium-ion batteries*. EES Batteries 1 (3), 385-426 (2025). DOI: 10.1039/D5EB00013K. Acceso abierto](https://pubs.rsc.org/en/content/articlehtml/2025/eb/d5eb00013k). Viscosidad y conductividad, energías de activación de la desolvatación y de la SEI, qué resistencia domina según la temperatura, depósito de litio al cargar en frío y punto de fusión del EC.
- [Luo, H. et al. *Lithium-Ion Batteries under Low-Temperature Environment: Challenges and Prospects*. Materials 15 (22), 8166 (2022). DOI: 10.3390/ma15228166. Acceso abierto](https://pmc.ncbi.nlm.nih.gov/articles/PMC9698970/). Papel de la cinética del ánodo y del electrolito a baja temperatura; potencial de trabajo del grafito y riesgo de depósito.
- [Texas Instruments — Theory and Implementation of Impedance Track Battery Fuel-Gauging Algorithm in bq20zxx Product Family. Informe de aplicación SLUA364B](https://ti.com/lit/SLUA364). Capacidad útil menor con frío por la caída I · R, modelo exponencial de la resistencia frente a la temperatura, relajación más lenta y límites de aprendizaje por temperatura.
- [Texas Instruments — End of Discharge SOC Jump Elimination. Informe de aplicación SLUAA45, abril de 2020](https://ti.com/document-viewer/lit/html/sluaa45). Saltos del porcentaje a cero al final de la descarga a muy baja temperatura con consumo variable.
- [Analog Devices — How should I choose VEmpty for ModelGauge m5 fuel gauges?](https://ez.analog.com/power/battery-management-system/w/documents/27220/how-should-i-choose-vempty-for-modelgauge-m5-fuel-gauges). Criterio para fijar la tensión de vacío y rango típico de 3,0 a 3,4 V.
- [Analog Devices — MAX17055 User Guide](https://wcm-cce.cldnet.analog.com/media/en/technical-documentation/user-guides/max17055-user-guide.pdf). Registro VEmpty (3,3 V por defecto), compensación del vacío según temperatura y consumo, y porcentaje filtrado.
- [Apple — Batería y rendimiento del iPhone (101575), junio de 2026](https://support.apple.com/en-us/101575). Aumento temporal de la impedancia con frío y con poca carga, tensión mínima de los componentes y apagados para protegerlos.
- [Apple — Si tu iPhone o iPad se calienta o se enfría demasiado (118431), mayo de 2026](https://support.apple.com/118431). Rango de temperatura de uso y de almacenamiento, y recuperación de la autonomía al volver a temperaturas más altas.
