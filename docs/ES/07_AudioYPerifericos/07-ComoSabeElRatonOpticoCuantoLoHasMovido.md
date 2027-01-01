---
title: "¿Cómo sabe un ratón óptico cuánto y hacia dónde lo has movido?"
section: "07_AudioYPerifericos"
language: "es"
status: "published"
order: 7
depth: "intermediate"
summary: "Bajo el ratón hay una cámara diminuta de unos cientos de píxeles que fotografía la mesa miles de veces por segundo, iluminada de lado por un LED o un láser. Un procesador dentro del mismo chip compara cada foto con la anterior y busca el desplazamiento que mejor las superpone. Ese desplazamiento, sumado foto a foto, se convierte en cuentas de X e Y que el ratón envía al ordenador por USB varios cientos o miles de veces por segundo."
prerequisites:
  - "Qué es una imagen digital: una matriz de píxeles con un número de brillo cada uno"
  - "Que una pulgada son 25,4 mm"
  - "La idea de muestrear algo a intervalos regulares"
translation: "../../EN/07_AudioAndPeripherals/07-HowAnOpticalMouseTracksMovement.md"
---

# ¿Cómo sabe un ratón óptico cuánto y hacia dónde lo has movido?

## Pregunta y encuadre

Mueves el ratón dos centímetros a la derecha y el puntero cruza media pantalla. Lo levantas, lo devuelves al centro de la alfombrilla y el puntero no se mueve. Si lo pasas sobre un cristal, deja de responder. ¿Qué mide exactamente el ratón para saber cuánto y hacia dónde se ha desplazado?

Este artículo explica el sensor de navegación óptica que llevan los ratones desde finales de los años noventa. Cubre cómo ilumina la superficie, cómo compara imágenes sucesivas, qué cifras lo limitan y cómo llega el resultado al ordenador. Usa como ejemplo las hojas de datos públicas de sensores de Agilent, Avago y PixArt, y las patentes que describen el método.

- **Profundidad:** intermedia. Hay cifras de hojas de datos, la idea de la correlación entre imágenes y algún cálculo propio sencillo.
- **Conocimientos previos:** qué es una imagen digital y la idea de muestrear. El artículo [¿Cómo sabe el móvil hacia qué lado lo has girado para rotar la pantalla?](06-ComoSabeElMovilCuandoGirarLaPantalla.md) ayuda a entender por qué un sensor de aceleración no serviría aquí.
- **Fuera de alcance:** los ratones de bola, la aceleración del puntero que aplica el sistema operativo, la radio de los ratones inalámbricos y la comparación entre modelos comerciales.

## Respuesta corta

El ratón lleva una cámara de muy pocos píxeles que fotografía la mesa miles de veces por segundo y un procesador que, en cada foto, busca cuánto se ha deslizado la textura respecto a la anterior; la suma de esos deslizamientos es el movimiento que envía al ordenador.

### Resumen de 60 segundos

Debajo del ratón hay un LED o un láser que ilumina la mesa casi en horizontal. Esa luz rasante hace que cualquier fibra, poro o rugosidad proyecte sombras. Una lente forma la imagen de un trozo de mesa de apenas un milímetro sobre un sensor de imagen de 18 × 18 o 30 × 30 píxeles.

El chip toma entre 1500 y 12 000 imágenes por segundo, según el modelo. A esa cadencia, la mesa solo se desliza unos pocos píxeles entre una imagen y la siguiente. Un procesador de señal, dentro del mismo chip, superpone la imagen nueva sobre la de referencia en varias posiciones de prueba. Se queda con la que menos diferencias deja. Esa posición es el desplazamiento.

El chip acumula esos desplazamientos en dos contadores, X e Y, en «cuentas». La resolución se expresa en cuentas por pulgada (cpi): a 400 cpi, cada cuenta equivale a 63,5 µm de recorrido. Un microcontrolador lee los contadores y los envía al ordenador como un informe USB de ratón. El ordenador lo pide cada 8 ms en un ratón USB de baja velocidad y hasta cada 1 ms en uno de velocidad completa.

El ratón nunca sabe dónde está. Solo sabe cuánto se ha movido desde la última vez. Por eso levantarlo no mueve el puntero, y por eso un cristal liso, sin textura que seguir, lo deja ciego.

## Modelo mental

Imagina que viajas en un tren con un agujero en el suelo. Por el agujero ves un trozo de traviesas y grava del tamaño de una moneda. Cierras los ojos, los abres un instante después y comparas lo que ves con lo que recordabas. Si la piedra que estaba en el centro ahora está un poco más a la izquierda, sabes que el tren ha avanzado esa distancia. Sumando todos esos saltos pequeños sabes cuánto has recorrido, aunque no sepas en qué estación estás.

La comparación funciona si miras con frecuencia. Si tardas demasiado en volver a abrir los ojos, la piedra ya ha salido del agujero y no tienes con qué comparar. Si el suelo fuera de cristal liso, no habría ninguna piedra que reconocer.

**Dónde se rompe la analogía.** Tú reconoces una piedra concreta. El chip no reconoce nada: compara dos matrices de números de brillo y calcula, para cada desplazamiento de prueba, cuánto se parecen. Además, no ve la textura como tú. La ilumina de lado para convertir rugosidades de micras en sombras. Y, sobre todo, no mira cada pocos segundos, sino cada 83 µs en los sensores más rápidos.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

Así trabaja un sensor de navegación óptica, según las patentes de HP y Agilent y las hojas de datos de sus sensores:

1. **Iluminación.** Un LED (rojo o infrarrojo) o un láser de tipo VCSEL ilumina la mesa. En los diseños con LED, la luz llega con un ángulo rasante de unos 5° a 20° sobre la superficie.
2. **Imagen.** Una lente forma la imagen de la superficie sobre una matriz de fotodetectores. La distancia entre la lente y la mesa está fijada por la base del ratón: 2,4 mm en el ADNS-2610, con ±0,2 mm de profundidad de campo.
3. **Captura.** El chip integra la luz durante un tiempo de exposición que ajusta solo y digitaliza cada píxel. Cada imagen completa es un «fotograma».
4. **Comparación.** El procesador desplaza el fotograma nuevo respecto a uno de referencia en varias posiciones de prueba. En cada una calcula una medida de parecido entre las zonas que se solapan.
5. **Decisión.** La posición con mejor parecido es el desplazamiento de ese fotograma. La forma de la «cuenca» de parecidos alrededor del mejor valor permite afinar por debajo de un píxel.
6. **Acumulación.** El desplazamiento, convertido a cuentas, se suma a dos registros: Delta_X y Delta_Y. Leerlos los pone a cero.
7. **Envío.** Un microcontrolador lee los registros por un bus serie y los empaqueta como informe USB, PS/2 o de radio. El ordenador recoge ese informe a intervalos fijos.

### 2. Qué hace cada componente

**La fuente de luz.** La luz rasante es la clave de los diseños con LED. La patente US 6,433,780 («Seeing eye mouse», Agilent) explica que la luz que llega con 5° a 20° crea brillos y sombras a partir de la microtextura de la superficie. Cita rasgos de entre 5 y 500 µm: fibras de papel, el tejido de una alfombrilla o los poros de la madera. El ADNS-2610 usa un LED rojo de 639 nm. Los sensores láser, como el ADNS-9800, usan un VCSEL infrarrojo de 832 a 865 nm, invisible para el ojo y de Clase 1 en seguridad ocular. La hoja de datos del ADNS-7530, otro sensor láser de la misma familia, fija el límite de Clase 1 en 716 µW de potencia emitida.

**El moteado del láser.** La luz coherente de un láser, al rebotar en una superficie rugosa, forma una distribución aleatoria de intensidad llamada moteado (*speckle*). La patente US 7,737,948 (Silicon Light Machines) la describe así: un patrón de puntos brillantes y oscuros que se desplaza cuando se mueve el aparato. Ese patrón es otra textura que seguir, además de las sombras.

**La matriz de píxeles.** Es un sensor de imagen de muy baja resolución. El ADNS-2610 tiene 324 píxeles (18 × 18) y el ADNS-9800, 900. La patente de Agilent habla de 16 × 16 a 24 × 24 detectores, de 45 µm de lado sobre una rejilla de 60 µm, con 6 a 8 bits por píxel. Pocos píxeles significa pocos datos que comparar: así se pueden procesar miles de fotogramas por segundo con un consumo bajo.

**El procesador de señal (DSP).** Está en el mismo chip. Para cada posición de prueba suma los cuadrados de las diferencias de brillo entre los píxeles que se solapan. Cuanto menor es la suma, más se parecen. En la versión más simple prueba nueve posiciones: quieto y un píxel en cada una de las ocho direcciones vecinas. Una variante prueba 25, hasta dos píxeles en cada dirección.

**La predicción.** La misma patente describe un truco para ir más rápido. El chip desplaza de antemano la referencia según el último movimiento medido. Si el ratón va a velocidad constante, el siguiente fotograma cae cerca de la posición «quieto» de la búsqueda. Así la búsqueda pequeña de nueve posiciones basta aunque el ratón avance varios píxeles por fotograma.

**La referencia que no se cambia en cada fotograma.** El fotograma de referencia no se sustituye en cada paso. Se mantiene mientras se solape lo suficiente con el nuevo: en una matriz de 16 × 16, hasta unos tres a cinco píxeles de desplazamiento, según la patente. Comparar varios fotogramas con la misma referencia evita que los pequeños errores de redondeo de cada paso se sumen.

**La calidad de superficie.** El chip informa de cuántos rasgos útiles ve en un registro llamado SQUAL. En el ADNS-2610, el número de rasgos es SQUAL × 2. Con nada bajo el sensor, el valor es «casi cero». Si la cuenca de parecidos sale plana, sin un mínimo claro, la patente indica que el ratón está en el aire o que la superficie no tiene rasgos. Entonces el chip deja de informar movimiento.

**El microcontrolador y el USB.** El sensor no habla USB. Un microcontrolador lee Delta_X y Delta_Y por un puerto serie de cuatro hilos y los convierte en un informe de ratón. La especificación HID de USB define un formato mínimo, el «de arranque»: un byte con los botones y un byte con el desplazamiento relativo en X y otro en Y, de −127 a +127. Un ratón puede declarar en su descriptor campos más anchos. El ordenador pide el informe por un canal de interrupción a un intervalo fijo.

### 3. Parámetros que importan

**Tres sensores de ejemplo** (hojas de datos públicas):

| Parámetro | ADNS-2610 (LED) | ADNS-7530 (láser) | ADNS-9800 (láser) |
|---|---|---|---|
| Fuente de luz | LED rojo, 639 nm | VCSEL, 832-865 nm | VCSEL, 832-865 nm |
| Píxeles por fotograma | 324 (18 × 18) | 676 (26 × 26, deducido de la hoja) | 900 |
| Fotogramas por segundo | 1500 | no indicado como cifra única | hasta 12 000 |
| Resolución | 400 cpi | 400 a 2000 cpi | 200 a 8200 cpi, en pasos de unos 200 |
| Velocidad máxima | 12 pulg/s (30 cm/s) | 30 pulg/s (76 cm/s) | 150 pulg/s (3,81 m/s) |
| Aceleración máxima | 0,25 g | 8 g | 30 g |
| Registros de movimiento | 8 bits | 12 bits | 16 bits |
| Detección de levantamiento | profundidad de campo ±0,2 mm | umbral de exposición | de 1 a 5 mm |

**Cuánto avanza la mesa entre fotogramas.** A su velocidad máxima, el ADNS-2610 ve desplazarse la mesa 0,2 mm por fotograma: 12 pulgadas entre 1500 fotogramas. A 400 cpi son unas 3 cuentas. El ADNS-9800 llega a unos 0,32 mm por fotograma a 150 pulg/s y 12 000 fotogramas por segundo (cálculos propios). Más fotogramas por segundo permiten ir más rápido sin que la textura salga del campo de visión.

**Qué significa una cuenta.** A 400 cpi, una cuenta son 63,5 µm. A 8200 cpi son unos 3,1 µm (cálculo propio: 25,4 mm entre las cpi). El sensor no tiene píxeles de 3 µm sobre la mesa. Esa resolución sale de la interpolación por debajo del píxel. Las hojas de datos no dan el error real de cada cuenta.

**Cada cuánto pide el ordenador los datos.** El intervalo lo fija el descriptor del ratón y la velocidad del bus. Según la documentación de Windows, un ratón USB de baja velocidad se consulta cada 8 ms (125 veces por segundo). Uno de velocidad completa puede pedir 1 ms (1000 veces por segundo). En alta velocidad el mínimo es un microfotograma de 125 µs.

**Cabe o no cabe en un informe.** Un ratón a 1600 cpi que se mueve a 1 m/s genera unas 63 000 cuentas por segundo (cálculo propio). Con un informe cada 1 ms, son 63 cuentas: caben en un byte con signo. Con uno cada 8 ms, son unas 504, que no caben en el formato de arranque de ±127. Por eso los sensores acumulan en registros de 16 bits y los ratones rápidos declaran campos más anchos.

**El consumo y los modos de reposo.** El ADNS-2610 consume unos 15 mA a 5 V moviéndose y se duerme tras un segundo sin movimiento. El ADNS-9800 tiene tres modos de reposo que toman un fotograma cada 20, 100 y 500 ms. En reposo, el sensor sigue mirando la mesa de vez en cuando, solo para saber si debe despertar.

### 4. Diagrama o flujo

```text
          LED o láser                 lente             matriz 18×18 a 30×30 px
   luz rasante (5°-20°) ──► mesa ──► (2,4 mm) ──► fotograma n, cada 83 µs a 667 µs
                              ▲
                  sombras de rugosidades de 5 a 500 µm

   Búsqueda de nueve posiciones (desplazamiento de prueba del fotograma nuevo):

        ┌─────┬─────┬─────┐
        │ ↖   │  ↑  │  ↗  │       para cada casilla:
        ├─────┼─────┼─────┤         S = Σ (referencia − nuevo)²  en la zona solapada
        │  ←  │  ·  │  →  │       gana la casilla con S mínima
        ├─────┼─────┼─────┤       la forma de la cuenca alrededor → fracción de píxel
        │ ↙   │  ↓  │  ↘  │       cuenca plana → «en el aire» o sin textura → no informa
        └─────┴─────┴─────┘
             (centradas en la predicción: el último movimiento medido)

   desplazamiento ──► Delta_X, Delta_Y (se acumulan) ──► microcontrolador
                                                               │ lee y pone a cero
                                                               ▼
                           informe HID: [botones][ΔX][ΔY]  ──► ordenador
                                                  cada 8 ms (baja velocidad)
                                                  o cada 1 ms (velocidad completa)
```

## Límites, excepciones y casos reales

- **Cristal y espejo.** Un cristal transparente no tiene textura en el plano que enfoca la lente. Un espejo devuelve la luz rasante hacia el lado contrario, no hacia la lente. En los dos casos la calidad de superficie cae y el chip deja de informar. La patente US 5,644,139 propone, para superficies brillantes, luz incoherente que llegue en perpendicular. Cuánto mejora cada diseño comercial sobre cristal no está verificado con fuentes primarias.
- **Demasiado rápido.** Si la mesa se desplaza más de lo que cubre la búsqueda entre dos fotogramas, el parecido ya no tiene un mínimo claro. El sensor pierde la cuenta y el puntero se para o salta. Por eso las hojas de datos dan una velocidad máxima. Un sensor de 12 pulg/s es fácil de superar en un gesto brusco. Uno de 150 pulg/s, casi imposible con la mano.
- **Acelerones.** La predicción supone que el movimiento cambia poco entre fotogramas. Un arranque muy brusco la desajusta. La hoja de datos lo refleja en el límite de aceleración: 0,25 g en el ADNS-2610 y 30 g en el ADNS-9800.
- **Levantar el ratón.** Al subirlo, la imagen se desenfoca y la textura se difumina. El ADNS-2610 solo enfoca bien dentro de ±0,2 mm. Los sensores más recientes detectan el levantamiento por encima de una altura de 1 a 5 mm y dejan de informar. Mientras el ratón está a medio subir, el puntero puede temblar.
- **Texturas que se repiten.** Si la superficie repite el mismo dibujo con un paso igual a un desplazamiento de prueba, dos posiciones encajan igual de bien. Es una consecuencia del método de comparación. No hay cifras de fabricante que indiquen cuándo ocurre (no verificado).
- **El error se acumula.** El ratón solo mide diferencias. Cualquier error pequeño de cada fotograma se suma y no se corrige nunca, porque no hay una referencia absoluta. Para un puntero no importa: tu ojo y tu mano corrigen en cada momento.
- **El primer movimiento tras el reposo.** En el modo de reposo más profundo del ADNS-9800, el chip mira la mesa cada 500 ms. El primer movimiento puede tardar hasta ese tiempo en detectarse (estimación propia a partir de la hoja de datos).

## Consecuencias prácticas

- **Una alfombrilla ayuda por su textura, no por su color.** Lo que el sensor necesita son rasgos que proyecten sombras o motas bajo su luz. Una superficie con textura fina y uniforme da una calidad de superficie alta y estable.
- **Más cpi no es más precisión.** Las cpi dicen cuántas cuentas envía el ratón por pulgada. No dicen cuánto se equivoca en cada una. Subirlas hace que el mismo gesto mueva más el puntero.
- **La tasa de consulta se nota en el retraso.** Con un informe cada 8 ms, un movimiento puede esperar hasta 8 ms antes de salir hacia el ordenador. Con uno cada 1 ms, hasta 1 ms (cálculo propio a partir de los periodos). Para un puntero de oficina, la diferencia casi no se percibe. En un juego rápido, sí puede importar.
- **Levantar el ratón para recolocarlo funciona por diseño.** Sin textura enfocada, el chip no informa movimiento. El puntero se queda quieto y puedes volver a apoyar el ratón donde quieras.
- **Los ratones inalámbricos viven del reposo.** Un sensor que toma miles de imágenes por segundo gasta decenas de miliamperios. Dormir tras un segundo quieto y mirar la mesa solo cada pocas décimas de segundo es lo que alarga las pilas.
- **Para quien diseña.** La cadencia de fotogramas es el parámetro que manda. Fija la velocidad máxima, el consumo y cuánto trabajo tiene el procesador. La resolución en cpi es casi un ajuste de escala.

## Preguntas frecuentes

### ¿Son lo mismo DPI y CPI?

En ratones se usan como sinónimos. El término correcto es cpi, cuentas por pulgada, porque el ratón no imprime ni muestra puntos: envía cuentas de desplazamiento. Las hojas de datos de los sensores usan cpi.

### ¿Qué diferencia hay entre un ratón óptico de LED y uno láser?

Los dos usan el mismo método: fotografiar la superficie y comparar fotogramas. Cambia la luz. El LED crea sombras con luz rasante. El láser, al ser coherente, crea además un moteado que también sirve de textura. Los sensores láser de las hojas citadas son más rápidos, pero lo que fija la velocidad máxima es sobre todo la cadencia de fotogramas, no el tipo de luz.

### ¿Podría un ratón medir su movimiento con un acelerómetro, como el móvil?

No con la precisión necesaria. Un acelerómetro mide aceleración, y para pasar a distancia hay que integrar dos veces. Cualquier pequeño error del cero crece entonces con el cuadrado del tiempo. El artículo [¿Cómo sabe el móvil hacia qué lado lo has girado para rotar la pantalla?](06-ComoSabeElMovilCuandoGirarLaPantalla.md) explica ese problema con el giroscopio. El ratón óptico mide la distancia directamente contra la mesa.

### ¿Funciona igual el panel táctil de un portátil?

No. El panel táctil no mira ninguna superficie: mide la posición del dedo con una rejilla de electrodos capacitivos, igual que una pantalla táctil. Se explica en [¿Cómo sabe la pantalla táctil del móvil en qué punto la estás tocando?](04-ComoSabeLaPantallaDondeLaTocas.md).

## Fuentes

- G. B. Gordon, D. L. Knee, R. Badyal y J. T. Hartlove (Agilent Technologies). *Seeing eye mouse for a computer system*. Patente US 6,433,780 B1, concedida el 13 de agosto de 2002. <https://uspto.report/patent/grant/6433780>
- R. R. Allen, D. Beard, M. T. Smith y B. J. Tullis. *Navigation technique for detecting movement of navigation sensors relative to an object*. Patente US 5,644,139, concedida el 1 de julio de 1997. <https://patents.google.com/patent/US5644139>
- B. A. Spurlock, J. I. Trisnadi, S. Sanders y C. B. Carlisle (Silicon Light Machines / Cypress Semiconductor). *Speckle navigation system*. Patente US 7,737,948 B2, concedida el 15 de junio de 2010. <https://patents.google.com/patent/US7737948>
- Agilent Technologies / Avago. *ADNS-2610 Optical Mouse Sensor*, hoja de datos. <https://fab.cba.mit.edu/classes/863.09/people/labrune/files/camera/ADNS2610.pdf>
- Avago Technologies. *ADNS-7530 Integrated Molded Lead-Frame DIP Sensor*, hoja de datos. <https://www.mouser.com/datasheet/2/678/avagotechnologies_datasheet-15-1217178.pdf>
- Avago Technologies / PixArt Imaging. *ADNS-9800 Laser Gaming Sensor*, hoja de datos. <https://datasheets.ibselectronics.com/ADNS-9800-Avago-datasheet-10666463.pdf>
- USB Implementers Forum. *Device Class Definition for Human Interface Devices (HID)*, versión 1.11 (apéndice B, «Boot Interface Descriptors»). <https://usb.org/node/1826> · Copia en PDF: <https://cscott.net/usb_dev/data/devclass/hid1_1.pdf>
- Microsoft. «USB_ENDPOINT_DESCRIPTOR structure (usbspec.h)», documentación de controladores de Windows (periodos de consulta por velocidad). <https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/usbspec/ns-usbspec-_usb_endpoint_descriptor>
