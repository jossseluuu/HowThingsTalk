---
title: "¿Cómo sintoniza un receptor de radio un solo canal entre todas las señales que llegan a su antena?"
section: "00_Fundamentos"
language: "es"
status: "published"
order: 6
depth: "intermediate"
summary: "La antena recoge a la vez todas las señales de su banda, y un filtro fijo no puede elegir entre canales separados unos pocos megahercios. El receptor no mueve el filtro: mueve el espectro. Un mezclador multiplica la señal por la de un oscilador local, y eso desplaza el canal elegido hasta una frecuencia fija, donde un filtro sencillo y estrecho lo aísla. Sintonizar es cambiar la frecuencia de ese oscilador. Los receptores heterodinos llevan el canal a una frecuencia intermedia y tienen que vigilar la frecuencia imagen; los de los móviles actuales lo llevan directamente a 0 Hz con dos mezcladores en cuadratura y corrigen en digital los defectos que eso trae."
prerequisites:
  - "Decibelios y dBm (glosario)"
  - "Ancho de banda y relación señal-ruido (artículo 00·02)"
translation: "../../EN/00_Foundations/06-HowARadioReceiverPicksOutOneChannel.md"
---

# ¿Cómo sintoniza un receptor de radio un solo canal entre todas las señales que llegan a su antena?

## Pregunta y encuadre

La antena de un móvil no sabe nada de canales. Recoge a la vez la señal de su estación base, la de las estaciones vecinas, el WiFi, la radio FM y el ruido. Todas se suman en el mismo cable como una única tensión. Aun así, el receptor saca de esa mezcla un canal de 10 MHz y descarta un vecino que puede llegarle mil veces más fuerte. La pregunta es cómo lo hace.

Este artículo explica la cadena que va de la antena a los números digitales: el filtro de banda, el amplificador de bajo ruido, el mezclador, el oscilador local, el filtro de canal y el conversor analógico-digital. Compara las dos arquitecturas principales, la heterodina y la de conversión directa, con cifras de la norma 5G y de artículos de diseño de circuitos.

- **Profundidad:** intermedia. Hay una identidad trigonométrica y sumas de decibelios. No hace falta saber diseñar circuitos.
- **Conocimientos previos:** qué son el ancho de banda y la relación señal-ruido, explicados en [¿Qué decide cuántos bits por segundo caben en una señal de radio?](02-QueDecideLaVelocidadDeUnEnlaceDeRadio.md). Qué son el decibelio y el dBm, en el [glosario](../../../guides/TaxonomyAndGlossary.md#decibelio--decibel).
- **Fuera de alcance:** el diseño interno de cada bloque, la cadena de transmisión, la demodulación de los símbolos (ver [¿Por qué el WiFi y el 5G reparten su señal en muchas subportadoras estrechas?](05-PorQueWiFiY5GRepartenLaSenalEnSubportadoras.md)) y los receptores con varias antenas.

## Respuesta corta

El receptor no persigue el canal con un filtro móvil: multiplica la señal de la antena por una onda que él mismo genera, y esa multiplicación desplaza el canal elegido hasta una frecuencia fija donde un filtro estrecho lo separa de todo lo demás.

### Resumen de 60 segundos

Separar dos canales vecinos a 2 GHz exige un filtro que pase 10 MHz y corte con fuerza justo al lado. Hacer ese filtro a 2 GHz, y además poder moverlo, es muy difícil. Hacerlo a una frecuencia baja y fija es mucho más fácil.

Por eso el receptor desplaza el espectro. Un mezclador multiplica la señal de la antena por la de un oscilador local. Al multiplicar dos ondas salen su diferencia y su suma. El canal que se quiere queda en la diferencia, a una frecuencia que siempre es la misma. Para cambiar de canal basta con cambiar la frecuencia del oscilador. Esa frecuencia la fija un sintetizador controlado por un cristal de cuarzo.

En el receptor heterodino, el canal baja a una frecuencia intermedia, por ejemplo 71 MHz. El problema es que otra frecuencia, la imagen, cae en el mismo sitio, y hay que quitarla con un filtro antes del mezclador.

Los móviles actuales suelen bajar el canal directamente a 0 Hz. Así no hay imagen externa, pero hacen falta dos mezcladores desfasados 90°, y aparecen otros problemas: una tensión continua parásita, ruido de baja frecuencia y desequilibrios entre los dos caminos. El chip los corrige en digital.

## Modelo mental

Imagina una ventana fija en una estación y un tren muy largo que pasa por delante. Cada vagón es un canal. Tú no puedes mover la ventana, pero puedes mover el tren. Si quieres ver el vagón 37, lo desplazas hasta que quede justo delante de la ventana. La ventana es estrecha y está bien hecha, así que solo ves ese vagón.

En el receptor, la ventana es el filtro de canal, fijo y estrecho. Mover el tren es lo que hace el mezclador. El mando que decide cuánto se mueve es la frecuencia del oscilador local.

**Dónde se rompe la analogía.** Un tren se desplaza en un solo sentido. El mezclador, en cambio, produce dos copias del espectro: una desplazada hacia abajo y otra hacia arriba. Además, lleva hasta la ventana a la vez dos vagones, uno a cada lado del oscilador. Uno es el que quieres y el otro es la imagen. La ventana no puede distinguirlos. Hay que quitar la imagen antes, con otro filtro, o cancelarla con dos mezcladores en cuadratura. Ningún tren real se comporta así.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

Este es el recorrido de la señal en el receptor de un móvil, para la bajada de la banda n1 de 5G (2110-2170 MHz, TS 38.101-1):

1. **La antena entrega todo.** Todas las señales que la alcanzan se suman en una sola tensión.
2. **Un filtro de banda deja pasar solo la banda.** Quita lo que está fuera de los 60 MHz de la banda, incluida la propia transmisión del móvil en 1920-1980 MHz. No puede separar canales dentro de la banda.
3. **El amplificador de bajo ruido (LNA) sube el nivel.** Añade unos 20 dB con poco ruido propio.
4. **El mezclador desplaza el espectro.** Multiplica la señal por la del oscilador local. El canal elegido baja a una frecuencia fija: una frecuencia intermedia (FI) o 0 Hz.
5. **El filtro de canal aísla el canal.** Como trabaja a una frecuencia baja y fija, puede ser estrecho y cortar con fuerza.
6. **Un amplificador de ganancia variable ajusta el nivel.** Deja la señal a la medida del conversor.
7. **El conversor analógico-digital (ADC) la convierte en números.** Los filtros digitales terminan de limpiar el canal y corrigen los defectos analógicos.

### 2. Qué hace cada componente

**El mezclador.** Es un multiplicador. La identidad trigonométrica que lo explica es:

cos(a) · cos(b) = ½ cos(a − b) + ½ cos(a + b)

Si la señal está en f_RF y el oscilador en f_OL, a la salida aparecen f_RF − f_OL y f_RF + f_OL. La suma está muy alta y se filtra con facilidad. La diferencia es la frecuencia útil. Cambiar f_OL cambia qué parte del espectro cae en la frecuencia útil. Eso es sintonizar.

**El oscilador local y el sintetizador.** El oscilador local tiene que estar exactamente en la frecuencia correcta y moverse cuando se le pide. Lo genera un sintetizador de bucle de enganche de fase (PLL): un oscilador controlado por tensión cuya frecuencia, dividida, se compara sin parar con la de un cristal de cuarzo. El chip de GSM de Analog Devices de 1999 usaba una referencia de 26 MHz y cambiaba de canal en menos de 250 µs. El transceptor AD9361 integra sintetizadores fraccionales y anuncia un paso máximo de 2,4 Hz.

**La arquitectura heterodina.** La inventó Edwin Armstrong en 1918. El canal baja a una frecuencia intermedia fija, y allí un filtro de onda acústica de superficie (SAW) o cerámico hace la selección fina. La ventaja de fondo es que todos los amplificadores y filtros después del mezclador trabajan siempre a la misma frecuencia, sea cual sea el canal.

**La frecuencia imagen.** El mezclador no distingue si la señal está por encima o por debajo del oscilador. Tanto f_OL + f_FI como f_OL − f_FI caen en f_FI. Una de las dos es el canal; la otra es la imagen, separada del canal por el doble de la FI. Un receptor GSM de Lucent bajaba de 900 MHz a 71 MHz de FI, así que su imagen estaba a 142 MHz del canal. Un diseño de Philips usaba 400 MHz de FI y su imagen caía en 1,7 GHz. La imagen se quita con un filtro antes del mezclador. Una FI alta aleja la imagen y facilita ese filtro, pero complica el filtro de canal. Una FI baja hace lo contrario. Es el compromiso central del diseño heterodino.

**La conversión directa (FI cero).** Si el oscilador se pone justo en el centro del canal, el canal baja a 0 Hz. Desaparece la imagen externa y desaparecen el filtro de imagen y el filtro de FI. Un diseño de doble banda para GSM de Analog Devices bajó así de unos 225 componentes a unos 90. Pero aparece otro problema: la mitad del canal que está por encima del centro y la que está por debajo caen sobre las mismas frecuencias bajas. Un solo mezclador las suma sin poder separarlas.

**Los dos mezcladores en cuadratura (I/Q).** La solución es usar dos mezcladores alimentados por el mismo oscilador, uno con un desfase de 90°. Salen dos señales, I y Q, que juntas forman una señal compleja. En ella, las frecuencias positivas y negativas son distinguibles, y las dos mitades del canal quedan separadas. El AD9361, por ejemplo, se describe en su hoja de datos como un receptor de conversión directa con amplificadores, mezcladores y filtros para I y Q.

**El filtro de canal y el ADC.** En conversión directa, el filtro de canal es un paso bajo, más fácil de integrar en el chip. Su trabajo no es dejar el canal perfecto, sino evitar que un vecino fuerte sature el conversor. Lo demás lo hace el filtrado digital.

### 3. Parámetros que importan

**El ruido de fondo.** Cualquier receptor a temperatura ambiente recibe ruido térmico de unos −174 dBm por cada hercio de ancho de banda (kT a 290 K; cálculo ilustrativo). En un canal de 10 MHz eso son unos −104 dBm. Todo lo que el receptor añade se suma a ese suelo.

**La sensibilidad.** La norma 5G exige que un móvil en la banda n1, con un canal de 10 MHz y subportadoras de 15 kHz, reciba bien una señal de unos −96,8 dBm por antena (REFSENS, TS 38.101-1, apartado 7.3). Son pocos decibelios por encima del ruido térmico del canal. Por eso el primer amplificador tiene que añadir muy poco ruido: un diseño de Razavi de 1997 lograba unos 20 dB de ganancia con una figura de ruido inferior a 2 dB. El AD9361 anuncia una figura de ruido de 2 dB a 800 MHz.

**La selectividad frente al canal vecino.** La norma 5G pide 33 dB de selectividad de canal adyacente (ACS) para canales de 5 y 10 MHz por debajo de 2,7 GHz, y para canales de 10 a 100 MHz por encima de 3,3 GHz. En una de sus pruebas, el canal útil llega a −56,5 dBm y el vecino a −25 dBm: 31,5 dB más fuerte, es decir, unas 1400 veces más potencia. El móvil tiene que seguir entregando al menos el 95 % del caudal.

**El margen dinámico total.** En GSM, el receptor debe funcionar con señales interferentes de 0 dBm, mientras su sensibilidad ronda −102 dBm. Son unos 100 dB entre lo más débil y lo más fuerte que llega a la antena. Razavi cifra la ganancia total desde la antena hasta la salida en unos 100 dB, con unos 25-30 dB en el amplificador y el mezclador y el resto después.

**El rechazo de imagen con I/Q.** Cancelar una imagen con dos caminos en cuadratura exige que sean idénticos. Con un 5 % de desequilibrio de ganancia y 5° de error de fase, el rechazo se queda en unos 26 dB. Para 60 dB, el error de fase tendría que estar por debajo de 0,1°. En la práctica, estos receptores se quedan en 30-40 dB (Razavi). Por eso los receptores de imagen no se fían solo de la cuadratura y los chips actuales añaden corrección digital.

**El conversor.** Un ADC ideal de 12 bits da como máximo unos 74 dB de relación señal-ruido (6,02 · N + 1,76 dB; cálculo ilustrativo). No alcanza para los 100 dB del margen dinámico. Por eso hacen falta el filtro de canal analógico y el control de ganancia antes del conversor.

### 4. Diagrama o flujo

```text
RECEPTOR HETERODINO

antena ─► filtro de banda ─► LNA ─► filtro de imagen ─► (×) ─► filtro de FI ─► (×) ─► ADC
                                                         ▲      (SAW, fijo)     ▲
                                                    OL1 (variable)         OL2 (fijo)

RECEPTOR DE CONVERSIÓN DIRECTA (FI CERO)

                                  ┌─► (×) ─► paso bajo ─► ganancia ─► ADC ─► I ─┐
antena ─► filtro de banda ─► LNA ─┤    ▲ cos                                     ├─► corrección digital ─► canal
                                  └─► (×) ─► paso bajo ─► ganancia ─► ADC ─► Q ─┘   (DC, I/Q, filtro fino)
                                       ▲ sen (90°)
                                  OL = centro del canal (PLL + cristal)

DÓNDE CAE LA IMAGEN (heterodino, FI = 71 MHz)

  imagen          OL           canal
    │◄── 71 MHz ──►│◄── 71 MHz ──►│        las dos bajan a 71 MHz:
  ──┴──────────────┴──────────────┴──► f   la imagen hay que quitarla antes del mezclador
```

## Límites, excepciones y casos reales

- **La conversión directa trae una tensión continua parásita.** Parte de la señal del oscilador se escapa hacia la entrada del amplificador y vuelve a entrar en el mezclador. Al multiplicarse por sí misma da una tensión continua, justo a 0 Hz, donde ahora está el centro del canal. En el ejemplo de Razavi, un oscilador de 0 dBm atenuado 60 dB y amplificado 30 dB deja unos 10 mV de desplazamiento a la salida del mezclador. Es mucho más que la señal útil en ese punto, y saturaría las etapas siguientes. El AD9361 incluye corrección y seguimiento de esa tensión continua en cada canal.
- **El ruido de baja frecuencia molesta más a 0 Hz.** Los transistores generan un ruido que crece al bajar la frecuencia, el ruido de parpadeo o 1/f. En un receptor de FI cero cae encima del canal. Razavi sitúa su frontera cerca de 1 MHz en transistores de canal mínimo. Por eso se da mucha ganancia antes del mezclador, para que la señal ya sea grande cuando llega ahí.
- **Dos interferentes fuertes pueden crear un tercero dentro del canal.** Las no linealidades de orden par del mezclador hacen que dos señales fuertes produzcan un batido de baja frecuencia. En conversión directa ese batido cae en banda base, donde está el canal.
- **El desequilibrio I/Q mezcla el canal consigo mismo.** En conversión directa la imagen es la otra mitad del propio canal. Un desajuste no deja entrar a un vecino fuerte, pero mezcla cada frecuencia del canal con su simétrica. En el ejemplo de Razavi, 5° de desequilibrio de fase cuestan alrededor de 1 dB de relación señal-ruido. Con modulaciones densas importa más, y los chips lo corrigen con algoritmos de corrección de cuadratura.
- **El oscilador también se escapa hacia fuera.** Si el oscilador está en el centro del canal, su fuga sale por la antena dentro de la banda. El diseño de Analog Devices para GSM lo evitaba poniendo el oscilador cerca de 1350 MHz, entre las bandas de 900 y 1800 MHz, donde los filtros lo atenúan.
- **Heterodino no es cosa del pasado.** Los receptores heterodinos siguen usándose donde su selectividad compensa su tamaño. Analog Devices describe arquitecturas heterodinas con muestreo en FI y de FI cero, ambas en forma muy integrada.
- **Digitalizar directamente en la antena todavía no es lo normal.** Convertir la señal a números sin bajarla antes exige un ADC muy rápido con un margen dinámico enorme. Analog Devices lo presenta como una opción de futuro, no como la práctica habitual.

## Consecuencias prácticas

- **Cambiar de canal es rápido porque no se mueve ningún filtro.** El sintetizador cambia de frecuencia en microsegundos. Por eso un móvil puede medir antenas vecinas en otros canales o seguir los saltos de frecuencia de Bluetooth (ver [¿Cómo comparte Bluetooth la banda de 2,4 GHz con el WiFi sin que se pisen?](../03_CortoAlcance/01-ComoConviveBluetoothConElWiFi.md)).
- **Una señal fuerte cercana puede dejarte sin cobertura aunque no esté en tu canal.** Si satura el amplificador o el conversor, el canal útil se pierde, aunque los filtros la separarían en teoría. Por eso la norma prueba los receptores con vecinos y bloqueadores fuertes, no solo con señales débiles.
- **La propia transmisión del móvil es el vecino más fuerte.** En las bandas FDD, el móvil transmite y recibe a la vez en frecuencias distintas. En n1 emite en 1920-1980 MHz hasta unos 23 dBm mientras recibe en 2110-2170 MHz señales de unos −97 dBm. Son unos 120 dB de diferencia. El filtro de banda que separa las dos direcciones, el duplexor, es una de las piezas críticas del frontal de radio.
- **Una radio heterodina mal filtrada puede oír una emisora donde no toca.** Si su filtro previo deja pasar la imagen, una emisora situada al doble de la FI aparece en otro punto del dial.
- **Para quien diseña el chip, el analógico se ha vuelto mínimo.** La conversión directa reduce componentes y lleva al silicio y al software lo que antes hacían los filtros externos. El precio es depender de la calibración digital: corrección de tensión continua, de cuadratura y de fuga del oscilador.

## Preguntas frecuentes

### ¿Sintonizar es lo mismo que filtrar?

No del todo. Filtrar es dejar pasar unas frecuencias y atenuar otras. Sintonizar es elegir qué parte del espectro llega al filtro. En los receptores actuales el filtro de canal no se mueve: lo que se mueve es la frecuencia del oscilador local.

### ¿La frecuencia intermedia es siempre la misma?

No. Es una decisión de diseño. En los ejemplos de este artículo se usan 71 MHz y 400 MHz para GSM, y en torno a 200 MHz para un receptor DECT. Un receptor de conversión directa usa una FI de cero.

### ¿Por qué no se digitaliza directamente lo que llega a la antena?

Porque haría falta un conversor que muestree a varios gigahercios con un margen dinámico de unos 100 dB, y eso hoy consume demasiado para un móvil. Bajar primero el canal y filtrarlo permite usar un conversor mucho más lento y modesto.

### ¿El receptor escucha todos los canales a la vez?

Hasta el filtro de banda, sí: ahí pasa toda la banda. Después del mezclador y del filtro de canal, solo queda el canal elegido. Para recibir varios canales a la vez, como en la agregación de portadoras, el receptor necesita un canal analógico más ancho o más cadenas de recepción.

## Fuentes

- E. H. Armstrong. *Method of receiving high frequency oscillations*. Patente US 1 342 885, solicitada el 1919-02-08, concedida el 1920-06-08. <https://reach.ieee.org/primary-sources/edwin-h-armstrong-of-paris-france-method-of-receiving-high-frequency-oscillations-patent-1342885-application-filed-feb-8-1919-patented-june-8-1920/>
- Analog Devices. *A Selected History on Receiver Innovations over the Last 100 Years*. Analog Dialogue. <https://www.analog.com/en/resources/analog-dialogue/articles/a-selected-history-on-receiver-innovations-over-the-last-100-years.html>
- B. Razavi. «Design Considerations for Direct-Conversion Receivers». *IEEE Transactions on Circuits and Systems II*, vol. 44, n.º 6, pp. 428-435, junio de 1997. <https://scispace.com/pdf/design-considerations-for-direct-conversion-receivers-mhrbpb7onw.pdf>
- B. Razavi. «A 900-MHz CMOS Direct Conversion Receiver». *1997 Symposium on VLSI Circuits, Digest of Technical Papers*. <https://www.seas.ucla.edu/brweb/papers/Conferences/RVLSI97.pdf>
- B. Razavi. «Recent Advances in RF Integrated Circuits». *IEEE Communications Magazine*, vol. 35, n.º 12, diciembre de 1997. <https://www.seas.ucla.edu/brweb/papers/Journals/BRMag97.pdf>
- D. E. Fague. «Othello: A New Direct-Conversion Radio Chip Set Eliminates IF Stages». *Analog Dialogue*, vol. 33, n.º 1, noviembre de 1999. <https://www.analog.com/en/resources/analog-dialogue/articles/direct-conversion-radio-chip-eliminates-if-stages.html>
- Analog Devices. *Complex RF Mixers, Zero-IF Architecture, and Advanced Algorithms: The Black Magic in Next-Generation SDR Transceivers*. Analog Dialogue. <https://www.analog.com/en/resources/analog-dialogue/articles/complex-mixers-zif-architecture-advanced-algorithms-black-magic-next-generation-sdr-transceivers.html>
- Analog Devices. *AD9361: RF Agile Transceiver*, página de producto y hoja de datos. <https://www.analog.com/en/products/ad9361.html>
- 3GPP. *TS 38.101-1: NR; User Equipment (UE) radio transmission and reception; Part 1: Range 1 Standalone*. Tabla 5.2-1 (bandas), apartados 7.3 (sensibilidad de referencia) y 7.5 (selectividad de canal adyacente). <https://www.3gpp.org/FTP/Specs/PDF/2026-09/Rel-16/38_series/38101-1-gs0.pdf>
- Copias de consulta de TS 38.101-1, apartados 7.3 y 7.5. <https://itecspec.com/spec/3gpp-38-101-1-7-3-reference-sensitivity> · <https://itecspec.com/spec/3gpp-38-101-1-7-5-adjacent-channel-selectivity>
