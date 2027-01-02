<div align="center">

# Índice general · Master index

**Español** · [English](#english)

</div>

---

## ¿Qué encontrarás aquí? / What you will find here

Este documento es la puerta de entrada al contenido técnico del repositorio. Organiza la biblioteca por temas y te permite moverte entre las secciones, siguiendo la misma estructura que el [README principal](../README.md) y la [hoja de ruta](RoadMap.md).

This document is the entry point to the repository's technical content. It organizes the library by topic and lets you move through the sections, following the same structure as the [main README](../README.md) and the [roadmap](RoadMap.md).

## Inicio rápido / Quick start

- [README principal / Main README](../README.md)
- [Hoja de ruta / Roadmap](RoadMap.md)
- [Guía de estilo / Style guide](../guides/StyleGuide.md)
- [Guía de contribución / Contribution guide](../guides/ContributionGuide.md)
- [Convención de nombres / Naming convention](../guides/NamingConvention.md)
- [Taxonomía y glosario / Taxonomy and glossary](../guides/TaxonomyAndGlossary.md)
- [Plantilla de artículo / Article template](../templates/ArticleTemplate.md)
- [Registro de cambios / Changelog](../CHANGELOG.md)

---

## Estado actual / Current status

La biblioteca sigue una progresión por temas, desde los fundamentos hasta las implicaciones de seguridad y privacidad. Ya hay once artículos publicados en las dos lenguas.

The library follows a progression from fundamentals to security and privacy implications. Eleven articles are now published in both languages.

<sub>Esta tabla se recalcula automáticamente a partir de los archivos reales. · <i>This table is recalculated automatically from the actual files.</i></sub>

| Sección / Section | En revisión / In review | Publicados / Published | Estado / Status |
|---|---|---|---|
| 00 · Fundamentos / Foundations | 0 | 7 | Publicada / Published |
| 01 · Redes WiFi / WiFi Networks | 0 | 5 | Publicada / Published |
| 02 · Redes Móviles / Cellular Networks | 0 | 6 | Publicada / Published |
| 03 · Corto Alcance / Short-Range Radio | 0 | 2 | Publicada / Published |
| 04 · Transferencia de Datos / Data Transfer | 0 | 5 | Publicada / Published |
| 05 · Geolocalización / Positioning | 0 | 6 | Publicada / Published |
| 06 · Almacenamiento / Storage | 0 | 3 | Publicada / Published |
| 07 · Audio y Periféricos / Audio and Peripherals | 0 | 7 | Publicada / Published |
| 08 · Energía y Baterías / Power and Batteries | 0 | 8 | Publicada / Published |
| 09 · IoT y Smart Home / IoT and Smart Home | 0 | 5 | Publicada / Published |
| 10 · Seguridad y Criptografía / Security and Cryptography | 0 | 4 | Publicada / Published |
| 11 · Privacidad y Huella / Privacy and Footprint | 0 | 5 | Publicada / Published |
| 99 · Referencia / Reference | 0 | 0 | Sin artículos / No articles |

---

## Índice por secciones / Section index

### 00 · Fundamentos / Foundations

- [ES · `00_Fundamentos`](ES/00_Fundamentos/)
  - 01 · [¿Por qué una señal de radio de más frecuencia llega menos lejos?](ES/00_Fundamentos/01-PorQueMasFrecuenciaLlegaMenosLejos.md)
  - 02 · [¿Qué decide cuántos bits por segundo caben en una señal de radio?](ES/00_Fundamentos/02-QueDecideLaVelocidadDeUnEnlaceDeRadio.md)
  - 03 · [¿Por qué la señal cambia tanto al mover el móvil unos centímetros?](ES/00_Fundamentos/03-PorQueLaCoberturaCambiaEnPocosCentimetros.md)
  - 04 · [¿Cómo corrige un receptor los bits que llegan mal sin pedir que se los repitan?](ES/00_Fundamentos/04-ComoCorrigeElReceptorLosBitsQueLleganMal.md)
  - 05 · [¿Por qué el WiFi y el 5G reparten su señal en muchas subportadoras estrechas?](ES/00_Fundamentos/05-PorQueWiFiY5GRepartenLaSenalEnSubportadoras.md)
  - 06 · [¿Cómo sintoniza un receptor de radio un solo canal entre todas las señales que llegan a su antena?](ES/00_Fundamentos/06-ComoAislaElReceptorUnSoloCanalDeRadio.md)
  - 07 · [¿Cómo consigue un cristal de cuarzo que el reloj y la radio de un aparato vayan al ritmo exacto?](ES/00_Fundamentos/07-ComoMarcaElRitmoUnCristalDeCuarzo.md)
- [EN · `00_Foundations`](EN/00_Foundations/)
  - 01 · [Why does a higher-frequency radio signal reach a shorter distance?](EN/00_Foundations/01-WhyHigherFrequenciesReachLess.md)
  - 02 · [What decides how many bits per second a radio signal can carry?](EN/00_Foundations/02-WhatSetsTheSpeedOfARadioLink.md)
  - 03 · [Why does signal strength change so much when you move a phone a few centimetres?](EN/00_Foundations/03-WhySignalChangesOverAFewCentimetres.md)
  - 04 · [How does a receiver fix bits that arrive wrong without asking for them again?](EN/00_Foundations/04-HowReceiversFixCorruptedBits.md)
  - 05 · [Why do WiFi and 5G split their signal into many narrow subcarriers?](EN/00_Foundations/05-WhyWiFiAnd5GSplitTheirSignalIntoSubcarriers.md)
  - 06 · [How does a radio receiver tune in a single channel among all the signals reaching its antenna?](EN/00_Foundations/06-HowARadioReceiverPicksOutOneChannel.md)
  - 07 · [How does a quartz crystal keep a device's clock and radio running at the exact rate?](EN/00_Foundations/07-HowAQuartzCrystalKeepsDevicesOnTime.md)

### 01 · Redes WiFi / WiFi Networks

- [ES · `01_RedesWiFi`](ES/01_RedesWiFi/)
  - 01 · [¿Cómo se turnan los aparatos de una red WiFi para no transmitir a la vez?](ES/01_RedesWiFi/01-ComoSeTurnanLosAparatosDeUnaRedWiFi.md)
  - 02 · [¿Cómo sigue conectado al WiFi el móvil con la pantalla apagada sin gastar la batería?](ES/01_RedesWiFi/02-ComoDuermeElMovilSinSoltarElWiFi.md)
  - 03 · [¿Cómo decide el móvil cuándo cambiar de un punto de acceso WiFi a otro?](ES/01_RedesWiFi/03-ComoDecideElMovilCuandoCambiarDePuntoDeAcceso.md)
  - 04 · [¿Cómo decide el WiFi a qué velocidad enviar cada trama?](ES/01_RedesWiFi/04-ComoDecideElWiFiAQueVelocidadEnviar.md)
  - 05 · [¿Cómo concentra el router WiFi su señal en tu móvil si sus antenas no se mueven?](ES/01_RedesWiFi/05-ComoConcentraElRouterWiFiSuSenalEnTuMovil.md)
- [EN · `01_WiFiNetworks`](EN/01_WiFiNetworks/)
  - 01 · [How do devices on a WiFi network take turns so they don't transmit at once?](EN/01_WiFiNetworks/01-HowWiFiDevicesTakeTurnsToTransmit.md)
  - 02 · [How does a phone stay connected to WiFi with the screen off without draining the battery?](EN/01_WiFiNetworks/02-HowPhonesSleepWithoutDroppingWiFi.md)
  - 03 · [How does a phone decide when to switch from one WiFi access point to another?](EN/01_WiFiNetworks/03-HowPhonesDecideWhenToSwitchAccessPoints.md)
  - 04 · [How does WiFi decide how fast to send each frame?](EN/01_WiFiNetworks/04-HowWiFiPicksItsTransmitRate.md)
  - 05 · [How does a WiFi router focus its signal on your phone when its antennas don't move?](EN/01_WiFiNetworks/05-HowAWiFiRouterFocusesItsSignalOnYourPhone.md)

### 02 · Redes Móviles / Cellular Networks

- [ES · `02_RedesMoviles`](ES/02_RedesMoviles/)
  - 01 · [¿Cómo reparte una antena de telefonía móvil su capacidad entre todos los móviles conectados a la vez?](ES/02_RedesMoviles/01-ComoReparteUnaAntenaSuCapacidad.md)
  - 02 · [¿Cómo pasa el móvil de una antena a otra sin cortar la conexión?](ES/02_RedesMoviles/02-ComoPasaElMovilDeUnaAntenaAOtra.md)
  - 03 · [¿Cómo encuentra la red a tu móvil para avisarle de una llamada si está en reposo?](ES/02_RedesMoviles/03-ComoEncuentraLaRedATuMovilEnReposo.md)
  - 04 · [¿Cómo consigue el móvil hablar por primera vez con una antena que todavía no lo conoce?](ES/02_RedesMoviles/04-ComoHablaElMovilPorPrimeraVezConUnaAntena.md)
  - 05 · [¿Cómo viaja tu voz en una llamada por 4G o 5G si esas redes solo transportan datos?](ES/02_RedesMoviles/05-ComoViajaTuVozEnUnaLlamadaPor4GY5G.md)
  - 06 · [¿Cómo decide el móvil con cuánta potencia transmitir hacia la antena, y por qué gasta más con poca cobertura?](ES/02_RedesMoviles/06-ComoDecideElMovilConCuantaPotenciaTransmitir.md)
- [EN · `02_CellularNetworks`](EN/02_CellularNetworks/)
  - 01 · [How does a cell tower share its capacity among all the connected phones at once?](EN/02_CellularNetworks/01-HowACellTowerSharesItsCapacity.md)
  - 02 · [How does your phone switch from one cell tower to another without dropping the connection?](EN/02_CellularNetworks/02-HowYourPhoneHandsOverBetweenCellTowers.md)
  - 03 · [How does the network find your phone to tell it about a call when it is idle?](EN/02_CellularNetworks/03-HowTheNetworkFindsAnIdlePhone.md)
  - 04 · [How does a phone manage to talk for the first time to a cell tower that doesn't know it yet?](EN/02_CellularNetworks/04-HowAPhoneFirstTalksToACellTower.md)
  - 05 · [How does your voice travel in a 4G or 5G call if those networks only carry data?](EN/02_CellularNetworks/05-HowYourVoiceTravelsInA4GAnd5GCall.md)
  - 06 · [How does a phone decide how much power to transmit to the cell tower, and why does it use more with poor coverage?](EN/02_CellularNetworks/06-HowAPhoneDecidesItsTransmitPower.md)

### 03 · Corto Alcance / Short-Range Radio

- [ES · `03_CortoAlcance`](ES/03_CortoAlcance/)
  - 01 · [¿Cómo comparte Bluetooth la banda de 2,4 GHz con el WiFi sin que se pisen?](ES/03_CortoAlcance/01-ComoConviveBluetoothConElWiFi.md)
  - 02 · [¿Cómo habla una tarjeta contactless con el lector si no tiene batería?](ES/03_CortoAlcance/02-ComoHablaUnaTarjetaSinBateriaConElLector.md)
- [EN · `03_ShortRangeRadio`](EN/03_ShortRangeRadio/)
  - 01 · [How does Bluetooth share the 2.4 GHz band with WiFi without clashing?](EN/03_ShortRangeRadio/01-HowBluetoothSharesTheBandWithWiFi.md)
  - 02 · [How does a contactless card talk to the reader without a battery?](EN/03_ShortRangeRadio/02-HowAContactlessCardTalksWithoutABattery.md)

### 04 · Transferencia de Datos / Data Transfer

- [ES · `04_TransferenciaDeDatos`](ES/04_TransferenciaDeDatos/)
  - 01 · [¿Cómo entrega TCP los datos en orden si los paquetes llegan desordenados?](ES/04_TransferenciaDeDatos/01-ComoEntregaTCPLosDatosEnOrden.md)
  - 02 · [¿Cómo sabe TCP a qué velocidad puede enviar sin saturar la red?](ES/04_TransferenciaDeDatos/02-ComoSabeTCPAQueVelocidadEnviar.md)
  - 03 · [¿Por qué la calidad de un vídeo en streaming cambia sola según tu conexión?](ES/04_TransferenciaDeDatos/03-PorQueElStreamingCambiaDeCalidad.md)
  - 04 · [¿Por qué HTTP/3 deja TCP y viaja sobre UDP?](ES/04_TransferenciaDeDatos/04-PorQueHTTP3DejaTCPYViajaSobreUDP.md)
  - 05 · [¿Cómo encuentra el móvil la dirección IP de una web a partir de su nombre?](ES/04_TransferenciaDeDatos/05-ComoEncuentraElMovilLaIPDeUnaWeb.md)
- [EN · `04_DataTransfer`](EN/04_DataTransfer/)
  - 01 · [How does TCP deliver data in order when packets arrive out of order?](EN/04_DataTransfer/01-HowTCPDeliversDataInOrder.md)
  - 02 · [How does TCP know how fast it can send without overloading the network?](EN/04_DataTransfer/02-HowTCPDecidesHowFastToSend.md)
  - 03 · [Why does streaming video quality change on its own with your connection?](EN/04_DataTransfer/03-WhyStreamingVideoChangesQuality.md)
  - 04 · [Why does HTTP/3 leave TCP behind and run over UDP?](EN/04_DataTransfer/04-WhyHTTP3LeavesTCPAndRunsOverUDP.md)
  - 05 · [How does your phone find a website's IP address from its name?](EN/04_DataTransfer/05-HowYourPhoneFindsAWebsitesIPAddress.md)

### 05 · Geolocalización / Positioning

- [ES · `05_Geolocalizacion`](ES/05_Geolocalizacion/)
  - 01 · [¿Cómo calcula un receptor GPS su posición a partir de las señales de los satélites?](ES/05_Geolocalizacion/01-ComoCalculaElGPSTuPosicion.md)
  - 02 · [¿Cómo sabe el móvil dónde está con el GPS apagado y sin conectarse a ninguna red WiFi?](ES/05_Geolocalizacion/02-ComoTeLocalizaElMovilSinGPS.md)
  - 03 · [¿Cómo ayuda la red móvil al GPS del teléfono a encontrar tu posición en pocos segundos?](ES/05_Geolocalizacion/03-ComoAyudaLaRedMovilAlGPSAArrancar.md)
  - 04 · [¿Por qué los móviles recientes escuchan el GPS en dos frecuencias?](ES/05_Geolocalizacion/04-PorQueElGPSDelMovilUsaDosFrecuencias.md)
  - 05 · [¿Cómo sabe el móvil en qué planta de un edificio estás?](ES/05_Geolocalizacion/05-ComoSabeElMovilEnQuePlantaEstas.md)
  - 06 · [¿Cómo mide el móvil por UWB la distancia a otro aparato con precisión de centímetros?](ES/05_Geolocalizacion/06-ComoMideElMovilLaDistanciaConUWB.md)
- [EN · `05_Positioning`](EN/05_Positioning/)
  - 01 · [How does a GPS receiver work out its position from satellite signals?](EN/05_Positioning/01-HowGPSComputesYourPosition.md)
  - 02 · [How does your phone know where it is with GPS off and without joining any WiFi network?](EN/05_Positioning/02-HowYourPhoneFindsItselfWithoutGPS.md)
  - 03 · [How does the mobile network help a phone's GPS find your position in a few seconds?](EN/05_Positioning/03-HowTheNetworkHelpsGPSFindYouFast.md)
  - 04 · [Why do recent phones listen to GPS on two frequencies?](EN/05_Positioning/04-WhyPhoneGPSUsesTwoFrequencies.md)
  - 05 · [How does a phone know which floor of a building you are on?](EN/05_Positioning/05-HowAPhoneKnowsWhichFloorYouAreOn.md)
  - 06 · [How does a phone measure the distance to another device to within centimetres using UWB?](EN/05_Positioning/06-HowAPhoneMeasuresDistanceWithUWB.md)

### 06 · Almacenamiento / Storage

- [ES · `06_Almacenamiento`](ES/06_Almacenamiento/)
  - 01 · [¿Qué ocurre en las celdas de memoria flash cuando borras una foto?](ES/06_Almacenamiento/01-QuePasaEnLaFlashCuandoBorrasUnaFoto.md)
  - 02 · [¿Cómo evita el móvil que sus archivos se corrompan si se apaga de golpe?](ES/06_Almacenamiento/02-ComoSobreviveElSistemaDeArchivosAUnApagon.md)
  - 03 · [¿Por qué la memoria del móvil escribe muy rápido al principio de una copia larga y luego se frena?](ES/06_Almacenamiento/03-PorQueLaMemoriaDelMovilSeFrenaEnCopiasLargas.md)
- [EN · `06_Storage`](EN/06_Storage/)
  - 01 · [What happens inside flash memory cells when you delete a photo?](EN/06_Storage/01-WhatHappensInFlashWhenYouDeleteAPhoto.md)
  - 02 · [How does your phone keep its files from getting corrupted when it shuts off suddenly?](EN/06_Storage/02-HowFileSystemsSurviveSuddenPowerLoss.md)
  - 03 · [Why does phone storage write very fast at the start of a long copy and then slow down?](EN/06_Storage/03-WhyPhoneStorageSlowsDownInLongWrites.md)

### 07 · Audio y Periféricos / Audio and Peripherals

- [ES · `07_AudioYPerifericos`](ES/07_AudioYPerifericos/)
  - 01 · [¿Cómo puede un auricular quitar ruido emitiendo más sonido?](ES/07_AudioYPerifericos/01-ComoQuitaRuidoUnAuricular.md)
  - 02 · [¿Cómo convierte el micrófono del móvil el sonido en números?](ES/07_AudioYPerifericos/02-ComoConvierteElMicrofonoElSonidoEnNumeros.md)
  - 03 · [¿Por qué el altavoz del móvil apenas da graves?](ES/07_AudioYPerifericos/03-PorQueElAltavozDelMovilApenasDaGraves.md)
  - 04 · [¿Cómo sabe la pantalla táctil del móvil en qué punto la estás tocando?](ES/07_AudioYPerifericos/04-ComoSabeLaPantallaDondeLaTocas.md)
  - 05 · [¿Cómo consigue el móvil dar toques de vibración tan cortos y precisos?](ES/07_AudioYPerifericos/05-ComoVibraElMovilConToquesPrecisos.md)
  - 06 · [¿Cómo sabe el móvil hacia qué lado lo has girado para rotar la pantalla?](ES/07_AudioYPerifericos/06-ComoSabeElMovilCuandoGirarLaPantalla.md)
  - 07 · [¿Cómo sabe un ratón óptico cuánto y hacia dónde lo has movido?](ES/07_AudioYPerifericos/07-ComoSabeElRatonOpticoCuantoLoHasMovido.md)
- [EN · `07_AudioAndPeripherals`](EN/07_AudioAndPeripherals/)
  - 01 · [How can headphones remove noise by playing more sound?](EN/07_AudioAndPeripherals/01-HowHeadphonesCancelNoise.md)
  - 02 · [How does a phone microphone turn sound into numbers?](EN/07_AudioAndPeripherals/02-HowAPhoneMicrophoneTurnsSoundIntoNumbers.md)
  - 03 · [Why does a phone speaker produce so little bass?](EN/07_AudioAndPeripherals/03-WhyPhoneSpeakersHaveLittleBass.md)
  - 04 · [How does a phone's touchscreen know exactly where you are touching it?](EN/07_AudioAndPeripherals/04-HowATouchscreenKnowsWhereYouTouch.md)
  - 05 · [How does a phone produce such short, precise vibration taps?](EN/07_AudioAndPeripherals/05-HowAPhoneVibratesInPreciseTaps.md)
  - 06 · [How does a phone know which way you have turned it, so it can rotate the screen?](EN/07_AudioAndPeripherals/06-HowAPhoneKnowsWhenToRotateTheScreen.md)
  - 07 · [How does an optical mouse know how far and which way you moved it?](EN/07_AudioAndPeripherals/07-HowAnOpticalMouseTracksMovement.md)

### 08 · Energía y Baterías / Power and Batteries

- [ES · `08_EnergiaYBaterias`](ES/08_EnergiaYBaterias/)
  - 01 · [¿Cómo sabe el móvil qué porcentaje de batería le queda?](ES/08_EnergiaYBaterias/01-ComoSabeElMovilCuantaBateriaLeQueda.md)
  - 02 · [¿Por qué la carga rápida del móvil se frena al acercarse al 100 %?](ES/08_EnergiaYBaterias/02-PorQueLaCargaRapidaSeFrenaAlFinal.md)
  - 03 · [¿Cómo acuerdan el cargador USB-C y el móvil a qué tensión cargar?](ES/08_EnergiaYBaterias/03-ComoAcuerdanElCargadorYElMovilLaTension.md)
  - 04 · [¿Cómo carga el cargador inalámbrico el móvil sin ningún contacto eléctrico?](ES/08_EnergiaYBaterias/04-ComoCargaElMovilSinCables.md)
  - 05 · [¿Por qué la batería del móvil guarda menos carga a medida que envejece?](ES/08_EnergiaYBaterias/05-PorQueLaBateriaPierdeCapacidadConLosAnos.md)
  - 06 · [¿Cómo convierte el móvil la tensión de su batería en la que necesita cada chip?](ES/08_EnergiaYBaterias/06-ComoConvierteElMovilLaTensionDeSuBateria.md)
  - 07 · [¿Por qué el móvil se queda sin batería de golpe con el frío y la recupera al calentarse?](ES/08_EnergiaYBaterias/07-PorQueLaBateriaSeDesplomaConElFrio.md)
  - 08 · [¿Qué protege a la batería del móvil si el cargador falla o hay un cortocircuito?](ES/08_EnergiaYBaterias/08-QueProtegeLaBateriaSiFallaElCargador.md)
- [EN · `08_PowerAndBatteries`](EN/08_PowerAndBatteries/)
  - 01 · [How does your phone know what percentage of battery it has left?](EN/08_PowerAndBatteries/01-HowYourPhoneKnowsItsBatteryPercentage.md)
  - 02 · [Why does a phone's fast charging slow down as it nears 100%?](EN/08_PowerAndBatteries/02-WhyFastChargingSlowsDownNearFull.md)
  - 03 · [How do a USB-C charger and a phone agree on what voltage to use?](EN/08_PowerAndBatteries/03-HowAChargerAndPhoneAgreeOnVoltage.md)
  - 04 · [How does a wireless charger power a phone without any electrical contact?](EN/08_PowerAndBatteries/04-HowAWirelessChargerPowersAPhone.md)
  - 05 · [Why does a phone battery hold less charge as it ages?](EN/08_PowerAndBatteries/05-WhyABatteryHoldsLessChargeAsItAges.md)
  - 06 · [How does a phone turn its battery voltage into the voltage each chip needs?](EN/08_PowerAndBatteries/06-HowAPhoneConvertsItsBatteryVoltage.md)
  - 07 · [Why does a phone battery suddenly run out in the cold and come back when it warms up?](EN/08_PowerAndBatteries/07-WhyPhoneBatteriesCollapseInTheCold.md)
  - 08 · [What protects a phone battery if the charger fails or there is a short circuit?](EN/08_PowerAndBatteries/08-WhatProtectsABatteryIfTheChargerFails.md)

### 09 · IoT y Smart Home / IoT and Smart Home

- [ES · `09_IOT`](ES/09_IOT/)
  - 01 · [¿Por qué una bombilla inteligente pasa por un servidor lejano para encenderse desde la misma habitación?](ES/09_IOT/01-PorQueLaBombillaInteligentePasaPorLaNube.md)
  - 02 · [¿Cómo llega un mensaje de aparato en aparato en una red Thread de casa, y qué pasa si desenchufas uno?](ES/09_IOT/02-ComoSaltanLosMensajesEnUnaRedThread.md)
  - 03 · [¿Cómo se une un aparato Matter a tu casa con solo escanear su código QR?](ES/09_IOT/03-ComoSeUneUnAparatoMatterATuCasa.md)
  - 04 · [¿Cómo aguanta años con una pila de botón un sensor de casa que sigue conectado a la red?](ES/09_IOT/04-ComoDuraTantoLaPilaDeUnSensorDeCasa.md)
  - 05 · [¿Cómo actualiza su firmware un aparato de casa inteligente sin quedarse inservible si algo falla a mitad?](ES/09_IOT/05-ComoSeActualizaUnAparatoDeCasaSinQuedarseInservible.md)
- [EN · `09_IOT`](EN/09_IOT/)
  - 01 · [Why does a smart bulb go through a distant server to turn on from the same room?](EN/09_IOT/01-WhySmartBulbsGoThroughTheCloud.md)
  - 02 · [How does a message hop from device to device in a home Thread network, and what happens if you unplug one?](EN/09_IOT/02-HowMessagesHopThroughAThreadMesh.md)
  - 03 · [How does a Matter device join your home just by scanning its QR code?](EN/09_IOT/03-HowAMatterDeviceJoinsYourHome.md)
  - 04 · [How does a smart home sensor last for years on a coin cell while staying connected to the network?](EN/09_IOT/04-HowSmartHomeSensorsLastYearsOnABattery.md)
  - 05 · [How does a smart home device update its firmware without ending up useless if something fails halfway?](EN/09_IOT/05-HowASmartHomeDeviceUpdatesWithoutBricking.md)

### 10 · Seguridad y Criptografía / Security and Cryptography

- [ES · `10_SeguridadYCriptografia`](ES/10_SeguridadYCriptografia/)
  - 01 · [¿Cómo acuerdan dos aparatos una clave secreta hablando por un canal que cualquiera puede escuchar?](ES/10_SeguridadYCriptografia/01-ComoAcuerdanDosAparatosUnaClaveSecreta.md)
  - 02 · [¿Cómo sabe el móvil que la web a la que se conecta es de verdad quien dice ser?](ES/10_SeguridadYCriptografia/02-ComoSabeElMovilQueUnaWebEsAutentica.md)
  - 03 · [¿Cómo genera la app de autenticación un código válido sin conectarse a internet?](ES/10_SeguridadYCriptografia/03-ComoGeneraLaAppDeAutenticacionSusCodigos.md)
  - 04 · [¿Cómo inicia sesión una passkey sin que la web guarde ningún secreto?](ES/10_SeguridadYCriptografia/04-ComoIniciaSesionUnaPasskeySinContrasena.md)
- [EN · `10_SecurityAndCryptography`](EN/10_SecurityAndCryptography/)
  - 01 · [How do two devices agree on a secret key over a channel anyone can listen to?](EN/10_SecurityAndCryptography/01-HowTwoDevicesAgreeOnASecretKey.md)
  - 02 · [How does your phone know a website is really who it claims to be?](EN/10_SecurityAndCryptography/02-HowYourPhoneKnowsAWebsiteIsGenuine.md)
  - 03 · [How does an authenticator app produce a valid code without connecting to the internet?](EN/10_SecurityAndCryptography/03-HowAuthenticatorAppsGenerateCodes.md)
  - 04 · [How does a passkey sign you in without the website storing any secret?](EN/10_SecurityAndCryptography/04-HowPasskeysSignYouInWithoutAPassword.md)

### 11 · Privacidad y Huella / Privacy and Footprint

- [ES · `11_PrivacidadYHuella`](ES/11_PrivacidadYHuella/)
  - 01 · [¿Por qué el móvil usa una dirección MAC distinta en cada red WiFi?](ES/11_PrivacidadYHuella/01-PorQueElMovilCambiaSuDireccionMAC.md)
  - 02 · [¿Qué puede ver tu operador de internet de lo que haces aunque la web use HTTPS?](ES/11_PrivacidadYHuella/02-QueVeTuOperadorAunqueUsesHTTPS.md)
  - 03 · [¿Qué cuenta una foto del móvil, además de lo que se ve en ella?](ES/11_PrivacidadYHuella/03-QueCuentaUnaFotoAdemasDeLaImagen.md)
  - 04 · [¿Cómo puede una web reconocer tu navegador sin usar cookies?](ES/11_PrivacidadYHuella/04-ComoTeReconoceUnaWebSinCookies.md)
  - 05 · [¿Cómo encuentran los móviles de desconocidos tu objeto perdido sin que nadie más sepa dónde está?](ES/11_PrivacidadYHuella/05-ComoSeEncuentraUnObjetoPerdidoSinRevelarDondeEsta.md)
- [EN · `11_PrivacyAndFootprint`](EN/11_PrivacyAndFootprint/)
  - 01 · [Why does your phone use a different MAC address on each WiFi network?](EN/11_PrivacyAndFootprint/01-WhyPhonesRandomizeTheirMACAddress.md)
  - 02 · [What can your internet provider see of what you do, even when the site uses HTTPS?](EN/11_PrivacyAndFootprint/02-WhatYourISPSeesDespiteHTTPS.md)
  - 03 · [What does a phone photo tell about you, beyond what it shows?](EN/11_PrivacyAndFootprint/03-WhatAPhotoRevealsBeyondTheImage.md)
  - 04 · [How can a website recognize your browser without using cookies?](EN/11_PrivacyAndFootprint/04-HowWebsitesRecognizeYouWithoutCookies.md)
  - 05 · [How do strangers' phones find your lost item without anyone else learning where it is?](EN/11_PrivacyAndFootprint/05-HowFindingNetworksLocateLostItemsPrivately.md)

### 99 · Referencia / Reference

- [ES · `99_Referencia`](ES/99_Referencia/) — _(sin artículos todavía)_
- [EN · `99_Reference`](EN/99_Reference/) — _(no articles yet)_

---

## Cómo usar este índice / How to use this index

- Si es la primera vez que visitas el proyecto, empieza por el [README](../README.md) y luego sigue la [hoja de ruta](RoadMap.md).
- Si ya conoces el tema, ve directamente a la sección correspondiente y lee los artículos en orden.
- Si quieres proponer o escribir un artículo, revisa la [guía de estilo](../guides/StyleGuide.md) y la [convención de nombres](../guides/NamingConvention.md).

- If this is your first visit, start with the [README](../README.md) and then follow the [roadmap](RoadMap.md).
- If you already know the topic, jump straight into the relevant section and read the articles in order.
- If you want to propose or write an article, review the [style guide](../guides/StyleGuide.md) and the [naming convention](../guides/NamingConvention.md).

---

## English

This index mirrors the repository structure in Spanish and English. Each section is split into two language folders, so both versions of every article grow in parallel and keep the same order number.

Publication status follows the roadmap, which records what has been published and what is in progress, aligned across both versions.

- [Main README](../README.md)
- [Roadmap](RoadMap.md)
- [Style guide](../guides/StyleGuide.md)
- [Contribution guide](../guides/ContributionGuide.md)
- [Article template](../templates/ArticleTemplate.md)

[Volver al español · Back to Spanish](#índice-general--master-index)
