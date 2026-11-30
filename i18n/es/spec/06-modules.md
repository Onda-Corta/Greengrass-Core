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
| Monitoreo de radio y TV | Captura (medios de difusión, transcritos), grafo de actores | Condicionado al sondeo de corpus de la Iteración 0; la transcripción es un costo medido |
| Monitoreo de redes | Captura (cuentas públicas) | Condicionado a la Iteración 0; solo cuentas públicas |
| Resumen de prensa | Captura (prensa), constructor de texto | Condicionado a la Iteración 0 |
| Constructor | Constructores, flujo de contenido, plantillas de identidad visual | **Decidido** el 2026-11-30 como módulo. Redacta contenido a partir del encargo de una persona y lleva cada borrador por las rondas de aprobación del [§ 14](14-the-content-pipeline.md). Cubre todo tipo de construcción —artes publicitarios, textos, ilustraciones, video— y su alcance crece con el tiempo. Las imágenes y los videos generados llevan las condiciones de consentimiento y procedencia del [§ 13](13-central-services-and-builders.md) |
| Distribución de contenido | Transporte por canal, flujo de contenido, CRM | Contacto, prensa y redes |
| Manejo de crisis | Monitoreo, libro de afirmaciones, puntos de mensaje | Nombrado, sin especificar |
| Encuestas y sondeos | CRM, transporte por canal | Nombrado, sin especificar; las encuestas propias de un cliente nunca entran al corpus compartido |
| Manejo de eventos y voluntarios | CRM | Registro de entrada en campo |
| Recaudación y pagos | CRM, adaptadores de pago | **Decidido:** un solo módulo con una capa de pagos compartida (los adaptadores) y el manejo de donaciones encima: límites de contribución, informes de financiamiento de campañas, repartos entre miembros de la alianza |
| Operaciones de calle | Padrón electoral, motor sin conexión | Trabajo de campo, inscripción de votantes, GOTV |
| Padrón electoral | CRM del Core | **Recomendado, no decidido** como módulo de Greengrass fuera del Core, que no contiene nada electoral. Hasta que se decida, los datos de votantes se quedan en el registro de la Persona como muestra el [§ 9](09-data-model.md) |
| Análisis electoral | Análisis, Padrón electoral, geografía | Sin iteración asignada |
| Fideicomiso de coalición | CRM, bus, supresión mutua | El MVP ([§ 20](20-the-mvp.md)); alianzas de partidos |
| Investigación de la oposición e investigación propia | Análisis, compartimentos | Revisión legal por país |
| Activismo | CRM, constructor de texto | Páginas públicas |

No son módulos: el Agente de Campaña (una persona más un conjunto de módulos, entre ellos el Constructor) y los conectores.
