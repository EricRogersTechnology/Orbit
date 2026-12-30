# Orbit — Política de privacidad

[English](https://ericrogerstechnology.com/Orbit/PRIVACY.html)

**Última actualización: 28 de diciembre de 2026**

Orbit (en la App Store aparece como **Orbit Dashboard**) es una app independiente de
panel personal. Esta política explica qué hace y qué no hace la app con tu información.
La versión corta: **Orbit no tiene cuenta, ni anuncios, ni analíticas. El desarrollador
no opera servidores y nunca recibe tus datos.**

Orbit accede a mucha de tu información personal: calendario, recordatorios, salud,
correo, contactos, fotos, ubicación. Se usa en tus dispositivos, para tu panel, y una
parte se guarda en tu propio iCloud privado, como se explica más abajo. Nada se envía al
desarrollador.

---

## Qué recopilamos

**El desarrollador no recopila nada.** Orbit no tiene cuentas de usuario, ni inicio de
sesión, ni publicidad, ni analíticas o SDK de seguimiento de terceros, ni un servidor
operado por el desarrollador. No hay ningún servidor del desarrollador en todo esto.

## Dónde viven tus datos

Lo que creas o importas en Orbit (capturas, notas, tareas, proyectos, entradas de diario,
personas, enlaces y documentos guardados, ajustes y el diseño del panel) se guarda:

- **En tu dispositivo**, y
- **En tu propio iCloud privado** (base de datos privada de Apple CloudKit y
  almacenamiento de clave-valor de iCloud), para que se sincronice entre tu iPhone,
  iPad, Mac, Apple TV y Apple Watch.

**El Historial de salud es distinto: se queda solo en tu dispositivo** y no se sincroniza.
Consulta "Historial de salud" más abajo.

La sincronización con iCloud usa **tu** cuenta de Apple y la infraestructura de Apple.
Se rige por la [Política de Privacidad de Apple](https://www.apple.com/legal/privacy/).
El desarrollador no tiene acceso a tus datos de iCloud.

## Información que Orbit lee de tu dispositivo

Cada una de estas es **opcional**: Orbit pregunta primero y funciona sin ninguna de
ellas:

- **Calendario y Recordatorios** — se leen, y se escriben cuando añades o completas algo.
  Provienen de las propias bases de datos de Calendario y Recordatorios de Apple en tu
  dispositivo.
- **Apple Salud** — actividad, sueño, entrenamientos y otras métricas, leídas de Apple Salud
  para mostrar tu página de Salud, los widgets y la app del reloj. Algunas básicas (pasos,
  energía activa, ejercicio, tiempo de pie, sueño y pulso en reposo) aparecen en cuanto das
  acceso; las demás están desactivadas hasta que las enciendes. Orbit no escribe en Apple
  Salud.
- **Historial de salud** — un organizador de medicamentos, análisis, síntomas, afecciones,
  vacunas, citas y documentos. Contiene lo que escribes o escaneas y, en el iPhone y el
  iPad, lo que decides traer con **Importar desde Apple Salud** (análisis, medicamentos,
  vacunas, afecciones y alergias de tus proveedores). Orbit los lee solo cuando tocas
  Importar. El Historial de salud se guarda **solo en tu dispositivo**; Orbit no lo pone en
  iCloud. Las versiones anteriores de Orbit lo sincronizaban mediante tu propio iCloud
  privado. Esa copia sigue ahí hasta que la quites en **Ajustes → Datos de salud → Quitar el
  Historial de salud de iCloud**. Si eliges **Compartir historial médico**, Orbit crea una copia
  cifrada para la persona que elijas, con un código aparte para abrirla.
- **Contactos** — si conectas Contactos, tú eliges qué contactos **copia** Orbit en su
  sección Personas: solo los que elijas, o todos. Cada copia guarda el nombre, teléfono,
  correo, empresa, cumpleaños y otras fechas del contacto, para mostrar cumpleaños y avisos
  para retomar contacto y guardar tus propias notas sobre cada persona. Si una versión
  anterior de Orbit ya copió a todos, eso continúa hasta que lo cambies en **Ajustes →
  Contactos**. Las copias se guardan en tu dispositivo, se sincronizan mediante tu propio
  iCloud privado y se actualizan cuando cambia tu agenda. Puedes eliminar personas de Orbit cuando quieras.
- **Fotos** — se muestran en Fotos y en tu Cronología. Tu fototeca cambia solo cuando lo
  pides, por ejemplo para guardar, marcar como favorita o eliminar una foto.
- **Cámara** — solo cuando eliges escanear o fotografiar algo.
- **Ubicación** — solo "Mientras se usa la app", para el tiempo. Ver más abajo.
- **Micrófono y reconocimiento de voz** — solo mientras dictas o grabas. Ver más abajo.

Orbit **nunca usa tu información de salud con fines publicitarios o de marketing, y nunca la
vende**. Nada de esta lista se envía al desarrollador.

## Ubicación (solo para el tiempo)

Si usas el Tiempo, Orbit solicita acceso a la ubicación **"Mientras se usa la app"** para
mostrar las condiciones locales. Se envían una latitud y una longitud al proveedor
meteorológico, **Open-Meteo** (`open-meteo.com`), para obtener un pronóstico. En el iPhone,
el iPad y el Mac se redondean antes a 1 km aproximadamente; la app del Apple Watch envía la
ubicación que indica el reloj. No se envía con ellas nada que te identifique, y nunca se
usan para publicidad ni seguimiento. El servicio de Mapas de Apple convierte la ubicación en
el nombre de un lugar.

Orbit guarda la **última ubicación redondeada en tu dispositivo**, para poder comprobar las
alertas del tiempo cuando la app no está abierta. No se sincroniza, y cada pronóstico nuevo
la reemplaza. Si nunca usas el Tiempo, la app no solicita tu ubicación.

## Dictado e inteligencia en el dispositivo

La Captura puede interpretar lo que escribes o dictas y convertirlo en una tarea, nota,
idea, cita o persona. Esa interpretación ocurre **en tu dispositivo** con los modelos en
el dispositivo de Apple.

**El dictado (voz a texto) es distinto y conviene aclararlo.** Orbit usa el framework
Speech de Apple para convertir dictados y grabaciones en texto. Orbit pide que se haga en tu
dispositivo siempre que el dispositivo y el idioma lo permitan. Cuando no es posible, Apple
podría realizar el reconocimiento en sus servidores. Ese paso es de Apple, regido por la
[Política de Privacidad de Apple](https://www.apple.com/legal/privacy/); el desarrollador
nunca recibe tu audio ni la transcripción. Si prefieres que nada salga del dispositivo,
escribe tus capturas en vez de dictarlas.

## Correo

Si conectas cuentas de correo, Orbit se comunica **directamente desde tu dispositivo con
tu proveedor de correo** mediante IMAP/SMTP. No hay ningún servidor de correo del
desarrollador de por medio.

**Las contraseñas de tu correo se guardan en el Llavero**, no en un archivo de ajustes ni en
ningún lugar que el desarrollador pueda leer. Si usas el Llavero de iCloud, Apple las
sincroniza, cifradas de extremo a extremo, con tus propios dispositivos. Para proveedores
que las requieren (como Gmail), usa una contraseña específica de la app.

Los mensajes pueden incluir imágenes que se cargan desde los servidores del remitente cuando
los abres, como en otras apps de correo. Si tocas Cancelar suscripción, Orbit envía la
solicitud a esa lista de correo.

Las entregas y los detalles de viaje se reconocen leyendo el correo **que ya tienes**, en
tu dispositivo, cotejando dominios de remitentes y números de seguimiento. Orbit **no**
contacta a transportistas, aerolíneas ni sitios de reservas para hacerlo.

## Otros servicios

Cada uno se usa solo cuando usas la función correspondiente, y se comunica directamente desde
tu dispositivo:

- **Noticias / RSS** — las fuentes que añadas, y sus artículos e imágenes. Cuando buscas
  fuentes, las palabras de tu búsqueda se envían a **Feedly** (`feedly.com`). No se usa
  ninguna cuenta de Feedly.
- **Finanzas** — precios, precios pasados, búsqueda de símbolos y titulares sobre un símbolo de
  Yahoo Finance (`query1.finance.yahoo.com`), que ve los símbolos que consultas. Los titulares
  económicos vienen de CNBC y MarketWatch. La deuda nacional viene del Tesoro de EE. UU.
  (`api.fiscaldata.treasury.gov`), que ve las fechas que consultas. Lo que escribes en la Cartera (acciones y precios
  pagados) se guarda en tus dispositivos y en tu propio iCloud. Esas cantidades nunca se envían a
  ninguno de ellos.
- **Precios de la gasolina** — si escribes un código postal en la sección Auto, Orbit pide a
  **AAA** (`gasprices.aaa.com`) el promedio de tu estado. Solo se envía el estado, nunca el
  código postal.
- **Conocimiento** — cuando guardas un enlace, Orbit descarga esa página de su sitio web. Si
  es de YouTube, descarga los subtítulos del video, y si es de un pódcast, el audio del
  episodio. El texto se guarda en Orbit, y las preguntas sobre él se responden en tu
  dispositivo.
- **Ventas de App Store Connect** — si publicas apps, Orbit lee tus propios informes de
  ventas desde `api.appstoreconnect.apple.com` con una clave de API que **tú** creas y
  pegas. La clave se guarda en tu Llavero. Los nombres e iconos de las apps vienen de la App
  Store de Apple.
- **Mapas** — cuando buscas un lugar, la búsqueda se envía al servicio de Mapas de Apple.

Como cualquier sitio web, estos servicios pueden ver la dirección de red (IP) de tu
dispositivo cuando se conecta. Se aplican sus propias políticas de privacidad. El
desarrollador no recibe nada de ninguno de ellos.

## Day One y Diario de Apple

Puedes enviar una entrada preparada en Orbit a **Day One** o a la app **Diario** de Apple, y
enviar notas a Day One. **No se envía nada hasta que tocas Enviar.** Orbit entrega entonces el
texto que revisaste, y las fotos o imágenes de Orbit que elegiste, a esa app en tu dispositivo:
directamente en el caso de Day One, o mediante la hoja para compartir en el caso de Diario.
Las imágenes para Day One pasan por el portapapeles de tu dispositivo. Tus fotos del
día aparecen en un borrador solo si permites el acceso a Fotos, y solo se envían las que elijas.

Tú eliges qué incluye un borrador y puedes desactivar cualquier línea antes de enviarlo. Puede
incluir tus propias palabras, eventos del calendario, recordatorios terminados, personas,
viajes, notas, proyectos, cuentas regresivas, el tiempo, noticias y tu resumen de Orbit. **La
información de salud, el correo, las ventas de apps, las finanzas, el salario y la jubilación
quedan fuera a menos que los actives.** Si lo haces, un borrador puede mostrar lo que elegiste
de Apple Salud, y los nombres de medicamentos solo si también los activas. Orbit comparte
información de salud de esta forma solo cuando tú lo pides, y nunca con fines publicitarios.

Los títulos y las notas que sugiere Orbit se escriben **en tu dispositivo**. Apple
Intelligence, cuando está disponible, ayuda a elegir el título. El texto
de tu día no se envía al desarrollador ni a ningún servicio de IA.

Tu cartera nunca se añade a un borrador.

Lo que la app de diario hace con una entrada, incluida la sincronización, se rige por la
[política de privacidad de Day One](https://dayoneapp.com/privacy-policy/) o la
[Política de Privacidad de Apple](https://www.apple.com/legal/privacy/). Los borradores se
quedan en tu dispositivo, no se sincronizan y se eliminan al cabo de unos 7 días.

## Conexiones de red que hace la app

En resumen, Orbit se conecta con:

1. **Apple** — iCloud, para sincronizar tus propios datos entre tus propios dispositivos,
   además de Mapas, la App Store y, cuando hace falta, el reconocimiento de voz.
2. **Tu proveedor de correo** — directamente, solo si conectas una cuenta, junto con las
   imágenes y los enlaces para cancelar suscripciones de tus mensajes.
3. **Open-Meteo** — para el tiempo, solo si lo usas.
4. **Yahoo Finance, CNBC, MarketWatch, el Tesoro de EE. UU., AAA, Feedly y App Store Connect** — solo si usas esas funciones.
5. **Las fuentes RSS que hayas añadido y los enlaces que guardes en Conocimiento.**

Los enlaces que tocas se abren en tu navegador o en otra app. No se envía ningún dato al
desarrollador ni a ningún anunciante.

## Face ID

Si activas el Bloqueo de la app, Orbit usa Face ID (o el código de tu dispositivo) para
protegerla. La autenticación la gestiona por completo iOS: **la app nunca recibe tus
datos biométricos**, solo una respuesta de sí o no del sistema.

## Copia de seguridad y exportación

Orbit hace copias automáticas y puede exportar tus datos a un archivo que tú controlas.
Esos archivos se crean en tu dispositivo y van a donde tú decidas ponerlos; el
desarrollador nunca los recibe. Una copia puede incluir tu Historial de salud, fotos y
documentos, y **no está cifrada**, así que guárdala en un lugar seguro. Las contraseñas nunca
se incluyen.

## Compras dentro de la app

Cualquier compra la procesa por completo la **App Store de Apple**; el desarrollador solo
recibe los informes de ventas estándar de Apple y **nunca** ve tus datos de pago.

## Menores

Orbit no está dirigido a menores y no recopila información personal de nadie.

## Cambios en esta política

Si esta política cambia, la versión actualizada se publicará aquí con una nueva fecha de
"Última actualización".

## Contacto

¿Preguntas sobre privacidad? Contacto: **Eric@EricRogersTechnology.com**
