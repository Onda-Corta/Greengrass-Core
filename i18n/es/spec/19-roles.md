# Roles

**Decidido.** Los permisos son plantillas de rol (qué acciones) cruzadas con ámbitos por usuario (geográfico, de equipo, de campaña o sin ámbito); las plantillas se apilan y se suman, y las revocaciones explícitas mandan; las organizaciones pueden definir plantillas propias. Los módulos aportan plantillas a través de sus manifiestos.

| Código | Rol | Ámbito | Puede |
|---|---|---|---|
| OA | Administrador de la organización | Toda la instancia | Todo: personal y roles, ajustes de la organización, todos los datos, facturación, delegación con fecha de vencimiento, designación de portavoces, excepción de emergencia para publicar, designaciones para el arnés, política de proveedores |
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
| — | Aprobador del titular | Un titular | *Propuesto aquí.* Los casos y las piezas del titular; aprobar o devolver sus piezas; responder una entrevista de entrada; resúmenes del día sobre el titular. Un candidato que aprueba el contenido de su propia campaña es un caso de este rol |
| S | Simpatizante | Sí mismo | Perfil, historial de donaciones, preferencias de consentimiento, confirmaciones de asistencia a eventos públicos, donar |
| — | Administrador de la plataforma | Fuera de toda instancia | Aprovisionar, suspender y dar de baja; facturación entre clientes; monitoreo; despliegues. Sin suplantación. El acceso de lectura está **Abierto** ([§ 11](11-security.md)) |

Toda plantilla de rol salvo Simpatizante tiene un coach del rol ([§ 3.8](03-the-agent-harness.md#38-personas-y-coaches)). El corpus registra un vacío y lo deja: no hay rol para quien dirige un grupo local estable.
