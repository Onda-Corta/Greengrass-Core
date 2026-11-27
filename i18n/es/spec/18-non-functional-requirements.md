# Requisitos no funcionales

| Área | Requisito |
|---|---|
| Rendimiento en 3G | JavaScript inicial por debajo de 150 KB comprimido con gzip; CSS por debajo de 30 KB; First Contentful Paint por debajo de 2 s; interactivo por debajo de 4 s; fragmentos por ruta por debajo de 50 KB; sin fuentes web |
| Dispositivos | Prioridad móvil; Android de gama baja; el escritorio es la experiencia ampliada; áreas táctiles de 44 px, 56 px en modo de campo |
| Paneles | Sondeo periódico, no WebSockets: 30 s los operativos, 5 min los de campaña, 15 min los administrativos y del candidato; indicador de actualidad obligatorio y actualización manual; en pausa cuando la pestaña no está visible |
| Día de elecciones | Diez veces la carga normal; paneles en menos de 30 s; retraso de sincronización por debajo de 2 min; sincronización cada 30 s con conexión; cargas solo de estado; gana lo más reciente |
| Volumen de eventos | Miles de eventos por día por instancia, no millones por segundo |
| Idiomas | Español, inglés, portugués, tailandés, hindi e idiomas regionales, árabe, francés; tres sistemas de escritura; LTR y RTL con propiedades lógicas de CSS; ICU MessageFormat; traducción asistida por IA con revisión humana, obligatoria para los textos de seguridad, legales, de consentimiento y de donación; idioma negociado desde la preferencia de la cuenta, después el valor por defecto del cliente, después el navegador, después el inglés |
| Accesibilidad | WCAG 2.1 AA; perfiles públicos renderizados en el servidor |
| Conservación de los datos del día de elecciones | 10 años |
| Escala | El electorado de India (más de 900 millones) se nombra como un reto de almacenamiento y rendimiento, todavía sin especificar |
