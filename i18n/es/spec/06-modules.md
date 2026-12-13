# Módulos

## 6.1 El contrato

*Propuesto*, salvo donde se indica. Todo módulo trae un manifiesto que declara:

- **Datos** — las extensiones de esquema a las entidades del Core, sus propias tablas, las clases de conservación.
- **Dependencias** — los módulos que requiere, y qué pasa con sus datos cuando se desactiva (**Abierto**: se conservan en solo lectura, se exportan o se purgan según el calendario operativo).
- **Eventos** — lo que publica y consume en el bus.
- **Acceso** — las plantillas de rol y los permisos que aporta.
- **Superficies** — sus operaciones de chat, cada una marcada como de lectura o de escritura, con la tarjeta de confirmación para las escrituras; sus pantallas de administración y sus entradas de navegación; sus capacidades de campo y su comportamiento sin conexión.
- **Servicios** — los servicios centrales a los que llama, y por lo tanto los derechos de uso que necesita.
- **Perímetro** — qué datos salen de la frontera de cifrado; qué niveles de aislamiento y jurisdicciones admite.
- **Arnés** — las personas que aporta, las fuentes de contexto que ofrece para designación, las clases de datos que tocan sus operaciones.
- **Situación frente a la postura** — alcance de lectura, capacidad de invocar herramientas, autonomía y amplitud de credenciales, declaradas contra el [§ 3](03-the-agent-harness.md). Dentro de la postura: sin revisión. Más allá: una ADR nueva.

Los módulos propios vienen en la imagen de despliegue y se activan por derecho de uso; no hay despliegues por módulo, y nada está activado por defecto. **Decidido:** los módulos los construye primero el propio proyecto, y el contrato se diseña para que terceros aprobados puedan construir después —lo que exige paridad de la API, el manifiesto, paquetes firmados y ninguna API de uso solo interno desde el principio.

## 6.2 El catálogo

*Propuesto*; los nombres son los del lado del producto.

| Módulo | Se apoya en | Nota |
|---|---|---|
| Monitoreo de radio y TV | Captura (medios de difusión, transcritos), grafo de actores | Condicionado al sondeo de corpus de la Iteración 0; la transcripción es un costo medido. Lo que hace todo módulo de monitoreo está en el [§ 6.4](#64-monitoreo) |
| Monitoreo de redes | Captura (cuentas públicas) | Condicionado a la Iteración 0; solo cuentas públicas |
| Resumen de prensa | Captura (prensa), constructor de texto | Condicionado a la Iteración 0 |
| Constructor | Constructores, flujo de contenido, plantillas de identidad visual | **Decidido** el 2026-11-30 como módulo. Redacta contenido a partir del encargo de una persona y lleva cada borrador por las rondas de aprobación del [§ 14](14-the-content-pipeline.md). Cubre todo tipo de construcción —artes publicitarios, textos, ilustraciones, video— y su alcance crece con el tiempo. Las imágenes y los videos generados llevan las condiciones de consentimiento y procedencia del [§ 13](13-central-services-and-builders.md). También trabaja dentro del editor de documentos ([§ 6.5](#65-trabajo-de-contenido)) |
| Advocates | El chat, una persona, Constructor, flujo de contenido, transporte por canal | **Decidido** el 2026-12-11 como módulo. Trabaja para un titular por el chat: le pregunta el enfoque del día, redacta las piezas del día a partir de la base de conocimiento y lleva cada una por las rondas de aprobación del [§ 14](14-the-content-pipeline.md). A petición, también le pide al Constructor cualquier entregable que este haga y lleva cada pieza por las mismas rondas; la persona invoca al Constructor desde el chat, dentro de los límites de los constructores del [§ 13](13-central-services-and-builders.md) (**Decidido** el 2026-12-12). Su demostración es la que describe el [§ 1](01-the-product.md) ([§ 23](23-what-is-built.md#235-las-herramientas)). Qué cubre más allá de la demostración, y cómo se relaciona con la persona del Agente de Campaña del [§ 3.8](03-the-agent-harness.md#38-personas-y-coaches), está **Abierto** ([§ 21](21-open-questions.md)). El corpus sigue registrando al Agente de Campaña como algo que no es un módulo ([§ 22](22-where-the-sources-disagree.md)) |
| Distribución de contenido | Transporte por canal, flujo de contenido, CRM | Contacto, prensa y redes, y el calendario de contenido planificado |
| Manejo de crisis | Libro de afirmaciones, puntos de mensaje, Constructor, Tareas; el monitoreo, si está activado | *Propuesto aquí* en el [§ 6.3](#63-manejo-de-crisis). El corpus lo nombra y no lo especifica ([§ 22](22-where-the-sources-disagree.md)) |
| Encuestas y sondeos | CRM, transporte por canal | Nombrado, sin especificar; las encuestas propias de un cliente nunca entran al corpus compartido |
| Manejo de eventos y voluntarios | CRM | Registro de entrada en campo |
| Recaudación y pagos | CRM, adaptadores de pago | **Decidido:** un solo módulo con una capa de pagos compartida (los adaptadores) y el manejo de donaciones encima: límites de contribución, informes de financiamiento de campañas, repartos entre miembros de la alianza |
| Operaciones de calle | Padrón electoral, motor sin conexión | Trabajo de campo, inscripción de votantes, GOTV |
| Padrón electoral | CRM del Core | **Recomendado, no decidido** como módulo fuera del Core, que no contiene nada electoral. Hasta que se decida, los datos de votantes se quedan en el registro de la Persona como muestra el [§ 9](09-data-model.md) |
| Análisis electoral | Análisis, Padrón electoral, geografía | Sin iteración asignada |
| Fideicomiso de coalición | CRM, bus, supresión mutua | El MVP ([§ 20](20-the-mvp.md)); alianzas de partidos |
| Investigación de la oposición e investigación propia | Análisis, compartimentos | Revisión legal por país |
| Activismo | CRM, constructor de texto | Páginas públicas |
| Tareas | CRM | *Propuesto aquí* en el [§ 6.6](#66-tareas); si las tareas son un módulo o parte del Core está **Abierto** |

No son módulos: los conectores. No es parte de ningún módulo: la gestión de creadores de contenido externos —listas de creadores, envío de encargos a creadores, una bandeja para lo que mandan—. El corpus especificó ese programa una vez y lo retiró.

Los módulos del § 6.3 al § 6.6 se especifican de forma genérica. Nada en ellos es propio de un tipo de cliente: un partido con varias candidaturas y una agencia con varias empresas los usan igual, cada uno a través de sus titulares ([§ 2](02-vocabulary.md)). Su funcionalidad viene de productos que ya funcionan, sobre todo una plataforma de manejo de crisis para agencias de relaciones públicas, y el corpus todavía no tiene registro de ella. Todo es *Propuesto aquí*: vuelve al corpus como una ADR antes de que se construya nada sobre ello.

## 6.3 Manejo de crisis

*Propuesto aquí.* Un **caso** es una situación que se maneja para un titular: un rumor sobre un candidato, el retiro de un producto en una empresa, una avería del agua en una cooperativa. Registra el titular, un título y una descripción, la jurisdicción (tomada del titular, editable), el comité de crisis y su portavoz, un estado (`borrador → activo → cerrado`) y todo lo que se produce para él: el documento de entrada, los borradores, las afirmaciones, los grupos de palabras clave, los informes de investigación y las tareas. La vista del caso lo reúne todo. Cuando al caso le falta algo que necesita —un documento de entrada sin publicar, un módulo que el cliente no ha activado, un tope de gasto ausente—, la vista dice qué, y enlaza a donde se arregla.

**La entrada.** Dos caminos llenan el mismo documento de entrada.

- **La entrevista guiada** es una persona del arnés. Parte de lo que ya tienen el caso y el perfil del titular, así que nunca pregunta lo que ya le dijeron. Propone cada pregunta; quien conduce la entrevista la edita o la aprueba antes de hacerla. Después de cada respuesta ofrece observaciones, riesgos y datos sensibles, visibles solo para el personal. La entrevista se puede pausar y reanudar, verse como la ve quien responde, y cerrarse con pendientes solo con una nota interna. Cada pregunta declara el campo que llena su respuesta, así que ninguna respuesta se queda solo en la transcripción.
- **El formulario fijo** pide los mismos campos por secciones, guarda mientras se llena y no necesita ningún modelo. Es el camino de un cliente que no tiene un modelo configurado.

Cómo responde alguien del lado del titular sin una cuenta en la instancia está **Abierto** ([§ 21](21-open-questions.md)).

**La publicación del documento de entrada.** La publica una persona. Antes de que salga, la pantalla lista los campos vacíos; la persona vuelve atrás, o publica con los vacíos anotados en el caso. Publicar produce dos tipos de resultado:

- **Borradores** —un plan de manejo, un comunicado preliminar, preguntas y respuestas, un mensaje interno; el conjunto se configura por organización—. Cada borrador entra al flujo de contenido marcado como generado, con cada vacío marcado ([§ 6.5](#65-trabajo-de-contenido)).
- **Propuestas** —grupos de palabras clave para el monitoreo, temas de investigación y tareas—. Son escrituras, así que llegan en una tarjeta y una persona las confirma. Si un solo toque puede confirmar el conjunto completo está **Abierto** ([§ 21](21-open-questions.md)).

Los borradores se regeneran cuando una persona lo pide, por ejemplo después de que llega material nuevo a la base de conocimiento. Una regeneración abre una ronda nueva y nunca sobrescribe una pieza aprobada.

**Las afirmaciones.** Una coincidencia del monitoreo con las palabras clave de un caso puede convertirse en una afirmación del libro de afirmaciones ([§ 4](04-the-core.md)). Se le buscan fuentes, recibe un estado de verificación y se le contesta con una respuesta aprobada, que se convierte en un punto de mensaje. El documento de entrada y el libro de afirmaciones comparten el caso: el primero parte de lo que el titular dice que pasó, el segundo de lo que se está diciendo sobre ello.

**La investigación.** Una persona pide un informe sobre un tema. El informe cita una fuente para cada afirmación de hecho, abre con lo que no pudo determinar y queda en el caso como un documento. Dónde corre la investigación está **Abierto** ([§ 21](21-open-questions.md)): no es un constructor, que lee solo lo que le entregan, ni la Captura, que recoge sin investigar.

**Un mensaje urgente.** Un mensaje del lado del titular que parece urgente se convierte en una tarjeta para el personal de turno: ¿abrir un caso en borrador, prellenado con el mensaje? Lo abre el toque de una persona. El módulo nunca abre un caso por su cuenta, porque una escritura sin confirmación queda fuera de la postura del arnés ([§ 3](03-the-agent-harness.md)). El mensaje en sí es contenido no confiable.

**El lado del titular.** El aprobador del titular ([§ 19](19-roles.md)) trabaja en el chat, en el canal que el cliente active: lee los casos del titular, aprueba o devuelve sus piezas, responde la entrevista y puede suscribirse a un resumen del día de lo que el monitoreo encontró sobre el titular, preparado bajo su propio alcance.

**Superficies.** El chat lleva la entrevista, los resúmenes del día, las aprobaciones y las tarjetas de confirmación; la interfaz de administración lleva la vista del caso, el formulario fijo y el comité.

## 6.4 Monitoreo

*Propuesto aquí*, para los tres módulos de monitoreo; el punto de decisión de la Iteración 0 del [§ 13](13-central-services-and-builders.md) se mantiene.

- **Los grupos de palabras clave** pertenecen a un caso o a un titular. Son las consultas propias del cliente: nunca se comparten con otro cliente, nunca las ve una alianza o asociación a la que el cliente pertenezca, nunca se agregan. El corpus sobre el que corren es público y se puede compartir; las palabras clave, las coincidencias y las respuestas no.
- **Las fuentes** las escoge una persona. Ninguna viene preseleccionada, conforme a la regla de que nada viene activado por defecto.
- **El tope de gasto** se fija donde se configura el monitoreo, junto a las fuentes. Cuando faltan el tope o el derecho de uso, la pantalla lo dice y enlaza a ellos.
- **Una coincidencia** informa el medio, el programa o la cuenta, la hora, la cita y un enlace, y llega a la bandeja de monitoreo y a cada caso cuyas palabras clave coinciden.
- **La vista diaria** muestra la parrilla de programas capturados del día y el resumen del día, y no necesita búsqueda.

El monitoreo de radio y TV añade lo que el Monitor de difusión del [§ 1](01-the-product.md) hace hoy: captura programada, transcripción, un resumen por programa y por día, y un catálogo de mensajes comerciales por anunciante. El resumen neutral es material público y se puede compartir. Una **lente** —el día leído para un cliente— es de ese cliente, se prepara bajo sus llaves y se le mide a él. Buscar las palabras clave de un caso en la radio y la televisión necesita un índice de búsqueda sobre el corpus, que el Monitor de difusión todavía no tiene.

## 6.5 Trabajo de contenido

*Propuesto aquí.* Lo que una persona hace con una pieza antes de que entre a revisión.

- **El Constructor en el editor.** Una persona selecciona un pasaje y pide que se reescriba. La propuesta aparece como un antes y un después, y la persona reemplaza el pasaje, inserta la propuesta debajo o la descarta. El editor en sí —páginas, tablas, imágenes, comentarios— es de la interfaz de administración.
- **Marcadores de vacío.** Un borrador marca lo que no sabe —una fecha, un portavoz, una cifra— con un marcador visible en vez de inventarlo. Los marcadores se ven en la revisión, y la política de aprobación puede rechazar una pieza que todavía lleve uno ([§ 14](14-the-content-pipeline.md)).
- **Perfiles del titular.** Un perfil versionado de cada titular, construido con una entrevista: voz, posiciones, públicos, palabras que se evitan. Para una candidatura es el del candidato; para el cliente de una agencia, el de la marca. Los perfiles se listan en un solo lugar, y un perfil no se puede publicar con menos respuestas de las que exige la organización. Un perfil publicado se suma a la capa de contexto, designado para el trabajo de ese titular ([§ 3.2](03-the-agent-harness.md#32-alcance-de-lectura-por-fuente)).
- **Conocimiento por titular.** Archivos y guías de estilo por tipo de contenido, designados para un titular o para toda la organización. Los resultados de búsqueda muestran la fuente por su título, nunca una puntuación de relevancia en crudo.
- **La revisión estratégica.** Un coach acotado que trae el producto ([§ 3.8](03-the-agent-harness.md#38-personas-y-coaches)). Una persona le entrega un documento; lee ese documento y los documentos de estrategia designados para él, y dice dónde el documento se aparta de la estrategia. Si no hay documentos de estrategia designados, lo dice en vez de fallar.
- **Los borradores privados y la biblioteca de la organización** viven en el almacén de contenido; la exportación está en el [§ 14](14-the-content-pipeline.md).

## 6.6 Tareas

*Propuesto aquí.* Si las tareas son un módulo o parte del Core está **Abierto**; el *Añadir tarea* de un coach y las tareas del Coordinador de voluntarios ([§ 19](19-roles.md)) ya las dan por hechas. Una tarea tiene un título, una persona asignada, una fecha de entrega, un estado y comentarios, y se enlaza a un caso o a cualquier registro. La crea una persona, o el arnés la propone y una persona la confirma. Vistas: las tareas propias, las del equipo, por titular, y un diagrama de Gantt. Asignar una tarea envía un aviso por el canal de la persona asignada.
