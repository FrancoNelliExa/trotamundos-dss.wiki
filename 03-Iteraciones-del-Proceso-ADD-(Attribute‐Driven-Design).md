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

---

## Iteración 2: Diseño del Módulo Avanzado (Asistente Virtual / Chatbot)

### Paso 1: Objetivo de la Iteración
Diseñar la arquitectura del Asistente Virtual (Chatbot) como primer nivel de soporte interactivo para gestionar reprogramaciones y consultas, asegurando la integración con la agencia preferida del usuario ante incidentes complejos.

### Paso 2: Seleccionar los Drivers de Diseño Relevantes
- **RF-07 (Módulo Avanzado):** Soporte conversacional de primer nivel y delegación a agencias externas.
- **QA-01 (Rendimiento):** Respuesta conversacional fluida sin bloquear el hilo principal de la aplicación.
- **QA-04 (Interoperabilidad):** Integración con APIs de agencias externas para la derivación de casos.

### Paso 3: Elección de Patrones y Tácticas Arquitectónicas
1. **Desacoplamiento del Bot:** El bot operará como un microservicio independiente con su propia API REST, evitando afectar la latencia del panel principal.
2. **Estrategia de Fallback / Derivación:** Cuando el bot detecte intenciones complejas (ej. cancelación con reembolso parcial), generará un token de transferencia y derivará la sesión a la API de la agencia preferida.

### Paso 4: Decisiones de Diseño Resultantes
- Las decisiones formales de esta iteración se documentan en **ADR-002: Arquitectura del Asistente Virtual y Estrategia de Derivación**.

---

## Iteración 3: Tácticas de Rendimiento y Disponibilidad

### Paso 1: Establecer el Objetivo de la Iteración
Diseñar mecanismos de arquitectura para garantizar respuestas web menores a 800ms, First Contentful Paint (FCP) móvil menor a 1.4s y tolerancia a fallas que asegure un uptime del 99.99% (máximo 5 minutos de inactividad mensual).

### Paso 2: Seleccionar los Drivers de Diseño Relevantes
- **QA-01 (Rendimiento/Latencia):** Tiempo de respuesta <800ms en Web y <1.4s FCP en Móvil.
- **QA-02 (Disponibilidad):** Máximo 5 minutos de inactividad no planificada por mes.
- **QA-03 (Escalabilidad):** Soportar picos masivos por cancelaciones o tormentas.

### Paso 3: Elección de Patrones y Tácticas Arquitectónicas
1. **Capa de Caching (Redis):** Se implementa una caché en memoria para las lecturas frecuentes de itinerarios y consultas de estado, reduciendo la latencia de lectura a menos de 50ms y protegiendo la base de datos principal.
2. **Balanceo de Carga y Redundancia:** Despliegue de múltiples instancias de los microservicios detrás de un balanceador de carga con políticas de auto-escalado para absorber picos de tráfico.

### Paso 4: Decisiones de Diseño Resultantes
- Las decisiones formales de esta iteración se documentan en **ADR-003: Estrategia de Caching y Redundancia para Alta Disponibilidad**.

---

## Iteración 4: Seguridad, Interoperabilidad e Internacionalización

### Paso 1: Establecer el Objetivo de la Iteración
Definir la arquitectura de seguridad para la lectura segura de casillas de correo, el control de acceso granular al compartir itinerarios y la preparación del sistema para entornos multi-región.

### Paso 2: Seleccionar los Drivers de Diseño Relevantes
- **QA-04 (Interoperabilidad):** Integración con proveedores de correo, aerolíneas y agencias externas.
- **QA-05 (Seguridad y Privacidad):** Acceso seguro a casillas de correo e itinerarios restringidos.
- **QA-07 (Internacionalización):** Soporte multi-región e idioma.

### Paso 3: Elección de Patrones y Tácticas Arquitectónicas
1. **Autenticación con OAuth2 y JWT:** Delegación de autenticación con proveedores de correo mediante OAuth2 (evitando almacenar contraseñas en texto plano) y emisión de tokens JWT firmados con permisos delimitados (*scopes*).
2. **Enlaces Temporales Firmados:** Generación de tokens únicos de lectura para compartir itinerarios con contactos específicos con fecha de expiración automática.

### Paso 4: Decisiones de Diseño Resultantes
- Las decisiones formales de esta iteración se documentan en **ADR-004: Protocolo de Seguridad y Control de Acceso Granular**.