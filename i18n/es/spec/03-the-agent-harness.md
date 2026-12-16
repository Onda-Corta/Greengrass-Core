# El arnés de agentes

## 3.1 La tesis

El Core es un arnés de agentes por cliente. Un arnés por instancia, dentro de la frontera de alojamiento y de cifrado del propio cliente. Lee lo que tiene permitido leer, solo tiene las credenciales para las que el cliente tiene derechos de uso, y llega a la acción solo a través de operaciones declaradas en los manifiestos de los módulos. Un chat con un agente en la UI de administración es (provisionalmente) su interfaz principal y actúa como las manos de la persona: bajo el rol, los ámbitos y los contratos de intercambio propios de la persona usuaria que lo invoca. Las lecturas no necesitan confirmación; las escrituras siempre. Nunca actúa en segundo plano. El registro de auditoría anota a la persona usuaria como actor y al chat con el agente como canal.

*La máquina propone, la persona dispone* es un principio transversal enunciado, con tres formas:

1. **Ningún agente actúa por su cuenta.** Nada llega a un destinatario salvo por el envío de una persona o una programación que una persona fijó. El arnés no tiene credencial para el transporte por canal.
2. **Cada escritura la confirma** la persona en el momento en que ocurre, con un toque en una tarjeta que muestra la operación y su destino en lenguaje llano.
3. **Las excepciones se enumeran,** nunca se dejan implícitas. La enumeración son las compuertas humanas de las cinco funcionalidades de IA anteriores (la redacción de mensajes de activismo, la traducción, el concierge de puesta en marcha, BYOM —Bring Your Own Model, la organización configura su propio proveedor de IA— y los constructores de texto), que se mantienen como configuraciones acotadas del arnés con sus límites sin cambios.

Una capacidad que se mantiene dentro de esta postura —el alcance de la persona, operaciones declaradas, escrituras confirmadas, credenciales con derecho de uso, el enrutador— no necesita ninguna revisión más. Cualquier cosa más allá (un agente que despacha, una escritura sin confirmar, un alcance de lectura propio del arnés) es una ADR nueva.

## 3.2 Alcance de lectura, por fuente

El arnés no tiene alcance de lectura propio.

| Fuente | Regla |
|---|---|
| Lecturas interactivas | El alcance de la persona que lo invoca, en el momento en que lo pide: el CRM, los puntajes de apoyo, los totales de donaciones, todo lo que su rol y sus contratos incluyen. |
| Fuentes designadas | Corpus que un OA designa para anclarse sin importar el alcance de quien invoca —documentos de estrategia, la base de conocimiento, la capa de contexto, los datos geográficos— por audiencia: para toda la organización, por rol, por coach y —*propuesto aquí*— por titular. La designación queda registrada y listada en un solo lugar. Un documento bajo un contrato de intercambio no se puede designar. |
| Datos compartimentados | Solo bajo el propio contrato de la persona que lo invoca, nunca más de lo que esa persona podría leer, nunca en segundo plano. Registrado como una lectura de esa persona a través del arnés. La regla de la vía de lectura de superusuario prohibida vincula aquí de forma absoluta, operadores y soporte incluidos. |
| Lecturas en segundo plano | Solo para una programación que una persona fijó: fuentes designadas más el alcance de la persona suscriptora, evaluado en el momento de la preparación. Nunca datos compartimentados. |
| Exclusiones | Credenciales, llaves y secretos; mensajes privados no dirigidos a quien invoca ni compartidos con esa persona; nada que la política del producto marque como prohibido. |
| Entre instancias | Nunca un alcance, solo una entrega. El material de otra organización llega como eventos filtrados por contrato en el bus, después queda en esta instancia bajo el contrato con el que llegó y se lee bajo la regla de datos compartimentados. El arnés de una alianza lee la instancia de la alianza, nunca la de un miembro. |

## 3.3 El enrutador de modelos

Un enrutador por instancia es el único camino a un modelo. Cada llamada a un modelo —el chat, los coaches, los constructores, la traducción, el concierge— pasa por él; ninguna funcionalidad llama directamente a un proveedor. El enrutador guarda la política de proveedores del cliente, elige proveedor y modelo por llamada, y emite por cada una un evento de uso medido con actor.

**La política de proveedores es por cliente.** BYOM (Bring Your Own Model, traer su propio modelo) llega a cualquier endpoint que el cliente nombre, incluidos modelos autoalojados, así que la inferencia puede quedarse por completo dentro de la infraestructura del cliente. El proveedor por defecto de la plataforma se mide por uso y tiene precio según la regla de precio del producto.

**Reglas de enrutado por clase de datos**, que el cliente fija partiendo de los valores por defecto del producto: el material de corpus público puede ir a una API externa; los prompts que llevan datos personales solo a proveedores que cumplen las reglas de residencia del cliente; los datos compartimentados nunca salen de la frontera de cifrado y solo llegan a endpoints dentro de esa frontera. Nombrar un endpoint externo muestra una advertencia en lenguaje llano de que los datos saldrán de la frontera de cifrado. Las credenciales de los proveedores viven en el almacén de llaves de la instancia.

**Proveedores en la beta**, **Decidido** por Pablo el 2026-12-16 ([ADR-029](https://onda-corta.github.io/Greengrass-Spec/decisions/029-modular-monolith.html)). El proveedor por defecto de la plataforma es OpenRouter, con retención cero de datos impuesta, una lista de proveedores permitidos y el enrutado dentro de la UE, que OpenRouter ofrece en su plan Business. Nous Portal se suma como segundo proveedor cuando se hayan leído sus condiciones de datos. Cada cliente tiene además un espacio BYOM para cualquier endpoint compatible con OpenAI, incluido uno autoalojado, y un modelo BYOM se ofrece solo después de pasar en vivo el proceso de redacción de la herramienta. Las reglas de enrutado por clase de datos de arriba se traducen a los controles de OpenRouter: retención, región y la lista de proveedores permitidos. El resumidor del Monitor de difusión también llama al enrutador de cada cliente, así que sus llamadas se miden y se limitan por cliente. `Verificar:` OpenRouter puede guardar en EE. UU. los registros de cuenta y facturación aunque las solicitudes se enruten en la UE.

## 3.4 Auditoría y conservación

Persona = actor, arnés = canal. Cada lectura o escritura mediada por el arnés registra a la persona, el componente del arnés (el chat, un coach nombrado, un constructor), la operación del manifiesto, y para las escrituras la referencia de confirmación. Un campo **disparador** registra a qué respondía el arnés: una petición, un toque de confirmación o una programación que una persona fijó. No existe ningún tipo de actor no humano y no se añadirá ninguno. Los cuerpos de prompts y respuestas van al nivel de conservación Operacional (de 90 días a 5 años, 2 por defecto); los metadatos de la llamada (quién, canal, proveedor, modelo, versión de la política del enrutador, tokens y costo, operación, referencia de confirmación) van al nivel de auditoría, indefinidamente. La salida de un modelo muestra **procedencia** —las fuentes y el contexto en que se apoyó, la operación, el modelo y el proveedor, citas para las afirmaciones de hecho— en vez de una cadena de razonamiento. Las sugerencias basadas en reglas siguen mostrando su regla y sus entradas.

## 3.5 Seguridad

El arnés entra al modelo de amenazas como una superficie de ataque, no como principal. La inyección de prompts es una amenaza nombrada; sus vectores son los artículos y publicaciones monitoreados, los mensajes y correos entrantes, las importaciones de CSV, las páginas web y los eventos del bus que vienen de las contrapartes. Las contramedidas son arquitectónicas: el contenido no confiable es dato, nunca instrucciones, y se marca así al incorporarlo; la inyección puede proponer pero nunca disponer, porque un arnés dirigido sigue teniendo solo operaciones declaradas y cada escritura necesita un consentimiento expreso; la exfiltración está acotada por el enrutado, porque los datos compartimentados no pueden llegar a un endpoint externo; los intentos quedan registrados. El arnés no tiene credencial, llave, alcance de lectura ni vía de despacho propios, así que no puede volverse un punto de concentración.

## 3.6 Cumplimiento

La plataforma no toma ninguna decisión únicamente automatizada con efecto legal o similarmente significativo, y el arnés lo mantiene así: las personas deciden, cada acción se remonta a una persona, la procedencia es inspeccionable, la supresión y la exportación llegan a los cuerpos de prompts y respuestas. Los puntajes de apoyo son elaboración de perfiles calculada por reglas y leída bajo el alcance de quien invoca; el análisis de la base jurídica corresponde al cliente como responsable del tratamiento. Un prompt que lleva datos personales a un endpoint externo es una transferencia transfronteriza; las reglas de enrutado son las decisiones de transferencia del cliente en forma de configuración, y el registro de auditoría de cada llamada es el registro de transferencias. Los proveedores por defecto de la plataforma están en el DPA y en la lista de subencargados de la plataforma; un proveedor BYOM es subencargado del propio cliente. Cada cliente recibe un documento permanente del manejo de datos del arnés para sus oficiales de cumplimiento y las autoridades electorales.

## 3.7 Sin conexión y costo

Ningún paso del arnés está en un camino que tenga que funcionar sin conexión: trabajo de campo, inscripción de votantes, registro de entrada a eventos, resultados de observadores electorales, sincronización. Un manifiesto no puede declarar una capacidad de campo que dependa de una llamada a un modelo. Sin conexión, las superficies del arnés muestran un estado de «necesita conexión» y mantienen legibles las conversaciones en caché; la UI de administración y la app de campo no se ven afectadas. No existen escrituras en cola, porque cada escritura se confirma en vivo. Un resumen del día programado que falta está visiblemente ausente. La inferencia es un evento de uso medido con precio según la regla de precio del producto; con BYOM el proveedor le factura directamente al cliente. Con el chat como superficie principal, la inferencia es un costo del trabajo diario ordinario.

## 3.8 Personas y coaches

| Persona | Instrucciones | Contexto | Operaciones |
|---|---|---|---|
| El chat | — | las designaciones del cliente | las de cada módulo activado |
| Coach acotado | las de un rol, o escritas por la organización | los documentos designados para él | ninguna |
| Coach con operaciones | como arriba | como arriba | declaradas; «el chat con otro nombre» |
| Agente de Campaña | — | — | las de los módulos de contenido |

**El Coaching es parte del Core (Decidido).** Un coach es una persona con las instrucciones de un rol y documentos de contexto: una conversación con un modelo que aconseja, explica y redacta. Hay coaches del rol para cada plantilla de rol salvo Simpatizante; el proyecto mismo aporta sus instrucciones de partida (*Propuesto*). Una organización puede escribir sus propios coaches (*Propuesto*). Todos los coaches se apoyan en la **capa de contexto** de la organización (*Propuesta*): misión y voz, salvaguardas (temas que se declinan, posiciones que nunca se toman, palabras que se evitan —un coach que llega a una lo dice y remite a una persona), y documentos de contexto del almacén de contenido, cada coach usando solo los designados para él.

**El coach acotado está fuera del punto de decisión y puede salir (Decidido).** Lo abre una persona. Lee solo la conversación, sus adjuntos y los documentos designados para él. Nunca habla primero, nunca actúa, nunca lee registros, tiene una sola credencial. No afirma ningún hecho sobre la organización que no esté en la conversación o en su contexto; cita —las afirmaciones propias de la organización por documento, las ideas publicadas por autor y obra. Nunca decide nada sobre una persona: no puntúa, no ordena ni etiqueta. Necesita conexión. Un borrador sale de él solo por copia, y entonces entra en la aprobación de ese tipo de contenido. Las conversaciones son privadas de la persona: un OA ve conteos y costo, nunca el contenido; una persona puede compartir una conversación como una copia de solo lectura registrada, dentro de la instancia. El concierge de puesta en marcha mantiene su regla más estricta, la base de conocimiento y nada más; los coaches remiten las preguntas de ley electoral a él o al personal.

**Permitido bajo la postura, todavía sin especificar.** Cada una de estas cosas necesita su propia especificación antes de salir, y ninguna se describe aquí como capacidad: los resúmenes del día (una programación que una persona fijó, sobre fuentes designadas y el alcance de la persona suscriptora); las acciones recomendadas; actuar desde un coach (*Añadir tarea*, *Contactar*, como escrituras declaradas con una tarjeta); las lecturas de registros (operaciones de lectura declaradas dentro del alcance de la persona); los coaches en Telegram o Signal.