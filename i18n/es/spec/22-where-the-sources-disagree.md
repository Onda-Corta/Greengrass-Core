# Dónde discrepan las fuentes

El corpus marca las contradicciones en vez de arreglarlas en silencio. Estas son las que harían tropezar a quien lea este documento. Este documento no resuelve ninguna; donde tuvo que elegir una lectura para mantenerse coherente, dice cuál y por qué.

| Tema | Una lectura | La otra | Este documento |
|---|---|---|---|
| Canal de chat por defecto | ADR-023 § Costo y canal: «Decidido 2026-11-26»: dentro de la app primero, Telegram o Signal por cliente, WhatsApp nunca se da por sentado | CLAUDE.md lo lista Abierto, no se resuelve | Abierto, siguiendo el registro de fase vinculante |
| Lecturas del Administrador de la plataforma | security.md: acceso de lectura silencioso y registrado para dar soporte | ADR-017: ninguna vía de lectura a los datos contratados, sin excepción de soporte; ADR-022: acceso del operador abierto | Se reporta como Abierto en § 11, con la regla del contrato en pie donde aplique |
| Organización (*tenant*) frente a cliente | La ADR-018 y harness.md dicen *tenant* | La ADR-022 y la ADR-026 dicen cliente, y la ADR-022 declara equivalentes los dos | Cliente e instancia; *tenant* solo en los nombres del esquema |
| Quién es «GreenGrass» | Las ADR anteriores: el operador y la plataforma entera | ADR-022: el producto | «La plataforma» para la capa compartida y su operador; «el proyecto mismo» donde una ADR dice «GreenGrass construye» |
| Constructores de imagen y video | El encabezado de la ADR-020 y § Constructores: aceptados | Tres pasajes del cuerpo de la ADR-020 todavía dicen propuestos y condicionados | Aceptados, según el encabezado y el registro de la revisión de la ADR-018 |
| Coach acotado | Tabla de situación de la ADR-028: decidido | ADR-028 § El coach acotado abre con «Propuesto» | Decidido, según la tabla de situación y CLAUDE.md |
| Capa de contexto frente a fuentes designadas | harness.md: la capa de contexto es una fuente designada entre varias | ADR-028: la capa deja fuera los datos geográficos y el CRM; coaching.md la trata como todo aquello en lo que se apoya un coach | § 3.2 lista la capa de contexto entre las fuentes designadas; § 3.8 la describe por separado |
| Datos de alianza en común | workflows.md y gotv.md describen bolsas de voluntarios fusionadas y universos de alianza deduplicados | mvp.md y ADR-024: una vista compartida, nunca un maestro compartido; marcas, no registros | No se recoge; § 7 y § 20 siguen la ADR-024 |
| Residuo de la identidad de plataforma | workflows.md, geography.md y la localización de system.md todavía dicen «identidad de plataforma» | ADR-025 | No se recoge; la ADR-025 lista la revisión de conciliación como pendiente |
| Dónde vive la supresión mutua | mvp.md: «el primer servicio central de la plataforma» | ADR-024: Entrega del Core, no una entrada del catálogo | Entrega del Core |
| Conservación de la auditoría | La ADR-004 y compliance.md: 10 años uniformes | ADR-016 §4 y system.md: escalonada, metadatos de auditoría indefinidos | Escalonada, según la decisión posterior |
| Fusión automática | ADR-004: sin fusión automática | ADR-016 §83: de 95 % en adelante se fusiona automáticamente, con reversión | La regla de tres niveles |
| La cifra de 70 a 80 % | ADR-023 § Contexto: del trabajo diario del equipo | ADR-023 § Tres superficies: del trabajo del equipo y de la candidatura, no de campo | Se enuncia sin el número |
| El candidato como compuerta | Filosofía de press.md: nada sale al público sin que el candidato lo sepa | ADR-021: un Aprobador puede ser final; existe una excepción de emergencia | El mecanismo de la ADR-021 |
| Manejo de crisis | ADR-022: nombrado, sin especificar; descrito como el flujo del libro de afirmaciones, del ataque al punto de mensaje | Este documento: un caso construido a partir de un documento de entrada, con el libro de afirmaciones dentro | El § 6.3 propone lo segundo como algo que incluye lo primero, marcado *Propuesto aquí*; el corpus todavía no lo registra |
| Funcionalidades de IA anteriores | workflows.md, support.md, geography.md y gotv.md especifican redacción con IA, el concierge, traducción y sugerencias de reasignación sin nombrar el enrutador | ADR-018: toda llamada a un modelo pasa por el enrutador | Rige la regla del enrutador; las cinco funcionalidades quedan como configuraciones acotadas |
