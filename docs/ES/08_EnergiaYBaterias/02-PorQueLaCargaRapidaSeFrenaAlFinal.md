---
title: "¿Por qué la carga rápida del móvil se frena al acercarse al 100 %?"
section: "08_EnergiaYBaterias"
language: "es"
status: "published"
order: 2
depth: "intermediate"
summary: "Un móvil carga su batería de ion-litio en dos fases: primero con corriente constante, que llena rápido la mayor parte, y después con tensión constante, en la que la corriente cae sola hasta un mínimo. El cambio de fase llega cuando la tensión de la celda toca su límite, en torno a 4,2 V. Cuanta más corriente, antes lo toca, porque la resistencia interna suma tensión. Frenar al final evita que el litio se deposite como metal en el ánodo, limita el calor y respeta la tensión máxima."
prerequisites:
  - "Corriente, tensión y la ley de Ohm (V = I · R)"
  - "Qué es un miliamperio-hora (mAh)"
  - "Cómo estima el móvil su porcentaje de batería (artículo 01 de esta sección)"
translation: "../../EN/08_PowerAndBatteries/02-WhyFastChargingSlowsDownNearFull.md"
---

# ¿Por qué la carga rápida del móvil se frena al acercarse al 100 %?

## Pregunta y encuadre

Conectas el móvil al cargador rápido. En media hora pasa del 10 % a más del 60 %. Luego algo cambia: el último tramo hasta el 100 % tarda casi tanto como todo lo anterior. No es un fallo del cargador ni una decisión comercial arbitraria. La pregunta de este artículo es concreta: ¿qué ocurre dentro de la batería y del circuito de carga para que la velocidad caiga al final?

El recorrido va del perfil de carga que aplica el chip cargador a la química de la celda que lo obliga. Los parámetros salen de la hoja de datos de un cargador de una celda documentado por Texas Instruments (BQ25895), de una nota de Texas Instruments sobre las recomendaciones de temperatura JEITA y de una revisión científica sobre carga rápida. Quedan fuera la negociación de tensión por USB-C (USB Power Delivery), los convertidores internos que usan algunos móviles para cargar a más potencia y la carga inalámbrica. Tampoco es una guía para alargar la vida de la batería ni compara modelos.

La profundidad es intermedia. Basta con la ley de Ohm, saber qué es un miliamperio-hora y la idea, explicada en el [artículo sobre el porcentaje de batería](01-ComoSabeElMovilCuantaBateriaLeQueda.md), de que la tensión de una celda depende de su estado de carga y cae o sube con la corriente por su resistencia interna.

## Respuesta corta

El cargador empuja una corriente fija hasta que la tensión de la celda toca su máximo, unos 4,2 V; a partir de ahí mantiene esa tensión y deja que la corriente caiga sola, porque seguir empujando fuerte depositaría litio metálico en el ánodo, calentaría la celda y superaría la tensión segura.

### Resumen de 60 segundos

Cargar una celda de ion-litio es mover iones de litio desde el cátodo hasta el ánodo de grafito, donde se alojan entre sus capas. El chip cargador lo hace en dos fases.

1. **Corriente constante.** Fija una corriente alta y la mantiene. La tensión de la celda sube poco a poco. Esta fase llena la mayor parte de la batería.
2. **Tensión constante.** Cuando la tensión toca el límite, el cargador deja de fijar la corriente y fija la tensión. La corriente baja sola, porque la celda cada vez «empuja de vuelta» con más fuerza. La carga termina cuando la corriente cae por debajo de un mínimo.

Hay un detalle que explica el frenazo. La tensión que ve el cargador es la de la celda más la caída en su resistencia interna. Con más corriente, esa caída es mayor y el límite llega antes, con la batería menos llena. Por eso un cargador rápido pasa antes a la fase lenta. La revisión de Tomaszewska y coautores lo resume así: la carga rápida suele ser posible solo hasta un 80 % de estado de carga.

El límite no es solo una cifra eléctrica. En el ánodo, una corriente alta con el grafito casi lleno puede hacer que el litio se deposite como metal en la superficie en vez de entrar en el grafito. Ese litio se pierde y degrada la celda. El calor, que crece con el cuadrado de la corriente, y el frío, que hace más lenta la entrada del litio, empeoran el problema.

## Modelo mental

Imagina un teatro que se llena por una sola puerta. Al principio hay butacas libres cerca de la entrada y los acomodadores dejan pasar a la gente deprisa. A medida que la sala se llena, las butacas libres quedan más al fondo y cada persona tarda más en llegar a su sitio. Si se sigue dejando entrar al mismo ritmo, la gente se amontona en el vestíbulo. Los acomodadores, por tanto, frenan la entrada al final.

Los iones de litio son el público, el grafito del ánodo es la sala y el cargador es el acomodador.

La analogía se rompe en tres puntos. Primero, el acomodador del teatro cuenta butacas; el cargador no cuenta nada, solo vigila una tensión y frena cuando toca el límite. Segundo, esa tensión incluye la caída por la resistencia interna: cuanto más deprisa entra la gente, antes «parece» llena la sala. Tercero, quien se amontona en el vestíbulo de un teatro acaba entrando. En la celda no: parte del litio que se deposita como metal en la superficie del ánodo ya no vuelve a moverse, y la batería pierde capacidad para siempre.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

El chip cargador está entre la entrada USB y la celda. Regula a la vez corriente y tensión, y decide en qué fase está según la tensión de la batería. La hoja de datos del BQ25895 describe este ciclo (apartados 8.2.7.1 a 8.2.7.6):

1. **Comprobación previa.** Mide la temperatura de la celda con un termistor. Si está fuera de la ventana permitida, no carga o carga con menos corriente.
2. **Precarga.** Si la tensión de la celda es menor de 3 V, la celda está muy descargada. El chip aplica una corriente pequeña (128 mA por defecto) hasta superar ese umbral. Por debajo de 2 V usa una corriente todavía menor (tabla 8-5).
3. **Corriente constante.** Por encima de 3 V aplica la corriente de carga programada. Por defecto son 2,048 A, y el chip admite hasta 5 A. La tensión de la celda sube mientras tanto.
4. **Tensión constante.** Cuando la tensión llega a la de regulación (4,208 V por defecto, con una precisión de ±0,5 %), el chip la mantiene fija. La corriente empieza a bajar.
5. **Fin de carga.** Cuando la corriente cae por debajo de la de terminación (256 mA por defecto) y la tensión está por encima del umbral de recarga, el chip corta la carga. Sigue alimentando al móvil desde el enchufe (apartado 8.2.7.3).
6. **Vigilancia.** Un temporizador de seguridad, de 12 horas por defecto, corta la carga si se alarga demasiado (tabla 8-4).

Los valores por defecto son los del BQ25895 sin programar. Un móvil concreto los ajusta por software a su celda, y esos ajustes no suelen publicarse.

### 2. Qué hace cada componente

**La celda y su tensión.** La tensión en bornes durante la carga es la tensión en circuito abierto (OCV) más una caída extra que provoca la propia corriente:

```text
V_bornes = OCV(estado de carga) + I · R
```

La OCV sube a medida que la celda se llena. R reúne la resistencia interna y la polarización de los electrodos. Es una simplificación: la polarización real no es una resistencia fija y cambia con el tiempo, la temperatura y el estado de carga. Para entender la forma de la curva basta.

**Por qué el límite llega antes con más corriente.** El cargador pasa a tensión constante cuando V_bornes alcanza la tensión de regulación. Despejando, eso ocurre cuando la OCV vale:

```text
OCV_cambio = V_regulación − I · R
```

Un ejemplo con números redondos, que no corresponde a ninguna celda medida. Con R = 100 mΩ y una tensión de regulación de 4,208 V:

- a 1 A, la caída es de 0,1 V y el cambio de fase llega con una OCV de 4,108 V;
- a 3 A, la caída es de 0,3 V y el cambio llega con una OCV de 3,908 V.

La celda cargada a 3 A entra en la fase lenta con una OCV 0,2 V más baja, es decir, menos llena. Qué porcentaje corresponde a cada OCV depende de la química de la celda, y este artículo no lo da. Es la misma caída I · R que, en descarga, hace que el porcentaje cambie con el consumo (véase el [artículo 01](01-ComoSabeElMovilCuantaBateriaLeQueda.md)).

**Por qué la corriente cae sola en la fase de tensión constante.** Con V_bornes fija, la corriente que puede pasar es:

```text
I = (V_regulación − OCV) / R
```

A medida que entra carga, la OCV sube y la diferencia se estrecha. Con los mismos números de ejemplo: con una OCV de 4,15 V pasan 0,58 A; la carga termina a 0,256 A, cuando la OCV ronda los 4,18 V. En la realidad la caída no es tan limpia. La fase de tensión constante también deja tiempo para que se igualen las diferencias de concentración de litio dentro de las partículas del electrodo. Sin ella no se aprovecharía la capacidad sin pasar de la tensión máxima (Tomaszewska et al., apartado 5.1).

**El ánodo de grafito y el depósito de litio.** Durante la carga, los iones de litio deben entrar en el grafito. El grafito trabaja a un potencial muy cercano al del litio metálico. Eso le da mucha densidad de energía, pero lo deja con poco margen (Tomaszewska et al., apartado 2.1). Si la corriente es alta, la superficie del ánodo puede bajar hasta el potencial del litio metálico o por debajo. Entonces parte de los iones no entra en el grafito: se deposita como litio metálico en la superficie. Es el llamado *lithium plating* o depósito de litio (apartado 3.2). Todo lo que frena la entrada del litio lo favorece: el frío, una corriente alta y poco margen de capacidad en el ánodo. Muchos autores lo observan por debajo de 25 °C, aunque también aparece a más temperatura con corrientes altas o celdas de mucha densidad de energía (apartados 2 y 3.2). Los modelos que buscan cargar sin depósito de litio hacen justo eso: limitan la corriente para que el potencial del ánodo se mantenga positivo (apartado 5).

**El calor.** La parte del calor que viene de la resistencia crece con el cuadrado de la corriente, Q = I² · R (apartado 3.1). Doblar la corriente cuadruplica ese calor. Y la temperatura acelera el envejecimiento: según modelos de envejecimiento del NREL citados en la revisión, la vida de la celda se duplica aproximadamente al bajar la temperatura media de 35 °C a 20 °C (apartado 3.1).

**La ventana de temperatura.** Las recomendaciones JEITA para baterías de una celda en aparatos de mano dividen la temperatura en tramos (SLYT365, figura 3). Entre 10 °C y 45 °C se permite la corriente completa, hasta 1C, con un máximo de 4,25 V, que ya incluye la tolerancia del cargador (4,2 V típicos). Entre 0 °C y 10 °C la corriente baja a la mitad. Por debajo de 0 °C no se carga. Por encima de 45 °C, y hasta 60 °C, se carga con una tensión máxima más baja. La nota de Texas Instruments da cifras distintas para esa tensión reducida en el texto (4,06 V) y en la figura (4,10 y 4,15 V), así que aquí no se fija una.

La «C» es la forma de expresar la corriente respecto a la capacidad: 1C es la corriente que llenaría la celda en una hora. Para una celda de 4000 mAh, elegida como ejemplo, 1C son 4 A y 0,5C son 2 A.

### 3. Parámetros que importan

| Parámetro | Valor | Escenario y fuente |
|---|---|---|
| Umbral de precarga | 3 V (por debajo, 128 mA) | BQ25895, valores por defecto (tabla 8-5) |
| Corriente de carga | 2,048 A por defecto · hasta 5 A | BQ25895 (tabla 8-4 y apartado 1) |
| Tensión de regulación | 4,208 V por defecto · ±0,5 % | BQ25895 (tabla 8-4 y apartado 1) |
| Corriente de terminación | 256 mA por defecto | BQ25895 (tabla 8-4) |
| Temporizador de seguridad | 12 h por defecto | BQ25895 (tabla 8-4) |
| Tensión máxima de carga | 4,25 V con tolerancia (4,2 V típicos) | JEITA, aparatos de una celda (SLYT365) |
| Corriente máxima por temperatura | 1C de 10 a 45 °C · 0,5C de 0 a 10 °C · nada bajo 0 °C | JEITA, aparatos de una celda (SLYT365, figura 3) |
| Límite práctico de la carga rápida | hasta un 80 % de estado de carga | Tomaszewska et al., apartado 1 |
| Calor resistivo | Q = I² · R | Tomaszewska et al., apartado 3.1 |
| Vida frente a temperatura | ×2 aprox. al pasar de 35 a 20 °C de media | modelos del NREL citados en Tomaszewska et al., apartado 3.1 |

### 4. Diagrama o flujo

Perfil de una carga típica, en forma cualitativa (sin escala):

```text
 tensión de la celda                     corriente de carga
 4,2 V ┤            ┌───────────────── ┐ ICHG ┤──────────────┐
       │          ╱                    │      │              │╲
       │        ╱                      │      │              │  ╲
       │      ╱                        │      │              │    ╲___
       │    ╱                          │      │              │        ╲____
 3,0 V ┤  ╱                            │ ITERM┤..............│.............╲── fin
       │╱                              │      │              │
       └──────────────┬──────────────► │      └──────────────┬──────────────►
         corriente    │  tensión       │        corriente    │  tensión
         constante    │  constante     │        constante    │  constante
                      ▲                                      ▲
            V_bornes = OCV + I·R toca 4,2 V: cambio de fase
```

La lógica del chip cargador, paso a paso:

```text
           ┌──────────────────────────┐
           │ ¿temperatura en ventana? │── no ──► no carga o reduce corriente/tensión
           └────────────┬─────────────┘
                        │ sí
                        ▼
           ┌──────────────────────────┐
           │ V_celda < 3 V ?          │── sí ──► precarga (128 mA)
           └────────────┬─────────────┘
                        │ no
                        ▼
           ┌──────────────────────────┐
           │ corriente constante ICHG │  V_bornes = OCV + I·R sube
           └────────────┬─────────────┘
                        │ V_bornes = 4,208 V
                        ▼
           ┌──────────────────────────┐
           │ tensión constante        │  I = (4,208 V − OCV) / R baja
           └────────────┬─────────────┘
                        │ I < 256 mA
                        ▼
                   fin de carga
```

## Límites, excepciones y casos reales

**El 80 % no es una constante física.** Es un orden de magnitud práctico que recoge la revisión de Tomaszewska y coautores para la carga rápida (apartado 1). El punto real de cambio depende de la corriente, la temperatura, la resistencia de la celda y su envejecimiento. Una celda vieja tiene más resistencia interna, así que con la misma corriente entra antes en la fase lenta.

**Más potencia no acorta el final.** La fase de tensión constante la marca la celda, no el cargador. La revisión cita un estudio con celdas de óxido de litio y cobalto con grafito: subir la corriente de la primera fase dejó de reducir el tiempo total a partir de cierto punto, porque la fase de tensión constante se alargaba (Zhang et al., citado en el apartado 5.1).

**La tensión constante no protege de todo.** En un experimento citado en la revisión, una celda cargada con corriente y tensión constantes durante cinco ciclos, a una velocidad comparable de 1,15C, mostró litio depositado en el ánodo. Otra cargada con un perfil que vigila el potencial del ánodo no lo mostró (Han et al., citado en el apartado 5). Por eso algunos cargadores reducen la corriente en varios escalones durante la primera fase, en lugar de mantenerla fija. Qué perfil exacto usa cada móvil no suele publicarse.

**El frío lo cambia todo.** Por debajo de 10 °C, las recomendaciones JEITA ya recortan la corriente a la mitad, y por debajo de 0 °C impiden cargar (SLYT365). Es justo la zona donde el litio entra peor en el grafito y el riesgo de depósito es mayor.

**El software puede frenar más que la química.** Apple explica que sus iPhone cargan rápido hasta el 80 % y luego pasan a una carga más lenta. Añade que el software puede limitar la carga por encima del 80 % si la batería supera las temperaturas recomendadas («Why Lithium-ion?»). La función de carga optimizada puede incluso retener la carga en el 80 % durante horas y completarla justo antes de la hora a la que sueles desenchufar (soporte de Apple, 108055).

**El porcentaje y la tensión no avanzan igual.** El número de la pantalla lo calcula el indicador de carga, no el cargador (véase el [artículo 01](01-ComoSabeElMovilCuantaBateriaLeQueda.md)). Durante la fase de tensión constante, la celda puede estar ya muy cerca de su tensión máxima mientras el porcentaje aún sube despacio.

## Consecuencias prácticas

**Para quien usa el móvil.** Los primeros minutos de carga rinden mucho más que los últimos. Una carga breve con la batería baja recupera más porcentaje que la misma carga con la batería ya alta. El frenazo final no indica que el cargador o el cable fallen: es el comportamiento previsto. Y que el móvil se quede en el 80 % un rato con el cargador puesto puede ser una decisión del software, no una avería.

**Para la vida de la batería.** Lo que desgasta no es solo cargar rápido. Según Apple, pasar mucho tiempo con la batería al 100 % también la envejece, y la carga optimizada existe para reducir ese tiempo (soporte de Apple, 108055). En los iPhone 15 y posteriores se puede fijar un límite de carga entre el 80 % y el 100 %, en pasos del 5 %.

**Para quien diseña el aparato.** La velocidad de carga útil no la decide la potencia del cargador, sino la celda: su resistencia interna, el margen del ánodo frente al depósito de litio y la temperatura. Un cargador más potente solo acorta la primera fase. Por eso los fabricantes trabajan sobre la celda (electrodos más finos, ánodos con más margen) y sobre la gestión térmica tanto como sobre el cargador (Tomaszewska et al., apartados 4.1 y 4.2).

## Preguntas frecuentes

### ¿La «carga lenta» final es lo mismo que la carga de goteo?

No del todo. Apple la llama *trickle charging* en su divulgación. En las hojas de datos de los cargadores, la corriente pequeña del principio, para celdas muy descargadas, se llama precarga. Lo que ocurre al final es la fase de tensión constante: la corriente no se fija en un valor pequeño, sino que cae sola mientras la tensión se mantiene.

### ¿Un cargador más potente llena antes el último 20 %?

En la práctica, poco o nada. La corriente de la fase de tensión constante la decide la diferencia entre la tensión de regulación y la OCV, dividida por la resistencia interna. El cargador no la puede subir sin superar la tensión máxima.

### ¿El móvil sigue cargando la batería si lo dejo enchufado toda la noche?

No de forma continua. Cuando la corriente cae por debajo de la de terminación, el chip corta la carga y alimenta el móvil desde el enchufe. Solo vuelve a cargar si la tensión baja del umbral de recarga (BQ25895, apartado 8.2.7.3). Lo que sí ocurre es que la celda pasa horas cerca de su tensión máxima. Eso es lo que la carga optimizada intenta acortar.

### ¿Por qué el móvil carga más despacio con frío o con calor?

Por la ventana de temperatura. Con frío, el litio entra más despacio en el grafito y el riesgo de depósito metálico sube. Con calor, el envejecimiento se acelera. Por eso el cargador reduce la corriente o la tensión fuera de la franja de 10 a 45 °C (SLYT365).

## Fuentes

- Texas Instruments. *BQ25895 I2C Controlled Single Cell 5-A Fast Charger with MaxCharge Technology for High Input Voltage and Adjustable Voltage 3.1-A Boost Operation* (SLUSC88C), hoja de datos, revisión de octubre de 2022. Apartados 1, 8.2.7.1 (tabla 8-4), 8.2.7.2 (tabla 8-5) y 8.2.7.3. <https://www.ti.com/document-viewer/BQ25895/datasheet>
- J. Qian (Texas Instruments). *Li-ion battery-charger solutions for JEITA compliance* (SLYT365). Analog Applications Journal, primer trimestre de 2010. <https://ti.com/lit/pdf/slyt365>
- A. Tomaszewska, Z. Chu, X. Feng et al. «Lithium-ion battery fast charging: A review». *eTransportation*, vol. 1, 100011, 2019. DOI: [10.1016/j.etran.2019.100011](https://doi.org/10.1016/j.etran.2019.100011). <https://spiral.imperial.ac.uk/bitstream/10044/1/72827/9/1-s2.0-S2590116819300116-main.pdf>
- Apple. «Why Lithium-ion?». Página técnica sobre baterías. <https://www.apple.com/uk/batteries/why-lithium-ion/>
- Apple. «About Charge Limit and Optimized Battery Charging on iPhone» (artículo de soporte 108055). <https://support.apple.com/108055>
