# Vocabulario

El vocabulario está *Propuesto* en la ADR-022, salvo donde aquello que un término nombra está decidido por sí mismo. Este documento lo usa de principio a fin, y usa **cliente** para la organización e **instancia** para su despliegue; los documentos anteriores dicen *tenant* —organización— para las dos cosas, y los nombres de entidades del [§ 9](09-data-model.md) conservan esa palabra donde el esquema lo hace.

| Término | Significado |
|---|---|
| **Core** | Lo que toda instancia tiene siempre. Headless; nada electoral vive en él; nunca dependiente de un módulo. |
| **Cliente** | Una organización que contrata el producto. Una alianza de partidos es un cliente como cualquier otro; «ligera» significa pocos módulos activados. |
| **Instancia** | El despliegue propio de un cliente: base de datos, aplicación, llaves, servicio de identidad, flujo de eventos, arnés. |
| **Client pack** | **Decidido** el 2026-12-08 como término de la demostración. La forma en que el sitio de demostraciones carga un cliente ([§ 1](01-the-product.md)): el sitio web propio del cliente, que publica sus pautas de marca y su voz (`DESIGN.md`), su base de conocimiento, sus fotos y lo que cada módulo lee de él (`core.json`). El menú del logo de la barra lateral cambia de un client pack a otro; Advocates y el Constructor redactan a partir del que esté cargado, y los dos monitores muestran su caso y su lente ([§ 23](23-what-is-built.md#234-los-client-packs)). Un recurso de presentación, no un mecanismo del producto; *cliente* sigue nombrando a la organización. *Client pack* igual en inglés y en español; masculino: *el client pack*, *los client packs*. |
| **Módulo** | La unidad que un cliente activa y que lista el catálogo. Lo describe un manifiesto. Está hecho de componentes de instancia, de llamadas a servicios centrales, o de las dos cosas. |
| **Componente de instancia** | Código que corre dentro de la instancia. (Los documentos anteriores dicen «módulo interno».) |
| **Servicio central** | Código que corre del lado de la plataforma para un cliente por llamada y no conserva nada entre llamadas: captura, análisis, constructores, transporte por canal. |
| **Constructor** | El módulo que redacta contenido a partir del encargo de una persona: artes publicitarios, textos, ilustraciones, video. Distinto de los *constructores*, el servicio central al que llama. |
| **Advocates** | **Decidido** el 2026-12-11 como módulo. El módulo que trabaja para un titular por el chat: le pregunta el enfoque del día, redacta las piezas del día a partir de la base de conocimiento y lleva cada una por la aprobación ([§ 6](06-modules.md)). A petición, también le pide al Constructor cualquier entregable que este haga y lleva cada pieza por la aprobación del mismo modo (**Decidido** el 2026-12-12). *Advocates* también en español: **Decidido** el 2026-12-12, sin traducir y sin artículo. |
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
| **Titular** | *Propuesto aquí.* La organización o la persona para quien se hace el trabajo: por defecto, el propio cliente; también una candidatura, un comité regional o un portavoz en un partido, o un cliente o una marca de una agencia. Vive en el CRM; la designación, el uso y los casos se pueden acotar a él. |
| **Caso** | *Propuesto aquí.* Una situación que se maneja para un titular, en Manejo de crisis ([§ 6.3](06-modules.md#63-manejo-de-crisis)). |
| **Portavoz** | *Propuesto aquí* como tipo de titular; **Decidido** el 2026-12-12 que una misma persona puede tener los dos usos que siguen. Como titular de tipo `spokesperson`: una persona que habla por el cliente en público, con su propio nombre y su propia voz, y para quien el equipo del cliente redacta y aprueba piezas, como lo hace para una candidatura. Como designación: la persona que el Administrador de la organización nombra para hablar por el cliente en un caso ([§ 6.3](06-modules.md#63-manejo-de-crisis), [§ 19](19-roles.md)). Designar a un titular portavoz en un caso le da a esa persona un papel en el caso y no crea un segundo titular. En español, *portavoz* (**Decidido** el 2026-12-12): *el portavoz* o *la portavoz*. |
| **Marcador de vacío** | *Propuesto aquí.* Una marca visible que deja un borrador donde le falta un dato, en vez de inventarlo ([§ 6.5](06-modules.md#65-trabajo-de-contenido)). |
| **Derecho de uso** | Un registro por cliente y por servicio central, creado cuando un OA lo activa; lleva una credencial acotada y un tope de gasto. |
