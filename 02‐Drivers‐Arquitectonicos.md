# 02. Drivers Arquitectónicos

Los drivers arquitectónicos constituyen los requerimientos funcionales y atributos de calidad que condicionan las decisiones de diseño con ADD.

## 1. Requerimientos funcionales

| ID | Requerimiento |
|---|---|
| RF-01 | Sondear casillas de correo para extraer datos de reservas. |
| RF-02 | Filtrar remitentes y confirmar que son seguros antes del procesamiento. |
| RF-03 | Obtener reservas, actualizaciones y cancelaciones desde APIs externas. |
| RF-04 | Permitir agregar, modificar y eliminar reservas manualmente. |
| RF-05 | Agrupar reservas por viaje y archivar viajes completados. |
| RF-06 | Permitir consultas analíticas sobre tendencias y destinos. |
| RF-07 | Proveer soporte conversacional de nivel uno y derivar casos complejos a la agencia preferida. |

## 2. Atributos de calidad

| ID | Atributo | Requerimiento cuantificable |
|---|---|---|
| QA-01 | Rendimiento | Respuesta web menor a 800 ms; actualización disponible en menos de cinco minutos. |
| QA-02 | Disponibilidad | Como máximo cinco minutos mensuales de inactividad no planificada. |
| QA-03 | Escalabilidad | Soportar 15 millones de cuentas, dos millones de usuarios activos semanales y picos por cancelaciones. |
| QA-04 | Interoperabilidad | Integrarse con correo, proveedores de viaje y agencia preferida mediante contratos definidos. |
| QA-05 | Seguridad y privacidad | Acceso seguro al correo y acceso solo autorizado a los itinerarios compartidos. |
| QA-06 | Evolucionabilidad | Incorporar nuevos medios de transporte sin modificar el modelo central. |
| QA-07 | Usabilidad e internacionalización | Preparar la aplicación para regiones, monedas y formatos de fecha distintos. |

## 3. Escenarios principales de calidad

### QA-01 — Rendimiento

Ante una consulta normal desde web, el sistema debe responder en menos de 800 ms bajo carga habitual. Ante una actualización publicada por un proveedor externo, esta debe estar disponible para el usuario en menos de cinco minutos.

### QA-02 — Disponibilidad

Ante la falla de una instancia o una dependencia no crítica, el sistema debe seguir disponible y equilibrar las solicitudes hacia instancias saludables. El objetivo de indisponibilidad no planificada es de cinco minutos por mes como máximo.

### QA-03 — Escalabilidad

Ante cancelaciones masivas o eventos climáticos que generen un pico superior a la carga habitual, el sistema debe absorber la demanda sin perder eventos ni impedir consultas básicas.

### QA-04 — Interoperabilidad

Ante la incorporación de una aerolínea, hotel o proveedor de correo nuevo, su integración debe realizarse mediante un adaptador y contrato, sin modificar los servicios principales.

### QA-05 — Seguridad y privacidad

Ante un intento de acceso de un usuario no autorizado, el sistema debe rechazar la consulta y evitar mostrar datos personales. Los enlaces compartidos vencidos o revocados deben dejar de funcionar.

### QA-06 — Evolucionabilidad

Ante la incorporación de una nueva modalidad de transporte, el modelo de reserva debe permitir extenderse sin cambios en los viajes existentes ni en las APIs principales.

### QA-07 — Usabilidad

Ante el acceso desde una región distinta, el sistema debe poder mostrar idioma, moneda, zona horaria y formatos regionales compatibles.

## 4. Drivers prioritarios

- Alta prioridad: QA-01, QA-02, QA-03, QA-05 y RF-07.
- Media prioridad: QA-04, QA-06 y RF-01 a RF-05.
- Acotación del prototipo: RF-06 puede implementarse mediante una consulta analítica básica.