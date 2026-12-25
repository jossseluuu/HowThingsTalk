---
title: "¿Por qué la batería del móvil guarda menos carga a medida que envejece?"
section: "08_EnergiaYBaterias"
language: "es"
status: "published"
order: 5
depth: "intermediate"
summary: "Una batería de ion-litio pierde capacidad porque el litio que debería ir y venir entre los electrodos se va quedando atrapado, y porque los propios electrodos pierden material útil. La causa principal es una capa que crece sobre el ánodo de grafito consumiendo litio y electrolito. Crece más deprisa con calor, con la batería muy llena durante mucho tiempo y con ciclos profundos. Además, la resistencia interna sube, y eso recorta todavía más la carga que se puede sacar."
prerequisites:
  - "Qué es un miliamperio-hora (mAh)"
  - "Cómo estima el móvil su porcentaje de batería (artículo 01 de esta sección)"
  - "Por qué la carga rápida se frena al final (artículo 02 de esta sección)"
translation: "../../EN/08_PowerAndBatteries/05-WhyABatteryHoldsLessChargeAsItAges.md"
---

# ¿Por qué la batería del móvil guarda menos carga a medida que envejece?

## Pregunta y encuadre

Un móvil nuevo aguanta el día con margen. Dos o tres años después, con el mismo uso, llega justo. El ajuste de «estado de la batería» marca un 85 % o un 80 %. Nada se ha roto y la batería sigue cargando hasta el 100 %. La pregunta de este artículo es concreta: ¿qué cambia dentro de una celda de ion-litio para que guarde menos carga, y por qué unas condiciones la desgastan más que otras?

El recorrido va de la química de los electrodos a lo que el usuario ve en pantalla. Las explicaciones salen de tres trabajos revisados por pares: una revisión sobre degradación del Imperial College y otros centros (Edge et al., 2021), un artículo sobre cómo diagnosticar la degradación (Birkl et al., 2017) y un estudio de envejecimiento en almacenamiento (Keil et al., 2016). Las cifras de ciclos salen de un ensayo de Sandia National Laboratories con celdas comerciales (Preger et al., 2020) y de la documentación de Apple. Quedan fuera la seguridad (incendios, fuga térmica), el reciclaje y la química de las baterías de estado sólido. No es una guía para alargar la vida de la batería ni compara modelos.

Profundidad intermedia. Ayuda saber qué es un miliamperio-hora y cómo calcula el móvil su porcentaje, que se explica en el [artículo 01](01-ComoSabeElMovilCuantaBateriaLeQueda.md). El depósito de litio metálico durante la carga rápida aparece en el [artículo 02](02-PorQueLaCargaRapidaSeFrenaAlFinal.md); aquí solo se recoge como una causa más de desgaste.

## Respuesta corta

La batería pierde capacidad porque, con cada hora y cada ciclo, parte del litio que transporta la carga queda atrapado en reacciones secundarias y parte del material de los electrodos deja de funcionar; el calor, el tiempo con la batería muy llena y los ciclos profundos aceleran las dos cosas.

### Resumen de 60 segundos

Una celda de ion-litio guarda energía moviendo iones de litio entre dos electrodos. Al cargar, el litio sale del cátodo, un óxido metálico, y entra en el ánodo, de grafito. Al descargar, vuelve. La capacidad es cuánto litio puede hacer ese viaje.

El problema es que el grafito cargado trabaja a un potencial en el que el electrolito no es estable. El electrolito reacciona en la superficie del grafito y forma una película sólida llamada SEI (*solid electrolyte interphase*, interfase de electrolito sólido). Esa película es necesaria: protege el grafito. Pero se construye con litio que ya no volverá a transportar carga. Se forma en el primer ciclo, con una pérdida de en torno al 10 % de la capacidad, y después sigue creciendo despacio durante toda la vida de la celda.

Ese crecimiento depende del tiempo, no solo del uso. Por eso una batería envejece aunque esté guardada en un cajón. Va más rápido con calor y con la batería llena, porque entonces el grafito está más cargado de litio y su potencial es más bajo.

A eso se suman otros daños. Las partículas de los electrodos se hinchan y encogen en cada ciclo, y acaban agrietándose. El cátodo pierde estructura y metales. Y la resistencia interna sube. Con más resistencia, la tensión cae antes bajo consumo y el móvil se queda sin carga útil antes de agotar la que queda dentro.

## Modelo mental

Imagina dos almacenes unidos por un camino, y un número fijo de cajas que van y vienen entre ellos. Las cajas son el litio. Llevar todas las cajas de un almacén al otro es cargar o descargar la batería.

En uno de los almacenes, el suelo está húmedo y pegajoso. Cada caja que pasa por él deja una parte pegada al suelo para siempre. Con el tiempo el suelo se cubre de una capa seca que protege, y ya se pega menos. Pero nunca deja de pegarse del todo. Además, con cada viaje las estanterías se mueven un poco y algunas se rompen. Lo que se guardaba en ellas ya no se puede usar.

La analogía se rompe en dos puntos. Primero, las cajas no se pierden solo al moverse. Se pierden aunque estén quietas, y más cuanto más tiempo pasan en el almacén pegajoso. En la celda, ese almacén es el grafito: una batería llena y guardada a 40 °C envejece sin hacer ningún ciclo. Segundo, en los almacenes perder cajas no hace más difícil mover las que quedan. En la celda, las capas y grietas también suben la resistencia interna. Eso no solo quita capacidad: hace que la que queda sea más difícil de sacar con un consumo alto o con frío.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

Birkl y coautores ordenan el desgaste en tres **modos**. Son la forma de agrupar lo que se puede medir desde fuera (Birkl et al.):

1. **Pérdida de inventario de litio (LLI, *loss of lithium inventory*).** El litio se consume en reacciones secundarias, sobre todo en el crecimiento de la SEI, o queda atrapado en partículas aisladas. Ya no puede ir y venir entre los electrodos.
2. **Pérdida de material activo del ánodo (LAM del electrodo negativo).** Parte del grafito ya no puede alojar litio: se ha agrietado, ha perdido contacto eléctrico o está cubierto por capas que no conducen.
3. **Pérdida de material activo del cátodo (LAM del electrodo positivo).** El óxido metálico pierde orden en su estructura, se agrieta o pierde contacto.

Los tres reducen la capacidad. Además, la resistencia interna sube, lo que reduce la potencia que la celda puede entregar. Edge y coautores tratan ese aumento de impedancia como un modo más (Edge et al., «Mechanisms of battery degradation»).

Detrás de cada modo hay **mecanismos** físicos y químicos concretos. Un mismo mecanismo puede alimentar varios modos. Una grieta, por ejemplo, desconecta material y a la vez deja superficie nueva donde crece más SEI.

### 2. Qué hace cada componente

**El ánodo de grafito y la SEI.** El grafito cargado trabaja por debajo de la ventana de estabilidad electroquímica del electrolito (Edge et al., «SEI layer growth»). El electrolito se reduce en su superficie y forma la SEI. La primera capa se forma en el primer ciclo y cuesta en torno a un 10 % de la capacidad. Después la capa sigue creciendo. Su ritmo es aproximadamente proporcional a la raíz cuadrada del tiempo: cuanto más gruesa es, más despacio crece. La temperatura alta lo acelera, porque acelera la difusión (Edge et al.). Cada molécula de SEI nueva contiene litio que sale del inventario útil. Es el modo LLI.

**El estado de carga importa por el ánodo.** Keil y coautores guardaron tres tipos de celdas comerciales 18650 con ánodo de grafito durante 9 a 10 meses. Usaron 16 estados de carga entre el 0 % y el 100 % y tres temperaturas: 25, 40 y 50 °C (Keil et al.). La pérdida de capacidad no subía de forma suave con el estado de carga. Formaba escalones, con mesetas de más del 20 o 30 % de anchura. El salto más marcado aparecía en torno al 60 % de carga en las celdas NCA y NMC, y por encima del 70 % en las LFP. Ese salto coincide con el punto en que el grafito pasa a estar más de medio lleno de litio, cuando su potencial baja otro escalón. Los autores concluyen que un potencial bajo del ánodo es el principal motor de la pérdida de capacidad en reposo, porque favorece la reducción del electrolito y el crecimiento de la SEI. La pérdida era sobre todo de litio ciclable, con poco o ningún daño en los electrodos.

**El depósito de litio metálico.** Con frío, con corriente de carga alta o con el grafito casi lleno, parte del litio se deposita como metal sobre el ánodo en vez de entrar en él. Es el mecanismo del [artículo 02](02-PorQueLaCargaRapidaSeFrenaAlFinal.md). Una parte se recupera en la descarga siguiente. Otra queda aislada por la SEI que crece encima y se convierte en «litio muerto», que ya no vuelve (Edge et al., «Lithium plating»). Birkl y coautores lo cuentan dentro de la pérdida de inventario de litio.

**Las grietas en las partículas.** Los electrodos son polvos de partículas micrométricas. Al entrar el litio, la red cristalina se expande. En el grafito totalmente cargado (LiC₆) el cambio de volumen es del 12 % (Edge et al., tabla 1). Ciclo a ciclo, esa respiración rompe partículas. Un trozo que pierde contacto eléctrico deja de contar: es pérdida de material activo. Y la superficie recién abierta queda expuesta al electrolito, donde se forma más SEI. Las grietas empeoran por encima de unos 45 °C, a 0 °C o menos, con corrientes altas y con descargas profundas (Edge et al., «Particle fracture»).

**El cátodo.** En los cátodos de óxidos laminares, la estructura se reorganiza poco a poco en fases que ya no alojan litio, y libera oxígeno. Ese oxígeno oxida el electrolito y produce CO₂ y CO. Además, trazas de ácido fluorhídrico, que se forma cuando la sal del electrolito encuentra humedad, disuelven metales del cátodo. Esos metales viajan al ánodo y catalizan una SEI más gruesa. La disolución empeora con temperatura alta y con tensión alta, es decir, con la batería muy llena (Edge et al., «Positive electrode structural change and decomposition»). Keil y coautores solo vieron un papel claro de la tensión alta por encima del 90 % de carga en NCA y al 100 % en NMC.

**La resistencia interna.** La SEI más gruesa, las partículas desconectadas y el electrolito consumido dificultan el paso de iones y electrones. La resistencia sube. Apple lo describe así: la impedancia de la batería puede aumentar con su edad química (Apple, «Batería y rendimiento del iPhone»).

### 3. Parámetros que importan

| Parámetro | Valor | Escenario y fuente |
|---|---|---|
| Pérdida al formarse la SEI | ≈ 10 % de la capacidad | primer ciclo de la celda (Edge et al.) |
| Ritmo de crecimiento de la SEI | ∝ √t, más rápido con calor | revisión de Edge et al.; confirmado en almacenamiento por Keil et al. |
| Cambio de volumen del grafito | 12 % | grafito totalmente litiado, LiC₆ (Edge et al., tabla 1) |
| Escalón de envejecimiento en reposo | ≈ 60 % de carga (NCA, NMC) · > 70 % (LFP) | 18650 comerciales guardadas a 25, 40 y 50 °C durante 9-10 meses (Keil et al.) |
| Pérdida en reposo, LFP | ≈ 0,2 puntos/mes a 25 °C · ≈ 0,5 puntos/mes a 50 °C | mismo estudio (Keil et al.) |
| Ciclos completos equivalentes hasta el 80 % | NMC 200-2500 · NCA 250-1500 · LFP 2500-9000 | 18650 comerciales, 15 a 35 °C, ventanas 0-100 %, 20-80 % y 40-60 %, descarga de 0,5C a 3C (Preger et al.) |
| Efecto de la profundidad de ciclo | ciclar 0-100 % deja un 5-10 % menos de capacidad que ventanas más estrechas | NCA y NMC tras 200 ciclos equivalentes (Preger et al., figura 5f) |
| Objetivo de diseño de un móvil | 80 % de la capacidad original a 500 ciclos (iPhone 14 y anteriores) · a 1000 ciclos (iPhone 15 y posteriores) | «en condiciones ideales» (Apple, «Battery Service and Recycling») |
| Temperatura ambiente | ideal 16-22 °C · por encima de 35 °C puede acortar la vida de forma permanente | uso y carga de un iPhone (Apple, «Carga y mantén la batería del iPhone») |

Un **ciclo completo** no es enchufar y desenchufar. Es haber gastado en total el 100 % de la capacidad, aunque sea en varias veces: un 60 % un día y un 40 % al siguiente suman un ciclo (Apple, «Acerca de la batería y el rendimiento del iPhone 11 y posteriores»). Los ensayos de laboratorio usan la misma idea con el nombre de ciclos completos equivalentes.

Las letras NMC, NCA y LFP son familias de cátodo: níquel-manganeso-cobalto, níquel-cobalto-aluminio y fosfato de hierro y litio. Las tres usaban ánodo de grafito en estos estudios.

### 4. Diagrama o flujo

```text
 CONDICIONES                MECANISMOS                       MODOS              LO QUE VE EL USUARIO
 ───────────                ──────────                       ─────              ────────────────────
 tiempo ─────────────┐
 calor ──────────────┼──►  crecimiento de la SEI ─────────►  pérdida de     ─┐
 batería muy llena ──┘      (consume litio y electrolito)     litio (LLI)    │
                                                                             ├─► menos capacidad
 frío + carga rápida ────►  depósito de litio ─► litio muerto ──► LLI        │    («capacidad máxima»
                                                                             │     más baja)
 ciclos profundos ───┐                                                       │
 corriente alta ─────┼──►  grietas en partículas ──────────►  pérdida de   ─┤
 temperaturas extremas ┘    (y superficie nueva ─► más SEI)    material      │
                                                               activo (LAM)  │
 tensión alta ───────┐                                                       │
 calor ──────────────┴──►  cambios en el cátodo,  ─────────►  LAM del       ─┘
                            disolución de metales,            cátodo
                            gas (CO₂, CO)

           SEI más gruesa + partículas aisladas ──► resistencia interna ↑ ──► caídas de tensión,
                                                                              apagados con carga baja
```

## Límites, excepciones y casos reales

**No hay una regla única para todas las químicas.** El ensayo de Sandia lo dice de forma explícita: entre las tres químicas no hay una dependencia universal de la temperatura, la profundidad de descarga o la corriente (Preger et al.). Entre 15 y 35 °C, las LFP envejecieron más con más temperatura, las NMC menos y las NCA no mostraron una tendencia clara. Fuera de ese rango, la revisión de Edge y coautores trata la temperatura como el factor de estrés más importante: alejarse de 25 °C, hacia arriba o hacia abajo, acelera el fallo por mecanismos distintos.

**La pérdida no es lineal.** Muchas celdas pierden capacidad de forma casi lineal durante una fase larga y después caen más deprisa. Es el llamado codo (*knee point*). No hay una causa única aceptada. Una de las explicaciones propuestas es que la SEI acaba obstruyendo los poros del ánodo y eso provoca depósito de litio (Edge et al., conclusiones). Por eso extrapolar en línea recta desde los primeros meses puede dar una vida demasiado optimista.

**Las cifras de laboratorio no son las de un móvil.** Los estudios citados usan celdas cilíndricas 18650 con ciclos controlados. Un móvil usa una celda distinta, con su propia química, y la somete a consumos variables, calor del procesador y cargas parciales. Las cifras de esta tabla explican tendencias, no predicen cuánto durará una batería concreta. El dato de Apple es un objetivo de diseño «en condiciones ideales», y el propio texto avisa de que el porcentaje real depende de cómo se usa y se carga.

**El frío no es envejecimiento.** Con frío la impedancia sube y el móvil da menos autonomía, pero Apple aclara que es temporal: al volver a su temperatura normal, el rendimiento se recupera. Cargar con frío sí puede dejar daño permanente, por el depósito de litio.

**El gas y la hinchazón.** Las reacciones secundarias del cátodo y del electrolito producen gases como CO₂ y CO (Edge et al.). En una celda cerrada, ese gas ocupa volumen. La relación entre cuánto gas se genera y cuánto se hincha una celda de bolsa no está cuantificada en las fuentes de este artículo.

## Consecuencias prácticas

**Para quien usa el móvil.** Las tres condiciones que más pesan son el calor, el tiempo con la batería muy llena y los ciclos profundos. Por eso existen funciones como la carga optimizada, que retrasa el último tramo hasta poco antes de desenchufar, o el límite de carga por debajo del 100 % (véase el [artículo 02](02-PorQueLaCargaRapidaSeFrenaAlFinal.md)). Ambas reducen el tiempo que el grafito pasa casi lleno de litio. Descargar del todo la batería «para calibrarla» no la conserva: en el ensayo de Sandia, cuanto más profundo era el ciclo, más rápido perdían capacidad todas las celdas (Preger et al.). Lo que sí necesita el indicador de carga son ocasiones para reaprender la capacidad, como se explica en el [artículo 01](01-ComoSabeElMovilCuantaBateriaLeQueda.md).

**El estado de la batería es una estimación.** La «capacidad máxima» que muestra el móvil compara la capacidad que el indicador de carga ha aprendido con la que tenía la celda nueva. Una batería al 80 % se llena hasta su 100 %, pero ese 100 % es más pequeño.

**La resistencia explica los apagados.** Con una celda envejecida, un pico de consumo hace caer la tensión más que antes. Si baja del mínimo que necesitan los componentes, el móvil se apaga para protegerlos, aunque marque carga restante. Apple señala que es más probable con poca carga, con frío y con una edad química alta (Apple, «Batería y rendimiento del iPhone»).

**Para quien diseña el aparato.** El margen de capacidad del ánodo, la ventana de tensión de carga y la gestión térmica deciden la vida útil tanto como la química elegida. Edge y coautores recomiendan dejar un 10-20 % de capacidad de sobra en el ánodo frente al cátodo, para reducir el riesgo de depósito de litio (Edge et al., «Lithium plating»).

## Preguntas frecuentes

### ¿Es lo mismo que la batería dure menos con frío?

No. El frío sube la resistencia de forma temporal y recorta la carga que se puede sacar en ese momento. Al calentarse, vuelve. El envejecimiento es permanente: el litio atrapado en la SEI y el material agrietado no se recuperan.

### ¿Gasta un ciclo cada vez que enchufo el móvil?

No. Un ciclo completo es haber usado el 100 % de la capacidad en total, aunque sea en varias cargas parciales. Cargar del 70 % al 100 % tres veces suma algo menos de un ciclo. Lo que sí cuenta, aparte de los ciclos, es el tiempo: la SEI crece aunque la batería no se use.

### ¿Hay que dejar que la batería se vacíe del todo de vez en cuando?

Para conservar la capacidad, no. Los mecanismos de este artículo no se deshacen con una descarga completa, y los ciclos profundos aceleraron el desgaste en todas las celdas del ensayo de Sandia. Algunos indicadores de carga sí aprovechan una descarga y carga amplias para reaprender la capacidad, pero eso cambia el número mostrado, no la química.

### ¿Por qué pierde capacidad una batería guardada sin usar?

Porque la SEI crece con el tiempo, no solo con el uso. Keil y coautores midieron pérdidas en celdas que no hicieron ningún ciclo durante meses. Fueron mayores con más temperatura y con el estado de carga por encima del escalón del grafito, en torno al 60 % en NCA y NMC.

## Fuentes

- [Edge, J. S. et al. *Lithium ion battery degradation: what you need to know*. Physical Chemistry Chemical Physics 23, 8200-8221 (2021). DOI: 10.1039/D1CP00359C. Acceso abierto](https://pubs.rsc.org/en/content/articlehtml/2021/cp/d1cp00359c). Modos de degradación, SEI (pérdida inicial del 10 %, crecimiento con √t, efecto de la temperatura), depósito de litio y litio muerto, grietas y tabla 1 de cambios de volumen, cambios en el cátodo y gases, codo de envejecimiento, factores de estrés y margen del ánodo.
- [Birkl, C. R., Roberts, M. R., McTurk, E., Bruce, P. G. y Howey, D. A. *Degradation diagnostics for lithium ion cells*. Journal of Power Sources 341, 373-386 (2017). DOI: 10.1016/j.jpowsour.2016.12.011. Copia de acceso abierto en CORE](https://core.ac.uk/download/346472389.pdf). Definición de los modos LLI, LAM del ánodo y LAM del cátodo, y qué mecanismos alimentan cada uno.
- [Keil, P. et al. *Calendar Aging of Lithium-Ion Batteries: I. Impact of the Graphite Anode on Capacity Fade*. Journal of The Electrochemical Society 163 (9), A1872 (2016). DOI: 10.1149/2.0411609jes](https://iopscience.iop.org/article/10.1149/2.0411609jes). Celdas NCA, NMC y LFP guardadas a 16 estados de carga y tres temperaturas; escalones ligados al potencial del grafito; pérdida dominada por litio ciclable.
- [Preger, Y. et al. *Degradation of Commercial Lithium-Ion Cells as a Function of Chemistry and Cycling Conditions*. Journal of The Electrochemical Society 167, 120532 (2020). DOI: 10.1149/1945-7111/abae37. Copia en OSTI](https://www.osti.gov/pages/biblio/1650174). Ciclos equivalentes hasta el 80 % por química, efecto de la profundidad de descarga, la temperatura y la corriente.
- [Apple — Battery Service and Recycling](https://www.apple.com/batteries/service-and-recycling/). Objetivos de diseño de capacidad a 500 y 1000 ciclos completos en condiciones ideales.
- [Apple — Acerca de la batería y el rendimiento del iPhone 11 y posteriores (106348), octubre de 2026](https://support.apple.com/en-sa/106348). Definición de ciclo completo y capacidad máxima.
- [Apple — Batería y rendimiento del iPhone (101575)](https://support.apple.com/en-sa/101575). Edad química, impedancia, efecto temporal del frío y apagados para proteger los componentes.
- [Apple — Carga y mantén la batería del iPhone (HT213868)](https://support.apple.com/en-gb/HT213868). Rango de temperatura ideal, límite de 35 °C y carga optimizada.
