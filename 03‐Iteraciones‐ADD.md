# 03. Iteraciones del Proceso ADD 3.0 (Attribute-Driven Design)

El método **Attribute-Driven Design (ADD 3.0)**, desarrollado por el *Software Engineering Institute* (SEI) y documentado por Cervantes y Kazman (2016) y Bass et al. (2021, Cap. 20), es un enfoque sistemático y recursivo para diseñar la arquitectura de software. En cada iteración se abordan un subconjunto de drivers prioritarios mediante la selección de patrones y **tácticas arquitectónicas**, instanciando elementos y verificando tradeoffs.

A continuación se detallan las **4 iteraciones formales de diseño**, estructuradas estrictamente en los **7 pasos canónicos del método ADD 3.0**.

---

## 🔁 Iteración 1: Estructura General del Sistema y Desacoplamiento Asíncrono

### Paso 1: Revisar entradas y establecer el objetivo de la iteración (Scope)
* **Entradas analizadas:** Drivers de escala (15M de cuentas, 2M WAU), picos de tráfico en días específicos, necesidad de procesamiento continuo de correo sin bloquear la experiencia web y móvil, y restricciones de nube pública (CON-04).
* **Objetivo de la iteración:** Definir el estilo arquitectónico global del sistema "Trotamundos" y la estructura de componentes de alto nivel para permitir el escalado independiente, desacoplar el procesamiento asíncrono de correo y brindar un punto único de entrada a los clientes.

### Paso 2: Seleccionar los drivers de arquitectura a abordar
1. **QA-03.A (Escalabilidad):** Soportar 15 millones de cuentas, 2 millones de usuarios activos semanales y absorber picos sin degradación.
2. **QA-01.C (Latencia de sincronización):** Ingesta de confirmaciones de viaje y cambios externos visible en $< 5\text{ minutos}$.
3. **RF-01 & RF-03:** Procesamiento automático de correos e integración con APIs de proveedores turísticos.
4. **CON-01:** Soporte de clientes Web y Móviles heterogéneos.

### Paso 3: Elegir elementos a refinar y conceptos de diseño (Patrones y Tácticas)
* **Elemento a refinar:** El sistema Trotamundos en su totalidad (diseño inicial *greenfield*).
* **Estilo y Patrones seleccionados:**
  * **Estilo de Microservicios:** Descomposición funcional en servicios autónomos e independientemente desplegables (Newman, Cap. 1).
  * **Arquitectura Orientada a Eventos (EDA - Event-Driven Architecture):** Comunicación asíncrona mediante un Message Broker con colas de mensajes y tópicos Publish-Subscribe.
  * **Backend for Frontend (BFF):** Separación de compuertas para Web y Móvil (Newman, Cap. 14).
* **Tácticas Arquitectónicas de Bass seleccionadas:**
  * *Manage Event Arrival (Asynchronous Message Queuing):* Desacoplar el escaneo periódico de correos y la notificación de aerolíneas del flujo interactivo web.
  * *Increase Available Resources (Horizontal Scaling):* Permitir que los servicios sin estado (*stateless*) se multipliquen independientemente ante aumentos de carga.
  * *Use an Intermediary:* Incorporación de API Gateway y BFF para aislar clientes de la topología interna de microservicios.
  * *Encapsulate:* Confinar las responsabilidades de dominio dentro de límites de contexto (*Bounded Contexts*).

### Paso 4: Instanciar elementos de arquitectura, asignar responsabilidades y definir propiedades
* **API Gateway & BFFs (Web-BFF / Mobile-BFF):** Autentican el tráfico de entrada, enrutan solicitudes, moldean payloads según el dispositivo y agregan respuestas.
* **Itinerary Service (Servicio de Itinerarios):** Mantiene la agregación de viajes y reservas manuales y automáticas (fuente autoritativa del itinerario).
* **Email Scanner Worker (Servicio Escáner de Correo):** Ejecuta sondeos periódicos asíncronos sobre las casillas de correo autorizadas, filtra remitentes seguros (whitelist) y publica eventos.
* **Message Broker (Cola de Eventos / Bus):** Sistema de colas de mensajes (ej. RabbitMQ / Kafka) que retiene y distribuye eventos `ReservationDetected` y `ItineraryUpdated`.

### Paso 5: Definir interfaces y conectores entre los elementos
* **Clientes $\leftrightarrow$ BFF / Gateway:** Conector síncrono HTTPS / REST (JSON).
* **Gateway $\leftrightarrow$ Microservicios:** Conector síncrono REST / gRPC interno.
* **Email Scanner Worker $\rightarrow$ Message Broker:** Conector asíncrono productor de mensajes (`AMQP` / Kafka Producer).
* **Message Broker $\rightarrow$ Itinerary Service:** Conector asíncrono consumidor con confirmación manual (*ack*) y manejo de reintentos (*dead-letter queue*).

### Paso 6: Verificar y refinar requerimientos y analizar Tradeoffs
* **Verificación de QA-01.C:** Al desacoplar la ingesta mediante colas, los correos se procesan en segundo plano en lotes continuos, cumpliendo holgadamente el plazo de $< 5\text{ minutos}$ sin saturar los servicios web.
* **Verificación de QA-03.A:** La separación en microservicios permite escalar únicamente el grupo de *workers* de correo durante la noche o los servicios de consulta durante los picos dominicales.
* **Análisis de Tradeoffs:** Se gana alta escalabilidad y desacoplamiento temporal, a costa de una mayor complejidad operativa de despliegue, monitoreo distribuido y necesidad de gestionar consistencia eventual entre la llegada del correo y su renderizado.

### Paso 7: Documentar decisiones de diseño
* Decisiones registradas en **ADR-001** (Microservicios y EDA) y **ADR-005** (Patrón BFF). Vistas generadas: C&C preliminar y vista de despliegue de alto nivel.

---

## 🔁 Iteración 2: Asistente Virtual (Chatbot) y Derivación Segura a la Agencia Preferida

### Paso 1: Revisar entradas y establecer el objetivo de la iteración (Scope)
* **Entradas analizadas:** Requerimiento avanzado Opción B (Chatbot de soporte de Nivel 1), necesidad de respuesta interactiva en la conversación, y riesgo de caída o degradación por lentitud en la API externa de la agencia de viajes preferida.
* **Objetivo de la iteración:** Diseñar el servicio de Asistente Virtual conversacional, estableciendo los mecanismos de resolución local de consultas frecuentes y el protocolo resiliente de transferencia de contexto y tickets hacia la agencia preferida.

### Paso 2: Seleccionar los drivers de arquitectura a abordar
1. **RF-08 (Módulo Avanzado - Chatbot):** Resolver consultas frecuentes (check-in, políticas, estado de vuelos) y derivar casos complejos (cancelaciones con reembolso, disputas).
2. **QA-04.A (Interoperabilidad con Agencia Externa):** Integración con el sistema de tickets de la agencia preferida del usuario mediante contratos estandarizados.
3. **QA-02.A (Disponibilidad y Resiliencia):** Evitar que fallos, tiempos de espera prolongados o caídas de la agencia externa dejen colgado al usuario o tumben el chatbot.
4. **QA-01.A (Latencia):** Respuestas conversacionales automáticas en $< 800\text{ ms}$.

### Paso 3: Elegir elementos a refinar y conceptos de diseño (Patrones y Tácticas)
* **Elementos a refinar:** Chatbot Service y su conector con la Agencia de Viajes Preferida.
* **Patrones seleccionados:**
  * **Autonomous Conversational Service:** Servicio autónomo desacoplado del núcleo transaccional de itinerarios.
  * **Circuit Breaker y Timeout (Newman, Cap. 12):** Cortar llamadas síncronas a la agencia externa si esta supera el umbral de latencia o acumula errores $5xx$.
  * **Compensating Action / Fallback:** Respuesta de contingencia al usuario cuando la agencia está inaccesible, encolando el ticket para entrega diferida.
* **Tácticas Arquitectónicas de Bass seleccionadas:**
  * *Detect Faults (Ping/Echo, Exception Monitoring):* Monitorear la disponibilidad de la API de la agencia mediante health-checks periódicos.
  * *Prevent Faults (Removal from Service / Circuit Breaker Open):* Bloquear temporalmente solicitudes a la agencia caída para permitir su recuperación y responder inmediatamente al usuario con un mensaje amigable.
  * *Maintain State Consistency (Idempotency Key):* Enviar un identificador de idempotencia en la derivación para prevenir duplicación de tickets ante reintentos de red.

### Paso 4: Instanciar elementos de arquitectura, asignar responsabilidades y definir propiedades
* **Chatbot Service:** Gestiona sesiones conversacionales activas, clasifica intenciones del usuario (mediante motor de reglas / NLP liviano), consulta el estado del viaje al Itinerary Service y genera tickets de derivación.
* **Agency Circuit Breaker & Adapter:** Componente wrapper que encapsula las llamadas HTTP a la API de la agencia, gestionando timeouts (límite de 3 segundos), reintentos con backoff exponencial y estado del circuito (Closed, Open, Half-Open).
* **Agency Outbox Queue:** Cola de persistencia temporal para derivaciones que no pudieron entregarse sincrónicamente debido a indisponibilidad de la agencia externa.

### Paso 5: Definir interfaces y conectores entre los elementos
* **Cliente $\leftrightarrow$ Chatbot Service:** `POST /api/v1/chatbot/consulta` vía HTTPS.
* **Chatbot Service $\rightarrow$ Itinerary Service:** Consulta interna REST de solo lectura para enriquecer el contexto del viaje del usuario.
* **Chatbot Service $\rightarrow$ Agencia Preferida:** Webhook / REST `POST /api/v1/agencia/derivacion` con payload JSON que incluye `ticketDerivacion`, `usuarioId`, `reservaId`, resumen del caso y encabezado `Idempotency-Key`.

### Paso 6: Verificar y refinar requerimientos y analizar Tradeoffs
* **Verificación de RF-08 y QA-01.A:** Las dudas automáticas se responden localmente en $< 200\text{ ms}$.
* **Verificación de QA-02.A y QA-04.A:** Si la agencia externa falla, el Circuit Breaker interviene en $< 3\text{ segundos}$ informando al usuario que su solicitud fue registrada y será procesada a la brevedad, almacenando el evento en la cola Outbox.
* **Análisis de Tradeoffs:** Aislar el chatbot como microservicio independiente añade una pequeña sobrecarga de red entre el bot y el servicio de itinerarios, pero garantiza que una sobrecarga en el chat jamás afecte la navegación del panel principal.

### Paso 7: Documentar decisiones de diseño
* Decisiones documentadas en **ADR-002** (Microservicio Chatbot) y **ADR-007** (Circuit Breaker y Resiliencia Externa). Vista generada: Diagrama de Secuencia de Consulta y Derivación.

---

## 🔁 Iteración 3: Rendimiento de Lectura, Alta Disponibilidad y Resiliencia en la Nube

### Paso 1: Revisar entradas y establecer el objetivo de la iteración (Scope)
* **Entradas analizadas:** Exigencia estricta de tiempo de respuesta web $< 800\text{ ms}$ (QA-01.A), FCP móvil $< 1.4\text{ s}$ (QA-01.B), y máximo 5 minutos mensuales de indisponibilidad no planificada (QA-02.A, 99.988% disponibilidad).
* **Objetivo de la iteración:** Diseñar la infraestructura de datos y computación para optimizar masivamente las lecturas frecuentes, eliminar puntos únicos de falla (SPOF) y garantizar tolerancia ante caídas de nodos en la nube.

### Paso 2: Seleccionar los drivers de arquitectura a abordar
1. **QA-01.A (Rendimiento Web):** Respuesta en menos de 800 ms bajo concurrencia normal y picos.
2. **QA-01.B (Rendimiento Móvil):** First Contentful Paint inferior a 1.4 segundos.
3. **QA-02.A (Disponibilidad Cuatro Nueves):** Máximo 5 minutos mensuales de inactividad no planificada.
4. **QA-03.A (Escalabilidad Elástica):** Absorber picos masivos de consultas durante cancelaciones en cadena.

### Paso 3: Elegir elementos a refinar y conceptos de diseño (Patrones y Tácticas)
* **Elementos a refinar:** Capa de almacenamiento y acceso a datos del Itinerary Service, balanceo de carga y nodos de cómputo.
* **Patrones seleccionados:**
  * **Cache-Aside con In-Memory Data Store (Redis Cluster):** Almacenar en memoria los itinerarios activos de los 2 millones de usuarios semanales.
  * **Database Read Replicas (Segregación Primario/Réplica):** El nodo primario atiende escrituras; múltiples réplicas atienden lecturas frías que escapan a la caché.
  * **Multi-AZ Redundancy & Autoscaling (Bass, Cap. 17):** Despliegue en al menos dos Zonas de Disponibilidad (AZ) independientes.
* **Tácticas Arquitectónicas de Bass seleccionadas:**
  * *Maintain Multiple Copies of Data (Caching):* Táctica directa para reducir el tiempo de respuesta sirviendo datos precomputados desde memoria RAM ($< 15\text{ ms}$).
  * *Active Redundancy / Spare:* Instancias paralelas de microservicios activas simultáneamente detrás de un Application Load Balancer.
  * *Automated Failover:* Promoción automática de una réplica de base de datos a nodo primario ante falla de hardware.
  * *Degrade Functionality Deliberately:* En caso extremo de caída total de Redis, conmutar transparentemente a la base de datos primaria (*cache miss fallback*).

### Paso 4: Instanciar elementos de arquitectura, asignar responsabilidades y definir propiedades
* **Clúster Distribuido Redis:** Configurado con replicación maestro-réplica y política de desalojo LRU (*Least Recently Used*). Almacena itinerarios en formato JSON con un TTL (*Time-To-Live*) de 15 minutos.
* **Application Load Balancer (ALB):** Distribuye el tráfico entrante de manera equitativa (*round-robin* ponderado) entre instancias saludables verificadas mediante `/health`.
* **Primary SQL Database & Read Replicas:** Base de datos relacional (PostgreSQL) con replicación asíncrona hacia dos réplicas de lectura en zonas de disponibilidad diferentes.

### Paso 5: Definir interfaces y conectores entre los elementos
* **BFF $\leftrightarrow$ Itinerary Service:** Conector REST HTTP/2.
* **Itinerary Service $\leftrightarrow$ Redis Cluster:** Conector TCP Redis RESP de ultra baja latencia ($< 5\text{ ms}$).
* **Itinerary Service $\rightarrow$ Primary DB:** Conexión JDBC/TCP transaccional para operaciones de escritura (`INSERT`, `UPDATE`, `DELETE`).
* **Itinerary Service $\rightarrow$ Read Replicas:** Conexión de solo lectura para cache-misses.
* **Message Broker $\rightarrow$ Itinerary Service (Invalidation):** Conector de eventos para invalidar o refrescar la clave de caché del usuario cuando arriba una nueva reserva por correo o API.

### Paso 6: Verificar y refinar requerimientos y analizar Tradeoffs
* **Verificación de QA-01.A & QA-01.B:** Al resolverse más del 90% de las consultas de itinerario directamente en Redis ($< 20\text{ ms}$ de latencia de backend), la latencia total del navegador se ubica holgadamente en el rango de 150 a 350 ms ($< 800\text{ ms}$). El payload mínimo provisto por el Mobile-BFF garantiza un FCP $< 1.1\text{ s}$ ($< 1.4\text{ s}$).
* **Verificación de QA-02.A:** La caída de una instancia de servicio o de una zona de disponibilidad entera es absorbida por el balanceador en $< 10\text{ segundos}$ sin interrumpir la operación del usuario, cumpliendo con creces la meta de $< 5\text{ min/mes}$ de indisponibilidad.
* **Análisis de Tradeoffs:** Se incurre en el costo de mantener un clúster de caché en memoria y se asume el riesgo de datos temporalmente obsoletos si la invalidación falla; se mitiga asignando TTLs cortos y mecanismos de invalidación reactiva por eventos.

### Paso 7: Documentar decisiones de diseño
* Decisiones documentadas en **ADR-003** (Caché Redis y Redundancia Multi-AZ). Vistas generadas: Vista de Despliegue en la Nube y Vista C&C refinada con caché y réplicas.

---

## 🔁 Iteración 4: Seguridad, Interoperabilidad, Extensibilidad y Segregación Analítica (CQRS)

### Paso 1: Revisar entradas y establecer el objetivo de la iteración (Scope)
* **Entradas analizadas:** Exigencias de privacidad de datos personales (QA-05), acceso autorizado a casillas de correo sin passwords, compartición segura de itinerarios mediante enlaces, necesidad de incorporar futuros medios de transporte (trenes, autobuses - QA-06) y requerimiento de consultas analíticas pesadas para monetización sin impactar el rendimiento del usuario (RF-07, CRN-01).
* **Objetivo de la iteración:** Definir los patrones de seguridad perimetral y de datos, la arquitectura modular interna para extensibilidad y desacoplar la carga de analítica pesada del sistema transaccional mediante segregación de lecturas y escrituras (CQRS).

### Paso 2: Seleccionar los drivers de arquitectura a abordar
1. **QA-05.A (Seguridad y Control de Enlaces):** Enlaces compartidos firmados temporalmente, con revocación y acceso restringido.
2. **QA-05.B (Privacidad OAuth2):** Delegación de lectura de correo mediante tokens OAuth2 cifrados en reposo.
3. **QA-06.A (Evolucionabilidad de Transportes):** Incorporar trenes, buses y ferries en $< 4\text{ días-persona}$ sin modificar el core.
4. **RF-07 & CRN-01 (Analítica de Datos y Monetización):** Ejecutar consultas analíticas pesadas (tendencias, destinos, cancelaciones) con cero impacto en la latencia transaccional.

### Paso 3: Elegir elementos a refinar y conceptos de diseño (Patrones y Tácticas)
* **Elementos a refinar:** Capa de Seguridad/Tokens, Módulo de Enlaces Compartidos, Arquitectura interna de los microservicios, y Canal de Datos Analítico.
* **Patrones seleccionados:**
  * **Stateless Tokens (JWT) & OAuth 2.0:** Autenticación basada en tokens criptográficos firmados con scopes mínimos.
  * **HMAC Signed Expiring URLs:** Enlaces compartidos protegidos por hash criptográfico con marca de tiempo de expiración.
  * **Arquitectura Hexagonal (Ports & Adapters) / Anti-Corruption Layer (ACL):** Aislar la lógica de dominio de las librerías externas y protocolos de proveedores de transporte.
  * **CQRS (Command Query Responsibility Segregation) & Data Lake Pipeline:** Segregar el almacén transaccional (OLTP) del almacén analítico (OLAP) mediante transmisión de eventos de cambio (*Change Data Capture / CDC*).
* **Tácticas Arquitectónicas de Bass seleccionadas:**
  * *Authenticate Actors:* Validar la firma y validez de JWTs en el API Gateway.
  * *Authorize Actors:* Comprobar que el usuario solo acceda a los recursos sobre los cuales posee privilegios explícitos.
  * *Revoke Access:* Permitir invalidar enlaces compartidos eliminando la firma o registrando el token en una lista negra efímera en Redis.
  * *Maintain Data Confidentiality:* Cifrado en reposo (AES-256) de tokens OAuth de correo y cifrado en tránsito (TLS 1.3).
  * *Encapsulate / Restrict Dependencies:* Aislar modelos de aerolíneas, hoteles y trenes en adaptadores independientes.
  * *Separate Concerns / Resource Arbitration:* Desviar todas las consultas OLAP pesadas a un Data Mart / Data Lake analítico independiente, garantizando que el motor OLTP mantenga su presupuesto de latencia de 800 ms.

### Paso 4: Instanciar elementos de arquitectura, asignar responsabilidades y definir propiedades
* **Auth Service:** Emite y valida tokens JWT de sesión; gestiona el intercambio de códigos OAuth 2.0 con Google Workspace / Microsoft 365 y cifra las credenciales de delegación en la base de datos con claves administradas (KMS).
* **Shared Link Handler:** Genera tokens HMAC efímeros para itinerarios compartidos, validando la expiración y los permisos de visualización.
* **Transport Provider Adapters (ACL):** Módulos que implementan interfaces comunes de transporte (`TransportAdapter`), traduciendo formatos propietarios de vuelos, autos, trenes y buses al modelo canónico de Trotamundos.
* **Analytics Event Streamer & Data Mart (OLAP):** Consumidor de eventos de dominio (`ReservationCreated`, `TripCompleted`, `ReservationCancelled`) que alimenta un almacén de datos columnar optimizado para agregaciones analíticas pesadas del Data Team.

### Paso 5: Definir interfaces y conectores entre los elementos
* **Cliente $\leftrightarrow$ Gateway:** `Authorization: Bearer <JWT>` en cabecera HTTP.
* **Terceros $\rightarrow$ Gateway (Itinerario compartido):** `GET /api/v1/compartido/{token}`.
* **Itinerary Service $\rightarrow$ Adaptadores de Transporte:** Invocación polimórfica interna a través de interfaces de dominio (Puertos).
* **Itinerary DB $\rightarrow$ Analytics Data Pipeline:** Publicación asíncrona de eventos transaccionales vía CDC / Message Broker hacia el Data Lake/Mart analítico.
* **Data Team $\leftrightarrow$ Analytics Data Mart:** Consultas SQL analíticas pesadas sobre el motor OLAP sin acceso directo a la base de datos de producción de itinerarios.

### Paso 6: Verificar y refinar requerimientos y analizar Tradeoffs
* **Verificación de QA-05.A & QA-05.B:** Nadie puede acceder a reservas ajenas; los enlaces compartidos expiran y pueden revocarse al instante; las contraseñas de correo nunca son solicitadas ni almacenadas.
* **Verificación de QA-06.A:** Para agregar un nuevo transporte (ej. autobuses), basta con escribir una clase que implemente `TransportAdapter` y su mapeador de datos, lográndose en $< 4\text{ días-persona}$.
* **Verificación de RF-07 y CRN-01:** Las consultas pesadas del equipo de monetización corren de forma 100% aislada sobre el Data Mart analítico; el tráfico transaccional de usuarios no sufre ninguna degradación de CPU ni contención de bloqueos.
* **Análisis de Tradeoffs:** CQRS introduce consistencia eventual entre el registro de una reserva y su aparición en los reportes analíticos (ventana de segundos a minutos), lo cual es perfectamente aceptable para fines analíticos de monetización.

### Paso 7: Documentar decisiones de diseño
* Decisiones documentadas en **ADR-004** (Seguridad y Enlaces Temporales), **ADR-006** (Segregación Analítica CQRS) y **ADR-008** (Arquitectura Hexagonal y Adaptadores). Vistas generadas: Vista de Módulos (Hexagonal) y Modelo de Datos ER.

---

## 📊 Matriz de Trazabilidad Integral del Proceso ADD

| Driver Arquitectónico | Iteración ADD | Tácticas de Bass Aplicadas | Patrones Arquitectónicos | ADR Asociado | Vistas de Soporte |
| :--- | :---: | :--- | :--- | :---: | :--- |
| **QA-01.A** (Latencia Web $< 800\text{ ms}$) | **1, 3** | *Maintain Multiple Copies (Caching), Reduce Overhead* | Cache-Aside (Redis), Backend for Frontend (BFF) | ADR-001, ADR-003, ADR-005 | C&C, Despliegue, Secuencia Caché |
| **QA-01.B** (FCP Móvil $< 1.4\text{ s}$) | **1, 3** | *Reduce Overhead, Resource Arbitration* | Mobile-BFF, Payload Shaping, CDN Edge | ADR-003, ADR-005 | C&C, Despliegue |
| **QA-01.C** (Sync Externa $< 5\text{ min}$) | **1** | *Manage Event Arrival (Asynchronous Queuing)* | Event-Driven Architecture (EDA), Workers | ADR-001 | Secuencia Correo, C&C |
| **QA-02.A** (Disponibilidad $99.988\%$) | **2, 3** | *Detect Faults, Active Redundancy, Failover, Removal from Service* | Circuit Breaker, Multi-AZ Replication, Health Checks | ADR-002, ADR-003, ADR-007 | Despliegue Nube, Secuencia Chatbot |
| **QA-03.A** (Escalabilidad y Picos) | **1, 3** | *Increase Available Resources, Maintain Multiple Copies* | Horizontal Autoscaling, Stateless Services, Redis | ADR-001, ADR-003 | Despliegue Nube, C&C |
| **QA-04.A** (Interoperabilidad Proveedores) | **2, 4** | *Use an Intermediary, Limit Dependencies* | Anti-Corruption Layer (ACL), Webhooks, Adapters | ADR-002, ADR-007, ADR-008 | Módulos (Hexagonal), Secuencia Chatbot |
| **QA-05.A** (Acceso Seguro y Enlaces) | **4** | *Authenticate, Authorize, Revoke Access* | JWT Claims, HMAC Signed Expiring URLs | ADR-004 | Modelo de Datos, C&C |
| **QA-05.B** (Privacidad de Correos) | **1, 4** | *Maintain Confidentiality, Delegate Authorization* | OAuth 2.0 / OpenID Connect, KMS Encryption | ADR-001, ADR-004 | Secuencia Correo, Despliegue |
| **QA-06.A** (Evolucionabilidad Transportes) | **4** | *Encapsulate, Restrict Dependencies* | Hexagonal Ports & Adapters, Polymorphic Models | ADR-008 | Vista de Módulos |
| **RF-07 / CRN-01** (Analítica y Monetización) | **4** | *Separate Concerns, Resource Demand Arbitration* | CQRS, Event Sourcing / CDC, OLAP Data Mart | ADR-006 | C&C, Despliegue |
| **RF-08** (Chatbot y Derivación) | **2** | *Encapsulate, Limit Dependencies, Detect Faults* | Autonomous Chat Service, Ticket Context Transfer | ADR-002, ADR-007 | Secuencia Chatbot, C&C |
