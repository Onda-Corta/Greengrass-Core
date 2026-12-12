# Lo construido

Esta sección registra las demostraciones tal como corren el 12 de diciembre de 2026. Describe código, no diseño, y no decide nada: donde una demostración hace algo que el resto de este documento deja *Propuesto* o **Abierto**, la demostración muestra una manera de hacerlo, no la respuesta. Las demostraciones corren sobre su propia infraestructura —Workers de Cloudflare en subdominios de `ondacorta.net`, y una Mac para la captura del Monitor de difusión—, y nada de eso es la pila del [§ 17](17-stack-and-deployment.md). El [§ 1](01-the-product.md) dice para qué son las demostraciones; esta sección dice cómo encajan.

## 23.1 El marco

El sitio de demostraciones, en [core.ondacorta.net](https://core.ondacorta.net), es el marco de navegación de la UI de administración, funcionando (`Onda-Corta/core-frame`). Es una página estática, sin compilación, sin código de servidor, sin cuentas y sin registros guardados. Sus ajustes —el nombre y el logo del cliente, la dirección de cada herramienta, el modo de color y el idioma— se guardan en el navegador de quien lo visita, y se lee en inglés o en español.

La barra lateral tiene al cliente arriba (logo, nombre, búsqueda), el menú de la cuenta al pie y, entre los dos, catorce módulos en cinco secciones:

| Sección | Módulo | Qué carga |
|---|---|---|
| Estrategia | ADN de marca | Nada todavía |
| | Identidad visual | El sitio de Estrategia de contenido del cliente, en su vista de identidad visual |
| | Voz y tono | El mismo sitio, en su vista de voz y tono |
| | Estrategia de contenido | El mismo sitio, en su vista de estrategia |
| Escucha | Monitor social | El Monitor social |
| | Monitor de difusión | El Monitor de difusión |
| | Monitor de anuncios | El Monitor de difusión, en su pestaña de anuncios, hasta que sea una herramienta propia |
| Creación | Advocates | La pantalla del equipo de Advocates |
| | Constructor | El Constructor |
| Distribución | Prensa | Nada todavía |
| | Redes | Nada todavía |
| Resultados | Panel | Nada todavía |
| | Informe al cliente | Nada todavía |
| | Cobertura | Nada todavía |

Cada módulo carga una herramienta, en un ancla cuando varios módulos comparten una. Un módulo cuya herramienta no tiene dirección aparece en gris, y su página dice que el módulo todavía no está hecho y pide una dirección, así que una herramienta que se construya después se conecta dándole una: en la pantalla, en la dirección de la página (`?<id>=https://…`) o como valor por defecto en el archivo de configuración del marco. En el teléfono, las pestañas de abajo son los primeros cuatro módulos que cargan la página propia de una herramienta y tienen dirección, y **Más** lista el resto; la barra lateral plegada muestra las cinco secciones, cada una con sus módulos en un menú desplegable. **Añadir más módulos**, en el menú de la cuenta, lista las secciones de administración de los wireframes (resumen, personas, campo, recaudación de fondos y las demás), ninguna construida.

La portada del marco es el **panel**, una página del propio marco y no el módulo Panel de la sección Resultados, que no tiene herramienta. Se abre al poner un client pack, desde el nombre del cliente cuando el cliente tiene un solo titular, y en lugar de un módulo que el cliente no tiene. Para el titular activo muestra cinco tarjetas:

| Tarjeta | Qué muestra | De dónde sale |
|---|---|---|
| **Hoy** | El día en una lectura corta: un titular, lo que pasó en cada uno de los temas del titular, aperturas y riesgos, cada punto con los programas de donde salió | La escribe cada mañana el Constructor a partir del lente del Monitor de difusión ([§ 23.5](#235-las-herramientas)) |
| **Te espera** | Las piezas de hoy del Constructor que esperan una decisión, y las de Advocates que esperan al titular cuando su client pack es este | El Constructor y Advocates |
| **Pide algo** | Una sola caja. Al enviarla abre el Constructor con el encargo escrito, sin enviar | El marco, y luego el Constructor |
| **Gasto de hoy** | Lo que costaron hoy los modelos para este titular: los encargos del Constructor, su Hoy y el gasto de Advocates desde su último reinicio, al lado del día completo del Constructor frente a su tope | El libro de registro del Constructor y el de Advocates |
| **Nombre del cliente** | El cliente, con los controles para poner un nombre y un logo a mano | El marco |

El gasto lo ve todo el que abre el panel (Pablo, 12 de diciembre de 2026); quién debería verlo está **Abierto** ([§ 21](21-open-questions.md)). La página lee sus fuentes desde el navegador, y cada una falla por su cuenta con una oración; vuelve a leerlas cada cinco minutos mientras está en pantalla y la pestaña está visible, y con **Actualizar**, al lado de la hora de la última lectura, como pide el [§ 18](18-non-functional-requirements.md) para un panel de campaña. Hoy, las piezas que esperan y el gasto salen del Constructor, así que sin dirección del Constructor las tarjetas lo dicen. Un cliente escrito a mano no tiene titular, y esas tarjetas dicen que Hoy es para los clientes de la lista.

El mapa de la barra lateral es el de la demostración. No sigue ni el catálogo del [§ 6.2](06-modules.md#62-el-catálogo) ni la regla del [§ 5](05-surfaces.md) de que la navegación se arma a partir de los módulos activados, y el [§ 22](22-where-the-sources-disagree.md) registra dónde difiere del catálogo.

Cada página del marco y de las herramientas se dibuja con un solo sistema de diseño: tres archivos (`tokens.css`, `wf.css`, `icons.js`) cuyos originales viven en el corpus de especificaciones. Cada repositorio de demostración guarda una copia idéntica byte por byte, fijada por un archivo de bloqueo que sus comprobaciones verifican, así que un cambio en el sistema llega a una herramienta cuando esa herramienta vuelve a copiar los archivos.

## 23.2 La cabecera del módulo

El marco dibuja la cabecera de cada módulo, encima de la herramienta: el nombre del módulo, sus distintivos, la dirección de la herramienta y tres acciones —cambiar la dirección, recargar, abrir en una pestaña nueva—. Una herramienta dentro del marco no dibuja título propio. Sus propios controles, como las pestañas y el día del Monitor de difusión o el enlace de la identidad visual al manual de marca, van en una sola fila de herramientas sin título, arriba, y los títulos de su contenido siguen siendo contenido. Abierta por su cuenta, fuera del marco, una herramienta dibuja la misma cabecera con su nombre y sus distintivos, sin la dirección ni las acciones del marco. En el teléfono la cabecera conserva el nombre y los distintivos, oculta la dirección y muestra las acciones como íconos.

Los distintivos se fijan por herramienta en la configuración del marco: **Beta** en el Monitor de difusión, y **Demo** en el Monitor social, Advocates y el Constructor. El distintivo **Demo** de Advocates y del Constructor abre la página de control de esa herramienta en una pestaña nueva.

Los tres módulos de Estrategia abren como lista y detalle: las subsecciones del módulo bajan por una columna a la izquierda, y la escogida se abre en un panel a la derecha que se desplaza por su cuenta. Un módulo que todavía no está hecho muestra solo su página vacía, sin cabecera.

## 23.3 El marco y sus herramientas

Cada herramienta es su propio sitio y su propio repositorio, y el marco la muestra en un iframe. Tres cosas las mantienen unidas.

- **El mensaje de contexto.** El marco le envía `core:context` a la herramienta cuando carga, cada vez que cambia uno de sus valores, y en respuesta al `core:ready` de la herramienta. Lleva el modo de color, el tema de marca que se impone, el idioma, y el cliente como `{ id, nombre, logo, estrategia }`: `id` es el id del client pack y `estrategia` la dirección de su sitio, los dos vacíos para un nombre escrito a mano. Toda herramienta sigue el modo de color; los sitios de los clientes y el Monitor social se quedan en español sea cual sea el idioma. Lo que cada herramienta hace con el cliente está en el [§ 23.5](#235-las-herramientas). Un mensaje más va solo al Constructor: `core:brief`, con el encargo de **Pide algo** del panel, que se envía cuando el Constructor contesta `core:ready`. El Constructor lo pone en su caja cuando el client pack termina de cargar, y no envía nada.
- **Las lecturas del panel.** El panel lee `/api/hoy`, `/api/gasto` y `/api/pendientes` del Constructor y el resumen de Advocates desde el navegador, con la cookie de la contraseña. Las dos herramientas contestan esas rutas solo a los orígenes del marco. Abrir el panel pone a su titular en el horario de la mañana del Constructor.
- **Quién puede enmarcar una herramienta.** Lo decide cada herramienta. Su encabezado `frame-ancestors` y los orígenes que acepta quien escucha sus mensajes listan los dos `core.ondacorta.net` y el servidor de desarrollo local del marco, y el Monitor de difusión y el Monitor social prueban que las dos listas coinciden. Si el marco se mudara, cada herramienta se vería en blanco dentro de él hasta que esas listas cambiaran.
- **La contraseña.** Todo sitio `*.ondacorta.net` está detrás de una sola contraseña, `ondacorta-gate`: un Worker que corre antes de cada sitio y fija una sola cookie para todos los subdominios, los iframes del marco incluidos. Los Workers propios de las herramientas leen los sitios de los clientes sin navegador y sin cookie, así que mandan la misma contraseña como token de portador. Las rutas que llaman las máquinas (los webhooks, la API de dibujo del Constructor, los archivos de lente de los clientes) quedan abiertas.

## 23.4 Los client packs

Un client pack ([§ 2](02-vocabulary.md)) es el sitio de estrategia de contenido de un cliente, con un repositorio por cliente que es el único lugar donde se edita el material de ese cliente. Cinco están en la lista del marco: Banco Ausubo, un banco inventado para la demostración, y cuatro clientes políticos —Juan Dalmau, La Alianza, el PIP y Victoria Ciudadana—. Cada sitio publica, en su raíz:

| Archivo | Qué guarda | Quién lo lee |
|---|---|---|
| `folder.json` y la base de conocimiento | El titular y la voz con que habla (`kind`: una persona, un comité o una marca), quien aprueba, sus temas, sus fuentes, sus declaraciones citables y sus vacíos conocidos | Advocates y el Constructor |
| `DESIGN.md` | Las pautas de marca como tokens y prosa, con la sección **Voice & Tone** que entra en cada prompt | Advocates, el Constructor y las vistas de identidad visual y de voz del propio sitio |
| `core.json` | Lo que cada módulo lee de este cliente: su composición de artes, sus símbolos y archivos de fuentes, su sector, su lente del Monitor de difusión y su caso del Monitor social, además de sus titulares, cada uno con lo que es para el cliente (`self`, `candidacy`, `committee` o `brand`), y los módulos que tiene activos. Se escribe a mano como `core.yaml`; la compilación del sitio comprueba cada clave contra lo que ofrecen los módulos, y falla si falta un archivo | Toda herramienta que dibuja para el cliente |
| `social/caso.json` | El caso de escucha del cliente | El Monitor social |
| Fotos y archivos de fuentes | Las fotos que puede usar una pieza, y los archivos de fuentes que fijan sus artes, cada uno con su licencia abierta | El Constructor |

Al escoger un client pack en el menú del logo de la barra lateral se fijan el nombre, el logo y la dirección de Estrategia de contenido en el navegador de quien visita. Si Advocates tiene dirección, el marco también pone allí el client pack. Eso reinicia la demostración de Advocates, así que el marco pregunta primero, y decir que no no cambia nada. Después el marco abre su panel.

Advocates, el Constructor y el Monitor social no guardan material de clientes propio. Cada uno lee el cliente del mensaje de contexto, o del client pack que el marco puso, y busca los archivos de ese cliente en su sitio a través de su propio Worker. Los Workers del Constructor y del Monitor social solo aceptan sitios bajo `ondacorta.net` y rechazan un archivo que nombra a otro cliente. Un cliente que no publica el archivo de un módulo recibe una oración que lo dice, nunca una página en blanco: la pestaña de análisis del Monitor de difusión dice que el cliente no tiene lente, y el Monitor social, que el client pack no publica un caso de escucha.

## 23.5 Las herramientas

| Módulo | Herramienta y repositorio | Modelo |
|---|---|---|
| Identidad visual, Voz y tono, Estrategia de contenido | El sitio propio del cliente (`banco-ausubo`, `juan-dalmau-demo`, `alianza-demo`, `pip-demo`, `mvc-demo`) | Ninguno |
| Monitor social | `social-monitor-demo` | Ninguno |
| Monitor de difusión, Monitor de anuncios | `monitor` | DeepSeek por defecto, se puede cambiar en tiempo de ejecución |
| Advocates | `campaign-agent-demo` | GLM-5.3, un modelo de pesos abiertos en Workers AI |
| Constructor | `builder-demo` | GLM-5.3 en Workers AI |

**La Estrategia de contenido del cliente.** Un sitio solo en español, construido a partir del documento de estrategia del cliente, su `DESIGN.md`, su logo, sus fotos y sus plantillas para redes. Sus tres vistas llenan los tres módulos de Estrategia: el documento de estrategia, la identidad visual (logo, color leído de los tokens de marca, tipografía, fotografía, piezas para redes) y la voz y el tono. La compilación se detiene ante una fecha cuyo día de la semana está mal, una entrada del calendario que no cita palabra por palabra la oración que la fecha, o un color cuya prosa y cuyo token no coinciden.

**El Monitor social.** Un facsímil de un caso de escucha: los términos que vigila, cada uno recolectándose o recolectado; los totales informados por tono; el tono de las menciones con fecha a lo largo del tiempo; y tablas por autor, plataforma y tema. El caso es el archivo del cliente, y la página calcula cada proporción y cada conteo a partir de él, así que ninguna cifra se dice dos veces. El caso de cada cliente está inventado a la medida de ese cliente. No se captura nada, y la gráfica todavía no tiene composición para teléfono.

**El Monitor de difusión.** Software que funciona. Procesos residentes en una Mac capturan, según una programación, transmisiones de radio y TV de Puerto Rico y pódcasts semanales, los transcriben localmente con Whisper y publican un corpus legible por máquina en un almacenamiento de objetos, detrás de una API protegida con token. Un modelo resume cada programa, de forma provisional mientras sale al aire y definitiva después, y el día cada diez minutos: el registro neutral. Las lentes leen ese registro para un cliente cada una, y la pestaña de análisis muestra la lente del cliente que el marco tiene puesto. Una segunda pasada cataloga cada mensaje comercial de las transcripciones por anuncio y anunciante; esa es la pestaña de anuncios, y el módulo Monitor de anuncios. Quien lee puede editar la guía de programación y corregir nombres desde la página, y esas ediciones vuelven al repositorio a través de la máquina de captura.

**Advocates.** Software que funciona, corrido como demostración. Una persona visitante se registra por un solo enlace compartido —un bot de Telegram, o un chat web que no necesita teléfono; un canal de WhatsApp está construido y no tiene número conectado—, contesta una pregunta, cómo llamarla, y pasa a ser el titular del client pack que esté puesto. Cada mañana el titular da el enfoque del día, y el agente devuelve mensajes clave, un PDF de puntos de mensaje que solo cita declaraciones públicas y muestra sus vacíos, y cuatro piezas (X, Facebook, una publicación de Instagram y una historia de Instagram), cada una en una tarjeta para aprobar, pedir cambios o descartar. Pedir cambios exige un comentario; el equipo escribe la versión siguiente en la pantalla del equipo, y el titular la aprueba en el chat. El libro de registro guarda cada versión, cada decisión contra la versión exacta y lo que costó cada llamada al modelo. No se publica nada, porque la programación y la publicación no están construidas. La estrategia y la base de conocimiento entran enteras en el prompt, sin recuperación. Los artes y el PDF los dibuja el motor de dibujo del Constructor a través de un enlace de servicio. Un tope de gasto por visitante y otro para toda la demostración, un interruptor de emergencia y un tope de 25 visitantes se fijan desde la página de control.

**El Constructor.** Software que funciona, corrido como demostración. Una persona escribe un encargo y marca entregables de un catálogo de catorce en cinco familias: cuatro publicaciones para redes, un comunicado de prensa, un aviso a medios, una declaración, puntos de mensaje, preguntas difíciles, una hoja informativa, una columna de opinión, un discurso, portadas de página y un cartel. Una primera llamada al modelo acuerda el enfoque, hasta tres mensajes clave, los hechos con sus fuentes y los vacíos; después una llamada por entregable lo escribe. Cada respuesta tiene que ajustarse a su esquema y pasar las reglas de veracidad: citas solo palabra por palabra de declaraciones que la carpeta marca como citables, cifras solo de la carpeta o del encargo, fuentes por sus ids, ningún enlace, ningún nombre en la voz de un comité o de una marca, y los vacíos listados, nunca llenados. Una respuesta que falla vuelve al modelo con sus problemas, hasta tres llamadas. Los artes y los PDF se dibujan en un navegador sin interfaz con la composición de marca propia del cliente —Viga para Banco Ausubo, Consigna para Juan Dalmau y el PIP, una composición provisional para La Alianza y Victoria Ciudadana—, y nunca por generación de imágenes. Cada versión se aprueba, se devuelve con un comentario para la versión siguiente o se descarta, y solo una versión aprobada se puede descargar. Un tope diario de US$3, un tope de US$0.40 por encargo y un interruptor de emergencia acotan el costo, y todo lo generado se borra cada noche.

El Constructor también escribe el **Hoy** del panel, con el mismo modelo, el mismo libro de registro, los mismos topes y el mismo interruptor de emergencia. Cada mañana, a una hora que se fija en su página de control (las 7:00 por defecto), escribe el Hoy de cada titular cuyo panel alguien abrió en los últimos siete días. Lee el client pack del titular por sus temas, que son las áreas en que se divide Hoy, y las lecturas del Monitor de difusión: el informe del lente del titular de ayer y de hoy hasta el momento, y el informe neutral del día. Cada lectura le llega al modelo numerada, y cada punto tiene que citar los números en que se apoya. Una respuesta vuelve al modelo cuando cita una lectura que no se le entregó, usa un tema que la carpeta no tiene, trae una cifra o una cita que sus lecturas citadas no tienen, se pasa del largo o se queda a mitad de oración. El largo que se pide queda por debajo del que se acepta, porque el modelo se pasa por unos caracteres y se acerca despacio. Un titular sin lente recibe Hoy solo del informe neutral, y la tarjeta lo dice. El caso del Monitor social queda fuera, porque sus datos son inventados. El trabajo convierte cada lectura citada de nuevo en sus programas, y la tarjeta los nombra bajo cada punto. El 12 de diciembre, el Hoy de Banco Ausubo leyó 25 lecturas y tomó tres llamadas al modelo, dos de ellas devueltas por largo, por US$0.025. La primera corrida en producción de ese día lo escribió para los cinco titulares de la lista, cada uno en dos o tres llamadas. La página de control puede escribir el Hoy de todos los titulares a la vez, y el reinicio de cada noche guarda el más reciente de cada uno.

**ADN de marca, Prensa, Redes, Panel, Informe al cliente y Cobertura** no tienen herramienta.

## 23.6 Dónde se apartan las demostraciones de esta especificación

Las demostraciones muestran el trabajo de los módulos, no la estructura del producto. Debajo de ellas:

- **Un solo despliegue sirve a todos los clientes.** Advocates y el Constructor corren cada uno como un solo Worker con un solo libro de registro para todos los client packs. No hay una instancia por cliente ([§ 2](02-vocabulary.md)), ni llaves en manos del cliente, ni servicio de identidad ([§ 8](08-identity.md)).
- **Sin cuentas.** Aprueba quien esté frente a la pantalla. El Constructor registra cada decisión a nombre de quien aprueba según la carpeta del cliente, marcada como decisión de demostración. Todo el que abre el panel ve lo que cuestan los modelos, donde el [§ 19](19-roles.md) le da la facturación al administrador de la organización.
- **Un resumen del día con horario.** El Hoy del panel es un resumen del día: el [§ 3.8](03-the-agent-harness.md#38-personas-y-coaches) lo cuenta entre lo permitido por la postura y todavía sin especificar. La demostración escribe uno cada mañana, con un horario que se fija en la página de control del Constructor, sobre el client pack del titular y las lecturas del monitor, y devuelve texto sin enviar nada. Los comentarios del propio equipo, que un resumen del día también podría leer, todavía no se registran en ninguna parte.
- **Sin enrutador de modelos.** Cada herramienta llama directamente a su proveedor de modelos, con sus propios topes y su interruptor de emergencia, en vez de pasar por el enrutador y la política de proveedores del [§ 3.3](03-the-agent-harness.md#33-el-enrutador-de-modelos).
- **Sin Core.** Debajo de las herramientas no hay CRM, ni flujo de eventos, ni bus, y Advocates y el Constructor llevan cada uno su propio libro de registro.
- **Canales de chat.** Advocates corre en Telegram y tiene WhatsApp construido, mientras que el canal de chat por defecto está **Abierto** y WhatsApp nunca se da por sentado ([§ 5](05-surfaces.md)).
- **Aprobación.** Advocates y el Constructor llevan cada pieza por aprobar, pedir cambios y descartar, con un comentario obligatorio para pedir cambios y cada decisión atada a una sola versión. Eso es parte del flujo del [§ 14](14-the-content-pipeline.md); sus otros estados, sus roles y sus ajustes de aprobación no están construidos.

Las demostraciones sí siguen los límites más cercanos a su propio trabajo. El Constructor se mantiene dentro de los límites de los constructores del [§ 13](13-central-services-and-builders.md) en los encargos: lo invoca una persona, lee solo el encargo y el client pack que se le entregan, devuelve borradores y nunca los envía, y no afirma ningún hecho ni ninguna cifra que no esté en sus fuentes. Hoy se aparta del primero de esos límites, porque lo invoca el horario y no una persona, y guarda los otros tres. Las dos herramientas que redactan marcan sus vacíos a la vista, como propone el [§ 6.5](06-modules.md#65-trabajo-de-contenido).
