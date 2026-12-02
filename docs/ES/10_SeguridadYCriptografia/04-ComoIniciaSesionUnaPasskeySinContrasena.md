---
title: "¿Cómo inicia sesión una passkey sin que la web guarde ningún secreto?"
section: "10_SeguridadYCriptografia"
language: "es"
status: "published"
order: 4
depth: "intermediate"
summary: "Al crear una passkey, tu aparato genera un par de claves solo para esa web y le entrega la pública. Para entrar, la web envía un desafío aleatorio y el aparato lo firma con la privada, después de que lo desbloquees con la huella, la cara o el PIN. La firma incluye el nombre del sitio, así que no sirve en una web falsa, y la web solo guarda claves públicas, que no valen para entrar."
prerequisites:
  - "Qué es una firma digital con clave pública y clave privada (artículo 10/02)"
  - "Qué es una función hash, a nivel general"
translation: "../../EN/10_SecurityAndCryptography/04-HowPasskeysSignYouInWithoutAPassword.md"
---

# ¿Cómo inicia sesión una passkey sin que la web guarde ningún secreto?

## Pregunta y encuadre

Entras en una web, eliges «iniciar sesión con passkey», pones el dedo en el sensor y ya estás dentro. No has escrito nada. La web no te ha pedido una contraseña ni un código. Este artículo explica qué ha pasado: qué guarda tu aparato, qué guarda la web, qué viaja entre los dos y por qué ese intercambio no sirve de nada a una web falsa ni a quien robe la base de datos del servidor.

Cubre el mecanismo de Web Authentication (WebAuthn), la norma del W3C que usan los navegadores, y lo imprescindible de CTAP, el protocolo de la FIDO Alliance para hablar con un autenticador externo. Explica el alta, el inicio de sesión, cómo queda ligada cada credencial a un sitio y cómo se sincronizan las passkeys entre aparatos. No cubre la configuración de ninguna web, app o gestor de contraseñas. Tampoco describe ataques contra servicios concretos.

La profundidad es intermedia. Hace falta la idea de firma digital: una clave privada firma y la pública correspondiente comprueba. El [artículo sobre certificados](02-ComoSabeElMovilQueUnaWebEsAutentica.md) la explica. El [artículo sobre las apps de autenticación](03-ComoGeneraLaAppDeAutenticacionSusCodigos.md) sirve para comparar, pero no es necesario.

## Respuesta corta

Tu aparato guarda una clave privada que solo sirve para una web y nunca sale de tu control; la web guarda la clave pública y, en cada inicio de sesión, te pide firmar un desafío nuevo que incluye su propio nombre, de modo que la firma no vale en ningún otro sitio ni en ningún otro momento.

### Resumen de 60 segundos

Una passkey es un par de claves criptográficas. Se crea en tu móvil, tu ordenador o una llave de seguridad cuando te das de alta en una web. La clave privada se queda en el aparato. La clave pública se envía a la web, que la guarda junto a tu cuenta.

Para entrar, la web genera un número aleatorio, el desafío, y te lo manda. El navegador le añade el origen exacto de la página, por ejemplo `https://example.com`. El aparato te pide la huella, la cara o el PIN. Esa comprobación es local: la web no recibe tu huella. Si la superas, el aparato firma el desafío junto con un resumen del nombre del sitio.

La web comprueba la firma con la clave pública que guardaba. También comprueba que el desafío es el que envió y que el nombre es el suyo. Si todo cuadra, estás dentro.

Una web falsa con otro dominio no consigue nada. El navegador no le ofrece la passkey de la web real. Aunque consiguiera una firma, llevaría su nombre falso dentro y la web real la rechazaría. Y si alguien roba la base de datos del servidor, solo se lleva claves públicas.

## Modelo mental

Imagina un sello de lacre con tu emblema. Al darte de alta, le dejas a la web un molde que solo sirve para reconocer la marca de tu sello. Cada vez que quieres entrar, la web te da un papel con un número que no ha usado nunca. Tú lo sellas y lo devuelves. La web compara la marca con su molde. Un papel sellado ayer no le sirve a nadie, porque el número de hoy es otro.

La analogía se rompe en tres puntos. Primero, con un molde de verdad se podría fabricar una copia del sello. Con una clave pública no: calcular la privada a partir de ella es inviable con los algoritmos actuales. Por eso la web puede guardar el «molde» sin protegerlo como un secreto. Segundo, un sello real marca cualquier papel que le acerques. Aquí, el papel lleva impreso el nombre del sitio y lo escribe tu navegador, no la web. Si el nombre no coincide, el aparato ni siquiera saca el sello. Tercero, no tienes un sello, sino uno distinto para cada web. Así, dos webs no pueden saber que sus usuarios son la misma persona comparando sellos.

## Mecanismo técnico

### 1. Qué ocurre en el sistema

Intervienen tres piezas. La **parte confiante** es la web y su servidor. El **cliente** es el navegador o el sistema operativo. El **autenticador** es lo que guarda las claves: el chip seguro del móvil, un gestor de contraseñas o una llave USB o NFC.

**Alta (una vez por web y aparato).**

1. El servidor genera un desafío aleatorio y llama, a través de la página, a `navigator.credentials.create()`. Indica el identificador del sitio (RP ID), los datos de la cuenta y los algoritmos que acepta.
2. El navegador comprueba que el RP ID es válido para el origen de la página. Construye `clientDataJSON` con el tipo `webauthn.create`, el desafío y el origen.
3. El autenticador te pide la huella, la cara o el PIN. Genera un par de claves nuevo, solo para ese RP ID, y guarda la privada.
4. Devuelve un identificador de credencial y la clave pública, dentro de una estructura llamada *authenticator data*.
5. El servidor comprueba el desafío y el origen. Guarda en tu cuenta el identificador, la clave pública y el contador de firmas (WebAuthn nivel 3, apartado 7.1).

**Cada inicio de sesión.**

1. El servidor genera otro desafío y llama a `navigator.credentials.get()`.
2. El navegador calcula el RP ID permitido y construye `clientDataJSON` con el tipo `webauthn.get`, el desafío y el origen.
3. El autenticador busca credenciales de ese RP ID. Descarta las de cualquier otro sitio (apartado 6.3.3).
4. Te pide la huella, la cara o el PIN y firma.
5. El servidor verifica la respuesta paso a paso (apartado 7.2) y, si todo es correcto, abre la sesión.

### 2. Qué hace cada componente

**El identificador del sitio (RP ID).** Es un nombre de dominio. Por defecto, el del origen de la página. La web puede elegir uno más corto, pero solo si es un sufijo registrable de su dominio. Para `https://login.example.com:1337` valen `login.example.com` y `example.com`, pero no `com` ni `m.login.example.com` (apartado 4). El origen tiene que usar HTTPS, salvo en `localhost`. Quien hace esta comprobación es el navegador, no la página. Una web en `examp1e.com` no puede pedir credenciales de `example.com`.

**El par de claves.** Lo genera el autenticador en el alta, uno por cada web y cuenta. La web elige entre los algoritmos que acepta, con identificadores del registro COSE de IANA. Si no indica ninguno, se usan ES256 (`-7`, ECDSA sobre la curva P-256 con SHA-256) y RS256 (`-257`, RSA con SHA-256) (apartado 5.1.3). En una passkey ligada a un aparato, la clave privada no sale nunca de él. En una sincronizada, sale cifrada hacia tus otros aparatos, como se describe más abajo.

**El identificador de credencial.** Es una cadena opaca de hasta 1023 bytes (apartado 4). Sirve para que el servidor encuentre la clave pública correcta. No va firmado. Si alguien lo altera, el servidor busca una clave que no corresponde y la firma falla (apartado 13.1).

**`clientDataJSON`.** Lo construye el navegador. Contiene el tipo de operación, el desafío y el origen real de la página, además de dos campos para páginas incrustadas, `crossOrigin` y `topOrigin` (apartado 5.1.3). Como lo rellena el navegador, una web falsa no puede escribir en él el origen de la web real.

**El *authenticator data*.** Lo construye el autenticador (apartado 6.1):

- `rpIdHash`: 32 bytes, el SHA-256 del RP ID.
- `flags`: 1 byte de indicadores. Bit 0, **UP**: el usuario estaba presente. Bit 2, **UV**: el usuario se verificó con huella, cara o PIN. Bit 3, **BE**: la credencial puede copiarse a otros aparatos. Bit 4, **BS**: la credencial está copiada ahora mismo. Bit 6, **AT**: hay datos de credencial nueva. Bit 7, **ED**: hay extensiones.
- `signCount`: 4 bytes, un contador de firmas.
- En el alta, además, los datos de la credencial: un identificador del modelo de autenticador (AAGUID, 16 bytes), la longitud del identificador de credencial (2 bytes), el propio identificador y la clave pública (apartado 6.5.1).

Sin datos de credencial ni extensiones, mide siempre 37 bytes.

**La firma.** En el inicio de sesión, el autenticador firma la concatenación de `authenticatorData` y el SHA-256 de `clientDataJSON` (apartado 6.3.3). La firma cubre a la vez el nombre del sitio (dentro de `rpIdHash`), el desafío y el origen (dentro de `clientDataJSON`) y los indicadores. Cambiar un solo bit de cualquiera de ellos invalida la firma.

**El servidor que verifica.** Comprueba, en este orden aproximado, que el tipo es `webauthn.get`, que el desafío coincide con el que envió y que el origen es el esperado. Después comprueba que `rpIdHash` es el SHA-256 de su RP ID, que UP está activo y, si lo exige, que también lo está UV. Por último, verifica la firma con la clave pública guardada y revisa el contador (apartado 7.2). La norma pide validar el origen aunque el autenticador ya filtre por sitio. Es una segunda barrera por si un autenticador defectuoso no aplicara bien ese filtro (apartado 13.4.9).

**La verificación local.** La huella, la cara o el PIN solo desbloquean la clave privada dentro del aparato. Al servidor solo le llega el bit UV dentro de los datos firmados. Los datos biométricos no se revelan a la web (apartado 14.3). NIST exige que en un autenticador criptográfico multifactor cada uso pida y verifique ese factor local (SP 800-63B-4, apartado 3.1.7.1).

### 3. Parámetros que importan

- **Longitud del desafío.** Al menos 16 bytes, generados en el servidor con entropía suficiente para que adivinarlos sea inviable (apartado 13.4.3). Con 16 bytes hay 2¹²⁸ valores posibles.
- **Tiempo de espera.** La norma recomienda entre 300 000 y 600 000 ms, con 300 000 ms (5 minutos) por defecto (apartado 15.1). El navegador puede recortar el valor que pida la web (apartado 5.1.3).
- **Tamaño del *authenticator data*.** 37 bytes en un inicio de sesión sin extensiones: 32 + 1 + 4 (apartado 6.1).
- **Identificador de credencial.** Hasta 1023 bytes (apartado 4).
- **Contador de firmas.** 32 bits sin signo. Si el servidor guardaba un valor distinto de cero y llega uno igual o menor, puede haber un clon del autenticador. La norma lo trata como una señal, no como una prueba. Un autenticador sin contador envía siempre 0 (apartado 6.1.1).
- **Nivel de garantía.** NIST considera resistentes al phishing los autenticadores criptográficos que ligan su respuesta al nombre del verificador, y pone WebAuthn como ejemplo (SP 800-63B-4, apartado 3.2.5). Las claves que se pueden copiar a otros aparatos llegan como máximo al nivel AAL2. El nivel AAL3 exige claves que no se puedan exportar (apartado 3.2.13).

### 4. Diagrama o flujo

Ejemplo de inicio de sesión en `https://example.com` con RP ID `example.com`. Los 8 primeros bytes de cada SHA-256 están calculados para este artículo. El byte de indicadores corresponde a una passkey sincronizada desbloqueada con huella.

```text
ALTA (una vez)
Autenticador: genera (privada, pública) solo para "example.com"
              guarda la privada
Servidor:     guarda en tu cuenta (id de credencial, pública, contador)

INICIO DE SESIÓN
Servidor ---- desafío aleatorio (>= 16 bytes) ----> Página en https://example.com
                                                     |
Navegador:  RP ID = "example.com"  (¿sufijo válido del origen? sí)
            clientDataJSON = { type: "webauthn.get",
                               challenge: <desafío>,
                               origin: "https://example.com" }
                                                     |
Autenticador:  ¿tengo credenciales de "example.com"? sí
               pide huella -> verificación local correcta
               authenticatorData (37 bytes):
                 rpIdHash  = SHA-256("example.com") = a3 79 a6 f6 ee af b9 a5 ...
                 flags     = 0x1D  (UP=1, UV=1, BE=1, BS=1)
                 signCount = 00 00 00 00
               firma = Firmar(privada, authenticatorData || SHA-256(clientDataJSON))
                                                     |
Servidor <--- id de credencial, authenticatorData, clientDataJSON, firma
   1. type == "webauthn.get"                ¿sí?
   2. challenge == el que envié             ¿sí?
   3. origin == "https://example.com"       ¿sí?
   4. rpIdHash == SHA-256("example.com")    ¿sí?
   5. UP (y UV si lo exijo)                 ¿sí?
   6. firma válida con la pública guardada  ¿sí?   -> sesión abierta

MISMO INTENTO DESDE UNA WEB FALSA EN https://examp1e.com
Navegador:    RP ID permitido = "examp1e.com"; "example.com" no es sufijo -> rechazado
Autenticador: SHA-256("examp1e.com") = 4f 3c c0 09 d5 c7 c0 0b ... -> ninguna credencial
Resultado:    no hay firma que reenviar a la web real
```

## Límites, excepciones y casos reales

**Las passkeys sincronizadas cambian dónde está el riesgo.** Una passkey puede quedarse en un solo aparato, por ejemplo una llave de seguridad. También puede copiarse a todos tus aparatos a través de un servicio en la nube. La FIDO Alliance llama a las primeras *device-bound* y a las segundas *synced*. El indicador BE dice si una credencial puede sincronizarse y BS si lo está (WebAuthn, apartado 4). NIST exige que las claves guardadas en el servicio de sincronización estén siempre cifradas. El acceso a ellas debe protegerse con autenticación multifactor equivalente a AAL2 (SP 800-63B-4, apéndice B). Apple afirma que el llavero de iCloud cifra de extremo a extremo con claves que la empresa no conoce. Con la sincronización, la seguridad de todas tus passkeys pasa a depender también de la cuenta del proveedor.

**El contador pierde valor al sincronizar.** Mantener un contador coherente entre varias copias de la misma clave es difícil. La norma permite enviar siempre 0, y entonces el servidor no puede detectar clones por esa vía (apartado 6.1.1).

**Usar el móvil para entrar en otro ordenador.** Si la passkey está en tu móvil y quieres entrar desde un ordenador, CTAP define el transporte híbrido (CTAP 2.2, apartado 11.5). El ordenador muestra un QR que contiene una clave pública P-256 comprimida de 33 bytes y un secreto aleatorio de 16 bytes. El móvil lo escanea y emite un anuncio Bluetooth Low Energy. Ese anuncio demuestra que el móvil está físicamente cerca. Los mensajes viajan luego por un servicio de túnel en internet, sobre WebSocket, cifrados con AES-256-GCM tras un saludo del protocolo Noise. El túnel solo retransmite datos cifrados. La exigencia de proximidad impide que alguien a distancia te haga escanear su QR y use tu passkey en su ordenador.

**El navegador y el aparato son la base de la confianza.** La protección contra el phishing depende de que el navegador escriba el origen real y aplique la regla del RP ID. Si el aparato está comprometido por software malicioso con control del navegador, esa garantía desaparece. La passkey tampoco protege lo que pasa después de entrar. La sesión suele mantenerse con una cookie, y quien la robe no necesita la passkey.

**La recuperación de la cuenta puede ser el eslabón débil.** Si pierdes el único aparato con una passkey no sincronizada, la clave privada se pierde con él. La web tendrá que ofrecerte otra forma de recuperar la cuenta. Si esa vía es un correo o un SMS, la cuenta es tan segura como esa vía, no como la passkey.

**No todas las webs piden verificación.** UP solo indica que alguien tocó el aparato. UV indica que se comprobó huella, cara o PIN. La web decide si exige UV. Si no lo exige, la passkey actúa como un solo factor: algo que tienes (apartado 7.2). NIST trata la autenticación como de un solo factor cuando el indicador muestra que no se usó el factor local (SP 800-63B-4, apartado 3.1.7.2).

## Consecuencias prácticas

Para quien la usa, lo importante es que no hay nada que teclear y, por tanto, nada que una página falsa pueda pedirte. Con una contraseña o un código, la defensa depende de que mires bien la dirección. Con una passkey, la comprobación la hace el navegador. Conviene, eso sí, saber dónde vive cada passkey. Si está sincronizada, protege bien la cuenta del proveedor. Si está en un solo aparato, ten registrada una segunda passkey o una vía de recuperación sólida.

Para quien diseña un servicio, el cambio es de fondo. La base de datos deja de contener secretos reutilizables: una filtración de claves públicas no permite entrar ni probar contraseñas en otros sitios. Las piezas críticas pasan a ser cuatro. Generar desafíos aleatorios de al menos 16 bytes y de un solo uso. Comprobar el origen y el `rpIdHash`. Decidir si se exige UV. Y diseñar una recuperación de cuenta que no anule todo lo anterior.

## Preguntas frecuentes

### ¿La web recibe mi huella o mi cara?

No. La huella, la cara o el PIN se comprueban dentro del aparato y solo desbloquean la clave privada. La web recibe un bit, UV, que dice que la verificación se hizo, y ese bit va dentro de los datos firmados (apartado 14.3).

### ¿Es lo mismo que un código de una app de autenticación?

No. Con TOTP, el servidor y el móvil guardan el mismo secreto, y el código vale en cualquier sitio que lo reciba durante unos segundos. Con una passkey, el servidor solo guarda la clave pública y la firma lleva dentro el nombre del sitio. Por eso NIST considera resistente al phishing a la passkey y no al código tecleado.

### ¿Qué pasa si roban la base de datos de la web?

El atacante obtiene identificadores de credencial y claves públicas. Con ellos no puede generar firmas, así que no puede entrar en tu cuenta. Tampoco puede reutilizarlos en otras webs, porque cada passkey es distinta para cada sitio.

### ¿Pueden dos webs saber que uso el mismo móvil?

No a partir de las passkeys. Cada credencial está ligada a un único RP ID. Los identificadores y las claves públicas de webs distintas no se pueden relacionar como pertenecientes a la misma persona (apartado 14.2).

### ¿Qué significa «passkey» en las normas?

La FIDO Alliance la define como una credencial basada en sus estándares, que desbloqueas igual que el aparato. En WebAuthn, el concepto técnico más cercano es la credencial descubrible: la que se puede usar sin que la web indique antes qué credencial quiere. Eso permite iniciar sesión sin escribir siquiera el nombre de usuario (apartado 4).

## Fuentes

- [W3C — Web Authentication: An API for accessing Public Key Credentials, Level 3 (Recomendación del W3C, 25 de agosto de 2026)](https://www.w3.org/TR/webauthn-3/). Terminología, RP ID y credenciales descubribles (apartado 4), `clientDataJSON` y algoritmos por defecto (5.1.3), *authenticator data* e indicadores (6.1), contador de firmas (6.1.1), operación de firma (6.3.3), datos de credencial (6.5.1), alta (7.1), verificación del inicio de sesión (7.2), identificador no firmado (13.1), desafíos (13.4.3), validación del origen (13.4.9), privacidad entre sitios y datos biométricos (14.2 y 14.3) y tiempos de espera (15.1). [Anuncio de la Recomendación](https://www.w3.org/news/2026/web-authentication-an-api-for-accessing-public-key-credentials-level-3-is-now-a-w3c-recommendation/).
- [FIDO Alliance — Client to Authenticator Protocol (CTAP) 2.2 (Proposed Standard, 14 de julio de 2025)](https://fidoalliance.org/specs/fido-v2.2-ps-20250714/fido-client-to-authenticator-protocol-v2.2-ps-20250714.html). Transporte híbrido: contenido del QR, anuncio BLE de proximidad, túnel WebSocket y cifrado tras el saludo Noise (apartado 11.5).
- [FIDO Alliance — Passkeys](https://fidoalliance.org/passkeys/). Definición de passkey y diferencia entre passkeys sincronizadas y ligadas a un aparato.
- [NIST SP 800-63B-4 — Digital Identity Guidelines: Authentication and Authenticator Management (julio de 2025)](https://pages.nist.gov/800-63-4/sp800-63b/authenticators). Autenticadores criptográficos multifactor (apartados 3.1.7.1 y 3.1.7.2), resistencia al phishing y ligadura al nombre del verificador (3.2.5) y exportabilidad de claves (3.2.13). [Apéndice B, autenticadores sincronizables](https://pages.nist.gov/800-63-4/sp800-63b/syncable/).
- [Apple — Acerca de la seguridad de las passkeys (soporte técnico de Apple)](https://support.apple.com/en-gb/102195). Cifrado de extremo a extremo del llavero de iCloud y ausencia de secreto compartido con el servidor.
