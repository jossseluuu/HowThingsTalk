---
title: "¿Cómo decide el móvil con cuánta potencia transmitir hacia la antena, y por qué gasta más con poca cobertura?"
section: "02_RedesMoviles"
language: "es"
status: "published"
order: 6
depth: "intermediate"
summary: "El móvil calcula su potencia de subida con una fórmula que fija la norma: parte de lo que la red quiere recibir, suma una fracción de la pérdida del camino que él mismo mide y añade las correcciones que la estación base le envía en cada permiso. Todo queda limitado a un máximo de unos 23 dBm (200 mW). Con poca cobertura el móvil transmite cerca de ese techo, donde el amplificador consume mucho más, y cuando lo alcanza la red solo puede darle menos bloques o una modulación más lenta."
prerequisites:
  - "Cómo reparte una antena su capacidad: planificador, DCI, PUSCH, PUCCH y bloques de recursos (artículo 02·01)"
  - "Cómo se calcula la potencia del primer contacto, el preámbulo (artículo 02·04)"
  - "Decibelios, dBm y pérdida de trayecto (artículos 00·01 y 00·02)"
translation: "../../EN/02_CellularNetworks/06-HowAPhoneDecidesItsTransmitPower.md"
---

# ¿Cómo decide el móvil con cuánta potencia transmitir hacia la antena, y por qué gasta más con poca cobertura?

## Pregunta y encuadre

Cuando el móvil envía datos, la estación base tiene que recibirlos con la calidad justa. Si llegan muy débiles, no se pueden decodificar. Si llegan muy fuertes, el móvil gasta batería de más y molesta a las celdas vecinas, que usan las mismas frecuencias. Además, un móvil puede estar a 50 m de la antena o a 5 km. Entre un caso y otro, la pérdida del camino cambia en decenas de decibelios.

La pregunta es quién decide la potencia de cada transmisión de subida, y con qué reglas. Es el control de potencia de subida (*uplink power control*). Este artículo lo explica con la norma 5G NR de 3GPP, centrado en el canal de datos de subida, el PUSCH. El 4G (LTE) usa una fórmula con la misma estructura (TS 36.213, apartado 5.1.1.1).

- **Profundidad:** intermedia. Hay una fórmula en decibelios y varios cálculos con números.
- **Conocimientos previos:** el planificador, el mensaje de control DCI, los canales PUSCH y PUCCH y los bloques de recursos, de [¿Cómo reparte una antena de telefonía móvil su capacidad entre todos los móviles conectados a la vez?](01-ComoReparteUnaAntenaSuCapacidad.md). La potencia del primer contacto se explica en [¿Cómo consigue el móvil hablar por primera vez con una antena que todavía no lo conoce?](04-ComoHablaElMovilPorPrimeraVezConUnaAntena.md). Ayuda saber qué son el dBm y la pérdida de trayecto, de [¿Por qué una señal de radio de más frecuencia llega menos lejos?](../00_Fundamentos/01-PorQueMasFrecuenciaLlegaMenosLejos.md).
- **Fuera de alcance:** el control de potencia de bajada, el reparto de potencia entre varias portadoras o entre 4G y 5G a la vez, la formación de haz en ondas milimétricas y los límites legales de exposición en detalle.

## Respuesta corta

El móvil fija su potencia con una fórmula de la norma: lo que la red quiere recibir, más una parte de la pérdida del camino que él mismo mide, más las correcciones que la antena le manda con cada permiso, todo ello con un techo de unos 23 dBm; con poca cobertura vive pegado a ese techo, que es justo donde el amplificador gasta más.

### Resumen de 60 segundos

La red publica un objetivo: la potencia con la que quiere recibir cada bloque de recursos. El móvil mide lo débil que le llega la señal de la antena y deduce cuánto se pierde por el camino. Con eso calcula cuánto debe emitir. Si le asignan más bloques, emite más, porque reparte la potencia entre más frecuencias.

Ese cálculo es de lazo abierto: el móvil lo hace solo, sin saber cómo le está llegando de verdad. Por eso la estación base mide lo que recibe y le envía correcciones de pocos decibelios. Van dentro de los mismos mensajes que le dan permiso para transmitir. Es el lazo cerrado.

Hay un techo. Un móvil normal puede emitir como mucho 23 dBm, unos 200 mW. Lejos de la antena, el cálculo pide más de lo que hay. Entonces el móvil avisa de que no le queda margen. La red responde dándole menos bloques o una modulación más robusta: transmite menos datos por ranura.

Cerca del techo, el amplificador de radio es el componente que más consume del módem. Por eso la poca cobertura se nota en la batería.

## Modelo mental

Imagina que hablas por teléfono con alguien en una sala ruidosa. Ajustas la voz según lo lejos que te parece que está: si le oyes bajito, supones que está lejos y subes la voz. Eso es el lazo abierto. Además, la otra persona te va diciendo «más alto» o «no grites». Eso es el lazo cerrado. Y tu voz tiene un máximo: cuando ya gritas, solo puedes hablar más despacio para que te entienda.

**Dónde se rompe la analogía.** En una conversación, quien escucha quiere oírte lo mejor posible. La estación base no: quiere oírte lo justo. Lo que sobra es interferencia para los móviles de las celdas vecinas. Por eso la norma permite que el móvil compense solo una parte de la pérdida del camino. Además, aquí las correcciones no son libres: son órdenes de −1, 0, +1 o +3 dB que llegan con cada permiso de transmisión.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

1. **La red configura los parámetros.** Por señalización de control de radio (RRC), la red comunica el objetivo de potencia, el factor de compensación de la pérdida y qué señal debe usar el móvil para medirla (TS 38.213, apartado 7.1.1).
2. **El móvil estima la pérdida del camino.** Resta la potencia que mide de una señal de referencia de bajada a la potencia con la que la celda dice que la emite (TS 38.213, apartado 7.1.1).
3. **Llega un permiso de subida.** El DCI dice qué bloques usar, con qué modulación y lleva un campo de corrección de potencia, la orden TPC (TS 38.213, apartado 7.1.1).
4. **El móvil calcula la potencia** con la fórmula del apartado siguiente y transmite.
5. **La estación base mide lo que recibe** y decide la siguiente orden TPC. Cómo lo decide no lo fija la norma: es diseño de cada fabricante.
6. **El móvil informa de su margen de potencia.** Cuando la pérdida cambia mucho, o cada cierto tiempo, envía un informe de margen (PHR). Con él, la red sabe cuántos bloques más podría darle (TS 38.321, apartado 5.4.6).

El canal de control de subida (PUCCH) y las señales de sondeo (SRS) tienen sus propios lazos, con la misma lógica y parámetros distintos (TS 38.213, apartados 7.2 y 7.3).

### 2. Qué hace cada componente

**La fórmula.** La potencia del PUSCH en una transmisión *i* es, en dBm (TS 38.213, apartado 7.1.1, simplificada para una portadora):

```text
P_PUSCH(i) = min{ P_CMAX ,  P_O_PUSCH + 10·log10(2^μ · M_RB(i)) + α·PL + Δ_TF(i) + f(i) }
```

- **P_CMAX:** el máximo que el móvil se configura en esa portadora. Depende de su clase de potencia y de varias rebajas permitidas (TS 38.101-1, apartados 6.2.1 y 6.2.4).
- **P_O_PUSCH:** el objetivo de la red. Es la suma de una parte común a la celda y otra propia de cada móvil (TS 38.213, apartado 7.1.1).
- **10·log10(2^μ · M_RB):** el término de ancho de banda. M_RB es el número de bloques de recursos asignados y μ fija la separación entre subportadoras (15·2^μ kHz). Duplicar los bloques suma 3 dB: se mantiene la misma potencia por bloque.
- **α·PL:** la compensación de la pérdida del camino. PL es la pérdida estimada en dB. α es un factor entre 0 y 1.
- **Δ_TF:** una corrección opcional según la cantidad de bits por recurso. Si la red la activa, una modulación más densa pide algo más de potencia. Vale 0 si no está activada o con varias capas MIMO (TS 38.213, apartado 7.1.1).
- **f(i):** el estado del lazo cerrado, construido con las órdenes TPC.

**La estimación de la pérdida.** La norma la define así (TS 38.213, apartado 7.1.1):

```text
PL = referenceSignalPower − RSRP filtrado por capas superiores     [dB]
```

referenceSignalPower es la potencia con la que la celda dice emitir su bloque de sincronización (ss-PBCH-BlockPower). El móvil mide la potencia recibida (RSRP) y la filtra en el tiempo para no reaccionar a cada fluctuación. Es la misma idea que en el preámbulo del acceso aleatorio, pero ahora se repite en cada transmisión.

**El factor α: compensación fraccionaria.** α puede valer 0, 0,4, 0,5, 0,6, 0,7, 0,8, 0,9 o 1 (TS 38.331, elemento Alpha; TS 36.213, apartado 5.1.1.1 para LTE). Con α = 1, cada decibelio de pérdida se compensa con un decibelio más de potencia. Todos los móviles llegan igual de fuertes, mientras no toquen el techo. Con α < 1, el móvil lejano compensa solo una parte. Llega más débil y recibe una modulación más lenta, pero emite menos y molesta menos a las celdas vecinas. Ese equilibrio entre la velocidad del usuario del borde y la interferencia que crea lo elige el operador.

**Las órdenes TPC.** El campo TPC del DCI toma cuatro valores. Su significado depende de si la red ha configurado el modo acumulado o el absoluto (TS 38.213, tabla 7.1.1-1):

| Campo TPC | Modo acumulado | Modo absoluto |
|---|---|---|
| 0 | −1 dB | −4 dB |
| 1 | 0 dB | −1 dB |
| 2 | +1 dB | +1 dB |
| 3 | +3 dB | +4 dB |

- **Modo acumulado** (el predeterminado): f(i) es una suma corrida. Cada orden se suma a las anteriores.
- **Modo absoluto:** cada orden fija directamente f(i), sin memoria.

Las órdenes llegan en el DCI que concede el PUSCH. La red también puede enviarlas a un grupo de móviles a la vez, en un DCI de formato 2_2 marcado con un identificador común (TPC-PUSCH-RNTI) (TS 38.213, apartado 7.1.1).

**Los topes del lazo.** Si el móvil ya está en su potencia máxima, las órdenes positivas no se acumulan. Si está en la mínima, tampoco las negativas (TS 38.213, apartado 7.1.1). Así, el estado del lazo no se dispara cuando la potencia ya no puede moverse. Cuando la red cambia por configuración el objetivo o el factor α, el móvil reinicia la acumulación a 0 (TS 38.213, apartado 7.1.1).

**El margen de potencia (PHR).** El margen de tipo 1 es lo que le falta al cálculo para llegar al techo (TS 38.213, apartado 7.7.1):

```text
PH = P_CMAX − { P_O_PUSCH + 10·log10(2^μ · M_RB) + α·PL + Δ_TF + f(i) }     [dB]
```

Un margen positivo indica que al móvil le sobra potencia. Uno negativo, que la fórmula pide más de lo que puede dar. El informe ocupa un campo de 6 bits, con 64 niveles. Su correspondencia en dB está en TS 38.133 (TS 38.321, apartado 6.1.3.8). Se envía, entre otros casos, cuando la pérdida del camino ha cambiado más de un umbral que fija la red (phr-Tx-PowerFactorChange), cuando vence un temporizador periódico o cuando cambia la rebaja de potencia por gestión de energía (TS 38.321, apartado 5.4.6).

**El techo, P_CMAX.** La clase de potencia 3, la de casi todos los móviles, es de 23 dBm. La tolerancia es de ±2 dB en bandas como la n1, y de +2/−3 dB en la n78 (3,5 GHz). La clase 2, de 26 dBm, existe en bandas como la n78 (TS 38.101-1, tabla 6.2.1-1). Sobre ese máximo, la norma permite rebajas:

- **MPR:** una reducción según la modulación y la posición de los bloques en el canal. Con modulaciones densas o bloques en el borde del canal, el amplificador distorsiona más y debe bajar. Para la clase 3 llega a 6,5 dB con CP-OFDM y 256QAM en el borde del canal (TS 38.101-1, tabla 6.2.2-1).
- **P-MPR:** una reducción por gestión de potencia. Sirve, por ejemplo, para cumplir los requisitos de absorción de energía electromagnética cuando el móvil detecta que está cerca del cuerpo (TS 38.101-1, apartado 6.2.4).

### 3. Parámetros que importan

**El rango.** La potencia mínima exigida es de −40 dBm en canales de 5 a 20 MHz, y sube hasta −33 dBm en uno de 100 MHz (TS 38.101-1, tabla 6.3.1-1). Con un máximo de 23 dBm, el móvil recorre más de 60 dB: un factor de más de un millón entre su mínimo y su máximo (cálculo propio).

**Un ejemplo de lazo abierto.** Valores ilustrativos, no de un operador concreto. Objetivo P_O_PUSCH = −80 dBm, α = 0,8, 10 bloques, μ = 0 (10·log10(10) = 10 dB), Δ_TF = 0 y f = 0. Clase 3, con P_CMAX = 23 dBm:

```text
pérdida PL   cálculo                        emite        llega a la antena
 80 dB      −80 + 10 + 0,8·80  = −6 dBm     −6 dBm       −86 dBm
100 dB      −80 + 10 + 0,8·100 = 10 dBm     10 dBm       −90 dBm
120 dB      −80 + 10 + 0,8·120 = 26 dBm     23 dBm       −97 dBm  (techo)
```

Entre el primer caso y el segundo, la pérdida sube 20 dB y la potencia emitida sube 16 dB. Los otros 4 dB se notan en la antena: el móvil llega más débil. Así funciona α = 0,8. En potencia lineal, −6 dBm son 0,25 mW, 10 dBm son 10 mW y 23 dBm son unos 200 mW. Del primer caso al tercero, el móvil emite unas 800 veces más (cálculo propio).

**El mismo ejemplo con el margen.** En el tercer caso, PH = 23 − 26 = −3 dB. El móvil está limitado por potencia. Si la red le da 5 bloques en vez de 10, el término de ancho de banda baja a 10·log10(5) ≈ 7 dB. El cálculo queda en 23 dBm, justo en el techo, con margen 0 dB. Con la mitad de bloques, el móvil puede concentrar su potencia y llegar con la calidad que pide la red. A cambio, envía menos datos por ranura (cálculo propio).

**Un ejemplo de lazo cerrado.** Si la antena recibe al móvil 3 dB por debajo de lo que quiere, puede mandar una orden «+3 dB» en modo acumulado. Si después se pasa por 1 dB, manda «−1 dB». f(i) queda en +2 dB. Si el móvil ya está a 23 dBm, una nueva orden «+3 dB» no cambia f(i).

**El coste energético.** Un estudio de la Universidad de Aalborg midió tres móviles LTE comerciales en 2013. Según su modelo, por encima de unos 10 dBm el amplificador de potencia pasa a dominar el consumo del módem. Por encima de unos 15,6 dBm, la curva ajustada sube del orden de 0,1 W por cada dB adicional (Lauridsen, Noël y Mogensen, 2013). Son cifras de esos aparatos y ese año: los amplificadores actuales pueden comportarse de otra forma. La forma de la curva, plana a baja potencia y muy empinada cerca del máximo, es lo que importa aquí.

### 4. Diagrama o flujo

```text
 Móvil                                                             Estación base (gNB)
   │ ◄── RRC: objetivo P_O, factor α, señal de referencia, modo TPC ──│
   │                                                                    │
   │ mide RSRP de la señal de referencia                                │
   │ PL = potencia anunciada − RSRP filtrado                            │
   │                                                                    │
   │ ◄── DCI: permiso de subida (M_RB bloques, modulación, TPC) ───────│
   │ f(i) = f(i−1) + δ_TPC      (sin sumar positivos si ya está al máximo)
   │ P = min( P_CMAX , P_O + 10·log10(2^μ·M_RB) + α·PL + Δ_TF + f(i) )
   │                                                                    │
   │ ── PUSCH a potencia P ────────────────────────────────────────────►│ mide la calidad recibida
   │                                                                    │ decide el siguiente TPC
   │ ¿PL cambió más del umbral o venció el temporizador?                 │ (algoritmo del fabricante)
   │ ── PHR: margen = P_CMAX − cálculo ────────────────────────────────►│
   │                                                                    │ margen < 0 → menos bloques
   │                                                                    │ o modulación más robusta
```

## Límites, excepciones y casos reales

- **La estimación de la pérdida es imperfecta.** El móvil mide la bajada y supone que la subida pierde lo mismo. Si la subida y la bajada usan frecuencias distintas, el desvanecimiento rápido no es el mismo en las dos. Por eso la medida se filtra y el lazo cerrado corrige el resto.
- **El lazo cerrado es lento comparado con el desvanecimiento.** Las órdenes van de 1 en 1 dB o de 3 en 3 dB, y solo llegan cuando hay un DCI. Siguen los cambios lentos, como la sombra de un edificio. Los cambios rápidos, de pocos centímetros, los absorben la codificación y las retransmisiones.
- **En el borde de la celda, la subida manda.** La estación base puede emitir con mucha más potencia que un móvil de 200 mW. Por eso es habitual que el móvil aún oiga bien la bajada cuando su subida ya está limitada por potencia. Ese desequilibrio es una de las razones del margen de potencia y de los modos de cobertura extendida.
- **El techo no siempre es 23 dBm.** Las rebajas MPR y P-MPR pueden bajarlo varios decibelios según la modulación, la posición de los bloques o la cercanía al cuerpo. Cuándo aplica cada fabricante la rebaja P-MPR no es público: queda **no verificado**.
- **Varias portadoras a la vez.** Si el móvil transmite en 4G y 5G a la vez, o en varias portadoras, el techo total se reparte entre ellas con reglas propias (TS 38.213, apartados 7.5 y 7.6). Ese reparto queda fuera de este artículo.
- **El algoritmo del lazo cerrado no está en la norma.** La norma fija el formato de las órdenes y cómo las aplica el móvil. Qué calidad objetivo persigue la estación base, y cada cuánto corrige, depende del fabricante y del operador.

## Consecuencias prácticas

- **Por qué la batería baja más con poca cobertura.** Con más pérdida, el móvil emite más potencia en cada transmisión. Cerca del techo, cada decibelio extra cuesta mucho más energía que a baja potencia. Además, al quedarse sin margen recibe menos bloques o una modulación más lenta. El mismo archivo tarda más en subir, con el amplificador encendido más tiempo.
- **Por qué la subida se resiente antes que la bajada.** Con señal débil, una descarga puede seguir yendo razonablemente bien mientras una subida de fotos se arrastra. La antena tiene potencia de sobra; el móvil, no.
- **Por qué un móvil cerca de la antena casi no gasta en transmitir.** En el ejemplo, a 80 dB de pérdida el móvil emite 0,25 mW. A esa potencia, el amplificador pesa poco en el consumo total.
- **Para quien diseña la red, α es una palanca.** Un α bajo protege a las celdas vecinas y a los usuarios del centro. Un α alto favorece a los usuarios del borde. Ninguno es gratis.

## Preguntas frecuentes

### ¿Es lo mismo que la potencia del preámbulo del acceso aleatorio?

No, pero se parecen. El preámbulo usa solo lazo abierto con subida por escalones: si no hay respuesta, repite con más potencia. El PUSCH añade el factor α, el término de ancho de banda y las órdenes del lazo cerrado. Tras el acceso aleatorio, el lazo cerrado arranca teniendo en cuenta la subida de potencia que hizo falta para el preámbulo (TS 38.213, apartado 7.1.1). El preámbulo se explica en [¿Cómo consigue el móvil hablar por primera vez con una antena que todavía no lo conoce?](04-ComoHablaElMovilPorPrimeraVezConUnaAntena.md).

### ¿Las barras de cobertura miden esto?

No directamente. Las barras suelen reflejar medidas de la señal de bajada, como el RSRP. El control de potencia trata de la subida. Están relacionados, porque el móvil usa la bajada para estimar la pérdida. Pero cómo convierte cada fabricante esas medidas en barras no lo fija 3GPP.

### ¿Es lo mismo que la adaptación de velocidad?

No. La adaptación elige la modulación y la codificación para una calidad de señal dada. El control de potencia ajusta esa calidad. En la subida trabajan juntos: cuando la potencia toca techo, la red solo puede seguir ajustando la modulación y el número de bloques. La idea equivalente en WiFi se explica en [¿Cómo decide el WiFi a qué velocidad enviar cada trama?](../01_RedesWiFi/04-ComoDecideElWiFiAQueVelocidadEnviar.md).

### ¿Puede el móvil emitir más de 23 dBm si la señal es muy mala?

No por encima de su clase de potencia. Un móvil de clase 3 tiene su techo en 23 dBm, con la tolerancia de la norma. Algunos aparatos son de clase 2 en ciertas bandas, con 26 dBm (TS 38.101-1, tabla 6.2.1-1). Ninguna orden de la red puede llevarlo por encima de su P_CMAX.

## Fuentes

- ETSI / 3GPP. *TS 38.213: NR; Physical layer procedures for control* (V16.14.0, Rel-16). Apartados 7.1.1, 7.2, 7.3, 7.5, 7.6 y 7.7.1: fórmula de potencia del PUSCH, estimación de la pérdida, tabla de órdenes TPC, topes y reinicio del lazo, DCI de formato 2_2 y margen de potencia de tipo 1. <https://www.etsi.org/deliver/etsi_ts/138200_138299/138213/16.14.00_60/ts_138213v161400p.pdf>
- ETSI / 3GPP. *TS 38.101-1: NR; User Equipment (UE) radio transmission and reception; Part 1: Range 1 Standalone* (V16.13.0, Rel-16). Tablas 6.2.1-1, 6.2.2-1 y 6.3.1-1 y apartado 6.2.4: clases de potencia, rebaja MPR, potencia mínima y definición de P-MPR. <https://www.etsi.org/deliver/etsi_ts/138100_138199/13810101/16.13.00_60/ts_13810101v161300p.pdf>
- ETSI / 3GPP. *TS 38.321: NR; Medium Access Control (MAC) protocol specification* (V16.8.0, Rel-16). Apartados 5.4.6 y 6.1.3.8: disparadores del informe de margen de potencia y formato del informe. <https://www.etsi.org/deliver/etsi_ts/138300_138399/138321/16.08.00_60/ts_138321v160800p.pdf>
- 3GPP. *TS 38.331: NR; Radio Resource Control (RRC) protocol specification* (Rel-17). Apartado 6.3.2, elemento Alpha: valores posibles del factor de compensación. Texto consultado en una copia de la norma: <https://itecspec.com/spec/3gpp-38-331-6-3-2-radio-resource-control-information-elements>
- ETSI / 3GPP. *TS 36.213: Evolved Universal Terrestrial Radio Access (E-UTRA); Physical layer procedures* (V15.13.0, Rel-15). Apartado 5.1.1.1: fórmula de potencia del PUSCH en LTE y valores de α. <https://etsi.org/deliver/etsi_TS/136200_136299/136213/15.13.00_60/ts_136213v151300p.pdf>
- M. Lauridsen, L. Noël y P. Mogensen. «Empirical LTE Smartphone Power Model with DRX Operation for System Level Simulations». *IEEE 78th Vehicular Technology Conference (VTC Fall)*, 2013. Medidas de consumo de tres móviles LTE en función de la potencia de transmisión. <https://vbn.aau.dk/files/194890384/UEpowerModel2013.pdf>
