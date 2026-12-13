---
title: "¿Cómo sabe el móvil hacia qué lado lo has girado para rotar la pantalla?"
section: "07_AudioYPerifericos"
language: "es"
status: "published"
order: 6
depth: "intermediate"
summary: "Dentro del móvil hay un acelerómetro: una pieza de silicio colgada de muelles microscópicos entre placas de condensador. La gravedad la desplaza una distancia diminuta, y el chip mide ese desplazamiento en tres ejes. El sistema calcula hacia dónde apunta la gravedad respecto a la pantalla, filtra las sacudidas y solo gira cuando el ángulo supera con claridad un umbral y se mantiene estable. Como el acelerómetro no distingue la gravedad de un acelerón, el móvil espera a que dejes de moverlo."
prerequisites:
  - "Qué es un condensador y de qué depende su capacidad"
  - "Qué es un vector y cómo se descompone en tres ejes"
  - "La idea de un filtro que suaviza una señal"
translation: "../../EN/07_AudioAndPeripherals/06-HowAPhoneKnowsWhenToRotateTheScreen.md"
---

# ¿Cómo sabe el móvil hacia qué lado lo has girado para rotar la pantalla?

## Pregunta y encuadre

Pones el móvil de lado para ver un vídeo y, un instante después, la imagen gira. Si lo dejas plano sobre la mesa, no gira. Si te tumbas en la cama de costado, a veces gira cuando no quieres. ¿Qué mide el móvil para saber hacia dónde está el suelo, y cómo decide cuándo girar?

Este artículo explica el sensor que detecta la gravedad, qué mide exactamente y el algoritmo que convierte esa medida en una decisión de girar la pantalla. Usa como ejemplo el código abierto de Android, que es el único algoritmo de este tipo publicado entero.

- **Profundidad:** intermedia. Hay cifras de fichas técnicas, constantes del código de Android y algún cálculo propio sencillo.
- **Conocimientos previos:** qué es un condensador, cómo se descompone un vector en ejes y la idea de suavizar una señal. El artículo [¿Cómo sabe la pantalla táctil del móvil en qué punto la estás tocando?](04-ComoSabeLaPantallaDondeLaTocas.md) explica la medida de capacidad, y [¿Cómo consigue el móvil dar toques de vibración tan cortos y precisos?](05-ComoVibraElMovilConToquesPrecisos.md), el sistema masa-muelle.
- **Fuera de alcance:** cómo bloquear o configurar la rotación, la navegación inercial, la brújula y el posicionamiento, y la comparación entre modelos comerciales.

## Respuesta corta

Un acelerómetro mide en tres ejes la fuerza con que unos muelles microscópicos sostienen una masa de silicio contra la gravedad; el sistema deduce de ahí hacia dónde está el suelo respecto a la pantalla y solo gira cuando ese ángulo cruza con margen un umbral y el móvil deja de moverse.

### Resumen de 60 segundos

El sensor es un acelerómetro de tipo MEMS: una estructura de silicio de unos milímetros con una masa móvil colgada de muelles. Entre la masa y unas placas fijas hay condensadores. Cuando la masa se desplaza, la capacidad cambia y el chip lo mide.

En reposo, la gravedad tira de la masa hacia el suelo. El chip mide cuánto empujan los muelles en cada uno de sus tres ejes. Esos tres números son la proyección de la gravedad sobre el móvil. Con un poco de trigonometría salen dos ángulos: cuánto está inclinada la pantalla respecto a la vertical y hacia qué borde apunta el suelo.

El problema es que el acelerómetro no distingue la gravedad de cualquier otra aceleración. Una sacudida, un frenazo o una curva en coche le parecen inclinaciones. Por eso el algoritmo de Android suaviza la señal con un filtro de 200 ms, descarta las lecturas cuya magnitud se aleja más de 4 m/s² de la gravedad y espera medio segundo de calma antes de girar.

Para no saltar de un lado a otro, Android deja una zona muerta de 45° entre orientaciones. Desde vertical, la pantalla solo pasa a horizontal cuando el borde inferior se ha girado más de 67,5°. Para volver, hay que bajar de 22,5°. Y si la pantalla mira casi al techo, más de 80° de inclinación, no decide nada: la gravedad apenas da pistas sobre el giro.

## Modelo mental

Imagina una plomada colgada dentro de una caja de cartón. Si inclinas la caja, la cuerda sigue apuntando al suelo y se acerca a una de las paredes. Mirando a qué pared se acerca, sabes qué lado de la caja está abajo.

La plomada también se engaña igual que el sensor. Si la caja va en un autobús que frena, la plomada se va hacia delante aunque nadie haya inclinado nada. Y si dejas la caja plana sobre la mesa, la cuerda cuelga recta en el centro: no te dice nada sobre si la caja está girada hacia un lado u otro de la mesa.

**Dónde se rompe la analogía.** La plomada te da un ángulo que se ve a simple vista. El acelerómetro no ve ningún ángulo: da tres números, la fuerza en cada eje, y el ángulo sale de un cálculo. Además, su masa no se balancea centímetros, sino una fracción diminuta del hueco de unas micras que la separa de las placas, y lo que se mide es un cambio de capacidad. Por último, la plomada cuelga por la gravedad, pero el sensor mide la fuerza de los muelles que sostienen la masa. Por eso en caída libre marca cero, y sobre la mesa marca 1 g hacia arriba, no hacia abajo.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

Así decide Android girar la pantalla cuando usa su propio algoritmo, la clase `WindowOrientationListener` de su código abierto:

1. **Muestreo.** El acelerómetro entrega una lectura de tres ejes a intervalos regulares. La guía de la herramienta de depuración de Android espera unos 60 ms entre muestras.
2. **Filtro.** Cada muestra se mezcla con la anterior en un filtro paso bajo de constante de tiempo 200 ms. Así se apagan las vibraciones y los golpes cortos.
3. **Control de magnitud.** Si el vector filtrado mide menos de 1 m/s², el móvil está en caída libre y no se decide nada. Si se aleja más de 4 m/s² de la gravedad estándar (9,81 m/s²), se marca que hay aceleración externa.
4. **Inclinación.** Calcula el ángulo entre el vector y el plano de la pantalla. Vale 0° con la pantalla vertical, +90° si mira al techo y −90° si mira al suelo.
5. **Orientación.** Si la inclinación lo permite, calcula hacia qué borde apunta la gravedad dentro del plano de la pantalla, de 0° a 360°, y elige la orientación más cercana de las cuatro posibles.
6. **Histéresis y tolerancias.** Comprueba que el ángulo no cae en la zona muerta entre orientaciones y que la inclinación está dentro del margen permitido para esa orientación.
7. **Espera.** La predicción debe mantenerse 40 ms. Además, debe haber pasado medio segundo desde la última aceleración externa, desde que el móvil dejó de estar plano y desde que soltaste la pantalla, y 300 ms desde el último balanceo.
8. **Propuesta.** Solo entonces el sistema propone la nueva rotación. Si la rotación automática está activada y la aplicación lo admite, la pantalla gira.

Si el fabricante ofrece un sensor propio de «orientación del dispositivo», Android usa su veredicto en lugar de los pasos 2 a 7. El código no impone cómo lo calcula ese sensor.

### 2. Qué hace cada componente

**El acelerómetro MEMS.** La ficha del ADXL345 de Analog Devices lo describe así: una estructura de polisilicio micromecanizada sobre una oblea de silicio. Unos muelles de polisilicio la mantienen suspendida sobre la superficie. Su desplazamiento se mide con condensadores diferenciales: unas placas fijas y otras unidas a la masa móvil. La aceleración desequilibra el condensador, y una demodulación sensible a la fase da el tamaño y el signo de la señal.

«Diferencial» significa que cada dedo móvil está entre dos fijos. Si la masa se acerca a uno, se aleja del otro: una capacidad sube y la otra baja. Restarlas dobla la señal y anula lo que cambia por igual en las dos, como la temperatura.

**Cuánto se mueve la masa.** El sensor es un sistema masa-muelle, con una frecuencia de resonancia propia. A frecuencias muy por debajo de ella, el desplazamiento es la aceleración dividida entre el cuadrado de la frecuencia angular de resonancia. La revisión de Wang *et al.* (2020) da ese modelo y huecos entre dedos de 2 a 5 µm en dispositivos publicados. Si la estructura resonara a 3 kHz, 1 g la movería unos 28 nm, en torno a un 1 % de un hueco de 2,2 µm (valor de resonancia ilustrativo; cálculo propio). La misma revisión muestra que la sensibilidad crece con la masa y baja con la rigidez y con el cuadrado del hueco.

**Qué mide en realidad.** Android define la lectura del acelerómetro como la aceleración del aparato menos la de la gravedad, en m/s². Con el móvil plano sobre la mesa, el eje z marca unos +9,81. En caída libre, la magnitud se acerca a 0. Esto es lo que dice la física: los muelles no notan la gravedad, que tira igual de la masa y del chip. Notan la fuerza que tienen que hacer para que la masa acompañe al chip cuando la mesa lo sostiene.

**Tres ejes.** El chip tiene estructuras sensibles en tres direcciones perpendiculares, alineadas con el móvil: x hacia la derecha de la pantalla, y hacia arriba y z saliendo del cristal. En reposo, cada eje mide la proyección de la gravedad sobre él. La nota AN-1057 de Analog Devices lo resume: la salida de un eje es el seno del ángulo entre ese eje y el horizonte. También advierte que un eje solo pierde sensibilidad cerca de ±90°, y que combinar dos o tres ejes la mantiene casi constante.

**El giroscopio.** Mide la velocidad de giro, en rad/s, no la dirección del suelo. Analog Dialogue describe el principio en un giroscopio MEMS: una masa vibra a su frecuencia de resonancia. Si el chip gira, la fuerza de Coriolis, de valor 2·m·Ω·v, empuja la masa en perpendicular a su vibración. Unos dedos capacitivos miden ese empuje. En los giroscopios ADXRS que describe, la masa pesa 4 µg, el chip resuelve 12 zF (12 × 10⁻²¹ F) y la menor deflexión detectable es de 16 fm. Usa dos resonadores en contrafase: un giro los empuja en sentidos opuestos y una sacudida lineal, en el mismo. Restar sus salidas deja el giro y rechaza golpes de hasta 1000 g.

**La fusión de sensores.** Android define sensores «compuestos» que no existen como pieza física. El sensor de gravedad da la dirección de la gravedad en los ejes del móvil: lo calcula con el acelerómetro y el giroscopio si existe, o con el acelerómetro y la brújula. El de aceleración lineal es el acelerómetro menos la gravedad. Apple ofrece lo mismo en Core Motion: el vector de gravedad y la aceleración del usuario por separado, combinando varios sensores. El giroscopio sigue bien los giros rápidos y el acelerómetro corrige la deriva del giroscopio a largo plazo.

**El algoritmo de rotación.** El de Android que se describe aquí solo usa el acelerómetro. Calcula la inclinación como el arcoseno de z entre la magnitud del vector. Calcula la orientación con el arcotangente de x e y. Y redondea al múltiplo de 90° más cercano.

### 3. Parámetros que importan

**Constantes del algoritmo de Android** (`WindowOrientationListener.java`, código abierto de Android):

| Parámetro | Valor | Qué hace |
|---|---|---|
| Constante de tiempo del filtro | 200 ms | Corte en 1/(2π·0,2 s) ≈ 0,8 Hz (fórmula del propio código; cálculo propio) |
| Caída libre | < 1 m/s² | No decide nada sin gravedad que medir |
| Tolerancia de aceleración | ±4 m/s² | Fuera de 5,81-13,81 m/s² se marca aceleración externa |
| Inclinación máxima | 80° | Más inclinado, se ignora la orientación |
| «Plano» | > 80° durante 1 s | El móvil está sobre la mesa |
| Balanceo | +20° en 300 ms | El móvil se está dejando o guardando |
| Modo «encima de la cabeza» | entra en −40°, sale en −15° | Leer tumbado boca arriba: no gira |
| Zona muerta entre orientaciones | 45° | Sin propuesta entre 22,5° y 67,5° desde vertical |
| Estabilidad de la predicción | 40 ms | Confirmación rápida tras el filtro |
| Espera tras aceleración, tras dejar de estar plano y tras tocar | 500 ms cada una | Evita girar mientras te mueves |
| Espera tras balanceo | 300 ms | Igual |

**Tolerancia de inclinación por orientación.** El código trae valores por defecto, que cada fabricante puede cambiar en su configuración. Vertical normal admite de −25° a 70°. Las dos horizontales, de −25° a 65°. Vertical invertida, de −25° a 60°. Las orientaciones menos naturales piden estar más cerca de la vertical para no activarse por accidente.

**Un sensor de móvil típico.** El BMI270 de Bosch Sensortec, una unidad inercial de acelerómetro y giroscopio, sirve de ejemplo con ficha pública:

- Acelerómetro de 16 bits con rangos de ±2, ±4, ±8 o ±16 g. En ±2 g, cada paso vale unos 0,061 mg (cálculo propio).
- Ruido del acelerómetro: 0,16 mg/√Hz. Desviación del cero: ±20 mg a lo largo de su vida.
- Giroscopio de ±125 a ±2000 °/s, con un desvío del cero de ±0,5 °/s.
- Consumo típico a 1,8 V: 685 µA con los dos sensores en modo normal, 420 µA en bajo consumo a 25 Hz y 3,5 µA en reposo.
- Encapsulado de 2,5 × 3,0 × 0,83 mm.

**Cuánto importa la desviación del cero.** AN-1057 calcula que un error de 50 mg en un eje da unos 2,9° de error de ángulo. Los ±20 mg del BMI270 equivalen a algo más de 1° (cálculo propio). Frente a una zona muerta de 45°, ese error es irrelevante para girar la pantalla.

### 4. Diagrama o flujo

```text
 ACELERÓMETRO (3 ejes)                                 ┌─ < 1 m/s²: caída libre → nada
   masa + muelles + condensadores     filtro paso bajo  │
   x, y, z cada ~60 ms  ───────────►  τ = 200 ms  ──────┼─ fuera de 9,81 ± 4: "acelerando"
                                     (≈ 0,8 Hz)         │
                                                        ▼
                      inclinación = asen(z / |a|)       |incl.| > 80° → nada (plano)
                      orientación = ángulo de (x, y) en el plano de la pantalla
                                                        │
                                                        ▼
   ¿fuera de la zona muerta? ¿inclinación dentro de la tolerancia?
                                                        │ sí
                                                        ▼
   ¿estable 40 ms? ¿500 ms sin aceleración, sin "plano" y sin tocar? ¿300 ms sin balanceo?
                                                        │ sí
                                                        ▼
                                          PROPUESTA DE ROTACIÓN → la pantalla gira

 Zona muerta vista desde vertical (0°), girando el móvil a la derecha:

   0°           22,5°                67,5°            90°
   ├─ vertical ──┼──── zona muerta ────┼─ horizontal ───┤
                 └ para volver a vertical hay que bajar de aquí
                                       └ para pasar a horizontal hay que superar esto
```

## Límites, excepciones y casos reales

- **Plano sobre la mesa, el sensor está ciego al giro.** La gravedad cae entera sobre el eje z. Si giras el móvil sobre la mesa, x e y siguen casi a cero. Android deja de decidir por encima de 80° de inclinación y conserva la orientación anterior.
- **Tumbado de lado en la cama.** Tu cabeza está girada 90°, pero el móvil solo ve la gravedad. Si sostienes el móvil vertical respecto a tus ojos, para él está horizontal y gira. El algoritmo no sabe dónde están tus ojos. Por eso existe el bloqueo de rotación. El modo «encima de la cabeza» solo cubre el caso de leer boca arriba con la pantalla mirando al suelo.
- **En un coche en curva.** Una curva que añade 0,3 g de aceleración lateral inclina el vector unos 17°. Su magnitud sube solo a unos 10,24 m/s², dentro de la tolerancia de ±4 m/s² (ejemplo ilustrativo; cálculo propio). El filtro de magnitud no lo detecta. Si el móvil ya estaba cerca del umbral, puede girar. AN-1057 lo advierte: el filtrado tolera aceleraciones que cambian deprisa, pero una aceleración sostenida, como la de un vehículo o la centrípeta, da ángulos incorrectos.
- **El giroscopio solo no basta.** Integrar la velocidad de giro da el ángulo girado. Pero un desvío del cero de 0,5 °/s acumula 30° en un minuto (cálculo propio). Por eso Android exige una corrección del sesgo en línea y la fusión usa el acelerómetro como referencia a largo plazo.
- **Cada fabricante puede cambiar las reglas.** Las tolerancias por defecto se sustituyen en la configuración del aparato. Si hay un sensor de «orientación del dispositivo», el algoritmo es del fabricante. El código actual de Android puede además pedir confirmación a un servicio de resolución de rotación, con 700 ms de espera máxima por defecto. Apple no publica su algoritmo: los umbrales de iOS no están verificados.
- **La aplicación manda.** Una aplicación puede fijar su orientación. Entonces la propuesta de rotación existe, pero la pantalla no gira.

## Consecuencias prácticas

- **El retraso al girar es deliberado.** Mientras mueves el móvil, el sensor ve aceleraciones y el algoritmo espera. Entre el filtro y las esperas de 500 ms, un giro hecho en movimiento tarda en torno a medio segundo o más en aplicarse (estimación propia a partir de esas constantes).
- **Un giro tímido no basta.** Desde vertical hay que pasar de 67,5° para que Android cambie a horizontal. Inclinar el móvil 45° deja la pantalla como estaba, a propósito.
- **Tocar la pantalla frena la rotación.** El algoritmo no propone girar mientras tocas la pantalla ni hasta 500 ms después. Así no gira a mitad de un gesto.
- **El mismo sensor sirve para mucho más.** El BMI270 trae en el propio chip detectores de movimiento, de reposo y de pasos. El acelerómetro puede estar siempre encendido con un consumo de cientos de microamperios o menos.
- **Para quien diseña.** La precisión del sensor no es el cuello de botella: un error de 1° no importa frente a 45° de histéresis. Lo difícil es separar la gravedad de los movimientos de la mano, y eso se resuelve con tiempo y con reglas, no con un sensor mejor.

## Preguntas frecuentes

### ¿El móvil usa la brújula para girar la pantalla?

No. La brújula, el magnetómetro, mide el campo magnético de la Tierra y sirve para saber hacia dónde está el norte. Para girar la pantalla basta saber dónde está el suelo, y eso lo da la gravedad. Android incluso define un vector de rotación «para juegos» que combina acelerómetro y giroscopio sin brújula.

### ¿En qué se diferencian el acelerómetro y el giroscopio?

El acelerómetro mide fuerzas lineales, incluida la de los muelles que sostienen la masa contra la gravedad: da una referencia absoluta de «abajo», pero ruidosa ante cualquier movimiento. El giroscopio mide la velocidad de giro: sigue bien los giros rápidos, pero no sabe dónde está el suelo y su error se acumula con el tiempo. Se combinan porque sus defectos son complementarios.

### ¿Por qué el móvil no gira si lo dejo plano y lo giro sobre la mesa?

Porque la gravedad es perpendicular a la pantalla y no cambia al girar el móvil en ese plano. El acelerómetro mide lo mismo en todas las posiciones. Android lo detecta como «plano» y mantiene la última orientación.

### ¿Es el mismo sensor que cuenta los pasos?

Normalmente sí. El contador de pasos y el detector de movimiento procesan la señal del mismo acelerómetro de otra forma. En lugar de la dirección media de la gravedad, buscan el patrón repetido que deja cada paso.

## Fuentes

- Android Open Source Project. `WindowOrientationListener.java` (algoritmo de rotación automática, clases `AccelSensorJudge` y `OrientationSensorJudge`), código fuente de `frameworks/base`, rama principal. <https://github.com/aosp-mirror/platform_frameworks_base/blob/main/services/core/java/com/android/server/wm/WindowOrientationListener.java>
- Android Open Source Project. `tools/orientationplot/README.txt` (herramienta de depuración de la orientación). <https://android.googlesource.com/platform/frameworks/base/+/068bde6/tools/orientationplot/README.txt>
- Android Open Source Project. «Sensor types». <https://source.android.com/devices/sensors/sensor-types>
- Apple. «Getting processed device-motion data», documentación de Core Motion. <https://developer.apple.com/documentation/coremotion/getting-processed-device-motion-data>
- Analog Devices. *AN-1057: Using an Accelerometer for Inclination Sensing*. Nota de aplicación. <https://www.analog.com/en/resources/app-notes/an-1057.html>
- Analog Devices. *ADXL345: 3-Axis, ±2 g/±4 g/±8 g/±16 g Digital Accelerometer*, hoja de datos («Theory of Operation»). <https://www.analog.com/media/en/knowledge-bundles/adxl345.md>
- J. Geen y D. Krakauer. «New iMEMS® Angular-Rate-Sensing Gyroscope». *Analog Dialogue*, vol. 37, n.º 1, 2003. <https://www.analog.com/en/resources/analog-dialogue/articles/imems-angular-rate-sensing-gyroscope.html>
- Bosch Sensortec. *BMI270: 6-axis smart, low-power Inertial Measurement Unit*, hoja de datos BST-BMI270-DS000. <https://cdn.sparkfun.com/assets/5/c/0/0/d/bst-bmi270-ds000.pdf> · Página del producto: <https://www.bosch-sensortec.com/products/motion-sensors/imus/bmi270/>
- C. Wang, F. Chen, Y. Wang *et al.* «Micromachined Accelerometers with Sub-µg/√Hz Noise Floor: A Review». *Sensors*, vol. 20, n.º 14, 4054, 2020. DOI: [10.3390/s20144054](https://doi.org/10.3390/s20144054). <https://pmc.ncbi.nlm.nih.gov/articles/PMC7411979>
