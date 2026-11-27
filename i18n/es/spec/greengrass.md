# Greengrass: Especificación v2

**Estado:** Borrador, 2026-11-27.
**Qué es este documento:** Una descripción autónoma del producto tal como el corpus lo especifica hoy. No reemplaza ningún documento y no decide nada. Cada afirmación de aquí se remonta a una especificación o a una ADR del [corpus de Greengrass](https://onda-corta.github.io/Greengrass/), donde viven la historia y el razonamiento. La historia, los fundamentos y los diseños que quedaron sin efecto se dejan fuera a propósito. Donde el corpus se contradice, el [§ 22](#22-dónde-discrepan-las-fuentes) nombra los dos lados y este documento no toma ninguno.

**Cómo leer las marcas de situación.** El corpus distingue cuatro estados, y este documento también. **Decidido** significa que una ADR aceptada o un registro de revisión lo dice. *Propuesto* significa que una ADR lo describe y nadie lo ha aceptado; no construyas nada sobre ello como si estuviera resuelto. **Abierto** significa que el corpus nombra la pregunta y declina responderla; no infieras una respuesta. `Verificar:` marca un hecho sobre un tercero que nadie ha comprobado; `REVISIT:` marca un término que el lado del producto usa sin definirlo. Las afirmaciones sin marca dentro de una sección llevan la marca de la sección.

---

## 1. El producto

**Decidido.** Greengrass es un producto para organizaciones políticas —movimientos comunitarios, sindicatos, partidos políticos y alianzas de partidos— construido sobre una infraestructura compartida: un producto central (Core) headless (sin interfaz propia: todo es primero una operación de la API) que toda instalación tiene, más un catálogo de módulos que cada cliente activa uno por uno. Cada cliente corre su propia instancia, con su propia base de datos, su aplicación, sus llaves, su servicio de identidad y sus cuentas.

| | Greengrass |
|---|---|
| Manejado por | Blimp.io y Onda Corta |
| Para | Movimientos comunitarios, sindicatos, partidos políticos, alianzas de partidos |
| Primeros clientes | PIP, MVC, la Alianza de País |
| Precio | Al costo, más una comisión que cubre el costo de vender |

Greengrass es un **carril** sobre el Core: configuración sobre una sola base de código, nunca una bifurcación —marca, vocabulario, qué módulos muestra el catálogo, reglas de precio, políticas por defecto. El Core en sí es neutral respecto al carril, nada electoral vive en él, y todavía no tiene nombre propio; «Greengrass» nombra el producto, no la infraestructura.

**El Core es un arnés de agentes por cliente, y el chat es su interfaz principal.** Cada instancia lleva un arnés. Actúa solo como las manos de una persona, dentro de los permisos propios de esa persona, y cada escritura que hace la confirma esa persona en el momento en que ocurre. Cada llamada a un modelo en el producto pasa por el enrutador de modelos de la propia instancia, bajo una política de proveedores que fija el cliente —incluido un modelo que el cliente aloja por su cuenta. El [§ 3](#3-el-arnés-de-agentes) lo especifica. Es la decisión de mayores consecuencias en todo el corpus y vincula al Core entero.

**Mercados objetivo.** Puerto Rico primero (español e inglés), después pilotos en Brasil (portugués), Tailandia (tailandés), India (hindi, inglés e idiomas regionales) y Líbano (árabe, francés, inglés; escritura de derecha a izquierda). Todos los primeros clientes son puertorriqueños.

**Las demostraciones.** Hoy existen dos cosas como demostraciones que funcionan, y ninguna de las dos es capacidad especificada. La primera es la presentación pre-MVP: un asistente de campaña en Telegram redacta las piezas del día y una candidata o un candidato real aprueba cada una desde su celular. Su código vive en un repositorio privado aparte; no guarda registros de votantes, donantes ni miembros y no publica nada. Su asistente es lo que el corpus llama el Agente de Campaña: el chat con los módulos de contenido activados, una persona y un conjunto de módulos, no un módulo. La segunda es el **Monitor de medios**, algo del mismo tipo: una demostración que funciona, no capacidad especificada. Monitorea los medios de difusión de Puerto Rico —transmisiones de radio y TV y pódcasts semanales—, los captura según una programación, los transcribe localmente con Whisper, publica un corpus legible por máquina y resume cada programa y el día con un modelo de lenguaje, elegido en la configuración y que se puede cambiar en tiempo de ejecución. Sobre el resumen neutral aplica lentes, una por la lectura del día de cada cliente, la de la Alianza primero, y cataloga cada mensaje comercial de las transcripciones por anuncio y anunciante. Quien lo lee ve una página en español; el corpus está detrás de una API protegida con token. Su código vive en un segundo repositorio privado, `Onda-Corta/monitor`. Lo que el corpus especifica como monitoreo es el servicio de captura y los tres módulos que se apoyan en él ([§ 6](#6-módulos), [§ 13](#13-servicios-centrales-y-constructores)), y esa construcción sigue condicionada al sondeo de corpus de la Iteración 0; la demostración es la prueba permanente de que la parte de captura y transcripción funciona para un país.


---

## 2. Vocabulario

El vocabulario está *Propuesto* en la ADR-022, salvo donde aquello que un término nombra está decidido por sí mismo. Este documento lo usa de principio a fin, y usa **cliente** para la organización e **instancia** para su despliegue; los documentos anteriores dicen *tenant* —organización— para las dos cosas, y los nombres de entidades del [§ 9](#9-modelo-de-datos) conservan esa palabra donde el esquema lo hace.

| Término | Significado |
|---|---|
| **Core** | Lo que toda instancia tiene siempre. Headless, neutral respecto al carril, nunca dependiente de un módulo. |
| **Carril** | Un producto y una marca construidos sobre el Core; Greengrass es uno. Configuración, no una bifurcación. |
| **Cliente** | Una organización que contrata el producto. Una alianza de partidos es un cliente como cualquier otro; «ligera» significa pocos módulos activados. |
| **Instancia** | El despliegue propio de un cliente: base de datos, aplicación, llaves, servicio de identidad, flujo de eventos, arnés. |
| **Módulo** | La unidad que un cliente activa y que lista el catálogo. Lo describe un manifiesto. Está hecho de componentes de instancia, de llamadas a servicios centrales, o de las dos cosas. |
| **Componente de instancia** | Código que corre dentro de la instancia. (Los documentos anteriores dicen «módulo interno».) |
| **Servicio central** | Código que corre del lado de la plataforma para un cliente por llamada y no conserva nada entre llamadas: captura, análisis, constructores, transporte por canal. |
| **Superficie** | Donde una persona hace el trabajo: el chat, la UI de administración o la app de campo. |
| **Conector** | Un enlace con una herramienta externa, como NationBuilder. Vive en el centro de integraciones; no es un módulo. |
| **Arnés de agentes** | El mecanismo por instancia dentro del cual corre toda capacidad de IA. Uno por instancia, nunca entre instancias. |
| **Operación declarada** | Una operación que el manifiesto de un módulo nombra, marcada como de lectura o de escritura. El modelo elige solo entre estas. |
| **Persona** | El arnés con un nombre, instrucciones, contexto designado y un conjunto de operaciones declaradas. Un solo arnés, muchas personas. |
| **Coach** | Una persona que aconseja, explica y redacta para un rol. *Coach* y *Coaching* igual en inglés y en español; nunca «eCoach», *asistente*, *agente* ni *concierge*. |
| **Designación** | El acto de un OA (Org Admin, el Administrador de la organización) de nombrar un corpus en el que el arnés puede anclarse sin importar quién pregunte. Registrado; listado en un solo lugar auditable. |
| **Enrutador de modelos** | El único camino de una instancia a cualquier modelo. Guarda la política de proveedores del cliente; mide cada llamada. |
| **Contrato de intercambio** | El único mecanismo para el flujo de datos a través de cualquier límite entre partes. Campo por campo, denegación por defecto. |
| **Compartimento** | Un contrato de intercambio cuyas partes son individuos nombrados. |
| **Flujo de eventos** | El flujo por instancia de eventos de dominio y de uso; la columna vertebral de integración. |
| **El bus** | Exportaciones filtradas por contrato del flujo de una instancia hacia las instancias con las que tiene contratos. |
| **Derecho de uso** | Un registro por cliente y por servicio central, creado cuando un OA lo activa; lleva una credencial acotada y un tope de gasto. |


---

## 3. El arnés de agentes

**Decidido** en su totalidad salvo donde se indica. Esta sección es la postura bajo la que trabajan todas las demás.

### 3.1 La tesis

El Core es un arnés de agentes por cliente. Un arnés por instancia, dentro de la frontera de cifrado del propio cliente. Lee lo que tiene permitido leer, solo tiene las credenciales para las que el cliente tiene derechos de uso, y llega a la acción solo a través de operaciones declaradas en los manifiestos de los módulos. El chat es su interfaz principal y actúa como las manos de la persona: bajo el rol, los ámbitos y los contratos de intercambio propios de la persona que lo invoca. Las lecturas no necesitan confirmación; las escrituras siempre. Nunca actúa en segundo plano. El registro de auditoría anota a la persona como actor y al chat como canal. El modelo elige entre operaciones declaradas y no puede inventar otras.

*La máquina propone, la persona dispone* es un principio transversal enunciado, con tres formas:

1. **Ningún agente despacha.** Nada llega a un destinatario salvo por el envío de una persona o una programación que una persona fijó. El arnés no tiene credencial para el transporte por canal.
2. **Cada escritura la confirma** la persona en el momento en que ocurre, con un toque en una tarjeta que muestra la operación y su destino en lenguaje llano.
3. **Las excepciones se enumeran,** nunca se dejan implícitas. La enumeración son las compuertas humanas de las cinco funcionalidades de IA anteriores (la redacción de mensajes de activismo, la traducción, el concierge de puesta en marcha, BYOM —Bring Your Own Model, la organización configura su propio proveedor de IA— y los constructores de texto), que se mantienen como configuraciones acotadas del arnés con sus límites sin cambios.

Una capacidad que se mantiene dentro de esta postura —el alcance de la persona, operaciones declaradas, escrituras confirmadas, credenciales con derecho de uso, el enrutador— no necesita ninguna revisión más. Cualquier cosa más allá (un agente que despacha, una escritura sin confirmar, un alcance de lectura propio del arnés) es una ADR nueva.

### 3.2 Alcance de lectura, por fuente

El arnés no tiene alcance de lectura propio.

| Fuente | Regla |
|---|---|
| Lecturas interactivas | El alcance de la persona que lo invoca, en el momento en que lo pide: el CRM, los puntajes de apoyo, los totales de donaciones, todo lo que su rol y sus contratos incluyen. |
| Fuentes designadas | Corpus que un OA designa para anclarse sin importar el alcance de quien invoca —documentos de estrategia, la base de conocimiento, la capa de contexto, los datos geográficos— por audiencia: para toda la organización, por rol, por coach. La designación queda registrada y listada en un solo lugar. Un documento bajo un contrato de intercambio no se puede designar. |
| Datos compartimentados | Solo bajo el propio contrato de la persona que lo invoca, nunca más de lo que esa persona podría leer, nunca en segundo plano. Registrado como una lectura de esa persona a través del arnés. La regla de la vía de lectura de superusuario prohibida vincula aquí de forma absoluta, operadores y soporte incluidos. |
| Lecturas en segundo plano | Solo para una programación que una persona fijó: fuentes designadas más el alcance de la persona suscriptora, evaluado en el momento de la preparación. Nunca datos compartimentados. |
| Exclusiones | Credenciales, llaves y secretos; mensajes privados no dirigidos a quien invoca ni compartidos con esa persona; nada que la política de un carril marque como prohibido. |
| Entre instancias | Nunca un alcance, solo una entrega. El material de otra organización llega como eventos filtrados por contrato en el bus, después queda en esta instancia bajo el contrato con el que llegó y se lee bajo la regla de datos compartimentados. El arnés de una alianza lee la instancia de la alianza, nunca la de un miembro. |

### 3.3 El enrutador de modelos

Un enrutador por instancia es el único camino a un modelo. Cada llamada a un modelo —el chat, los coaches, los constructores, la traducción, el concierge— pasa por él; ninguna funcionalidad llama directamente a un proveedor. El enrutador guarda la política de proveedores del cliente, elige proveedor y modelo por llamada, y emite por cada una un evento de uso medido con actor.

**La política de proveedores es por cliente.** BYOM llega a cualquier endpoint que el cliente nombre, incluido un modelo autoalojado, así que la inferencia puede quedarse por completo dentro de la infraestructura del cliente. El proveedor por defecto de la plataforma se mide por uso y tiene precio según la regla del carril. **Reglas de enrutado por clase de datos**, que el cliente fija partiendo de los valores por defecto que pone el carril: el material de corpus público puede ir a una API externa; los prompts que llevan datos personales solo a proveedores que cumplen las reglas de residencia del cliente; los datos compartimentados nunca salen de la frontera de cifrado y solo llegan a endpoints dentro de esa frontera. Requisitos permanentes para cualquier proveedor: no entrenar con los prompts ni los datos del cliente; límites de conservación declarados; declarado como subencargado del tratamiento donde la ley lo exija. Nombrar un endpoint externo muestra una advertencia en lenguaje llano de que los datos saldrán de la frontera de cifrado. Las credenciales de los proveedores viven en el almacén de llaves de la instancia. Se debe una pantalla de ajustes de administración para todo esto, todavía sin dibujar.

### 3.4 Auditoría y conservación

Persona = actor, arnés = canal. Cada lectura o escritura mediada por el arnés registra a la persona, el componente del arnés (el chat, un coach nombrado, un constructor), la operación del manifiesto, y para las escrituras la referencia de confirmación. Un campo **disparador** registra a qué respondía el arnés: una petición, un toque de confirmación o una programación que una persona fijó. No existe ningún tipo de actor no humano y no se añadirá ninguno. Los cuerpos de prompts y respuestas van al nivel de conservación Operacional (de 90 días a 5 años, 2 por defecto); los metadatos de la llamada (quién, canal, proveedor, modelo, versión de la política del enrutador, tokens y costo, operación, referencia de confirmación) van al nivel de auditoría, indefinidamente. La salida de un modelo muestra **procedencia** —las fuentes y el contexto en que se apoyó, la operación, el modelo y el proveedor, citas para las afirmaciones de hecho— en vez de una cadena de razonamiento. Las sugerencias basadas en reglas siguen mostrando su regla y sus entradas. El visor de auditoría gana una faceta de canal (debida).

### 3.5 Seguridad

El arnés entra al modelo de amenazas como una superficie de ataque, no como principal: el delegado confundido, al que un atacante dirige a través del contenido que lee. La inyección de prompts es una amenaza nombrada; sus vectores son los artículos y publicaciones monitoreados, los mensajes y correos entrantes, las importaciones de CSV, las páginas web y los eventos del bus que vienen de las contrapartes. Las contramedidas son arquitectónicas: el contenido no confiable es dato, nunca instrucciones, y se marca así al incorporarlo; la inyección puede proponer pero nunca disponer, porque un arnés dirigido sigue teniendo solo operaciones declaradas y cada escritura necesita un toque; la exfiltración está acotada por el enrutado, porque los datos compartimentados no pueden llegar a un endpoint externo; los intentos quedan registrados. El arnés no tiene credencial, llave, alcance de lectura ni vía de despacho propios, así que no puede volverse un punto de concentración.

### 3.6 Cumplimiento

La plataforma no toma ninguna decisión únicamente automatizada con efecto legal o similarmente significativo, y el arnés lo mantiene así: las personas deciden, cada acción se remonta a una persona, la procedencia es inspeccionable, la supresión y la exportación llegan a los cuerpos de prompts y respuestas. Los puntajes de apoyo son elaboración de perfiles calculada por reglas y leída bajo el alcance de quien invoca; el análisis de la base jurídica corresponde al cliente como responsable del tratamiento. Un prompt que lleva datos personales a un endpoint externo es una transferencia transfronteriza; las reglas de enrutado son las decisiones de transferencia del cliente en forma de configuración, y el registro de auditoría de cada llamada es el registro de transferencias. Los proveedores por defecto de la plataforma están en el DPA y en la lista de subencargados de la plataforma; un proveedor BYOM es subencargado del propio cliente. Cada cliente recibe un documento permanente del manejo de datos del arnés para sus oficiales de cumplimiento y las autoridades electorales.

### 3.7 Sin conexión y costo

Ningún paso del arnés está en un camino que tenga que funcionar sin conexión: trabajo de campo, inscripción de votantes, registro de entrada a eventos, resultados de observadores electorales, sincronización. Un manifiesto no puede declarar una capacidad de campo que dependa de una llamada a un modelo. Sin conexión, las superficies del arnés muestran un estado de «necesita conexión» y mantienen legibles las conversaciones en caché; la UI de administración y la app de campo no se ven afectadas. No existen escrituras en cola, porque cada escritura se confirma en vivo. Un resumen del día programado que falta está visiblemente ausente. La inferencia es un evento de uso medido con precio según la regla del carril; con BYOM el proveedor le factura directamente al cliente. Con el chat como superficie principal, la inferencia es un costo del trabajo diario ordinario.

### 3.8 Personas y coaches

| Persona | Instrucciones | Contexto | Operaciones |
|---|---|---|---|
| El chat | — | las designaciones del cliente | las de cada módulo activado |
| Coach acotado | las de un rol, o escritas por la organización | los documentos designados para él | ninguna |
| Coach con operaciones | como arriba | como arriba | declaradas; «el chat con otro nombre» |
| Agente de Campaña | — | — | las de los módulos de contenido |

**El Coaching es parte del Core (Decidido).** Un coach es una persona con las instrucciones de un rol y documentos de contexto: una conversación con un modelo que aconseja, explica y redacta. Hay coaches del rol para cada plantilla de rol salvo Simpatizante; un carril aporta sus instrucciones de partida (*Propuesto*). Una organización puede escribir sus propios coaches (*Propuesto*). Todos los coaches se apoyan en la **capa de contexto** de la organización (*Propuesta*): misión y voz, salvaguardas (temas que se declinan, posiciones que nunca se toman, palabras que se evitan —un coach que llega a una lo dice y remite a una persona), y documentos de contexto del almacén de contenido, cada coach usando solo los designados para él.

**El coach acotado está fuera del punto de decisión y puede salir (Decidido).** Lo abre una persona. Lee solo la conversación, sus adjuntos y los documentos designados para él. Nunca habla primero, nunca actúa, nunca lee registros, tiene una sola credencial. No afirma ningún hecho sobre la organización que no esté en la conversación o en su contexto; cita —las afirmaciones propias de la organización por documento, las ideas publicadas por autor y obra. Nunca decide nada sobre una persona: no puntúa, no ordena ni etiqueta. Necesita conexión. Un borrador sale de él solo por copia, y entonces entra en la aprobación de ese tipo de contenido. Las conversaciones son privadas de la persona: un OA ve conteos y costo, nunca el contenido; una persona puede compartir una conversación como una copia de solo lectura registrada, dentro de la instancia. El concierge de puesta en marcha mantiene su regla más estricta, la base de conocimiento y nada más; los coaches remiten las preguntas de ley electoral a él o al personal.

**Permitido bajo la postura, todavía sin especificar.** Cada una de estas cosas necesita su propia especificación antes de salir, y ninguna se describe aquí como capacidad: los resúmenes del día (una programación que una persona fijó, sobre fuentes designadas y el alcance de la persona suscriptora); las acciones recomendadas; actuar desde un coach (*Añadir tarea*, *Contactar*, como escrituras declaradas con una tarjeta); las lecturas de registros (operaciones de lectura declaradas dentro del alcance de la persona); los coaches en Telegram o Signal.


---

## 4. El Core

Toda instancia recibe todo esto, siempre, sin importar qué módulos active el cliente. El Core es headless: cada elemento es una API con eventos y no tiene pantallas propias más allá de las que la UI de administración necesita para configurarlo. La agrupación está *Propuesta*; la situación de cada fila es la suya propia.

| Grupo | Contenido | Situación |
|---|---|---|
| Confianza | Niveles de aislamiento; identidad y passkeys, un servicio de identidad por cliente; llaves y BYOK; contratos de intercambio; el registro de auditoría | **Decidido** |
| Datos: el CRM | Las personas y la lista única; tipos de registro; consentimiento por canal y por finalidad; deduplicación con sugerir y confirmar; segmentos; importación y exportación; sincronización con terceros | **Decidido** |
| Contenido | Almacén de contenido; recursos versionados; flujo de aprobación por rondas | Agrupación *Propuesta*; el flujo está **Decidido** |
| Entrega | Transporte por canal con verificación de consentimiento, topes de frecuencia, la ventana de silencio y la supresión mutua | Agrupación *Propuesta*; cada capa **Decidida** |
| Comercio | Catálogo, derechos de uso, medición de uso | **Decidido** |
| Eventos | El flujo de eventos por instancia; el bus, con su filtro de exportación y su destino de importación | **Decidido** |
| Coaching | Coaches del rol; coaches que escribe la organización; la capa de contexto | **Decidido** en el Core |
| El arnés de agentes | El arnés, su enrutador de modelos y sus personas; las operaciones declaradas; la compuerta humana | **Decidido** |
| Configuración de carril | Marca, vocabulario, visibilidad del catálogo, reglas de precio, políticas por defecto | *Propuesta* |
| Infraestructura común | Centro de integraciones y conectores; abstracción de IA (BYOM); localización; el motor de sincronización sin conexión; la API pública y los webhooks | Agrupación *Propuesta*; componentes **Decididos** |

El CRM está en el Core porque un solo registro por persona, el consentimiento y la deduplicación sostienen casi todos los módulos, y mantenerlos en un solo lugar es lo que hace que la baja de una persona valga en todas partes dentro de una instancia. Un módulo que no usa el CRM corre igual, con el CRM vacío. Dos primitivas de la inteligencia de comunicaciones están *Propuestas* como Core: el grafo de actores (medios, propiedad, periodistas, analistas) como entidades y relaciones del CRM, y el libro de afirmaciones (afirmación, fuentes, estado de verificación, respuesta aprobada) como una pieza de contenido. El expediente compartimentado sigue siendo propio de un módulo. Nada electoral vive en el Core; la ubicación del padrón electoral está **Abierta** ([§ 6](#6-módulos)).


---

## 5. Superficies

*Propuesto* como división; la posición del chat está **Decidida**. Tres superficies llaman a la misma API pública; ninguna es privilegiada, y no hay ninguna API de uso solo interno. Quien usa el chat no puede hacer nada que la UI de administración le negaría. Los manifiestos declaran qué pone un módulo en cada superficie, y la navegación se arma a partir de los módulos activados.

| Superficie | Para |
|---|---|
| **El chat** | La mayor parte del trabajo diario de una persona del equipo o de una candidatura: aprobar contenido; hacer preguntas; redactar con un constructor; notificaciones y resúmenes del día; actualizaciones sencillas de registros; el resumen de medios; totales de recaudación y conteos de confirmaciones de asistencia. No el trabajo de campo. |
| **La UI de administración** | El trabajo que necesita una pantalla: importaciones y mapeo de columnas; contratos de intercambio y configuración de la coalición; ceremonias de llaves, BYOK y ajustes de seguridad; corte de territorios y mapas; segmentos; deduplicación a escala; informes de cumplimiento; el centro de mando de GOTV; ajustes de módulos y conectores. La mayoría de las 240 pantallas con wireframe vive aquí. |
| **La app de campo** | Trabajo de campo, inscripción de votantes, registro de entrada a eventos, resultados de observadores electorales. La superficie sin conexión. |

**Abierto:** el canal de chat por defecto —dentro de la app, Telegram, Signal, o decidido por cliente. Los términos comerciales de WhatsApp excluyen a los partidos políticos, así que nunca se da por sentado. Ver el [§ 22](#22-dónde-discrepan-las-fuentes) para las dos lecturas que hay en el corpus. También se debe: reclasificar por superficie cada pantalla con wireframe.


---

## 6. Módulos

### 6.1 El contrato

*Propuesto*, salvo donde se indica. Todo módulo trae un manifiesto que declara:

- **Datos** — las extensiones de esquema a las entidades del Core, sus propias tablas, las clases de conservación.
- **Dependencias** — los módulos que requiere, y qué pasa con sus datos cuando se desactiva (**Abierto**: se conservan en solo lectura, se exportan o se purgan según el calendario operativo).
- **Eventos** — lo que publica y consume en el bus.
- **Acceso** — las plantillas de rol y los permisos que aporta.
- **Superficies** — sus operaciones de chat, cada una marcada como de lectura o de escritura, con la tarjeta de confirmación para las escrituras; sus pantallas de administración y sus entradas de navegación; sus capacidades de campo y su comportamiento sin conexión.
- **Servicios** — los servicios centrales a los que llama, y por lo tanto los derechos de uso que necesita.
- **Perímetro** — qué datos salen de la frontera de cifrado; qué niveles de aislamiento y jurisdicciones admite.
- **Arnés** — las personas que aporta, las fuentes de contexto que ofrece para designación, las clases de datos que tocan sus operaciones.
- **Situación frente a la postura** — alcance de lectura, capacidad de invocar herramientas, autonomía y amplitud de credenciales, declaradas contra el [§ 3](#3-el-arnés-de-agentes). Dentro de la postura: sin revisión. Más allá: una ADR nueva.

Los módulos propios vienen en la imagen de despliegue y se activan por derecho de uso; no hay despliegues por módulo, y nada está activado por defecto. **Decidido:** los módulos los construye primero el propio proyecto, y el contrato se diseña para que terceros aprobados puedan construir después —lo que exige paridad de la API, el manifiesto, paquetes firmados y ninguna API de uso solo interno desde el principio.

### 6.2 El catálogo

*Propuesto*; los nombres son los del lado del producto.

| Módulo | Se apoya en | Nota |
|---|---|---|
| Monitoreo de radio y TV | Captura (medios de difusión, transcritos), grafo de actores | Condicionado al sondeo de corpus de la Iteración 0; la transcripción es un costo medido |
| Monitoreo de redes | Captura (cuentas públicas) | Condicionado a la Iteración 0; solo cuentas públicas |
| Resumen de prensa | Captura (prensa), constructor de texto | Condicionado a la Iteración 0 |
| Constructor de artes publicitarios | Constructores, flujo de contenido, plantillas de identidad visual | Las imágenes generadas llevan las condiciones de consentimiento y procedencia del [§ 13](#13-servicios-centrales-y-constructores) |
| Distribución de contenido | Transporte por canal, flujo de contenido, CRM | Contacto, prensa y redes |
| Manejo de crisis | Monitoreo, libro de afirmaciones, puntos de mensaje | Nombrado, sin especificar |
| Encuestas y sondeos | CRM, transporte por canal | Nombrado, sin especificar; las encuestas propias de un cliente nunca entran al corpus compartido |
| Manejo de eventos y voluntarios | CRM | Registro de entrada en campo |
| Recaudación y pagos | CRM, adaptadores de pago | **Decidido:** un solo módulo con una capa de pagos compartida (los adaptadores) y el manejo de donaciones encima: límites de contribución, informes de financiamiento de campañas, repartos entre miembros de la alianza |
| Operaciones de calle | Padrón electoral, motor sin conexión | Trabajo de campo, inscripción de votantes, GOTV |
| Padrón electoral | CRM del Core | **Recomendado, no decidido** como módulo de Greengrass fuera del Core neutral respecto al carril. Hasta que se decida, los datos de votantes se quedan en el registro de la Persona como muestra el [§ 9](#9-modelo-de-datos) |
| Análisis electoral | Análisis, Padrón electoral, geografía | Sin iteración asignada |
| Fideicomiso de coalición | CRM, bus, supresión mutua | El MVP ([§ 20](#20-el-mvp)); alianzas de partidos |
| Investigación de la oposición e investigación propia | Análisis, compartimentos | Revisión legal por país |
| Activismo | CRM, constructor de texto | Páginas públicas |

No son módulos: el Agente de Campaña (una persona más un conjunto de módulos) y los conectores.


---

## 7. Entre organizaciones

**Decidido.** El flujo entre organizaciones son exportaciones de eventos entre instancias, filtradas por contrato. Ningún componente central guarda ni media los datos de otra organización.

**El contrato de intercambio** es el único mecanismo para el flujo de datos a través de cualquier límite trazado; los roles rigen solo dentro de un límite. Las partes son una alianza, un partido u organización, una candidatura, una campaña o un compartimento, mediante una referencia polimórfica a la parte. Un contrato concede campo por campo, con denegación por defecto. Los términos son uniformes en cada peldaño: unanimidad para ampliar una concesión, decisión unilateral para restringirla; la revocación nunca es silenciosa y corta el acceso continuo sin recuperar lo ya entregado; el estancamiento es el statu quo. La plataforma nunca es parte y nunca desempata. Las llaves se acotan a los contratos: las llaves de un contrato las generan y las tienen sus miembros, nunca la plataforma, y rotan con cada cambio de membresía. El consentimiento a nivel de la persona prevalece sobre los términos del contrato.

**Los compartimentos** son contratos cuyas partes son personas nombradas. La creación es unilateral, el crecimiento por unanimidad de los miembros actuales, la salida unilateral; un miembro que deja la organización pierde la condición de parte. Las lecturas de registros compartimentados se registran en los dos niveles de metadatos. La plataforma no tiene vía de lectura, sin excepción para soporte ni depuración.

**El bus.** El flujo de eventos de cada instancia lleva eventos de dominio (`person.created`, `consent.changed`, `interaction.recorded`, `donation.received`, `content.approved`) y eventos de uso. El **filtro de exportación**, un componente del Core, compila cada contrato en un filtro en el origen que se aplica antes de publicar, así que nada cruza en bruto; un cambio en el contrato recompila el filtro, y la revocación detiene ahí la exportación. Las versiones de esquema se declaran por exportación, y una exportación nunca emite una versión que la receptora no haya declarado. El **destino de importación**, un componente del Core, escribe los eventos entregados en el almacén de la receptora, marcados con su contrato y como no confiables: datos, nunca instrucciones. `consent.changed` cruza todo contrato que cubra a la persona antes que los demás eventos. Las cargas viajan cifradas con las llaves del contrato; cualquier retransmisor que opere la plataforma ve solo metadatos de enrutamiento. Los consumidores duraderos absorben la conectividad intermitente. Una alianza es una tercera instancia que se suscribe a las exportaciones de sus miembros y publica de vuelta campañas conjuntas, solicitudes de supresión y puntos de mensaje compartidos. `Verificar:` la exportación e importación de flujos de NATS JetStream entre cuentas, nodos hoja, clústeres separados y nubes separadas no está confirmada.

**La supresión mutua** es Entrega del Core, no una entrada del catálogo: una solicitud y respuesta sobre el bus, sobre un índice ciego con llave por contrato de alianza, que corre antes de cada envío como la tercera capa del momento del envío, después del consentimiento y los topes de frecuencia. Un miembro que no responde no es un veto. La deduplicación entre organizaciones más allá de ese índice ciego no tiene mecanismo y está **Abierta**.

**`alliance_pays`.** Una afiliación lleva `billing_mode`: `member_pays` (por defecto) o `alliance_pays`, en el que la alianza paga los costos medidos de sus miembros. Los resultados aterrizan en la instancia del miembro bajo las llaves del miembro; quien paga ve servicio, unidades y costo, nunca contenido. Se fija en la puesta en marcha y se muestra en cada solicitud de afiliación; cambiarlo en una afiliación activa requiere a los dos Administradores de la organización.


---

## 8. Identidad

**Decidido.** Cada instancia corre su propio servicio de identidad —almacén de credenciales, gestor de sesiones, servicio de recuperación— y guarda sus propias cuentas. Una cuenta (credenciales, nombre, datos de contacto, idioma preferido) existe en una sola instancia. Una persona que trabaja en dos organizaciones tiene dos cuentas, sin selector de organización y sin inicio de sesión único; el SSO, si alguna vez se agrega, es una confianza opcional entre instancias, nunca un servicio compartido. El consentimiento y las preferencias de comunicación viven en el CRM del Core de cada instancia; una baja vale en toda su instancia y llega a otra organización solo bajo un contrato, por el bus. Los datos de identidad viven con los datos del cliente, en el mismo país, el mismo nivel y las mismas llaves. La recuperación de un Administrador de la organización que perdió el acceso es un procedimiento del operador de cada instancia: verificación por el canal de registro, un período de espera de 72 horas, notificación a todos los contactos de la organización.

Tres cosas que daba la identidad compartida anterior no tienen ahora reemplazo y están **Abiertas**: el registro del propio donante entre organizaciones; la portabilidad de la cuenta cuando una organización cierra; una sola baja del intercambio a nivel de la persona que obligue a todas las organizaciones a la vez.


---

## 9. Modelo de datos

**Decidido** salvo donde se marque. Los nombres de entidades de abajo son los del esquema y conservan *tenant*.

### 9.1 Nivel de plataforma (solo metadatos; ningún registro de ninguna persona)

| Entidad | Campos clave |
|---|---|
| `TenantRegistration` | entity_type (alliance / party_org / candidate), country, hosting_tier, encryption_model (byok / managed), referencia de llave, affiliations[], billing_info, entitlements[], status |
| `Affiliation` | parent, child, affiliation_type (alliance_member / party_candidate), sharing_contract, billing_mode (member_pays / alliance_pays), status |
| `ServiceCatalogueEntry` | service, countries[], hosting_tiers[], supplier, unit, precio unitario trasladado al costo, allocation_method, data_leaves_perimeter |
| `Entitlement` | tenant, catalogue_entry, referencia de credencial acotada, acknowledged_perimeter_exit, spend_cap, billed_to, status, enabled_by |
| `UsageEvent` | tenant, entitlement, actor (siempre una persona; canal y disparador registran la mediación del arnés), contract_reference, units, supplier_cost, billed_to, occurred_at. Nivel de auditoría; sin contenido |

### 9.2 Nivel de instancia

| Entidad | Notas |
|---|---|
| `Account` | Una por cada persona que inicia sesión en esta instancia: teléfono y correo cifrados, nombre, language_preference, communication_preferences por canal y finalidad, credenciales de passkey, contactos de confianza |
| `Person` (el registro de la lista única) | account_id nullable; record_types[] (voter / donor / volunteer / supporter / contact / candidate / staff); voter_data (precinct, registration_status, voting_history solo como participación, support_score, demographics); donor_data (historial, recurrente, compliance_info cifrada); volunteer_data (role_templates, scopes, team, shifts, hours, training_completion con `required_before_field`); tags, segments, communication_history, household, notes (cifradas), merged_from[], mapa de identificadores externos |
| `Campaign` | type (electoral / advocacy / voter_registration / fundraising / gotv), status, geographic_scope, parent |
| `GeographicArea` | Jerárquica, niveles configurables por país, límite en GeoJSON en WGS 84; precargada para los cinco países objetivo, importable en los demás |
| `Turf` | Lista de recorrido ordenada → Person, assignee, status, stats; la define la campaña, no la división administrativa |
| `CanvassingInteraction` | person, canvasser, turf, contact_result, script_responses, notes (cifradas), recorded_at en el dispositivo, synced_at en el servidor, device_id, location |
| `CanvassingScript` | Versionado; los turnos activos quedan fijados a una versión; las plantillas son copias |
| `Donation` | amount, currency, type, method (card / pix / upi / promptpay / cash …), covers_fees, campos de evento y de entrada (las entradas son donaciones), compliance_data (cifrados), registro de auditoría |
| `Event` | type, rsvp_settings, rsvps[], attendance[] |
| `Communication` | channel (email / sms / whatsapp), purpose (transactional / event / fundraising / gotv / activism / newsletter), segment, stats |
| `ContentItem` | content_type, variants[] {language BCP 47, body, status (draft / ai_generated / human_reviewed / published), reviewed_by}, source_language; rondas y recursos versionados según el [§ 14](#14-el-flujo-de-contenido) |
| `AuditEntry` | actor (una persona, o un Administrador de la plataforma en el registro separado de la plataforma), action, entity, diferencia cifrada, ip, device, timestamp; canal y disparador en las acciones mediadas por el arnés |

### 9.3 Reglas de integridad

- **Registro de auditoría completo.** Cada modificación queda registrada; inmutable, imborrable por cualquiera, incluido un Administrador de la plataforma, que tiene un registro inmutable propio y separado. Las lecturas no se registran, salvo sobre registros compartimentados.
- **Deduplicación por cruce compuesto.** Teléfono celular (E.164) como primario, correo como secundario, identificación nacional o electoral como definitiva, nombre más dirección de forma aproximada; pesos por despliegue. Tres niveles: 95 % o más fusiona automáticamente con una entrada de auditoría y una ventana de reversión de 30 días; 70–94 % va a una cola de revisión; menos de 70 % se ignora. Los umbrales se configuran por organización. Sugerir y confirmar es la regla en todo lo demás; la sincronización nunca fusiona por su cuenta.
- **Fusionar y marcar en caso de conflicto.** Los registros en conflicto de dispositivos distintos se conservan los dos y se marcan para el Gestor de datos. Reglas automáticas para lo que no es contencioso: gana la última escritura en los campos simples, fusión aditiva en las interacciones, gana el servidor en las asignaciones, gana el cliente en el trabajo de campo en curso.
- **Exportación completa.** Todos los datos con sus relaciones, en formatos abiertos con un esquema documentado, como garantía contractual de portabilidad. Una exportación de más de 100 registros exige un motivo de una lista fija, que queda registrado.
- **Los segmentos dinámicos** se actualizan al acceder y a diario; la pantalla muestra cuándo.

### 9.4 Clases de datos

Las tres clases del enrutador —pública, personal, compartimentada— y adónde puede ir cada una están en el [§ 3.3](#33-el-enrutador-de-modelos). Dos reglas más aplican al almacenamiento: los campos de alta sensibilidad llevan cifrado a nivel de aplicación (un índice ciego para teléfono, correo e identificación nacional; descifrado en lectura para notas, datos de cumplimiento y puntajes de apoyo), y todos los datos políticos se tratan como sensibles en todas partes, al nivel de la LGPD/GDPR.

### 9.5 Niveles de conservación

| Nivel | Qué guarda | Por defecto | Límites |
|---|---|---|---|
| Operacional | Cuerpos de mensajes, adjuntos, respuestas del trabajo de campo, datos de GOTV, bitácoras de turno, cuerpos de prompts y respuestas | 2 años | De 90 días a 5 años; lo fija el Administrador de la organización |
| Cumplimiento | Donaciones, recibos, documentos fiscales, declaraciones presentadas | Según la ley local | De 5 a 10 años; no se puede borrar antes del mínimo legal |
| Registro de auditoría | Solo metadatos de la acción, incluidos los de las llamadas a modelos | Indefinido | No se puede borrar |
| Reversión de importaciones | Deshacer importaciones | 30 días | De 7 a 90 días; expira sola |

Una solicitud de eliminación purga el contenido operativo y conserva el esqueleto de metadatos; una retención por cumplimiento bloquea la purga hasta que pase el mínimo legal. Los expedientes de la investigación de la oposición expiran al final del ciclo electoral.


---

## 10. Sin conexión y sincronización

**Decidido.** El trabajo de campo, la inscripción de votantes, el registro de entrada a eventos, el puerta a puerta de GOTV y los resultados de los observadores electorales funcionan por completo sin conexión. Todo lo demás necesita conexión y se degrada de forma visible —atenuado, con un distintivo de sin conexión, nunca oculto. Las jornadas de llamadas, los envíos de salida, los paneles, la incorporación y el activismo no funcionan sin conexión, y tampoco ninguna superficie del arnés.

El modelo es event sourcing (el estado se deriva de un registro inmutable de eventos): cada modificación es un evento inmutable (quién, qué, cuándo, desde qué dispositivo); el estado es una vista materializada; los eventos se reproducen en el servidor en orden y con idempotencia; el registro de eventos es el registro de auditoría. En el dispositivo: SQLite con SQLCipher, con la llave derivada del token de sesión de campo y destruida al terminar la sesión o al revocarla. Al dispositivo van solo datos operativos —nombre, dirección, edad, resultado del contacto anterior, guion—, nunca notas, puntajes, donaciones, identificaciones ni historial de comunicaciones. Una lista de recorrido tiene de 50 a 200 direcciones; las teselas de mapa se precargan para el territorio más un margen de 500 m.

El protocolo: descarga antes del turno (lista de recorrido, guion, lista del equipo, punto de control) → cola local durante el turno, que empuja y trae cambios cuando hay conexión → sincronización final al terminar el turno, evento de turno, borrado. Las listas de recorrido se actualizan por push del servidor a los dispositivos conectados (los votantes que ya votaron salen de la lista), con deslizar para actualizar como alternativa de reserva. Cinco estados de conectividad —Conectado, Desactualizado, Sincronizando, Sin conexión, Error—, con la marca de tiempo de la sincronización siempre visible en modo de campo, en ámbar después de 12 minutos sin conexión, y niveles de desactualización de los registros a una hora, un día y una semana. La sincronización es consciente de la batería. Los duplicados de registro de entrada sin conexión se resuelven a favor de la marca de tiempo más temprana, y el duplicado queda registrado. En el bus, los consumidores duraderos permiten que una instancia que estuvo sin conexión se ponga al día.


---

## 11. Seguridad

**Decidido** salvo donde se marque.

**Modelo de amenazas.** Cinco niveles de actor: actores estatales (interceptación, requerimiento legal a los proveedores de internet, acceso a la nube, spyware de la clase Pegasus, incautación de dispositivos) como la amenaza que lo define todo; actores geopolíticos no estatales; oponentes políticos, mediante ingeniería social, personas con acceso legítimo y filtraciones; actores criminales; amenazas internas entre el personal, los voluntarios y las organizaciones afiliadas. El arnés es una superficie de ataque, no un nivel ([§ 3.5](#35-seguridad)). Principios: asumir la brecha, reducir el radio de impacto, recolectar lo mínimo, cifrar todo, auditar todo, privado por defecto, datos e infraestructura soberanos, ningún punto único de compromiso.

**Niveles de aislamiento**, elegidos en el aprovisionamiento, con subida de nivel sin tiempo de inactividad por migración:

| Nivel | Implementación |
|---|---|
| Estándar | Contenedores y espacio de nombres dedicados en un clúster de Kubernetes compartido; instancia de base de datos separada |
| Reforzado | Grupo de nodos dedicado o clúster separado; base de datos separada |
| Máximo | Cuenta de proveedor de nube separada; pueden exigirse passkeys vinculados al dispositivo; aceptación de la salida del perímetro para cada servicio central |
| Autoalojado | La infraestructura propia del cliente; las llamadas remotas a servicios centrales desactivadas por defecto |

La protección de metadatos es un eje aparte: Moderada por defecto (registros de acceso detallados purgados según un calendario, analítica agregada, metadatos guardados aparte del contenido) y Agresiva como opción que el cliente activa (relleno de tráfico, ofuscación temporal, registro mínimo, acceso por Tor, domain fronting, modo de coacción: un passkey secundario abre una vista señuelo saneada y alerta en silencio a los contactos de confianza y al Administrador de la organización).

**Llaves.** Una llave maestra de la plataforma, respaldada por HSM, está por encima de las llaves por instancia. BYOK es el valor por defecto: el cliente genera su llave maestra en el dispositivo de un Administrador de la organización, hace una copia de seguridad con el reparto de secreto de Shamir (N partes, umbral K, como QR o tarjetas imprimibles), y la llave nunca toca la infraestructura de la plataforma. Las llaves gestionadas, guardadas en Vault, son la opción que el cliente activa. Cifrado de sobre: llaves de cifrado de datos por tabla o por campo, cifradas con la llave maestra del cliente y guardadas junto a los datos; llaves de mensajería para la mensajería de extremo a extremo. Las llaves de contrato ([§ 7](#7-entre-organizaciones)) las tienen solo los miembros. La rotación es decisión del cliente, con avisos ante eventos de seguridad y un recordatorio a los doce meses; vuelve a cifrar solo las DEK. Perder una llave BYOK significa datos irrecuperables, por diseño. No hay llave del servicio de identidad ni llave de federación.

**Transporte y almacenamiento.** TLS 1.2 o posterior, con preferencia por 1.3, HSTS, fijación de certificados en móvil, TLS mutuo entre servidores. Cifrado a nivel de almacenamiento en todas partes, más cifrado a nivel de aplicación en los campos de alta sensibilidad.

**Autenticación.** Passkeys por defecto, sincronizados en la nube por debajo del nivel Máximo y vinculados al dispositivo en ese nivel; TOTP como opción que la organización activa en Reforzado y Máximo; un enlace mágico como alternativa de reserva automática por debajo de Android 9, iOS 16 o Chrome 109; contraseña con argon2id solo para casos heredados; sin inicio de sesión con redes sociales. Tokens de acceso de corta duración que llevan cuenta, instancia, plantillas de rol y ámbitos, validados contra el servicio de identidad propio de la instancia en cada solicitud; duración de sesión según el rol; revocación remota inmediata; un token de la duración del turno validado localmente para el modo de campo. Recuperación por contactos de confianza en 24 horas. Las operaciones destructivas (eliminar la organización, revocar todas las llaves de API, bajar el nivel, quitar la última integración crítica) requieren a un segundo Administrador de la organización, o un período de espera de 48 horas con confirmación por correo en las organizaciones con un solo administrador.

**Autorización.** Plantillas de rol apilables (aditivas; las revocaciones explícitas ganan) cruzadas con ámbitos —geográfico, de equipo, de campaña—, aplicadas del lado del servidor en la capa de consulta en cada solicitud, con las decisiones registradas.

**Mensajería de extremo a extremo.** Los mensajes directos y los grupos internos van cifrados de extremo a extremo por defecto (Signal Protocol o equivalente); los pares de llaves del dispositivo se generan en la incorporación, las llaves públicas se registran en el servicio de identidad, las llaves privadas nunca salen del dispositivo, y a un dispositivo nuevo lo autoriza uno existente. La custodia de llaves a nivel de organización es una opción que la organización activa, se revela en la interfaz, y es la única manera de tener búsqueda de texto completo; sin ella, la búsqueda es solo de metadatos más una caché local. Las difusiones van cifradas del lado del servidor con la llave de sobre de la instancia, se revelan como tales y no admiten respuestas. Sin acuses de lectura; sin mensajes que desaparecen.

**Operaciones y divulgación.** La respuesta a incidentes avisa a los clientes afectados en horas —un primer aviso incompleto es aceptable—, por varios canales, con una firma externa de análisis forense preacordada. Divulgación responsable desde el primer día, un programa de recompensas por vulnerabilidades después del piloto. Los dispositivos de los voluntarios reciben advertencia sin bloqueo ante indicios de compromiso; la atestación de dispositivos del personal es una opción que se activa por organización o por rol. El código de la aplicación, los modelos de datos, las API, la criptografía, los clientes y la autorización son de código abierto; la configuración de monitoreo, los detalles antivigilancia, la automatización del aprovisionamiento y los manuales de operación no. Constitución en una jurisdicción con protección fuerte de la privacidad (Estonia o Suiza son las candidatas), con la imposibilidad arquitectónica de cumplir como primera línea (BYOK), un warrant canary y un informe anual de transparencia.

**El acceso del operador** está **Abierto**. La especificación de seguridad decidió un acceso de lectura silencioso y registrado a los datos del cliente para el soporte y la depuración del equipo de la plataforma. La decisión del contrato de intercambio prevalece sobre eso para cualquier dato contratado o compartimentado, donde la plataforma no tiene ninguna vía de lectura. La ADR-022 propone que los operadores queden acotados al carril que operan, y deja sin decidir el acceso de Onda Corta y qué se les dice a los clientes sobre quién opera la infraestructura compartida. Hasta que eso se resuelva, la regla de ninguna vía de lectura rige dondequiera que exista un contrato, y el resto queda como está escrito.


---

## 12. Cumplimiento

**Decidido** salvo donde se marque. Diseñar primero para la jurisdicción más estricta; cumplimiento arquitectónico antes que política; asesoría legal local antes de cada lanzamiento.

| Restricción | Enunciado |
|---|---|
| Roles | La plataforma es encargada del tratamiento; el cliente es responsable. Un DPA por cliente; una lista de subencargados que cubre alojamiento, correo, pagos y proveedores de modelos; una plantilla de DPIA. |
| Derechos del interesado | Acceso por exportación autogestionada; corrección; eliminación mediante un flujo de solicitud con retenciones por cumplimiento que decide el cliente, con orientación por jurisdicción y temporizadores de SLA; portabilidad en JSON y CSV; oposición; retiro del consentimiento en un clic. El cliente atiende cada solicitud de un simpatizante; la plataforma aporta las herramientas. |
| Transfronterizo | Los datos del cliente se quedan en su país por defecto. El intercambio dentro de una alianza que cruza una frontera necesita cláusulas contractuales tipo o equivalentes y una evaluación de impacto de la transferencia. Un prompt a un modelo que lleva datos personales a un endpoint externo es una transferencia ([§ 3.6](#36-cumplimiento)). Los datos compartimentados nunca cruzan. |
| Decisiones automatizadas | Ninguna con efecto legal o similarmente significativo. Sin filtrado automático de contenido. |
| Consentimiento | Por canal y por finalidad, con valores por defecto inteligentes según el contexto del alta; verificado al momento del envío; la baja en un clic tiene efecto inmediato; un registro de auditoría del consentimiento. Consentimiento previo, expreso y por escrito de la TCPA en Estados Unidos y Puerto Rico; CAN-SPAM; LGPD sin casillas premarcadas; consentimiento explícito separado y consentimiento de los padres para menores bajo la PDPA; avisos de la DPDPA en inglés o en un idioma del Octavo Anexo. |
| Período de campaña | Fechas de inicio y fin por cliente; restricciones de canal por jurisdicción; aplicación estricta por defecto, con advertencias seleccionables. |
| Avisos legales | Texto «Paid for by» de la jurisdicción añadido automáticamente, configurable, con verificación de presencia en el contenido público de salida y registros conservados. |
| Contribuciones extranjeras | Dos niveles: lo claramente no elegible se bloquea en el pago, en tiempo real; los casos límite (diáspora, doble ciudadanía, información incompleta) quedan en retención en custodia para aprobación manual. Se recaban nacionalidad y residencia. |
| Límites de contribución | Verificaciones en tiempo real; umbrales para anónimos; empleador y ocupación donde se exijan; las donaciones a la alianza se reportan como donaciones repartidas. |
| Reportes | Generadores integrados para las jurisdicciones prioritarias, la FEC primero; exportación estructurada en todas partes desde el primer día; módulos de reporte por jurisdicción detrás de un adaptador. |
| Acceso legal | Responder que la plataforma no posee las llaves; remitir a la autoridad al cliente; impugnar la base jurídica de todos modos; avisar al cliente salvo orden de confidencialidad; contarlo en el informe de transparencia. |
| Corporativo | Una sola entidad en la jurisdicción de constitución, con filiales donde un mercado lo exija (India bajo la FCRA, probablemente; Brasil bajo el TSE, posiblemente). |

Por mercado, las decisiones vinculantes son: **Puerto Rico** — los regímenes de la FEC y de la CEE, la prohibición a los nacionales extranjeros, el desglose por encima de $200 con empleador y ocupación, la TCPA y el CAN-SPAM, el aviso de brecha de la Ley 111-2005; **Brasil** — gestión de canales según las reglas del TSE, que las aplica (límites de volumen, restricciones de contenido, sin envíos masivos por WhatsApp) solo durante el período de campaña configurado, la LGPD con la opinión política como dato sensible, reportes en tiempo real a DivulgaCandContas, sin donaciones corporativas, PIX; **Tailandia** — advertencias visibles de lesa majestad (un delito penal grave en Tailandia) con el cliente como responsable y sin filtrado automático, la PDPA, y BYOK más el nivel agresivo de metadatos porque el Computer Crime Act puede exigir las llaves por vía legal, PromptPay; **India** — posicionamiento como proveedor de tecnología bajo la FCRA, que requiere una opinión legal india formal antes de cualquier piloto, la DPDPA, aplicación del Model Code of Conduct en el período de campaña, datos localizados en India, BYOK frente a las exigencias de descifrado de la sección 69 del IT Act, UPI; **Líbano** — el GDPR como línea base contractual, los topes de gasto y la declaración a los 60 días de la elección de la Ley 44/2017, efectivo y OMT, y la opción autoalojada y el nivel agresivo como esenciales.


---

## 13. Servicios centrales y constructores

**Decidido.** Cuatro servicios centrales corren del lado de la plataforma para un cliente por llamada, bajo las credenciales, las llaves y los contratos de ese cliente, y no conservan nada entre llamadas: código compartido, nunca estado compartido. El resultado aterriza donde digan los contratos del cliente. Las encuestas que un cliente encarga por su cuenta son datos del cliente y nunca entran en ningún corpus compartido. Los datos públicos son lo único que puede compartirse, dentro de un país, y solo los datos: las consultas se acotan al cliente y nunca se agregan.

| Servicio | Hace | Lee | Resultado | Calendario |
|---|---|---|---|---|
| Captura | Recoge prensa publicada, medios de difusión (TV, radio, pódcasts; transcritos), cuentas públicas de redes sociales, encuestas publicadas | Solo fuentes públicas; nunca mensajería cerrada | La bandeja de monitoreo del cliente | Condicionada al sondeo de corpus de la Iteración 0; menos del 30 % de cobertura alcanzable en Brasil la elimina |
| Análisis | Análisis electoral sobre resultados publicados; entrega de investigación de la oposición y de hallazgos de investigación propia | Resultados publicados; hallazgos de investigación, nunca compartidos | El cliente; la investigación, en el compartimento que nombre su contrato | Investigación en las Iteraciones 4–6; análisis electoral sin fecha |
| Constructores | Producen borradores de texto, imágenes o video a partir del encargo de una persona | Solo el encargo, los puntos de mensaje seleccionados y los recursos adjuntos; sin vía hacia contactos, registros de votantes, mensajes, donaciones ni compartimentos | Un borrador en la instancia del cliente, marcado como generado, que entra al flujo de aprobación de su tipo | Texto en la Iteración 7; imagen y video aceptados en los mismos términos |
| Transporte por canal | Envíos por correo, SMS y WhatsApp; distribución a cuentas de redes sociales | Los mensajes propios del cliente | El destinatario, después de las tres capas del momento del envío | Especificado |

**Los constructores** no tienen ninguna de las características condicionadas del arnés: los invoca una persona, leen lo que se les entrega, devuelven un borrador y nunca un envío, no tienen credencial de transporte por canal, no afirman ningún hecho ni cifra que no esté en su material de origen, y cada llamada se mide. Dos condiciones aplican a imagen y video: una persona real e identificable puede retratarse solo con el consentimiento documentado de esa persona, registrado y adjunto al recurso; los medios generados que se publican llevan metadatos de procedencia (generado, modelo, fecha) y una identificación visible dondequiera que muestren a una persona real o la ley lo exija; un carril puede exigir más. La *edición* de video sigue siendo externa; un video generado es un archivo terminado que entra al redactor como una subida.

Costos medidos: transcripción por minuto, cargos por mensaje de las pasarelas, inferencia y generación. El correo autoalojado tiene costo fijo. Disponibilidad por nivel: Estándar y Reforzado tienen todo; Máximo tiene los servicios que cruzan el perímetro solo con una aceptación explícita; Autoalojado los tiene desactivados por defecto.


---

## 14. El flujo de contenido

**Decidido.** Cada pieza de contenido —publicación, comunicado, aviso a medios, declaración, correo— pasa por `pendiente → borrador → en revisión → cambios pedidos → aprobado → publicado`. Un pedido de cambios devuelve la pieza y exige un comentario; abre una ronda, y el recurso de cada ronda se guarda como una versión y se muestra junto a la anterior con las diferencias marcadas. Dos plantillas de personal por defecto: un **Editor** revisa, pide cambios y puede escalar a un Aprobador sin pasar la pieza a aprobación; un **Aprobador** da la aprobación final, o pide cambios o rechaza. Donde la organización así lo disponga, el candidato es el aprobador final. La aprobación en bloque funciona como para las publicaciones programadas. La aprobación es obligatoria por defecto; un Administrador de la organización puede relajarla, y existe una excepción de emergencia, que queda registrada. Publicar es la acción de una persona o la programación de una persona; una versión nueva anula una aprobación anterior, y una pieza sin aprobar a su hora no sale. Los borradores del constructor entran como cualquier otra pieza. Los recursos versionados son el núcleo de una biblioteca compartida de contenidos y están en la primera construcción. **Abierto:** si una persona puede aprobar desde WhatsApp sin ningún agente de por medio.


---

## 15. Conectores y sincronización con terceros

**Decidido:** el CRM del Core se sincroniza en las dos direcciones con herramientas de terceros; NationBuilder primero; por CSV primero, para traer al MVC; las reglas y los conectores viven en el Core. La sincronización no es un módulo; un conector vive en el centro de integraciones, se activa por organización, tiene solo su propia credencial, que saca de Vault, y nunca toca la base de datos directamente.

*Propuesto:* **Fase A**, el CSV de ida y vuelta: importar la exportación de personas de NationBuilder por la cadena de importación que ya existe, con un mapeo que se guarda una vez; exportar los cambios como un CSV que NationBuilder pueda importar, con `nationbuilder_id` como clave; sin API, sin aplicación OAuth ni credenciales guardadas. **Fase B**, sincronización por API: el mismo mapeo, corrido de forma continua por webhooks o por sondeo periódico con cursores incrementales. Reglas *propuestas*, que viven en el CRM del Core: un mapa de identificadores externos por persona; sugerir y confirmar para los registros que entran, nunca una fusión automática; un sistema de referencia elegido por campo al conectar; los conflictos se guardan en los dos lados y se marcan; consentimiento asimétrico: una baja o un `do_not_contact` cruza en las dos direcciones, gana el valor más restrictivo y un consentimiento expreso nunca pasa por encima de una baja más reciente; campos incluidos con denegación por defecto (`support_level`, `tags` y los campos cifrados se quedan fuera a menos que se activen); un campo sincronizado nunca entra a una vista compartida por el hecho de llegar; los datos de salida salen de la frontera de BYOK y exigen la misma aceptación explícita que BYOM; cada lote es una entrada de auditoría con el conector como actor.

**Abierto:** Parsons como capa de conectores, a la espera de tres comprobaciones: `Verificar:` que Parsons tiene un conector de NationBuilder y qué cubre (solo personas, o también donaciones y eventos); `Verificar:` la licencia de Parsons; `Verificar:` los límites de solicitudes de la API de NationBuilder y qué cubren sus webhooks. El alcance de Parsons se centra en Estados Unidos, y los otros cuatro mercados necesitarían conectores que no tiene. También abierto: si la mitad de salida de la Fase A entra al piloto de solo ingesta, y una prueba técnica de comprobación sin fecha (una ida y vuelta real con una exportación del MVC, y después la supresión mutua entre dos instancias sobre el bus).


---

## 16. Comercio y precios

**Decidido.** La capa de plataforma tiene un **catálogo de servicios** (servicio, países, niveles de aislamiento, proveedor, precio unitario trasladado, si los datos salen del perímetro). Activar un servicio crea un **derecho de uso** para ese cliente, con una credencial acotada al cliente y al servicio y un **tope de gasto** (un aviso y un corte). Antes de activar, el cliente ve el precio unitario, el proveedor y una estimación con números; nada viene activado por defecto. Cada llamada emite un **evento de uso** —cliente, servicio, unidad, cantidad, costo del proveedor, actor, contrato—, solo metadatos. Un **estado de cuenta** mensual desglosa cada servicio por unidades y por costo, y muestra el costo, el margen y la comisión en líneas separadas.

**El precio es una regla del carril, no del Core.** El Core mide el costo del proveedor por llamada y nada más; el carril aplica su regla como configuración. Greengrass cobra al costo, más la comisión que cubre el costo de vender. Con BYOM, el proveedor del cliente le factura directamente al cliente y nada se traslada. La cero comisión de la plataforma sobre las donaciones sigue en pie; una comisión porcentual tiene que decir sobre qué base, y una base que incluyera el volumen de donaciones revertiría esa decisión y tendría que decirlo.

**Abierto, y no se puede dar por sentado en ninguna cotización, contrato o implementación:** qué incluye el «costo» (solo los cargos de los proveedores, o también una parte del alojamiento y de construir y operar el Core y los módulos); cómo se calcula la comisión (un monto fijo o un porcentaje, y de qué); si el plan gratuito sobrevive, y si incluye alguna asignación medida.


---

## 17. Stack y despliegue

**Decidido** donde la arquitectura lo dice; el framework del backend todavía está por elegir.

| Capa | Tecnología |
|---|---|
| Backend | TypeScript sobre Node.js; framework por definir |
| Frontend | SvelteKit con renderizado en el servidor |
| Móvil | Capacitor envolviendo SvelteKit; una vía nativa en Swift que se mantiene abierta con el diseño con la API primero y un protocolo de sincronización independiente del cliente |
| Base de datos | PostgreSQL por instancia, con PostGIS |
| En el dispositivo | SQLite con SQLCipher |
| Caché | Redis, por instancia o por espacio de nombres |
| Trabajos | BullMQ sobre Redis o Graphile Worker sobre PostgreSQL |
| Eventos | NATS JetStream, un flujo por instancia; `Verificar:` la exportación e importación de flujos entre clústeres |
| Búsqueda | Meilisearch o la búsqueda de texto completo de PostgreSQL |
| Objetos | Compatible con S3; MinIO cuando es autoalojado |
| Secretos | HashiCorp Vault |
| Orquestación | Kubernetes, independiente del proveedor de nube (Rancher o Crossplane); clústeres gestionados donde los haya, k3s donde no; GKE no |
| Infraestructura como código | Terraform u OpenTofu |
| Correo | Haraka o Postfix autoalojado por país (`REVISIT:` un remitente gestionado puede servir para el alfa de Puerto Rico) |
| Mapas | Teselas de OpenStreetMap autoalojadas, geocodificación con Pelias o Nominatim, cálculo de rutas con OSRM, Valhalla o GraphHopper; alternativa comercial de reserva |
| Monitoreo | Prometheus, Grafana, Loki; una página de estado autoalojada |
| Proceso de conectores | *Propuesto:* Python con Parsons en un contenedor en un entorno restringido por instancia, que habla solo con el flujo de eventos |

Un clúster de Kubernetes por país aloja las instancias de ese país más los servicios de plataforma locales (agente de aprovisionamiento, monitoreo). Una plataforma central en la jurisdicción de constitución aloja el retransmisor (solo metadatos de enrutamiento), la administración de la plataforma, la facturación y el orquestador de aprovisionamiento. El aprovisionamiento es totalmente automático y de autoservicio, sin intervención humana. Los clientes autoalojados reciben imágenes de contenedor y charts de Helm con actualización automática y reversión; los parches de seguridad se aplican de inmediato y no se pueden aplazar, las demás actualizaciones se pueden aplazar hasta unas dos semanas; sin telemetría por defecto. URL por defecto `orgname.greengrass.app`, dominios propios por CNAME con Let's Encrypt.

La **API pública** es REST, documentada, versionada, con OAuth2 y CRUD completo acotado por el rol y los ámbitos de quien llama: la misma API que usan los frontends, sin ninguna puerta trasera privada. Límites de solicitudes por instancia y por llave, que el Administrador de la organización puede ajustar, y encabezados `X-RateLimit-*`. **Webhooks** hacia endpoints que configura el cliente, para los eventos de dominio. El **centro de integraciones** le da a cada sistema externo un adaptador por instancia (autenticación, límites de solicitudes, mapeo) con registro de auditoría y estados de la integración (Conectada, Degradada, Fallida; alerta en la app, después correo tras tres fallos, después un banner para las integraciones críticas); los servicios centrales se consumen por el mismo centro. Los **pagos** pasan por una interfaz de adaptadores (crear la intención de pago, procesar, reembolsar, estado, listar, informe de cumplimiento) con Stripe a nivel global más ATH Móvil, PIX, PromptPay, UPI, OMT y efectivo; el cliente es el comerciante registrado y contrata su propio procesador; se aceptan varias monedas y se liquida en una sola, con la tasa de cambio registrada. Los adaptadores de **comunicaciones** cubren el correo autoalojado por país (SPF, DKIM y DMARC por cliente, calentamiento de IP), SMS y WhatsApp independientes del proveedor (Twilio, Vonage, proveedores locales), y la publicación, la programación y la analítica en redes sociales, con copiar y pegar como alternativa de reserva obligatoria. Los **datos electorales** siguen un esquema estándar (centros de votación, candidaturas, límites, resultados) con conectores por jurisdicción donde existan fuentes de datos y con importación por CSV en todas partes.


---

## 18. Requisitos no funcionales

| Área | Requisito |
|---|---|
| Rendimiento en 3G | JavaScript inicial por debajo de 150 KB comprimido con gzip; CSS por debajo de 30 KB; First Contentful Paint por debajo de 2 s; interactivo por debajo de 4 s; fragmentos por ruta por debajo de 50 KB; sin fuentes web |
| Dispositivos | Prioridad móvil; Android de gama baja; el escritorio es la experiencia ampliada; áreas táctiles de 44 px, 56 px en modo de campo |
| Paneles | Sondeo periódico, no WebSockets: 30 s los operativos, 5 min los de campaña, 15 min los administrativos y del candidato; indicador de actualidad obligatorio y actualización manual; en pausa cuando la pestaña no está visible |
| Día de elecciones | Diez veces la carga normal; paneles en menos de 30 s; retraso de sincronización por debajo de 2 min; sincronización cada 30 s con conexión; cargas solo de estado; gana lo más reciente |
| Volumen de eventos | Miles de eventos por día por instancia, no millones por segundo |
| Idiomas | Español, inglés, portugués, tailandés, hindi e idiomas regionales, árabe, francés; tres sistemas de escritura; LTR y RTL con propiedades lógicas de CSS; ICU MessageFormat; traducción asistida por IA con revisión humana, obligatoria para los textos de seguridad, legales, de consentimiento y de donación; idioma negociado desde la preferencia de la cuenta, después el valor por defecto del cliente, después el navegador, después el inglés |
| Accesibilidad | WCAG 2.1 AA; perfiles públicos renderizados en el servidor |
| Conservación de los datos del día de elecciones | 10 años |
| Escala | El electorado de India (más de 900 millones) se nombra como un reto de almacenamiento y rendimiento, todavía sin especificar |


---

## 19. Roles

**Decidido.** Los permisos son plantillas de rol (qué acciones) cruzadas con ámbitos por usuario (geográfico, de equipo, de campaña o sin ámbito); las plantillas se apilan y se suman, y las revocaciones explícitas mandan; las organizaciones pueden definir plantillas propias. Los módulos aportan plantillas a través de sus manifiestos.

| Código | Rol | Ámbito | Puede |
|---|---|---|---|
| OA | Administrador de la organización | Toda la instancia | Todo: personal y roles, ajustes de la organización, todos los datos, facturación, delegación con fecha de vencimiento, designación de voceros, excepción de emergencia para publicar, designaciones para el arnés, política de proveedores |
| — | Adjunto | Casi administrador | Manejar el personal, dirigir las operaciones, ver todos los datos; no la facturación, ni revocar administradores, ni eliminar la organización |
| CD | Director de comunicaciones | Personal | Campañas de correo, SMS y WhatsApp; programación en redes sociales; analítica de participación; plantillas y listas; operaciones de prensa |
| FiD | Director de finanzas | Personal | Formularios de donación y procesadores; informes financieros y exportación; reembolsos y donaciones recurrentes; efectivo; informes de cumplimiento; revisión de fraude |
| FD | Director de campo | Personal | Trabajo de campo y territorios; jornadas de inscripción; jornadas de llamadas y guiones; analítica de campo |
| VC | Coordinador de voluntarios | Personal | Reclutar, aprobar e incorporar voluntarios; turnos, eventos, tareas; mensajes a los voluntarios; horas |
| DM | Gestor de datos | Personal | Importación, exportación y limpieza; el padrón electoral; segmentación; consultas; la cola de revisión de deduplicación |
| — | Editor / Aprobador | Contenido | Editor: revisar, pedir cambios con un comentario, escalar. Aprobador: aprobación final, pedir cambios o rechazar |
| V | Voluntario | Sus propias asignaciones | Turnos, tareas y eventos; herramientas de trabajo de campo y de jornadas de llamadas sin conexión; su propia actividad y perfil. No puede ver los datos personales de otros ni los datos financieros, enviar comunicaciones masivas, exportar ni editar el CRM más allá de sus propios datos de campo |
| TL | Líder de equipo de voluntarios | Su propio equipo, una operación | Lista del equipo, registro de entrada, avance del territorio del equipo, reasignación durante la operación, reporte de problemas, un panel de equipo. No puede crear turnos ni territorios |
| C | Candidato | Curado | Paneles, perfil público, totales de recaudación, agenda, mensajería interna, aprobación del contenido público |
| S | Simpatizante | Sí mismo | Perfil, historial de donaciones, preferencias de consentimiento, confirmaciones de asistencia a eventos públicos, donar |
| — | Administrador de la plataforma | Fuera de toda instancia | Aprovisionar, suspender y dar de baja; facturación entre clientes; monitoreo; despliegues. Sin suplantación. El acceso de lectura está **Abierto** ([§ 11](#11-seguridad)) |

Toda plantilla de rol salvo Simpatizante tiene un coach del rol ([§ 3.8](#38-personas-y-coaches)). El corpus registra un vacío y lo deja: no hay rol para quien dirige un grupo local estable.


---

## 20. El MVP

**Decidido.** El MVP es el Core más el módulo Fideicomiso de coalición, y prueba una sola tesis: que las organizaciones políticas soberanas van a juntar sus datos bajo las reglas correctas. Dos partidos —el MVC, en NationBuilder, y el PIP, cuyas herramientas no se conocen— suben los datos de contacto que ya tienen. La plataforma le muestra a cada uno a quién conocen entre todos y dónde se solapan, sin que ningún miembro vea los registros no solapados de otro. La única funcionalidad es la supresión mutua: un sí o no de «contactado en los últimos N días» por registro, que se consulta antes del envío propio de cada partido. El `support_level` y las `tags` del MVC nunca entran en la vista compartida.

La construcción son unas doce pantallas: autenticación, una puesta en marcha recortada con BYOK, importación, el contrato de intercambio, miembros, el universo compartido, un registro de auditoría multilateral y un libro de contribuciones. Sin migración, sin app de campo, sin modo sin conexión. Se conserva del diseño completo: BYOK, el registro de auditoría inmutable, el event sourcing y el esquema general de contratos detrás de una UI angosta. Gobernanza: sin organización líder; un custodio por miembro; unanimidad para ampliar, decisión unilateral para restringir; el estancamiento es una funcionalidad; la plataforma nunca desempata; una vista compartida, nunca un maestro compartido; una salida ensayada con exportación completa. Las fases van de una etapa manual de Mago de Oz (de noviembre de 2026 a enero de 2027) a la construcción (de febrero a junio de 2027), un piloto en vivo (de julio de 2027 a enero de 2028) y una prueba de retiro (febrero de 2028), con un punto de decisión en marzo de 2028, nunca durante la campaña de 2028. Los criterios de cancelación están predefinidos. La inteligencia de comunicaciones espera a ese punto de decisión, salvo la Iteración 0, el sondeo de corpus en Brasil y en India o Líbano, que corre ahora.

Las capacidades que llevan los demás módulos —trabajo de campo con corte de territorios y guiones con ramificaciones, jornadas de inscripción de votantes, jornadas de llamadas desde los teléfonos propios de los voluntarios, GOTV con puntos de concentración, llamadas de seguimiento, transporte a las urnas y observación electoral, recaudación de fondos con donaciones recurrentes, promesas de donación, cadena de custodia del efectivo y repartos entre alianzas, eventos con registro de entrada sin conexión, operaciones de prensa con comunicados, listas de medios, voceros y registro de cobertura, acciones de activismo y peticiones, mensajería interna cifrada de extremo a extremo con un centro de mando— están especificadas en las especificaciones de dominio y todas son posteriores al MVP.


---

## 21. Preguntas abiertas

Agrupadas según dónde caería la respuesta. Ninguna lleva aquí una recomendación, ni siquiera donde una ADR la ofrece.

**Producto y carriles**
1. Un nombre para el Core, y dónde vive su especificación.
2. El padrón electoral como módulo de Greengrass fuera del Core (la ADR-022 lo recomienda; no está decidido).
3. Qué pasa con los datos de un módulo desactivado.
4. El acceso de los operadores, incluido el de Onda Corta, y qué se les dice a los clientes sobre quién opera la infraestructura compartida.
5. El canal de chat por defecto.
6. Manejo de crisis y Encuestas y sondeos: nombrados en el catálogo, especificados en ninguna parte.

**Precios**
7. Qué incluye el «costo»; cómo se calcula la comisión; si el plan gratuito sobrevive y con qué asignación.

**Coaching**
8. Quién puede escribir un coach: solo el Administrador de la organización, el personal, los líderes de equipo o una alianza para sus miembros sobre el bus. Es también una pregunta de seguridad, porque las instrucciones escritas se confían por designación.
9. Quién escribe y mantiene el conocimiento sobre organización del que se nutren los coaches, y en qué idiomas.
10. Quién paga cuando un voluntario habla con un coach; qué incluye el plan por defecto.

**Identidad y el bus**
11. El registro propio de un donante entre organizaciones; la portabilidad de la cuenta cuando una organización cierra; una baja del intercambio a nivel de persona que obligue a todas las organizaciones.
12. Cruzar personas entre instancias más allá del índice ciego de supresión.
13. `Verificar:` la exportación e importación de flujos de NATS entre cuentas, nodos hoja, clústeres y nubes.
14. La prueba técnica de comprobación (CSV de ida y vuelta del MVC, después supresión entre dos instancias), sin fecha.

**Conectores**
15. Parsons como capa de conectores; `Verificar:` su conector de NationBuilder y qué cubre, su licencia, los límites de la API de NationBuilder y sus webhooks.
16. Si la sincronización de salida de la Fase A entra al piloto.

**Contenido**
17. Aprobar desde WhatsApp sin ningún agente de por medio.

**Artefactos pendientes**
18. La pantalla de ajustes de proveedores; la faceta de canal del visor de auditoría; sus entradas en el inventario de pantallas y en los wireframes; reclasificar por superficie todos los wireframes.
19. Una revisión de conciliación de los documentos que todavía dan por sentada una identidad de plataforma compartida.
20. El framework del backend.

**Seguridad y legal**
21. El calendario de conservación del nivel Moderado de metadatos; la vista señuelo bajo coacción; el plan completo de respuesta a incidentes; los precios por nivel y cualquier nivel mínimo obligatorio.
22. Para el asesor legal: constitución y estructura corporativa, FCRA, inscripción ante el TSE, la defensa jurídica de BYOK, la responsabilidad de la plataforma por el contenido, las obligaciones del DPO, la legalidad del warrant canary, la legalidad del cifrado de extremo a extremo, seguros; los campos de los informes de la CEE.

**Las especificaciones de dominio** llevan sus propias listas abiertas (seguimiento de las papeletas, encuestas a boca de urna, llamadas de voz y video, pauta pagada en redes sociales, servicios de recortes, la base jurídica de la investigación de la oposición, y otras); no se repiten aquí.

---

## 22. Dónde discrepan las fuentes

El corpus marca las contradicciones en vez de arreglarlas en silencio. Estas son las que harían tropezar a quien lea este documento. Este documento no resuelve ninguna; donde tuvo que elegir una lectura para mantenerse coherente, dice cuál y por qué.

| Tema | Una lectura | La otra | Este documento |
|---|---|---|---|
| Canal de chat por defecto | ADR-023 § Costo y canal: «Decidido 2026-11-26»: dentro de la app primero, Telegram o Signal por cliente, WhatsApp nunca se da por sentado | CLAUDE.md lo lista Abierto, no se resuelve | Abierto, siguiendo el registro de fase vinculante |
| Lecturas del Administrador de la plataforma | security.md: acceso de lectura silencioso y registrado para dar soporte | ADR-017: ninguna vía de lectura a los datos contratados, sin excepción de soporte; ADR-022: operadores por carril, abierto | Se reporta como Abierto en § 11, con la regla del contrato en pie donde aplique |
| Organización (*tenant*) frente a cliente | La ADR-018 y harness.md dicen *tenant* | La ADR-022 y la ADR-026 dicen cliente, y la ADR-022 declara equivalentes los dos | Cliente e instancia; *tenant* solo en los nombres del esquema |
| Quién es «GreenGrass» | Las ADR anteriores: el operador y la plataforma entera | ADR-022: el producto; el Core no tiene nombre | «La plataforma» para la capa compartida y su operador; «el proyecto mismo» donde una ADR dice «GreenGrass construye» |
| Constructores de imagen y video | El encabezado de la ADR-020 y § Constructores: aceptados | Tres pasajes del cuerpo de la ADR-020 todavía dicen propuestos y condicionados | Aceptados, según el encabezado y el registro de la revisión de la ADR-018 |
| Coach acotado | Tabla de situación de la ADR-028: decidido | ADR-028 § El coach acotado abre con «Propuesto» | Decidido, según la tabla de situación y CLAUDE.md |
| Capa de contexto frente a fuentes designadas | harness.md: la capa de contexto es una fuente designada entre varias | ADR-028: la capa deja fuera los datos geográficos y el CRM; coaching.md la trata como todo aquello en lo que se apoya un coach | § 3.2 lista la capa de contexto entre las fuentes designadas; § 3.8 la describe por separado |
| Datos de alianza en común | workflows.md y gotv.md describen bolsas de voluntarios fusionadas y universos de alianza deduplicados | mvp.md y ADR-024: una vista compartida, nunca un maestro compartido; marcas, no registros | No se recoge; § 7 y § 20 siguen la ADR-024 |
| Residuo de la identidad de plataforma | workflows.md, geography.md y la localización de system.md todavía dicen «identidad de plataforma» | ADR-025 | No se recoge; la ADR-025 lista la revisión de conciliación como pendiente |
| Dónde vive la supresión mutua | mvp.md: «el primer servicio central de la plataforma» | ADR-024: Entrega del Core, no una entrada del catálogo | Entrega del Core |
| Conservación de la auditoría | La ADR-004 y compliance.md: 10 años uniformes | ADR-016 §4 y system.md: escalonada, metadatos de auditoría indefinidos | Escalonada, según la decisión posterior |
| Fusión automática | ADR-004: sin fusión automática | ADR-016 §83: de 95 % en adelante se fusiona automáticamente, con reversión | La regla de tres niveles |
| El «punto de decisión de la IA» como política de carril | La ADR-022 lo lista entre las políticas que fija el carril | La postura abarca todo el Core después de la revisión | No se lista como configuración de carril |
| La cifra de 70 a 80 % | ADR-023 § Contexto: del trabajo diario del equipo | ADR-023 § Tres superficies: del trabajo del equipo y de la candidatura, no de campo | Se enuncia sin el número |
| El candidato como compuerta | Filosofía de press.md: nada sale al público sin que el candidato lo sepa | ADR-021: un Aprobador puede ser final; existe una excepción de emergencia | El mecanismo de la ADR-021 |
| Funcionalidades de IA anteriores | workflows.md, support.md, geography.md y gotv.md especifican redacción con IA, el concierge, traducción y sugerencias de reasignación sin nombrar el enrutador | ADR-018: toda llamada a un modelo pasa por el enrutador | Rige la regla del enrutador; las cinco funcionalidades quedan como configuraciones acotadas |


