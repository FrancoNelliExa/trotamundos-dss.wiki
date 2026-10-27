# 03. Iteraciones del Proceso ADD (Attribute-Driven Design)

## Iteración 1: Estructura General y Elección del Estilo Arquitectónico

### Paso 1: Establecer el Objetivo de la Iteración
Definir la estructura de alto nivel del sistema "Trotamundos" para garantizar la escalabilidad masiva (15M de usuarios), la baja latencia (<800ms) y la capacidad de procesar correos de forma asíncrona sin bloquear la interfaz.

### Paso 2: Seleccionar los Drivers de Diseño Relevantes
* **QA-01 (Rendimiento/Latencia):** Tiempo de respuesta <800ms en Web y <1.4s FCP en Móvil.
* **QA-03 (Escalabilidad):** Manejo de 15 millones de cuentas y picos de uso ante disrupciones de viaje.
* **RF-01 (Procesamiento de Correo):** Escaneo y sondeado asíncrono de emails.

### Paso 3: Elección de Patrones y Tácticas Arquitectónicas
Se selecciona una **Arquitectura Orientada a Eventos**¹ combinada con microservicios desacoplados:
1. **API Gateway / Proxy:** Punto de entrada único para clientes Web y Móviles para garantizar baja latencia y autenticación unificada.
2. **Servicio de Procesamiento de Correo (Asíncrono):** Procesa casillas de correo en segundo plano mediante colas de mensajes sin degradar la experiencia de navegación del cliente.
3. **Servicio de Gestión de Itinerarios:** Administra el CRUD manual de viajes y la vista consolidada.
4. **Servicio de Chatbot (Módulo Avanzado):** Microservicio dedicado para responder consultas de primer nivel y derivar casos complejos.

### Paso 4: Decisiones de Diseño Resultantes
* Las decisiones formales de esta iteración se documentan en **ADR-001: Selección de Arquitectura Orientada a Eventos y Microservicios**.