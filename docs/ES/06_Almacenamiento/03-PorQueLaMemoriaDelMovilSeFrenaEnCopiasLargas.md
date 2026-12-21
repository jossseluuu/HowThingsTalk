---
title: "¿Por qué la memoria del móvil escribe muy rápido al principio de una copia larga y luego se frena?"
section: "06_Almacenamiento"
language: "es"
status: "published"
order: 3
depth: "intermediate"
summary: "La memoria flash de un móvil guarda tres bits por celda, y escribir así es lento porque cada celda tiene que quedar en uno de ocho niveles muy estrechos. Para que las escrituras parezcan rápidas, una parte de las celdas trabaja guardando un solo bit, que se programa varias veces más deprisa. Ese búfer SLC, que en UFS se llama WriteBooster, absorbe el principio de la copia. Cuando se llena, los datos van directos al modo de tres bits y la velocidad cae. Más tarde, en reposo, el controlador reescribe lo que guardó en el búfer en modo TLC para recuperar el espacio."
prerequisites:
  - "Celdas, páginas y bloques de la memoria flash, y programación por pulsos (artículo 06·01)"
  - "Qué es una caché"
translation: "../../EN/06_Storage/03-WhyPhoneStorageSlowsDownInLongWrites.md"
---

# ¿Por qué la memoria del móvil escribe muy rápido al principio de una copia larga y luego se frena?

## Pregunta y encuadre

Copias una carpeta de vídeos del ordenador al móvil, o el móvil descarga una actualización grande. Los primeros segundos la transferencia vuela. Después, sin que cambie nada visible, la velocidad cae a una fracción. La pregunta de este artículo es por qué: ¿qué ocurre dentro de la memoria del móvil para que escriba mucho más deprisa al principio de una copia larga que al final?

El recorrido empieza en la celda: por qué guardar tres bits en ella cuesta mucho más tiempo que guardar uno. Después explica el búfer de escritura en modo de un bit, que el estándar UFS de los móviles llama WriteBooster, y lo que pasa cuando se llena y cuando se vacía. No es una guía para acelerar el móvil ni compara modelos. Tampoco trata la velocidad de lectura ni el cable o la red, que pueden ser el cuello de botella antes que la memoria.

La profundidad es intermedia. Ayuda haber leído el [artículo 06·01](01-QuePasaEnLaFlashCuandoBorrasUnaFoto.md), que explica qué es una celda flash, cómo se programa con pulsos y por qué se escribe por páginas y se borra por bloques. Para la caché de RAM del sistema operativo, que también influye, sirve el [artículo 06·02](02-ComoSobreviveElSistemaDeArchivosAUnApagon.md).

## Respuesta corta

La memoria escribe primero en celdas configuradas para guardar un solo bit, que se programan varias veces más deprisa que las de tres bits; cuando ese búfer se agota, el resto de la copia tiene que escribirse en el modo lento de tres bits.

### Resumen de 60 segundos

Casi toda la memoria de un móvil actual es TLC: cada celda guarda 3 bits, así que tiene que distinguir 8 niveles de carga. Colocar una celda en uno de ocho niveles estrechos exige muchos pulsos pequeños, cada uno seguido de una comprobación. Por eso programar en TLC tarda del orden de milisegundos por página. Las mismas celdas usadas con un solo bit solo necesitan dos niveles muy separados. Se programan con pocos pulsos grandes, en una fracción de ese tiempo.

El controlador aprovecha esa diferencia. Reserva una zona y la usa en modo de un bit (pseudo-SLC) como búfer de escritura. Mientras hay hueco en ese búfer, la copia va a velocidad de SLC. Cuando se llena, los datos nuevos van directos a TLC y la velocidad cae. En una memoria UFS 3.1 de 128 GB, el fabricante declara 950 MB/s de escritura secuencial con WriteBooster y 200 MB/s como valor típico.

El búfer no es gratis. Cuando el móvil está en reposo, el controlador relee lo que guardó en modo SLC y lo reescribe en TLC, para liberar el búfer y no perder capacidad. Cada dato se escribe dos veces, lo que gasta más ciclos de la flash.

## Modelo mental

Piensa en una oficina de correos en plena campaña de Navidad. Los paquetes que llegan se dejan primero en una mesa grande junto a la puerta, sin clasificar. Dejar un paquete ahí lleva un segundo. Colocarlo en su estantería exacta, en un casillero entre miles, lleva mucho más. Mientras queda sitio en la mesa, la cola avanza deprisa. Cuando la mesa se llena, cada paquete nuevo tiene que ir directo a su casillero y la cola se frena. Por la noche, con la oficina cerrada, los empleados vacían la mesa y colocan todo en su sitio.

La analogía se rompe en dos puntos. Primero, la mesa y las estanterías no son muebles distintos: son las mismas celdas usadas de dos maneras. Una celda que guarda un bit «rápido» ocupa el sitio de una que podría guardar tres. Segundo, en correos ordenar por la noche no estropea nada. En la flash, vaciar el búfer significa volver a programar los datos en otras celdas, y cada programación y borrado desgasta un poco la memoria.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

Una copia larga hacia el almacenamiento del móvil pasa por cinco fases:

1. **Llega la orden de escritura.** El sistema operativo envía los datos a la memoria UFS por bloques lógicos. Los primeros pueden quedarse un momento en la caché de RAM del sistema operativo, como explica el [artículo 06·02](02-ComoSobreviveElSistemaDeArchivosAUnApagon.md).
2. **El controlador los escribe en el búfer SLC.** Si WriteBooster está activo y queda búfer libre, el controlador programa los datos en celdas configuradas en modo de un bit. JEDEC lo describe como «una caché SLC no volátil que amplifica la velocidad de escritura» (anuncio de UFS 3.1). Al ser no volátil, los datos ya están a salvo ahí aunque se corte la corriente.
3. **El búfer se agota.** El búfer tiene capacidad limitada. Cuando se llena, los datos nuevos se escriben directamente en la zona de usuario, que es TLC, y el rendimiento de escritura cae (KIOXIA, ficha técnica de WriteBooster).
4. **El controlador vacía el búfer en reposo.** Cuando el anfitrión lo permite, el controlador lee lo que guardó en modo SLC, lo programa en TLC y borra los bloques del búfer. La documentación del núcleo Linux indica que, con el vaciado activado, el dispositivo lo ejecuta cuando la cola de órdenes está vacía. También puede permitirse durante el estado de hibernación del enlace.
5. **El búfer vuelve a estar disponible.** La siguiente ráfaga de escrituras vuelve a ir rápida. Mientras el vaciado está en marcha, las escrituras nuevas pueden ir más lentas (KIOXIA).

### 2. Qué hace cada componente

**La celda y sus niveles.** Una celda flash guarda carga, y esa carga fija su tensión umbral. Para guardar *n* bits, la celda tiene que caer en una de 2ⁿ ventanas de tensión: 2 en SLC, 4 en MLC y 8 en TLC (Cai et al., apartado 3.1). El rango total de tensión no crece con los bits. Por tanto, cada ventana es más estrecha y los márgenes entre ventanas se reducen (Cai et al., apartado 1).

**Programar por pulsos (ISPP).** La celda se programa con pulsos cortos de alta tensión. Después de cada pulso se verifica si ya ha llegado a su nivel. El proceso se repite hasta alcanzarlo (Cai et al., apartado 3.4). La programación solo puede subir la tensión umbral. Si un pulso se pasa, la celda queda con un valor equivocado. Por eso, cuanto más estrecha es la ventana destino, más pequeños tienen que ser los pulsos y más pulsos hacen falta (Grupp et al., apartado 2).

**Programar TLC en varias pasadas.** En TLC, la programación se hace por etapas. Primero se escribe un bit con pulsos muy grandes. Luego una pasada «gruesa» con pulsos menores lleva las celdas a estados provisionales. Al final, una pasada «fina» con los pulsos más pequeños las deja en su nivel y estrecha las distribuciones. Entre etapas, los datos se guardan en búferes SLC reservados, porque las ventanas estrechas de TLC son más propensas a errores (Cai et al., apartado 3.4).

**El modo pseudo-SLC.** Las mismas celdas TLC pueden usarse guardando un solo bit. Solo hacen falta dos ventanas, muy separadas, que se alcanzan con pocos pulsos grandes. Ese modo mejora además la resistencia a ciclos y la retención de cada celda, a costa de capacidad (KIOXIA, ficha técnica de WriteBooster). Un gigabyte guardado en modo de un bit ocupa las celdas que en TLC guardarían tres gigabytes. Esa cuenta es de este artículo, a partir de 1 bit frente a 3 bits por celda.

**WriteBooster en UFS.** UFS es el estándar de JEDEC para la memoria integrada de los móviles. La versión 3.1 (JESD220E, enero de 2020) incorporó Write Booster, y UFS 4.0 lo mantiene (KIOXIA). Antes, en UFS 2.1 y 3.0, el anfitrión no tenía forma de activar o desactivar temporalmente un búfer de escritura pSLC. El estándar define:

- **Activación.** El anfitrión enciende o apaga el búfer con una marca (`fWriteBoosterEn`).
- **Tipo de búfer.** Un búfer dedicado a una unidad lógica o un búfer único compartido (documentación del núcleo Linux, `wb_type`).
- **Origen del espacio.** O bien el búfer reduce la capacidad de usuario, o bien se configura en modo «preserve user space», que comparte espacio con los datos del usuario (`wb_sup_red_type`). La ficha de Kingston advierte de que este segundo modo reduce la vida útil del búfer. La FAQ de KIOXIA explica que la consolidación en TLC hace que la capacidad útil no se reduzca de forma permanente.
- **Vaciado.** El anfitrión autoriza el vaciado en reposo (`fWriteBoosterBufferFlushEn`) y durante la hibernación del enlace (`fWriteBoosterBufferFlushDuringHibernate`).
- **Información de estado.** El dispositivo informa del búfer libre que queda (`wb_avail_buf`) y de cuánto se ha gastado su vida útil, en tramos del 10 % (`wb_life_time_est`).

**El controlador y su FTL.** El firmware decide qué datos van al búfer y cuándo vaciarlo. También reparte el desgaste entre bloques. Ninguna de esas políticas está fijada por el estándar, y los fabricantes no las publican en detalle.

### 3. Parámetros que importan

| Parámetro | Valor | Escenario y fuente |
|---|---|---|
| Ventanas de tensión por celda | 2 / 4 / 8 | SLC / MLC / TLC (Cai et al., 3.1) |
| Tiempo de programación SLC | 50 a 200 µs | rangos recopilados de estudios previos (Ren et al., 4.3) |
| Tiempo de programación TLC | 0,8 a 2 ms | ídem |
| Tiempo de programación QLC | 2 a 3 ms | ídem |
| Aumento por cada bit extra por celda | ×4 en latencia de escritura | chips de 72 a 25 nm medidos en 2012 (Grupp et al., introducción) |
| Escritura secuencial con WriteBooster | 520 / 950 / 1150 MB/s | UFS 3.1 de 64 / 128 / 256 GB, 2 carriles HS-Gear 4 (ficha de Kingston) |
| Escritura secuencial, valor típico | 100 / 200 / 390 MB/s | mismos dispositivos y condiciones (ficha de Kingston) |
| Lectura secuencial | 820 / 1650 / 1750 MB/s | igual en las dos tablas (ficha de Kingston) |
| Tamaño del búfer | ejemplo: 0400h unidades = 4 GB | valor de ejemplo de la documentación del núcleo Linux, no un tamaño típico |
| Escritura con búfer en reposo previo | ~1090 MB/s sostenidos | SSD de PC de 500 GB con búfer de ~65 GB (Yang et al., preimpresión) |

Dos avisos sobre la tabla. La ficha de Kingston no dice en qué condiciones se mide el «valor típico». Que corresponda a escribir sin búfer es una interpretación de este artículo: la lectura es idéntica en las dos tablas y solo cambia la escritura. Los rangos de tiempo de programación proceden de una revisión de la literatura que no indica la generación de chip a la que se refieren.

Con esos números se puede estimar cuánto dura la parte rápida. Con un búfer de 4 GB y 950 MB/s, el búfer se llena en unos 4 s. A partir de ahí la escritura bajaría hacia 200 MB/s. Es un cálculo de este artículo con el tamaño de ejemplo del núcleo, no una medida de un móvil concreto.

### 4. Diagrama o flujo

Recorrido de los datos:

```text
App / sistema     Caché de RAM        Controlador UFS (FTL)            Celdas NAND
     │ escribir        │                       │                             │
     │────────────────>│ páginas sucias        │                             │
     │                 │──────────────────────>│ ¿queda búfer libre?         │
     │                 │                       │   sí ──> programar 1 bit ──>│ zona pSLC (rápida)
     │                 │                       │   no ──> programar 3 bits ─>│ zona TLC (lenta)
     │                 │                       │                             │
     │                 │      ... cola de órdenes vacía o enlace en hibernación ...
     │                 │                       │ vaciado: leer pSLC ────────>│
     │                 │                       │          programar TLC ────>│ zona TLC
     │                 │                       │          borrar bloques ───>│ búfer libre otra vez
```

Velocidad de escritura a lo largo de una copia larga (forma cualitativa, cifras de la ficha de Kingston para 128 GB):

```text
MB/s
 950 ┤████████████
     │            █
     │             █
 200 ┤              ██████████████████████████████
     │
   0 ┼────────────┬───────────────────────────────> datos escritos
                  búfer SLC lleno
```

## Límites, excepciones y casos reales

**El tamaño del búfer varía.** El estándar fija cómo se configura y se consulta el búfer, no su tamaño. Cada fabricante y cada capacidad eligen el suyo. En el modo que comparte espacio con los datos del usuario, el búfer vive en celdas que podrían estar ocupadas. Que el búfer disponible se reduzca cuando la memoria está casi llena es plausible por este diseño, pero no está verificado en las fuentes consultadas.

**Lo que se vacía en reposo vuelve a escribirse.** Cada dato que pasa por el búfer se programa dos veces: una en SLC y otra en TLC. KIOXIA advierte de que WriteBooster aumenta el factor de amplificación de escritura y recomienda activarlo solo cuando hace falta mucho ancho de banda. En simulaciones de un SSD híbrido con uso diario, Yang y colaboradores obtuvieron una amplificación de escritura superior a 1,9.

**El reposo importa.** Si el móvil nunca está en reposo, el búfer no se vacía y la siguiente ráfaga empieza ya en modo lento. En el SSD de 500 GB que midieron Yang y colaboradores, una escritura secuencial continua bajaba de velocidad tras unos 65 GB. Con pausas entre ráfagas, se mantenía en torno a 1090 MB/s más allá de esa cifra.

**No toda caída de velocidad es el búfer.** La caché de RAM del sistema operativo absorbe los primeros datos antes de que lleguen a la memoria, y eso también hace que el principio parezca más rápido. La memoria puede reducir su rendimiento por temperatura: UFS 3.1 añadió una notificación para avisar al anfitrión de ese recorte (JEDEC). Y el cable, el ordenador de origen o la red pueden ser más lentos que la propia memoria.

**El búfer también se desgasta.** Las celdas del búfer reciben muchos más ciclos que el resto. Por eso el estándar incluye un indicador propio de vida útil del búfer, en tramos del 10 %.

**QLC agrava el efecto.** Con 4 bits por celda hay 16 niveles, y la programación es aún más lenta: de 2 a 3 ms según la revisión citada. Cuanto más bits por celda, mayor es la distancia entre la velocidad con búfer y sin él.

## Consecuencias prácticas

Para quien usa el móvil, la velocidad de escritura anunciada describe sobre todo ráfagas. Grabar vídeo de alta resolución durante mucho tiempo, instalar un juego de muchos gigabytes o copiar una carpeta entera son casos en los que el búfer puede agotarse. A partir de ahí manda la velocidad del modo TLC.

Dejar el móvil en reposo entre copias grandes da tiempo al controlador para vaciar el búfer. La siguiente ráfaga vuelve a empezar rápida.

Para quien diseña el aparato, el búfer es un compromiso entre tres cosas. Más búfer da ráfagas más largas a velocidad alta. Pero también ocupa celdas que podrían guardar el triple de datos y añade escrituras que desgastan la flash. Por eso el estándar deja al anfitrión decidir cuándo activarlo y cuándo permitir el vaciado.

## Preguntas frecuentes

### ¿Es lo mismo que la caché de RAM del sistema operativo?

No. La caché de RAM es memoria volátil del procesador: si el móvil se cuelga, lo que había ahí se pierde. El búfer SLC está dentro de la propia flash y es no volátil. Los datos escritos en él ya están guardados, aunque todavía no en su formato final de tres bits.

### ¿Por qué no fabrican toda la memoria en modo SLC, si es más rápida?

Porque guardaría un tercio de los datos con las mismas celdas. Un chip TLC de 256 GB usado entero en modo de un bit almacenaría unos 85 GB (cuenta aproximada de este artículo). La industria eligió densidad y usa el modo SLC solo como búfer.

### ¿Usar WriteBooster desgasta antes la memoria?

Algo más, sí, porque cada dato se escribe dos veces. Las celdas en modo SLC aguantan más ciclos que en modo TLC (KIOXIA), y el estándar vigila el desgaste del búfer por separado. El efecto total depende de cuántos datos pasen por el búfer y de la política del fabricante, que no se publica.

### ¿Es lo mismo que el recorte por temperatura?

No. Agotar el búfer es una cuestión de capacidad: deja de haber sitio rápido. El recorte por temperatura lo decide el controlador para no calentarse, y puede ocurrir con el búfer medio vacío. Los dos pueden coincidir en una copia larga.

## Fuentes

- [JEDEC — Publishes Update to Universal Flash Storage (UFS) Standard (30 de enero de 2020)](https://www.businesswire.com/news/home/20200130005626/en/JEDEC-Publishes-Update-Universal-Flash-Storage-UFS). Anuncio de JESD220E (UFS 3.1): Write Booster como caché SLC no volátil, notificación de recorte de rendimiento por temperatura y Host Performance Booster.
- [The Linux Kernel — ABI: sysfs-driver-ufs](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-driver-ufs). Atributos de WriteBooster: activación (`wb_on`), búfer dedicado o compartido (`wb_type`), reducción de espacio de usuario o «preserve user space» (`wb_sup_red_type`), búfer libre (`wb_avail_buf`), vaciado con la cola vacía y en hibernación, vida útil en tramos del 10 % y ejemplo 0400h = 4 GB (`wb_buf_alloc_units`).
- [KIOXIA — WriteBooster Feature Tech Brief](https://kioxia.com/content/dam/kioxia/en-us/business/memory/mlc-nand/asset/KIOXIA_WriteBooster_Feature_Tech_Brief.pdf). Búfer pSLC en un dispositivo TLC, desbordamiento a la zona TLC con caída de rendimiento, marcas de activación y vaciado, aumento de la amplificación de escritura y más de 1 GB/s con WriteBooster.
- [KIOXIA — UFS FAQ](https://kioxia.com/content/dam/kioxia/en-us/business/memory/mlc-nand/asset/KIOXIA_UFS_FAQ.pdf). Escritura temporal a 1 bit por celda en lugar de 3 y consolidación en TLC en reposo sin reducción permanente de capacidad.
- [Kingston — UFS 3.1 UFSnnn-CY14-02N01, ficha técnica v1.0 (2025)](https://www.mouser.com/datasheet/2/1389/Kingston_03_06_2025_UFSnnn_CY14_02N01_v1_0-3572225.pdf). Apartado 2.2: velocidades secuenciales «Write Booster value» y «Typical value» para 64, 128 y 256 GB en 2 carriles HS-Gear 4; nota sobre el modo «preserve user space» y la vida útil del búfer.
- [Cai, Y., Ghose, S., Haratsch, E. F., Luo, Y., Mutlu, O. — Error Characterization, Mitigation, and Recovery in Flash-Memory-Based Solid-State Drives. Proceedings of the IEEE, 2017](https://arxiv.org/abs/1706.08642). Ventanas de tensión SLC/MLC/TLC (apartado 3.1), ISPP y programación en dos pasos y gruesa-fina con búferes SLC (3.4), márgenes decrecientes (1).
- [Grupp, L. M., Davis, J. D., Swanson, S. — The Bleak Future of NAND Flash Memory. USENIX FAST, 2012](https://static.usenix.org/events/fast12/tech/full_papers/Grupp.pdf). Cada bit extra por celda multiplica por 4 la latencia de escritura (introducción) y las distribuciones estrechas alargan la programación (apartado 2).
- [Ren et al. — Device-Level Optimization Techniques for Solid-State Drives: A Survey. arXiv:2507.10573](https://arxiv.org/abs/2507.10573). Rangos de tiempo de programación SLC, MLC, TLC y QLC recopilados de estudios previos (apartado 4.3). Revisión en preimpresión.
- [Yang, X., Zheng, J., Gao, C. — In-place Switch: Reprogramming based SLC Cache Design for Hybrid 3D SSDs. arXiv:2409.14360](https://arxiv.org/abs/2409.14360). Caída de velocidad tras ~65 GB en un SSD de 500 GB, ~1090 MB/s con pausas y amplificación de escritura superior a 1,9 en simulación. Preimpresión.
