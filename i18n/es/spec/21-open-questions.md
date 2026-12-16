# Preguntas abiertas

Agrupadas según dónde caería la respuesta. Ninguna lleva aquí una recomendación, ni siquiera donde una ADR la ofrece.

**Producto**
1. El padrón electoral como módulo fuera del Core (la ADR-022 lo recomienda; no está decidido).
2. Qué pasa con los datos de un módulo desactivado.
3. El acceso de los operadores, incluido el de Onda Corta, y qué se les dice a los clientes sobre quién opera la infraestructura compartida.
4. El canal de chat por defecto. *Respondida solo para Advocates (Pablo, 2026-12-15): chat web y Telegram para todo cliente, WhatsApp activable por cliente solo donde las condiciones de Meta lo permiten, lo que excluye a las organizaciones políticas. Abierta para toda otra superficie.*
5. Encuestas y sondeos: nombrado en el catálogo, especificado en ninguna parte. Manejo de crisis se especifica solo en este documento ([§ 6.3](06-modules.md#63-manejo-de-crisis)), como *Propuesto aquí*.

**Precios**
6. Qué incluye el «costo»; cómo se calcula la comisión; si el plan gratuito sobrevive y con qué asignación.

**Coaching**
7. Quién puede escribir un coach: solo el Administrador de la organización, el personal, los líderes de equipo o una alianza para sus miembros sobre el bus. Es también una pregunta de seguridad, porque las instrucciones escritas se confían por designación.
8. Quién escribe y mantiene el conocimiento sobre organización del que se nutren los coaches, y en qué idiomas.
9. Quién paga cuando un voluntario habla con un coach; qué incluye el plan por defecto.

**Identidad y el bus**
10. El registro propio de un donante entre organizaciones; la portabilidad de la cuenta cuando una organización cierra; una baja del intercambio a nivel de persona que obligue a todas las organizaciones.
11. Cruzar personas entre instancias más allá del índice ciego de supresión.
12. ~~`Verificar:` la exportación e importación de flujos de NATS entre cuentas, nodos hoja, clústeres y nubes.~~ *Descartada el 2026-12-15: el bus corre por HTTPS sin NATS ([§ 7](07-between-organizations.md), ADR-029).*
13. La prueba técnica de comprobación (CSV de ida y vuelta del MVC, después supresión entre dos instancias), sin fecha.

**Conectores**
14. Parsons como capa de conectores; `Verificar:` su conector de NationBuilder y qué cubre, su licencia, los límites de la API de NationBuilder y sus webhooks.
15. Si la sincronización de salida de la Fase A entra al piloto.

**Contenido**
16. Aprobar desde WhatsApp sin ningún agente de por medio.

**Artefactos pendientes**
17. La pantalla de ajustes de proveedores; la faceta de canal del visor de auditoría; sus entradas en el inventario de pantallas y en los wireframes; reclasificar por superficie todos los wireframes.
18. Una revisión de conciliación de los documentos que todavía dan por sentada una identidad de plataforma compartida.
19. ~~El framework del backend.~~ *Respondida el 2026-12-15: Hono para las API y SvelteKit para las pantallas, en un solo servidor Node ([§ 17](17-stack-and-deployment.md), ADR-029).*

**Seguridad y legal**
20. El calendario de conservación del nivel Moderado de metadatos; la vista señuelo bajo coacción; el plan completo de respuesta a incidentes; los precios por nivel y cualquier nivel mínimo obligatorio.
21. Para el asesor legal: constitución y estructura corporativa, FCRA, inscripción ante el TSE, la defensa jurídica de BYOK, la responsabilidad de la plataforma por el contenido, las obligaciones del DPO, la legalidad del warrant canary, la legalidad del cifrado de extremo a extremo, seguros; los campos de los informes de la CEE.

**Funcionalidad propuesta aquí** ([§ 6.3 al § 6.6](06-modules.md#63-manejo-de-crisis))
22. Si las tareas son un módulo o parte del Core.
23. Si una sola tarjeta de confirmación puede confirmar un conjunto de escrituras, como las propuestas que produce un documento de entrada.
24. Dónde corre la investigación a pedido: una operación de lectura declarada sobre contenido web no confiable, una extensión del servicio de Análisis, u otra cosa.
25. Cómo responde una entrevista, o aprueba, alguien del lado del titular sin una cuenta en la instancia.
26. Si el punto de decisión de la Iteración 0 aplica al monitoreo en un mercado donde la captura ya funciona, como Puerto Rico.
27. Los derechos de grabación y redistribución de la radio y la televisión capturadas.
28. Los valores por defecto de cada ajuste de aprobación del [§ 14](14-the-content-pipeline.md).

**Advocates** ([§ 6.2](06-modules.md#62-el-catálogo))
29. Qué cubre el módulo Advocates más allá de su demostración, y si la persona del Agente de Campaña del [§ 3.8](03-the-agent-harness.md#38-personas-y-coaches) es la persona que aporta.

**El panel** ([§ 23.1](23-what-is-built.md#231-el-marco))
30. Quién ve lo que cuestan los modelos. La demostración se lo muestra a la administración del cliente, acotado por el cliente y el titular del selector ([§ 23.1](23-what-is-built.md#231-el-marco)). Si el gasto en modelos es facturación, que el [§ 19](19-roles.md) le da solo al administrador de la organización, o una cifra operativa que ve el personal de cada titular, está abierto.

**Ajustes** ([§ 23.1](23-what-is-built.md#231-el-marco))
31. Cuánto del costo compartido del Monitor de difusión, un solo resumen neutral para todos los clientes, debería cargar cada cliente. La demostración lo muestra entero en la vista de cada cliente.

**Las especificaciones de dominio** llevan sus propias listas abiertas (seguimiento de las papeletas, encuestas a boca de urna, llamadas de voz y video, pauta pagada en redes sociales, servicios de recortes, la base jurídica de la investigación de la oposición, y otras); no se repiten aquí.
