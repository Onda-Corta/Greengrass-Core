# Modelo de datos

**Decidido** salvo donde se marque. Los nombres de entidades de abajo son los del esquema y conservan *tenant*.

## 9.1 Nivel de plataforma (solo metadatos; ningún registro de ninguna persona)

| Entidad | Campos clave |
|---|---|
| `TenantRegistration` | entity_type (alliance / party_org / candidate), country, hosting_tier, encryption_model (byok / managed), referencia de llave, affiliations[], billing_info, entitlements[], status |
| `Affiliation` | parent, child, affiliation_type (alliance_member / party_candidate), sharing_contract, billing_mode (member_pays / alliance_pays), status |
| `ServiceCatalogueEntry` | service, countries[], hosting_tiers[], supplier, unit, precio unitario trasladado al costo, allocation_method, data_leaves_perimeter |
| `Entitlement` | tenant, catalogue_entry, referencia de credencial acotada, acknowledged_perimeter_exit, spend_cap, billed_to, status, enabled_by |
| `UsageEvent` | tenant, entitlement, actor (siempre una persona; canal y disparador registran la mediación del arnés), contract_reference, units, supplier_cost, billed_to, occurred_at. Nivel de auditoría; sin contenido |

## 9.2 Nivel de instancia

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
| `ContentItem` | content_type, variants[] {language BCP 47, body, status (draft / ai_generated / human_reviewed / published), reviewed_by}, source_language; rondas y recursos versionados según el [§ 14](14-the-content-pipeline.md) |
| `Principal` | *Propuesto aquí.* kind (self / candidacy / committee / spokesperson / client / brand …), registro del CRM (organización o Person), jurisdicción, versiones del perfil, titular padre |
| `Case` | *Propuesto aquí.* titular, título, descripción, jurisdicción, comité y portavoz (una designación, que puede nombrar a un titular de tipo spokesperson; [§ 2](02-vocabulary.md)), estado (draft / active / closed), documento de entrada (campos, respuestas, vacíos anotados al publicar), enlaces a piezas de contenido, afirmaciones, grupos de palabras clave, informes de investigación y tareas |
| `Task` | *Propuesto aquí*; ubicación **Abierta**. título, persona asignada, fecha de entrega, estado, comentarios, registro enlazado, origen (persona / propuesta confirmada) |
| `AuditEntry` | actor (una persona, o un Administrador de la plataforma en el registro separado de la plataforma), action, entity, diferencia cifrada, ip, device, timestamp; canal y disparador en las acciones mediadas por el arnés |

## 9.3 Reglas de integridad

- **Registro de auditoría completo.** Cada modificación queda registrada; inmutable, imborrable por cualquiera, incluido un Administrador de la plataforma, que tiene un registro inmutable propio y separado. Las lecturas no se registran, salvo sobre registros compartimentados.
- **Deduplicación por cruce compuesto.** Teléfono celular (E.164) como primario, correo como secundario, identificación nacional o electoral como definitiva, nombre más dirección de forma aproximada; pesos por despliegue. Tres niveles: 95 % o más fusiona automáticamente con una entrada de auditoría y una ventana de reversión de 30 días; 70–94 % va a una cola de revisión; menos de 70 % se ignora. Los umbrales se configuran por organización. Sugerir y confirmar es la regla en todo lo demás; la sincronización nunca fusiona por su cuenta.
- **Fusionar y marcar en caso de conflicto.** Los registros en conflicto de dispositivos distintos se conservan los dos y se marcan para el Gestor de datos. Reglas automáticas para lo que no es contencioso: gana la última escritura en los campos simples, fusión aditiva en las interacciones, gana el servidor en las asignaciones, gana el cliente en el trabajo de campo en curso.
- **Exportación completa.** Todos los datos con sus relaciones, en formatos abiertos con un esquema documentado, como garantía contractual de portabilidad. Una exportación de más de 100 registros exige un motivo de una lista fija, que queda registrado.
- **Los segmentos dinámicos** se actualizan al acceder y a diario; la pantalla muestra cuándo.

## 9.4 Clases de datos

Las tres clases del enrutador —pública, personal, compartimentada— y adónde puede ir cada una están en el [§ 3.3](03-the-agent-harness.md#33-el-enrutador-de-modelos). Dos reglas más aplican al almacenamiento: los campos de alta sensibilidad llevan cifrado a nivel de aplicación (un índice ciego para teléfono, correo e identificación nacional; descifrado en lectura para notas, datos de cumplimiento y puntajes de apoyo), y todos los datos políticos se tratan como sensibles en todas partes, al nivel de la LGPD/GDPR.

## 9.5 Niveles de conservación

| Nivel | Qué guarda | Por defecto | Límites |
|---|---|---|---|
| Operacional | Cuerpos de mensajes, adjuntos, respuestas del trabajo de campo, datos de GOTV, bitácoras de turno, cuerpos de prompts y respuestas | 2 años | De 90 días a 5 años; lo fija el Administrador de la organización |
| Cumplimiento | Donaciones, recibos, documentos fiscales, declaraciones presentadas | Según la ley local | De 5 a 10 años; no se puede borrar antes del mínimo legal |
| Registro de auditoría | Solo metadatos de la acción, incluidos los de las llamadas a modelos | Indefinido | No se puede borrar |
| Reversión de importaciones | Deshacer importaciones | 30 días | De 7 a 90 días; expira sola |

Una solicitud de eliminación purga el contenido operativo y conserva el esqueleto de metadatos; una retención por cumplimiento bloquea la purga hasta que pase el mínimo legal. Los expedientes de la investigación de la oposición expiran al final del ciclo electoral.
