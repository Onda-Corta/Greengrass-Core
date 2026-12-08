# Stack y despliegue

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

Un clúster de Kubernetes por país aloja las instancias de ese país más los servicios de plataforma locales (agente de aprovisionamiento, monitoreo). Una plataforma central en la jurisdicción de constitución aloja el retransmisor (solo metadatos de enrutamiento), la administración de la plataforma, la facturación y el orquestador de aprovisionamiento. El aprovisionamiento es totalmente automático y de autoservicio, sin intervención humana. Los clientes autoalojados reciben imágenes de contenedor y charts de Helm con actualización automática y reversión; los parches de seguridad se aplican de inmediato y no se pueden aplazar, las demás actualizaciones se pueden aplazar hasta unas dos semanas; sin telemetría por defecto. URL por defecto `orgname.<dominio-del-producto>` (no hay dominio escogido), dominios propios por CNAME con Let's Encrypt.

La **API pública** es REST, documentada, versionada, con OAuth2 y CRUD completo acotado por el rol y los ámbitos de quien llama: la misma API que usan los frontends, sin ninguna puerta trasera privada. Límites de solicitudes por instancia y por llave, que el Administrador de la organización puede ajustar, y encabezados `X-RateLimit-*`. **Webhooks** hacia endpoints que configura el cliente, para los eventos de dominio. El **centro de integraciones** le da a cada sistema externo un adaptador por instancia (autenticación, límites de solicitudes, mapeo) con registro de auditoría y estados de la integración (Conectada, Degradada, Fallida; alerta en la app, después correo tras tres fallos, después un banner para las integraciones críticas); los servicios centrales se consumen por el mismo centro. Los **pagos** pasan por una interfaz de adaptadores (crear la intención de pago, procesar, reembolsar, estado, listar, informe de cumplimiento) con Stripe a nivel global más ATH Móvil, PIX, PromptPay, UPI, OMT y efectivo; el cliente es el comerciante registrado y contrata su propio procesador; se aceptan varias monedas y se liquida en una sola, con la tasa de cambio registrada. Los adaptadores de **comunicaciones** cubren el correo autoalojado por país (SPF, DKIM y DMARC por cliente, calentamiento de IP), SMS y WhatsApp independientes del proveedor (Twilio, Vonage, proveedores locales), y la publicación, la programación y la analítica en redes sociales, con copiar y pegar como alternativa de reserva obligatoria. Los **datos electorales** siguen un esquema estándar (centros de votación, candidaturas, límites, resultados) con conectores por jurisdicción donde existan fuentes de datos y con importación por CSV en todas partes.
