# Superficies

*Propuesto* como división; la posición del chat está **Decidida**. Tres superficies llaman a las mismas operaciones que expone la API pública, con las mismas reglas de acceso y la misma auditoría; ninguna es privilegiada, y ninguna superficie tiene una API propia. Las pantallas del producto llegan a esas operaciones en el servidor, llamando al código de cada módulo en vez de hacer solicitudes HTTP a `/api/v1`, así que una pantalla y una herramienta de afuera corren el mismo código (**Decidido**, 2026-12-18). Quien usa el chat no puede hacer nada que la UI de administración le negaría. Los manifiestos declaran qué pone un módulo en cada superficie, y la navegación se arma a partir de los módulos activados.

| Superficie | Para |
|---|---|
| **El chat** | La mayor parte del trabajo diario de una persona del equipo o de una candidatura: aprobar contenido; hacer preguntas; redactar con un constructor; notificaciones y resúmenes del día; actualizaciones sencillas de registros; el resumen de medios; totales de recaudación y conteos de confirmaciones de asistencia. No el trabajo de campo. |
| **La UI de administración** | El trabajo que necesita una pantalla: importaciones y mapeo de columnas; contratos de intercambio y configuración de la coalición; ceremonias de llaves, BYOK y ajustes de seguridad; corte de territorios y mapas; segmentos; deduplicación a escala; informes de cumplimiento; el centro de mando de GOTV; ajustes de módulos y conectores. La mayoría de las 240 pantallas con wireframe vive aquí. |
| **La app de campo** | Trabajo de campo, inscripción de votantes, registro de entrada a eventos, resultados de observadores electorales. La superficie sin conexión. |

**Abierto:** el canal de chat por defecto —dentro de la app, Telegram, Signal, o decidido por cliente. Los términos comerciales de WhatsApp excluyen a los partidos políticos, así que nunca se da por sentado. Ver el [§ 22](22-where-the-sources-disagree.md) para las dos lecturas que hay en el corpus. También se debe: reclasificar por superficie cada pantalla con wireframe.
