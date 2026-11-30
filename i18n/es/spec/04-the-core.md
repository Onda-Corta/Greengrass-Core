# El Core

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
| Configuración del producto | Marca, vocabulario, visibilidad del catálogo, reglas de precio, políticas por defecto | *Propuesta* |
| Infraestructura común | Centro de integraciones y conectores; abstracción de IA (BYOM); localización; el motor de sincronización sin conexión; la API pública y los webhooks | Agrupación *Propuesta*; componentes **Decididos** |

El CRM está en el Core porque un solo registro por persona, el consentimiento y la deduplicación sostienen casi todos los módulos, y mantenerlos en un solo lugar es lo que hace que la baja de una persona valga en todas partes dentro de una instancia. Un módulo que no usa el CRM corre igual, con el CRM vacío. Dos primitivas de la inteligencia de comunicaciones están *Propuestas* como Core: el grafo de actores (medios, propiedad, periodistas, analistas) como entidades y relaciones del CRM, y el libro de afirmaciones (afirmación, fuentes, estado de verificación, respuesta aprobada) como una pieza de contenido. El expediente compartimentado sigue siendo propio de un módulo. *Propuesto aquí*, para los módulos del [§ 6.3 al § 6.6](06-modules.md#63-manejo-de-crisis): los titulares como registros del CRM, cada uno con su jurisdicción, para que la designación, el uso y los casos se puedan acotar a uno de ellos; los marcadores de vacío en el almacén de contenido; los ajustes de aprobación del [§ 14](14-the-content-pipeline.md). Si las tareas pertenecen al Core está **Abierto**. Nada electoral vive en el Core; la ubicación del padrón electoral está **Abierta** ([§ 6](06-modules.md)).
