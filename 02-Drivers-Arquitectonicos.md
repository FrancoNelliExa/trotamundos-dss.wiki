# 02. Drivers Arquitectónicos

Los *drivers* arquitectónicos constituyen el conjunto inmutable de requerimientos funcionales y atributos de calidad que guían y condicionan las decisiones del diseño con ADD.

## 1. Requerimientos Funcionales (RF)
* **RF-01 (Procesamiento de Correo):** Sondear y escanear casillas de correo de usuarios para extraer automáticamente datos de reservas[cite: 2].
* **RF-02 (Filtros y Whitelists):** Filtrar remitentes seguros para el escaneo de mensajes[cite: 2].
* **RF-03 (Integración con Terceros):** Obtener detalles de reservas, actualizaciones y cancelaciones de aerolíneas, hoteles y rentadoras vía APIs estándar[cite: 2].
* **RF-04 (Gestión Manual):** Permitir a los usuarios agregar, actualizar o eliminar reservas manualmente[cite: 2].
* **RF-05 (Ciclo de Vida del Viaje):** Agrupar reservas por viaje y archivar/eliminar automáticamente viajes completados[cite: 2].
* **RF-06 (Analítica de Datos):** Permitir consultas analíticas pesadas sobre tendencias y destinos para su monetización por el equipo de datos[cite: 2].
* **RF-07 (Módulo Avanzado - Chatbot):** Proveer soporte conversacional de nivel 1 para consultas y reprogramaciones, derivando casos complejos a la agencia preferida[cite: 2].

## 2. Atributos de Calidad (Quality Attributes)
* **QA-01 (Rendimiento - Latencia):** 
  * Las actualizaciones de viaje deben reflejarse dentro de los 5 minutos posteriores a su generación externa[cite: 2, 3].
  * Tiempo de respuesta web menor a 800 ms[cite: 2, 3].
  * First-contentful paint (FCP) en app móvil menor a 1.4 segundos[cite: 3].
* **QA-02 (Disponibilidad):** Disponibilidad continua con un tiempo de inactividad no planificado máximo de 5 minutos por mes[cite: 3].
* **QA-03 (Escalabilidad):** Soportar 15 millones de cuentas totales, 2 millones de usuarios activos semanales y picos de tráfico drásticos por disrupciones de viaje o clima[cite: 2, 3].
* **QA-04 (Interoperabilidad):** Integración transparente con APIs de viajes, proveedores de correo y redes sociales[cite: 2, 3].
* **QA-05 (Seguridad y Privacidad):** Acceso seguro a casillas de correo y visibilidad restringida al compartir itinerarios únicamente con contactos autorizados[cite: 3].
* **QA-06 (Evolucionabilidad):** Arquitectura extensible para incorporar nuevos medios de transporte en el futuro, respaldada en contratos e historial de decisiones (ADRs)[cite: 1, 3].
* **QA-07 (Usabilidad e Internacionalización):** Uso de capacidades nativas (GPS) y preparación arquitectónica para operar en múltiples regiones[cite: 3].