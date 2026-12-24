---
title: "¿Cómo sabe el móvil en qué planta de un edificio estás?"
section: "05_Geolocalizacion"
language: "es"
status: "published"
order: 5
depth: "intermediate"
summary: "El aire pesa: al subir una planta de unos 3 m, la presión baja unos 36 Pa. El barómetro del móvil detecta cambios de pocos pascales, así que nota cuándo subes o bajas. Para saber a qué altura absoluta estás necesita además una presión de referencia cercana y actualizada, porque el tiempo atmosférico y el propio sensor desplazan la lectura decenas de pascales. Y pasar de altura a número de planta exige conocer el edificio."
prerequisites:
  - "Cómo calcula el GPS una posición (artículo 05·01)"
  - "Cómo localiza el móvil sin GPS (artículo 05·02)"
translation: "../../EN/05_Positioning/05-HowAPhoneKnowsWhichFloorYouAreOn.md"
---

# ¿Cómo sabe el móvil en qué planta de un edificio estás?

## Pregunta y encuadre

En un mapa, el móvil te sitúa sobre el plano con un margen de pocos metros. Pero dentro de un edificio de diez plantas, la posición horizontal no basta. La pregunta es cómo averigua el móvil la tercera coordenada: a qué altura estás y, si se puede, en qué planta.

El artículo explica el barómetro del móvil, la física que relaciona presión y altura, y por qué hace falta una referencia externa para pasar de «he subido 6 m» a «estás a 42 m». También explica qué pide el estándar de posicionamiento de las redes móviles y qué exige la normativa de llamadas de emergencia en Estados Unidos. No cubre cómo se dibujan los planos de interiores ni el posicionamiento horizontal dentro de edificios.

Conviene haber leído cómo calcula el GPS una posición ([artículo 05·01](01-ComoCalculaElGPSTuPosicion.md)) y cómo se localiza el móvil con WiFi y antenas ([artículo 05·02](02-ComoTeLocalizaElMovilSinGPS.md)). La profundidad es intermedia. Hay una relación física sencilla, explicada paso a paso. Las cuentas propias se marcan como «calculado».

## Respuesta corta

El móvil mide la presión del aire con un barómetro diminuto, que cae unos 12 Pa por cada metro que sube, y la compara con una presión de referencia cercana para convertirla en altura; el número de planta sale después de cruzar esa altura con datos del edificio.

### Resumen de 60 segundos

El aire tiene peso. Cuanto más arriba estás, menos aire tienes encima y menos presión soportas. Cerca del nivel del mar, la presión baja unos 12 Pa por metro. Una planta de 3 m supone unos 36 Pa.

Los barómetros de los móviles son chips de 2 × 2 mm. Uno diseñado para móviles, el Bosch BMP390, mide cambios relativos con una precisión de ±3 Pa, unos ±25 cm. Eso basta para notar que has subido una planta en el ascensor.

El problema es el valor absoluto. La presión también cambia con el tiempo atmosférico, a lo largo de horas. Y cada sensor tiene su propio desvío: el mismo chip admite ±50 Pa de error absoluto, unos ±4 m. Si el móvil solo conoce su lectura, no puede separar «estoy en la planta 8» de «hoy hay borrasca».

La solución es una referencia. Una estación cercana publica su presión a una altura conocida. El móvil, o un servidor, resta las dos y obtiene la diferencia de altura. El estándar de las redes 4G y 5G ya define cómo enviar esa referencia al móvil.

Aun así, el resultado es una altura en metros, no una planta. Para saber la planta hace falta saber a qué altura está el suelo del edificio y cuánto mide cada piso.

## Modelo mental

Piensa en una pila de mantas sobre una cama. La manta de abajo soporta el peso de todas las demás. La de arriba no soporta ninguna. Si alguien pudiera medir cuánto peso tiene encima, sabría en qué manta está.

La atmósfera es esa pila. Cada metro de aire es una manta que pesa unos 12 Pa cerca del suelo. El barómetro mide el peso que tiene encima.

La analogía se rompe en dos puntos. Primero, las mantas no cambian, pero el aire sí. Una borrasca es como si alguien quitara mantas de toda la pila a la vez: tu lectura baja aunque no te muevas. Por eso hace falta comparar con alguien que esté quieto a una altura conocida. Segundo, el aire se comprime. Las capas de abajo están más apretadas y pesan más por metro que las de arriba. A 1000 m de altitud, un metro ya no pesa 12 Pa sino unos 10,9 Pa (calculado).

## Mecanismo técnico

### 1. Qué ocurre en el sistema

El móvil usa la presión de dos maneras distintas.

**Modo relativo: ¿he subido o bajado?** El móvil lee el barómetro de forma periódica. Si la presión cae 36 Pa en 20 segundos, es casi seguro que has subido una planta. El tiempo atmosférico cambia la presión mucho más despacio, en horas. Los acelerómetros ayudan a separar un ascensor (aceleración breve y luego quietud) de unas escaleras (pasos). Este modo no necesita ninguna referencia externa, pero solo da cambios, no la altura absoluta.

**Modo absoluto: ¿a qué altura estoy?** Este modo sigue cinco pasos:

1. **Medida.** El barómetro entrega la presión del aire en pascales, sin corregir.
2. **Referencia.** Una fuente externa aporta la presión en un punto de altura conocida, cercano y reciente. Puede ser una estación meteorológica o una red de sensores fijos.
3. **Diferencia.** Se restan las dos presiones. Con la relación de la atmósfera, esa diferencia se convierte en metros de altura.
4. **Calibración.** Se corrige el desvío propio del sensor del móvil, que puede ser de decenas de pascales.
5. **Altura y planta.** Se obtiene la altura sobre una superficie de referencia. Si se conoce el edificio, se traduce a planta.

El cálculo puede hacerlo el propio móvil o un servidor de la red. El estándar de posicionamiento contempla las dos opciones.

### 2. Qué hace cada componente

**El sensor.** Es un chip MEMS: una membrana muy fina sobre una cavidad cerrada. La presión del aire empuja la membrana y la deforma. El chip convierte esa deformación en una señal eléctrica y la digitaliza. El sensor que se toma como ejemplo en este artículo, el Bosch BMP390, mide 2,0 × 2,0 × 0,75 mm y consume unos 3,2 µA de media con una lectura por segundo. Puede leer hasta 200 veces por segundo.

**La física: presión y altura.** La presión en un punto es el peso de la columna de aire que hay encima. Al subir una altura pequeña Δh, la presión cae en ρ·g·Δh. Aquí ρ es la densidad del aire y g la gravedad. En la atmósfera estándar de EE. UU. de 1976, a nivel del mar, ρ = 1,225 kg/m³ y g = 9,80665 m/s². Eso da unos 12,0 Pa por metro, o 1 hPa cada 8,3 m (calculado).

Para diferencias grandes, la densidad no es constante. Se usa entonces la fórmula de la atmósfera estándar, que tiene en cuenta que el aire se enfría y se enrarece con la altura. Android incluye una función para hacerlo. Su propia documentación recomienda restar dos alturas calculadas con la misma presión estándar, de 1013,25 hPa, cuando solo interesa la diferencia.

**La temperatura.** El aire caliente es menos denso. Con la misma diferencia de presión, la diferencia de altura es mayor si hace calor. El efecto es proporcional a la temperatura absoluta. Un error de 10 °C supone un 3,5 % de error en la altura (calculado). En una planta de 3 m son unos 10 cm. En 100 m ya son unos 3,5 m. Por eso el estándar permite enviar también la temperatura de la referencia.

**La referencia.** El protocolo de posicionamiento de 4G y 5G (LPP, especificación 3GPP TS 37.355) define qué puede enviar el servidor al móvil:

- La presión de referencia, en pascales. Se codifica como diferencia respecto a 101 325 Pa, entre −20 000 y +10 000 Pa.
- La temperatura en ese punto, opcional.
- La zona donde vale la referencia: un rectángulo de hasta 128 × 128 km, con gradientes de presión hacia el norte y el este, en Pa/km.
- El periodo de validez, en pasos de 15 minutos.
- El ritmo al que cambia la presión, en unidades de 10 Pa por hora.

Los dos últimos campos existen porque la referencia envejece. El tiempo atmosférico la mueve mientras el móvil la usa.

**El informe del móvil.** El móvil envía su presión sin corregir, como un número entero de pascales entre 30 000 y 115 000. Puede añadir su incertidumbre y su nivel de confianza. Una ampliación posterior le permite enviar además el ajuste que él mismo aplica. El estándar define tres modos: el móvil mide y la red calcula; el móvil calcula con ayuda de la red; o el móvil calcula solo.

**La calibración.** Es la parte menos estandarizada. La FCC, el regulador de telecomunicaciones de EE. UU., recoge que los sensores ya instalados pueden calibrarse de forma remota con datos de estaciones meteorológicas. Los métodos concretos de cada fabricante no son públicos y no se han podido verificar para este artículo.

### 3. Parámetros que importan

**Cuánto es una planta.**

| Magnitud | Valor | Escenario |
|---|---|---|
| Caída de presión por metro | 12,0 Pa | Nivel del mar, atmósfera estándar (calculado) |
| Caída de presión por metro | 10,9 Pa | 1000 m de altitud, atmósfera estándar (calculado) |
| Una planta de 3 m | unos 36 Pa (0,36 hPa) | Nivel del mar (calculado) |
| 1 hPa equivale a | unos 8,3 m | Nivel del mar (calculado) |

**Lo que da el sensor.** Cifras del Bosch BMP390, convertidas a altura a nivel del mar (calculado):

| Parámetro | Valor | Equivalente en altura |
|---|---|---|
| Precisión relativa | ±3 Pa (700–1100 hPa, 25–40 °C) | ±25 cm |
| Precisión absoluta | ±50 Pa (300–1100 hPa, 0–65 °C) | unos ±4,2 m |
| Ruido eficaz | 0,02 Pa (filtro más lento) | menos de 1 cm |
| Deriva por temperatura | ±0,6 Pa/K | unos 5 cm por grado |
| Estabilidad a 12 meses | ±16 Pa | unos ±1,3 m |
| Desplazamiento al soldarlo | menos de ±80 Pa | hasta unos ±6,7 m |

La precisión relativa basta para distinguir plantas. La absoluta, no. Y el desplazamiento al soldar el chip a la placa ya equivale a más de dos plantas.

**Lo que se mide en móviles reales.** Dos estudios con móviles de 2013 a 2015 dan una idea del problema:

- Xia y colaboradores (2015) compararon tres móviles con un barómetro de referencia. Los desvíos fijos fueron de +109, +164 y +325 Pa. Equivalen a unos 9, 14 y 27 m (calculado). Con barómetros de referencia en el edificio, acertaron la planta entre el 88 % y el 99 % de las veces, según el móvil y el lugar.
- Muralidharan y colaboradores (2014) midieron una diferencia media de 120 Pa entre dos móviles del mismo modelo, unos 10 m. Un móvil quieto derivó el equivalente a 1,4 m en 15 minutos.

**Lo que se exige.** La FCC fijó en 2019 un requisito de altura para las llamadas de emergencia desde móviles en interiores:

- Error vertical de ±3 m en el 80 % de las llamadas, medido respecto al móvil.
- En las 25 mayores áreas de mercado antes del 3 de abril de 2021, y en las 50 mayores antes del 3 de abril de 2023, para los operadores nacionales.
- El dato se entrega como altura sobre el elipsoide, en metros, no como planta.

En las pruebas previas, la solución de NextNav logró 1,8 m en el 80 % de las medidas en interiores. La de Polaris, 2,8 m tras recalibrar los sensores.

**Comparación con el GPS.** El estándar de rendimiento del GPS de 2020 observó errores verticales de 5 m o menos el 95 % del tiempo, a cielo abierto. Dentro de un edificio la señal llega muy debilitada o no llega. Por eso la altura en interiores depende sobre todo del barómetro.

### 4. Diagrama o flujo

```text
 Estación de referencia (altura conocida)        Móvil en la planta 8
   presión p_ref, temperatura T_ref                 barómetro: p_móvil
          │                                                │
          ▼                                                ▼
 Servidor de posicionamiento ── LPP ──►  presión sin corregir (Pa)
   refPressure, refTemperature,              + incertidumbre
   zona de validez, gradientes,                     │
   periodo, ritmo de cambio (10 Pa/h)               ▼
          │                               corrección de calibración
          └──────────────► resta: Δp = p_ref − p_móvil
                                    │
                                    ▼
                    Δh ≈ Δp / (ρ·g)   ≈ Δp / 12 Pa por metro
                    (fórmula completa si Δh es grande)
                                    │
                                    ▼
                 altura en metros (lo que pide la FCC: ±3 m, 80 %)
                                    │
                     ¿datos del edificio? (cota del suelo, altura de plantas)
                         │ sí                        │ no
                         ▼                           ▼
                   número de planta          solo altura en metros
```

## Límites, excepciones y casos reales

**El tiempo atmosférico mueve la referencia.** La presión a nivel del mar cambia con el paso de las borrascas y los anticiclones. Un móvil quieto puede ver su lectura derivar el equivalente a más de un metro en un cuarto de hora. Si la referencia tiene una hora de antigüedad, esa deriva entra entera en la altura calculada. El estándar incluye el periodo de validez y el ritmo de cambio justo para esto.

**El edificio tiene su propia presión.** En un edificio alto con calefacción en invierno, el aire caliente del interior tiende a subir y salir por arriba. Esto se llama efecto chimenea. Crea diferencias de presión entre dentro y fuera. Un boletín técnico del Consejo Nacional de Investigación de Canadá da un ejemplo extremo: un edificio de 183 m con 55 °C de diferencia entre dentro y fuera. La diferencia total es de unos 500 Pa, y unos 200 Pa caen en la entrada (convertido desde pulgadas de agua). Esos 200 Pa equivalen a unos 17 m de altura aparente (calculado). Muralidharan y colaboradores observaron además que, en edificios climatizados, la presión variaba dentro de una misma planta. Casos así hacen que la presión dentro no siga la de la atmósfera exterior.

**El sensor se desvía.** Montar el chip en la placa ya puede desplazarlo hasta 80 Pa. Con el tiempo deriva más. Sin calibrar, un móvil puede leer la presión de dos o tres plantas más arriba o más abajo. Calibrar exige comparar el sensor con algo fiable: una referencia cercana cuando la altura del móvil se conoce bien, por ejemplo.

**Bolsillos, viento y manos.** El barómetro mide la presión justo en el orificio del móvil. En el estudio de Xia, el acierto bajó del 99,4 % con el móvil en la mano a cerca del 95,5 % en el bolsillo. El viento sobre el orificio o una funda que lo tape también pueden alterar la medida. Esto último no está cuantificado en las fuentes consultadas.

**De metros a planta no hay atajo.** La FCC concluyó en 2019 que identificar la planta no era técnicamente viable en ese momento. Por eso exige altura en metros y solo pide la planta cuando el operador tenga información fiable. Hay edificios con la entrada principal en la planta 2, entresuelos o plantas de 5 m. Sin un modelo del edificio, la misma altura puede ser dos plantas distintas.

**Lo que hace cada sistema operativo no es público.** Cómo combina cada móvil barómetro, GNSS, WiFi y acelerómetros para estimar la planta no está documentado de forma abierta. No se ha podido verificar para este artículo.

## Consecuencias prácticas

En una llamada de emergencia desde un edificio alto, la altura puede ahorrar a los servicios de rescate buscar planta por planta. Por eso la FCC la exige en EE. UU. La propia FCC señala que casi todos los móviles del mercado parecen tener ya un barómetro.

En una aplicación de mapas, el modo relativo es el más robusto. Saber que has bajado dos plantas desde la entrada no requiere referencia. Si el mapa conoce en qué planta está la entrada, puede seguirte sin saber tu altura absoluta.

En una aplicación de deporte, el barómetro mide bien el desnivel de una subida. Lo que no puede dar sin referencia es la altitud exacta de la cima, porque el tiempo cambia durante la ruta. Cada hectopascal que cambie el tiempo equivale a unos 8 m de error (calculado).

Para quien diseña el móvil, el sensor es barato en energía: unos pocos microamperios. El coste está en el diseño mecánico. El chip necesita contacto con el aire exterior a través de un orificio protegido del agua y del polvo. Y el fabricante tiene que resolver la calibración, que es lo que separa una buena altura de una mala.

## Preguntas frecuentes

### ¿Por qué no basta con el GPS para saber la altura?

Porque el GPS es peor en vertical que en horizontal. Todos los satélites que ve el móvil están por encima del horizonte, ninguno por debajo. Esa geometría deja peor resuelta la altura. A cielo abierto, el GPS observó errores verticales de hasta 5 m el 95 % del tiempo. Dentro de un edificio suele no haber señal útil.

### ¿El móvil sabe en qué planta estás si está en modo avión?

Puede saber que has subido o bajado, porque el modo relativo no necesita red. Para la altura absoluta necesita una referencia reciente. Sin conexión, solo puede usar la última que recibió, que va perdiendo validez con el tiempo.

### ¿Altura sobre el elipsoide es lo mismo que altura sobre el nivel del mar?

No. El elipsoide es una superficie matemática que aproxima la forma de la Tierra. El GPS da la altura respecto a él. El nivel medio del mar sigue la gravedad. Las dos superficies no coinciden, y la diferencia varía de un lugar a otro. La FCC pide altura sobre el elipsoide porque es la misma referencia que usa el GNSS.

## Fuentes

- [FCC — Wireless E911 Location Accuracy Requirements, Fifth Report and Order (FCC 19-124), Federal Register, 16 de enero de 2020](https://www.govinfo.gov/content/pkg/FR-2020-01-16/html/2019-28483.htm). Requisito de ±3 m para el 80 % de las llamadas en interiores; plazos de 2021 y 2023; altura sobre el elipsoide en lugar de planta; resultados de NextNav (1,8 m) y Polaris (2,8 m tras recalibrar); calibración remota con estaciones meteorológicas; casi todos los móviles con barómetro.
- [3GPP TS 37.355 — LTE Positioning Protocol (LPP)](https://3gpp.org/dynareport/37355.htm). Apartado 6.5.5, posicionamiento con sensores: presión sin corregir de 30 000 a 115 000 Pa, incertidumbre y ajuste; datos de asistencia con presión de referencia respecto a 101 325 Pa, temperatura, zona de validez de hasta 128 × 128 km con gradientes, periodo en pasos de 15 minutos y ritmo de cambio en 10 Pa/h.
- [3GPP TS 38.305 V19.3.0 — NG-RAN; Stage 2 functional specification of UE positioning in NG-RAN (2026)](https://www.3gpp.org/ftp/specs/PDF/2026-09/Rel-19/38_series/38305-j30.pdf). Apartado 8.4, posicionamiento con sensor de presión barométrica: presión de referencia, punto y temperatura de referencia; modos asistido por el móvil, basado en el móvil y autónomo.
- [Bosch Sensortec — BMP390, ficha del producto](https://www.bosch-sensortec.com/products/environmental-sensors/pressure-sensors/bmp390/). Precisión relativa ±0,03 hPa (±25 cm), absoluta ±0,50 hPa, ruido de 0,02 Pa, coeficiente de temperatura ±0,6 Pa/K, estabilidad de ±0,16 hPa en 12 meses, desplazamiento al soldar menor de ±0,8 hPa, 3,2 µA a 1 Hz, encapsulado de 2,0 × 2,0 × 0,75 mm, hasta 200 Hz.
- [NOAA, NASA y USAF — U.S. Standard Atmosphere, 1976 (NOAA-S/T-76-1562)](https://ntrs.nasa.gov/search.jsp?R=19770009539). Atmósfera estándar: valores a nivel del mar de presión, densidad, temperatura y gravedad, y gradiente térmico de 6,5 K/km, usados para los cálculos de este artículo.
- [Android Developers — SensorManager](https://developer.android.com/reference/android/hardware/SensorManager). Función getAltitude y constante PRESSURE_STANDARD_ATMOSPHERE de 1013,25 hPa; recomendación de restar dos alturas para obtener una diferencia.
- [H. Xia, X. Wang, Y. Qiao, J. Jian e Y. Chang, «Using Multiple Barometers to Detect the Floor Location of Smart Phones with Built-in Barometric Sensors for Indoor Positioning», Sensors 15(4), 7857–7877 (2015)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4431287/). Desvíos de tres móviles frente a un barómetro de referencia; acierto de planta por móvil, lugar y forma de llevarlo.
- [K. Muralidharan, A. J. Khan, A. Misra, R. K. Balan y S. Agarwal, «Barometric Phone Sensors – More Hype Than Hope!», ACM HotMobile 2014](https://microsoft.com/en-us/research/wp-content/uploads/2016/02/hotmobile14b.pdf). Diferencia de 1,2 hPa entre dos móviles del mismo modelo; deriva de 1,4 m en 15 minutos con el móvil quieto; presión variable dentro de una misma planta en edificios climatizados; necesidad de infraestructura de calibración.
- [A. G. Wilson y G. T. Tamura, «Stack Effect and Building Design», Canadian Building Digest CBD-107, National Research Council Canada (1968)](https://web.mit.edu/parmstr/Public/NRCan/CanBldgDigests/cbd107_e.html). Efecto chimenea: ejemplo de un edificio de 600 ft con 100 °F de diferencia, unas 2 pulgadas de agua en total y unas 0,8 en la entrada.
- [GPS Standard Positioning Service (SPS) Performance Standard, 5.ª edición (2020)](https://www.gps.gov/technical/ps/2020-SPS-performance-standard.pdf). Precisión observada de 5 m o menos en vertical el 95 % del tiempo (resumen ejecutivo).
