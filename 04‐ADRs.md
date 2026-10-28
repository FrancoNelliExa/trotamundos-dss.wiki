# 04. Architecture Decision Records (ADRs en Formato MADR)

Este documento registra las decisiones arquitectónicas significativas adoptadas para el sistema **Trotamundos**, estructuradas formalmente bajo el estándar **MADR (Markdown Architectural Decision Records)**.

---

## Índice de ADRs

* [ADR-001: Adopción del Estilo de Microservicios y Arquitectura Orientada a Eventos (EDA)](#adr-001-adopción-del-estilo-de-microservicios-y-arquitectura-orientada-a-eventos-eda)
* [ADR-002: Servicio Autónomo de Chatbot y Derivación Contextual con Tickets](#adr-002-servicio-autónomo-de-chatbot-y-derivación-contextual-con-tickets)
* [ADR-003: Estrategia de Caché Distribuida Redis (Cache-Aside) y Redundancia Multi-AZ](#adr-003-estrategia-de-caché-distribuida-redis-cache-aside-y-redundancia-multi-az)
* [ADR-004: Autenticación con OAuth 2.0 / JWT y Enlaces Temporales Firmados](#adr-004-autenticación-con-oauth-20--jwt-y-enlaces-temporales-firmados)
* [ADR-005: Patrón Backend for Frontend (BFF) Diferenciado para Web y Móvil](#adr-005-patrón-backend-for-frontend-bff-diferenciado-para-web-y-móvil)
* [ADR-006: Segregación de Consultas Analíticas y Monetización mediante CQRS](#adr-006-segregación-de-consultas-analíticas-y-monetización-mediante-cqrs)
* [ADR-007: Resiliencia ante APIs Externas mediante Circuit Breaker, Timeouts y Outbox](#adr-007-resiliencia-ante-apis-externas-mediante-circuit-breaker-timeouts-y-outbox)
* [ADR-008: Arquitectura Hexagonal y Anti-Corruption Layer (ACL) para Adaptadores de Transporte](#adr-008-arquitectura-hexagonal-y-anti-corruption-layer-acl-para-adaptadores-de-transporte)

---

## ADR-001: Adopción del Estilo de Microservicios y Arquitectura Orientada a Eventos (EDA)

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-27
* **Historia Técnica:** Iteración ADD 1 — Definición de la estructura general del sistema

### Contexto y Planteo del Problema
Trotamundos debe gestionar 15 millones de cuentas y 2 millones de usuarios activos semanales. La plataforma combina dos tipos de carga fundamentalmente disímiles: consultas sincrónicas de usuarios en paneles interactivos que exigen baja latencia ($< 800\text{ ms}$), y tareas en segundo plano pesadas y continuas como el escaneo de casillas de correo electrónico y sincronizaciones con aerolíneas. En un monolito tradicional, un pico en el procesamiento de correos o una falla en un conector externo bloquearía el pool de hilos de atención web. ¿Cómo organizar la arquitectura global para permitir escalado diferenciado y desacoplar las operaciones asíncronas?

### Drivers de Decisión
* **QA-03.A (Escalabilidad):** Soportar 15M de cuentas y 2M WAU con picos semanales pronunciados.
* **QA-01.C (Latencia de sincronización):** Ingesta y procesamiento de reservas de correo en $< 5\text{ minutos}$.
* **RF-01:** Procesamiento y escaneo asíncrono de correo electrónico.
* **Newman Microservices:** Despliegue y escalabilidad independientes (*Independent Deployability*).

### Opciones Consideradas
1. **Monolito Modular:** Una única aplicación desplegable con módulos internos bien delimitados.
2. **Microservicios Sincrónicos (REST puro):** Microservicios comunicados exclusivamente mediante HTTP/REST síncrono.
3. **Microservicios con Arquitectura Orientada a Eventos (EDA) y Colas:** Servicios desacoplados donde las operaciones pesadas emiten y consumen eventos a través de un Message Broker.

### Decisión
Opción elegida: **Opción 3 (Microservicios con EDA y Colas)**, porque permite desacoplar temporalmente los procesos de ingesta de correo e integraciones de vuelos respecto al flujo transaccional de usuarios, permitiendo que cada microservicio escale horizontalmente según su propia demanda.

### Consecuencias
* **Positivas:**
  * Escalado independiente: los workers de escaneo de correo pueden escalarse elásticamente sin gastar recursos en los servicios interactivos.
  * Resiliencia: si el servicio de itinerarios se reinicia, los mensajes de correo permanecen a resguardo en la cola.
  * Autonomía de despliegue por equipo e interfaces bien delimitadas.
* **Negativas:**
  * Mayor complejidad operativa en infraestructura (orquestación de contenedores, monitoreo distribuido y tracing).
  * Consistencia eventual en la visualización de reservas procesadas asíncronamente.
* **Neutrales:**
  * Requiere definir contratos estrictos de eventos con claves de idempotencia y correlación.

### Pros y Contras de las Opciones
* **Opción 1 (Monolito):**
  * *Bueno:* Despliegue simple y transacciones ACID locales.
  * *Malo:* Imposibilidad de escalar el escáner de correos independientemente; riesgo de contención de recursos que tumbe la aplicación web durante picos.
* **Opción 2 (Microservicios REST sincrónicos):**
  * *Bueno:* Separación de código fuente.
  * *Malo:* Alto acoplamiento temporal; si el servicio de correos invoca sincrónicamente al de itinerarios, se produce efecto cascada ante lentitud de red (*latency kills*, Newman Cap. 12).
* **Opción 3 (Microservicios con EDA):**
  * *Bueno:* Desacoplamiento temporal total, absorción natural de ráfagas mediante buffers de colas, escalabilidad granular.
  * *Malo:* Requiere gestionar un broker de mensajería (Kafka/RabbitMQ) y manejar mensajes duplicados.

### Validación y Cumplimiento
Se verifica inyectando una ráfaga masiva de correos en la cola mientras se mide la latencia de respuesta web en el panel de itinerarios, comprobando que permanece $< 800\text{ ms}$.

---

## ADR-002: Servicio Autónomo de Chatbot y Derivación Contextual con Tickets

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-27
* **Historia Técnica:** Iteración ADD 2 — Soporte conversacional y derivación externa

### Contexto y Planteo del Problema
Como parte del alcance obligatorio para la 2da entrega, se seleccionó el requerimiento avanzado **Opción B: Asistente Virtual (Chatbot)**. El bot debe actuar como primer nivel de soporte interactivo para resolver dudas comunes (políticas de equipaje, fechas de check-in) y tramitar reprogramaciones simples, pero debe ser capaz de transferir casos complejos (solicitudes de reembolso con penalidad, reclamos de indemnización) a la agencia de viajes preferida del viajero. Se debe evitar acoplar la lógica conversacional al servicio central de itinerarios y garantizar que la derivación no duplique incidentes ni exponga datos sensibles no requeridos.

### Drivers de Decisión
* **RF-08:** Módulo avanzado de soporte conversacional y derivación.
* **QA-01.A:** Respuesta interactiva del chatbot en $< 800\text{ ms}$.
* **QA-04.A:** Interoperabilidad con la API/Webhook de la agencia preferida.
* **QA-05.A:** Mínima divulgación de datos personales (PII) durante la derivación.

### Opciones Consideradas
1. **Lógica de Chat embebida en el Servicio de Itinerarios:** Manejar las conversaciones como un sub-módulo dentro del servicio core.
2. **Servicio Autónomo de Chatbot con Protocolo de Derivación Formal:** Un microservicio independiente que interactúa con el core mediante lecturas y despacha tickets de derivación a la agencia vía webhooks autenticados.
3. **Delegación completa a un servicio SaaS externo de soporte:** Contratar una plataforma de terceros (ej. Zendesk) delegando todo el flujo.

### Decisión
Opción elegida: **Opción 2 (Servicio Autónomo de Chatbot)**, porque aísla la carga y el estado de las sesiones conversacionales del motor transaccional de itinerarios, permitiendo escalar el chatbot independientemente durante eventos de disrupción masiva y controlar exactamente qué datos se transfieren a la agencia.

### Consecuencias
* **Positivas:**
  * Alta disponibilidad del servicio de itinerarios aun bajo avalanchas de mensajes en el chat.
  * Capacidad de mockear o cambiar el proveedor de agencia sin alterar el core del sistema.
  * Transferencia de contexto rica (ID de reserva, historial de conversación) empaquetada en un ticket formal.
* **Negativas:**
  * Requiere sincronizar el estado del usuario mediante llamadas internas entre el chatbot y el servicio de itinerarios.
* **Neutrales:**
  * Es mandatorio incluir cabeceras de idempotencia en la derivación para evitar generar múltiples tickets ante reintentos de red.

### Pros y Contras de las Opciones
* **Opción 1 (Embebido):**
  * *Bueno:* Menor número de microservicios para el prototipo.
  * *Malo:* Fuerte acoplamiento; un bucle de procesamiento de lenguaje natural o saturación de sockets de chat degradaría las reservas de viaje.
* **Opción 2 (Servicio Autónomo):**
  * *Bueno:* Modularidad, escalado elástico independiente y cumplimiento del principio de responsabilidad única.
  * *Malo:* Sobrecarga de red para consultas internas de contexto de viaje.
* **Opción 3 (SaaS externo completo):**
  * *Bueno:* Menor código propio de chatbot.
  * *Malo:* Costo económico elevado, nula capacidad de probar el prototipo en el TPE y pérdida de control sobre la privacidad de datos.

### Validación y Cumplimiento
Se verifica ejecutando casos de prueba donde preguntas sencillas se resuelven en $< 300\text{ ms}$ y preguntas complejas generan un `ticketDerivacion` con estado `RECIBIDO` en la agencia externa simulada.

---

## ADR-003: Estrategia de Caché Distribuida Redis (Cache-Aside) y Redundancia Multi-AZ

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-28
* **Historia Técnica:** Iteración ADD 3 — Rendimiento y disponibilidad

### Contexto y Planteo del Problema
El sistema cuenta con 15 millones de cuentas registradas y 2 millones de usuarios activos semanales que consultan repetidamente su panel de control para chequear vuelos y alojamientos. Las consultas web deben responder en menos de 800 ms (QA-01.A) y tolerar un máximo de 5 minutos mensuales de inactividad no programada (QA-02.A, 99.988% disponibilidad). Las lecturas superan a las escrituras en una proporción estimada de 20 a 1. Si todas las consultas impactaran directamente en la base de datos relacional, el pool de conexiones colapsaría durante los picos de tráfico.

### Drivers de Decisión
* **QA-01.A:** Tiempo de respuesta web menor a 800 ms ($P_{95}$).
* **QA-02.A:** Disponibilidad del 99.988% (máximo 5 minutos mensuales de inactividad no planificada).
* **QA-03.A:** Absorción de picos repentinos de tráfico del 500% ante cancelaciones masivas.
* **Táctica de Bass:** *Maintain Multiple Copies of Data (Caching)*.

### Opciones Consideradas
1. **Consultas directas a Base de Datos con índices optimizados y escalado vertical:** Aumentar tamaño de instancia de la base de datos.
2. **Caché en Memoria Local (In-Process Cache en cada instancia de servicio):** Almacenar itinerarios en la memoria RAM del proceso del microservicio.
3. **Clúster Distribuido Redis con patrón Cache-Aside e invalidación por eventos:** Capa de almacenamiento en memoria externa compartida con réplicas de lectura y conmutación por error.

### Decisión
Opción elegida: **Opción 3 (Clúster Distribuido Redis bajo patrón Cache-Aside)**, complementado con despliegue en múltiples Zonas de Disponibilidad (Multi-AZ) y base de datos con réplicas de lectura.

### Consecuencias
* **Positivas:**
  * Latencia de lectura de itinerarios reducida a $< 20\text{ ms}$ en la capa de datos, garantizando holgadamente el SLA de 800 ms totales.
  * La base de datos primaria queda protegida frente a ráfagas de lectura masivas.
  * Redis Cluster provee tolerancia a fallos mediante conmutación automática (*failover*) de nodos.
* **Negativas:**
  * Costo adicional de infraestructura para el clúster de Redis.
  * Riesgo de inconsistencia temporal (*stale data*) si la invalidación falla; se establece un TTL de seguridad de 15 minutos.
* **Neutrales:**
  * Si la caché Redis llega a caerse por completo, el sistema cuenta con *graceful degradation* recurriendo a las réplicas de lectura de la base relacional.

### Pros y Contras de las Opciones
* **Opción 1 (Consultas directas a BD):**
  * *Bueno:* Consistencia estricta garantizada en todo momento.
  * *Malo:* Costo de escalado vertical prohibitivo y punto único de fallo bajo picos del 500%.
* **Opción 2 (Caché local in-process):**
  * *Bueno:* Latencia prácticamente nula.
  * *Malo:* Inconsistencia grave entre múltiples réplicas de microservicios sin estado y alto consumo de memoria por contenedor.
* **Opción 3 (Redis Distribuido):**
  * *Bueno:* Consistencia compartida entre réplicas, soporte de alta concurrencia y resiliencia probada.
  * *Malo:* Exige implementar lógica de invalidación y manejo de reconexiones.

### Validación y Cumplimiento
Medición de tiempos de respuesta en endpoints de consulta de itinerarios verificando que se mantengan por debajo de 350 ms bajo una carga simulada de 1.000 solicitudes concurrentes por segundo.

---

## ADR-004: Autenticación con OAuth 2.0 / JWT y Enlaces Temporales Firmados

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-28
* **Historia Técnica:** Iteración ADD 4 — Seguridad y privacidad

### Contexto y Planteo del Problema
Trotamundos accede a casillas de correo personales de usuarios para escanear reservas y ofrece la funcionalidad de compartir itinerarios en redes sociales o con contactos elegidos. Se debe impedir terminantemente el almacenamiento de contraseñas de casillas externas (riesgo crítico de seguridad y violación de privacidad) y garantizar que los itinerarios compartidos sean visibles únicamente por las personas designadas, con posibilidad de revocar o expirar los permisos de acceso.

### Drivers de Decisión
* **QA-05.A (Seguridad y Privacidad):** Control estricto de acceso y prevención de accesos no autorizados a itinerarios.
* **QA-05.B (Privacidad OAuth2):** Delegación de permisos de lectura de correo sin persistir contraseñas.
* **CON-02:** Cero almacenamiento de credenciales de correo externas.
* **RF-06:** Compartición segura de itinerarios en redes sociales y con contactos.

### Opciones Consideradas
1. **Almacenamiento de credenciales IMAP/SMTP cifradas en base de datos:** Guardar usuario y contraseña del correo cifrados con llave simétrica.
2. **Autenticación con sesiones en servidor (Stateful Sessions con cookies):** Mantener sesiones en base de datos relacional y generar enlaces compartidos públicos basados en ID secuencial.
3. **Flujo de Delegación OAuth 2.0 con PKCE, Tokens JWT sin estado y Enlaces Firmados con HMAC:** Autenticación perimetral con JWT, acceso al correo mediante tokens de refresco OAuth cifrados en reposo, y enlaces compartidos con tokens criptográficos efímeros.

### Decisión
Opción elegida: **Opción 3 (OAuth 2.0 + JWT + Enlaces Firmados con HMAC)**, adoptando el estándar de la industria para delegación de permisos y autorización sin estado.

### Consecuencias
* **Positivas:**
  * Trotamundos nunca conoce ni manipula contraseñas de las cuentas de correo de los usuarios.
  * Los tokens JWT permiten validación criptográfica rápida en el API Gateway y BFFs sin consultar la base de datos de usuarios en cada petición.
  * Los enlaces compartidos poseen firma criptográfica contra manipulaciones y fecha de caducidad obligatoria (*TTL*).
* **Negativas:**
  * Necesidad de gestionar el ciclo de vida y renovación de *refresh tokens* OAuth 2.0.
  * La revocación inmediata de un JWT no expirado exige consultar una lista de revocación distribuida en Redis.
* **Neutrales:**
  * Los tokens OAuth 2.0 almacenados deben estar protegidos con cifrado en reposo AES-256 utilizando un servicio de gestión de llaves (AWS KMS / Vault).

### Pros y Contras de las Opciones
* **Opción 1 (Credenciales cifradas):**
  * *Bueno:* Permite soporte de servidores de correo antiguos sin OAuth.
  * *Malo:* Riesgo catastrófico ante una filtración de base de datos; violación de normativas de privacidad (GDPR).
* **Opción 2 (Sesiones en servidor y enlaces secuenciales):**
  * *Bueno:* Control de sesión centralizado.
  * *Malo:* Degrada la escalabilidad horizontal; los IDs secuenciales son susceptibles a ataques de enumeración (*Insecure Direct Object References - IDOR*).
* **Opción 3 (OAuth 2.0 + JWT + Enlaces Firmados):**
  * *Bueno:* Seguridad robusta, estándares modernos, escalabilidad sin estado y enlaces no enumerables ni falsificables.
  * *Malo:* Mayor complejidad en la implementación de flujos de redirección y manejo de llaves criptográficas.

### Validación y Cumplimiento
Pruebas de seguridad automatizadas que intenten acceder a un itinerario sin token, con un token vencido o con una firma HMAC alterada, verificando que el sistema responda invariablemente con códigos HTTP `401 Unauthorized` o `403 Forbidden`.

---

## ADR-005: Patrón Backend for Frontend (BFF) Diferenciado para Web y Móvil

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-28
* **Historia Técnica:** Iteración ADD 1 y 3 — Optimización de canales de cliente

### Contexto y Planteo del Problema
Trotamundos ofrece dos canales principales con requerimientos técnicos muy dispares: una aplicación Web de escritorio orientada a pantallas grandes y conexiones estables, y una Aplicación Móvil sujeta a redes móviles variables (4G/5G con latencia fluctuante) que debe lograr un **First Contentful Paint (FCP) menor a 1.4 segundos** (QA-01.B) y utilizar capacidades de hardware nativas como geolocalización por GPS. Si ambos clientes consumieran una API REST monolítica genérica, el cliente móvil sufriría de *over-fetching* (descarga de datos innecesarios) y múltiples viajes de ida y vuelta (*chattiness*), incumpliendo el umbral de 1.4s.

### Drivers de Decisión
* **QA-01.B (Rendimiento Móvil):** First Contentful Paint inferior a 1.4 segundos.
* **QA-01.A (Rendimiento Web):** Tiempo de respuesta inferior a 800 ms.
* **QA-07.A (Usabilidad Móvil):** Integración contextual con sensores nativos (GPS).
* **Newman Microservices (Cap. 14):** *One experience, one BFF*.

### Opciones Consideradas
1. **API Gateway Única y Genérica (One-size-fits-all):** Una única compuerta REST que expone los mismos endpoints y payloads para web y móviles.
2. **Capa GraphQL Centralizada Compartida:** Un endpoint GraphQL que permite a cada cliente consultar los campos que desee.
3. **Patrón Backend for Frontend (BFF) con compuertas dedicadas:** Un servicio `Web-BFF` y un servicio `Mobile-BFF` independientes, adaptados a las necesidades específicas de cada experiencia de usuario.

### Decisión
Opción elegida: **Opción 3 (Patrón BFF Diferenciado)**, implementando compuertas independientes para Web y Móvil.

### Consecuencias
* **Positivas:**
  * El `Mobile-BFF` realiza agregación de llamadas en el servidor (*server-side aggregation*) y comprime los payloads al mínimo estricto, reduciendo la transferencia de datos y cumpliendo el FCP $< 1.4\text{ s}$.
  * El `Mobile-BFF` gestiona la lógica contextual de coordenadas GPS para entregar el itinerario relevante de forma instantánea.
  * Los equipos de frontend móvil y web pueden evolucionar sus contratos sin interferencias mutuas ni bloqueos de release.
* **Negativas:**
  * Se duplica parcialmente la lógica de enrutamiento y orquestación entre BFFs.
  * Costo de desplegar y mantener dos componentes de borde adicionales.
* **Neutrales:**
  * La lógica de negocio nuclear permanece estrictamente confinada en los microservicios backend de dominio; los BFFs actúan únicamente como adaptadores de presentación y agregadores.

### Pros y Contras de las Opciones
* **Opción 1 (API Gateway Única):**
  * *Bueno:* Un solo componente que desplegar.
  * *Malo:* Compromete el rendimiento móvil por payloads inflados o fuerza al frontend web a realizar múltiples llamadas adicionales.
* **Opción 2 (GraphQL Centralizado):**
  * *Bueno:* Gran flexibilidad para los clientes al seleccionar campos.
  * *Malo:* Complejidad elevada de caching en capas intermedias, riesgo de consultas anidadas costosas que saturen el backend y difícil gobernanza en equipos pequeños.
* **Opción 3 (BFFs Diferenciados):**
  * *Bueno:* Máxima optimización para cada canal, soporte directo de capacidades nativas móviles y despliegue independiente.
  * *Malo:* Mantenimiento de dos servicios de borde.

### Validación y Cumplimiento
Auditoría mediante Google Lighthouse / emuladores móviles verificando que el FCP se mantenga por debajo de 1.4 segundos bajo emulación de red móvil 4G.

---

## ADR-006: Segregación de Consultas Analíticas y Monetización mediante CQRS

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-28
* **Historia Técnica:** Iteración ADD 4 — Arquitectura de datos analíticos

### Contexto y Planteo del Problema
El requerimiento funcional **RF-07** especifica que Trotamundos recopilará datos analíticos sobre tendencias de viajes, destinos más solicitados y tasas de cancelación para su monetización por parte del equipo interno de datos. Esto implica la ejecución regular de consultas analíticas sumamente pesadas (agregaciones masivas, análisis de series temporales, barridos sobre millones de registros históricos). Si estas consultas se ejecutaran directamente sobre la base de datos relacional transaccional (OLTP), provocarían contención de bloqueos (*locks*), agotamiento de CPU e inevitablemente destruirían el presupuesto de latencia de 800 ms y la disponibilidad de la plataforma.

### Drivers de Decisión
* **RF-07:** Consultas analíticas pesadas sobre destinos, tendencias y cancelaciones para monetización.
* **QA-01.A:** Preservar la latencia web $< 800\text{ ms}$ libre de interferencias.
* **QA-02.A:** Mantener disponibilidad continua del sistema operacional.
* **CRN-01:** Desacoplamiento estricto del tráfico transaccional respecto a la analítica de negocio.

### Opciones Consideradas
1. **Ejecutar consultas analíticas en la Base de Datos Primaria OLTP en horarios nocturnos:** Restringir las consultas del equipo de datos a ventanas de bajo tráfico.
2. **Ejecutar consultas analíticas sobre una Réplica de Lectura Transaccional:** Apuntar las herramientas de BI a una réplica de base de datos relacional.
3. **Segregación mediante CQRS y Pipeline de Eventos hacia un Almacén OLAP (Data Mart Columnar):** Publicar eventos de cambio desde los servicios de itinerarios hacia un canal asíncrono que alimenta un almacén de datos columnar optimizado para analítica pesada.

### Decisión
Opción elegida: **Opción 3 (Segregación mediante CQRS y Almacén OLAP)**, aislando por completo la infraestructura analítica del núcleo transaccional.

### Consecuencias
* **Positivas:**
  * Cero impacto en el rendimiento transaccional: el equipo de datos puede ejecutar queries analíticas de horas sin consumir un solo ciclo de CPU de la base transaccional.
  * Almacenamiento optimizado: el Data Mart analítico organiza la información por columnas (ej. Parquet / ClickHouse / BigQuery), logrando velocidades de agregación hasta 100 veces mayores.
  * Consistencia y trazabilidad: los datos analíticos se nutren de eventos inmutables emitidos durante el ciclo de vida del viaje.
* **Negativas:**
  * Consistencia eventual en el almacén analítico (retraso de segundos a minutos en la disponibilidad de nuevos datos).
  * Necesidad de mantener una infraestructura de ingestión y almacenamiento separada.
* **Neutrales:**
  * El prototipo académico puede validar este patrón mediante una tabla/almacén separado sincronizado por eventos en memoria o base SQLite analítica desacoplada.

### Pros y Contras de las Opciones
* **Opción 1 (Consultas en BD primaria):**
  * *Bueno:* Costo cero de infraestructura adicional.
  * *Malo:* Riesgo inaceptable de voltear el sistema operacional ante consultas no optimizadas.
* **Opción 2 (Réplica de lectura relacional):**
  * *Bueno:* Aísla las consultas del nodo primario de escritura.
  * *Malo:* Las bases relacionales tradicionales no están optimizadas para agregaciones masivas en millones de filas; saturaría los recursos de la réplica y afectaría lecturas de usuarios si comparten réplicas.
* **Opción 3 (CQRS con Almacén OLAP):**
  * *Bueno:* Aislamiento de cargas total, consultas ultrarrápidas para monetización y arquitectura preparada para crecimiento a escala de Big Data.
  * *Malo:* Requiere pipeline de eventos para sincronización.

### Validación y Cumplimiento
Ejecución de un benchmark donde una consulta de agregación sobre 1 millón de reservas en el almacén analítico corre concurrentemente con consultas de itinerario en el endpoint transaccional, confirmando que la latencia transaccional no varía más de un 2%.

---

## ADR-007: Resiliencia ante APIs Externas mediante Circuit Breaker, Timeouts y Outbox

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-28
* **Historia Técnica:** Iteración ADD 2 y 3 — Tolerancia a fallos de dependencias externas

### Contexto y Planteo del Problema
Trotamundos interactúa de forma continua con sistemas externos sobre los que no tiene control operacional: APIs de aerolíneas, cadenas hoteleras, servicios de renta de autos y sistemas de ticketing de agencias de viajes preferidas. En la práctica, las APIs de aerolíneas sufren latencias impredecibles y caídas frecuentes durante tormentas o cancelaciones. Si Trotamundos realiza llamadas HTTP síncronas bloqueantes sin protección, los hilos de los servidores locales quedarán retenidos esperando respuestas, desencadenando agotamiento de recursos (*thread pool exhaustion*) y volteando la plataforma por efecto dominó (*cascading failure*).

### Drivers de Decisión
* **QA-02.A (Disponibilidad 99.988%):** El sistema debe tolerar caídas de dependencias externas sin exceder 5 minutos mensuales de inactividad.
* **QA-04.A (Interoperabilidad):** Integración con múltiples proveedores turísticos y agencias.
* **Newman Microservices (Cap. 12):** *Resiliency & Stability Patterns*.

### Opciones Consideradas
1. **Llamadas HTTP directas con Timeout genérico largo (30s):** Esperar respuesta estándar de HTTP client.
2. **Reintentos automáticos continuos en bucle cerrado (Immediate Retries):** Reintentar inmediatamente cada falla hasta tener éxito.
3. **Patrón Circuit Breaker combinado con Timeouts agresivos, Bulkheads y Cola Outbox:** Cortar solicitudes si la tasa de error supera un umbral, aislar recursos por proveedor y persistir solicitudes pendientes para reenvío diferido.

### Decisión
Opción elegida: **Opción 3 (Circuit Breaker + Timeouts + Bulkhead + Outbox)**, aplicando las mejores prácticas de sistemas distribuidos tolerantes a fallos.

### Consecuencias
* **Positivas:**
  * Detección y contención inmediata de fallas: si la API de una aerolínea específica se cuelga, el circuito se abre en $< 2\text{ segundos}$ y se retorna una respuesta degradada elegante al usuario.
  * Aislamiento por Bulkheads: una falla en el proveedor de vuelos no agota los hilos necesarios para consultar hoteles o trenes.
  * Las derivaciones del Chatbot a la agencia que no puedan entregarse sincrónicamente se almacenan en la cola Outbox para entrega automática apenas la agencia restablezca su servicio.
* **Negativas:**
  * Mayor sofisticación en la capa de clientes HTTP.
  * Requiere monitorear el estado de los circuitos para alertar al equipo de soporte.
* **Neutrales:**
  * Toda llamada saliente hacia terceros debe acompañarse de claves de idempotencia para prevenir efectos colaterales ante reintentos diferidos.

### Pros y Contras de las Opciones
* **Opción 1 (Timeouts largos genéricos):**
  * *Bueno:* Muy simple de codificar.
  * *Malo:* Letal para la disponibilidad: basta que 100 usuarios consulten vuelos de una aerolínea degradada para agotar los hilos de atención del microservicio.
* **Opción 2 (Reintentos inmediatos):**
  * *Bueno:* Puede resolver problemas de red efímeros.
  * *Malo:* Fenómeno de "estampida de tormenta" (*thundering herd*): bombardea un servicio que ya está colapsado impidiendo su recuperación.
* **Opción 3 (Circuit Breaker con Bulkhead y Outbox):**
  * *Bueno:* Protege la estabilidad del sistema Trotamundos, degrada de forma controlada y garantiza entrega eventual mediante Outbox.
  * *Malo:* Complejidad adicional de implementación y pruebas de caos.

### Validación y Cumplimiento
Prueba de inyección de latencia (5 segundos) y fallos HTTP 500 en un mock de aerolínea externa, verificando que tras 5 fallos consecutivos el circuito se abra de inmediato y las solicitudes posteriores fallen rápido (*fail fast*) en $< 5\text{ ms}$ sin afectar a los demás servicios.

---

## ADR-008: Arquitectura Hexagonal y Anti-Corruption Layer (ACL) para Adaptadores de Transporte

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-28
* **Historia Técnica:** Iteración ADD 4 — Extensibilidad y mantenibilidad

### Contexto y Planteo del Problema
Trotamundos debe integrar reservas de múltiples medios de transporte y hospedaje: aerolíneas, hoteles, empresas de alquiler de automóviles, y prevé la incorporación futura de trenes de alta velocidad, autobuses interurbanos y servicios fluviales (QA-06.A). Cada proveedor posee formatos de datos heterogéneos (modelos XML legados, JSON propietarios, campos con nomenclaturas distintas). Si los modelos de dominio centrales del sistema se adaptan directamente a las particularidades de cada API externa, la arquitectura se degradará rápidamente (*architectural erosion*), imposibilitando agregar nuevos transportes sin alterar el código nuclear de viajes.

### Drivers de Decisión
* **QA-06.A (Evolucionabilidad):** Capacidad de integrar una nueva modalidad de transporte en $< 4\text{ días-persona}$.
* **QA-04.A (Interoperabilidad):** Integración fluida con APIs heterogéneas.
* **Keeling (Cap. 7):** *Create a Foundation with Patterns (Hexagonal / Ports & Adapters)*.
* **Newman Microservices (Cap. 2 & 3):** *Information Hiding & Anti-Corruption Layer*.

### Opciones Consideradas
1. **Consumo directo de APIs de terceros en la lógica de negocio:** Mapear directamente las respuestas externas en los controladores y servicios de aplicación.
2. **Capa Común de Utilidades / Helper Functions:** Funciones sueltas de conversión y parseo.
3. **Arquitectura Hexagonal (Puertos y Adaptadores) con Anti-Corruption Layer (ACL):** El núcleo de dominio define contratos polimórficos puros de transporte (`TransportPort`), y cada proveedor se implementa como un adaptador aislado que traduce entre el modelo externo y el modelo de dominio canónico.

### Decisión
Opción elegida: **Opción 3 (Arquitectura Hexagonal con Anti-Corruption Layer)**, garantizando que el dominio interno permanezca limpio, estable e independiente de protocolos externos.

### Consecuencias
* **Positivas:**
  * Alta evolucionabilidad: incorporar un nuevo medio de transporte (ej. trenes o ferries) solo requiere crear un nuevo adaptador que satisfaga la interfaz canónica, sin tocar la lógica de agregación de viajes ni la base de datos.
  * Alta testeabilidad: los adaptadores pueden mockearse con total facilidad mediante pruebas unitarias sin requerir conexión a APIs reales de aerolíneas.
  * Protección contra cambios externos: si una aerolínea modifica su estructura JSON, el impacto queda confinado exclusivamente al adaptador correspondiente.
* **Negativas:**
  * Mayor cantidad de clases e interfaces (puertos, adaptadores, DTOs y mappers).
* **Neutrales:**
  * Se requiere mantener una disciplina estricta de nombres y segregación de paquetes en la estructura de código fuente (*evident coding style*).

### Pros y Contras de las Opciones
* **Opción 1 (Consumo directo):**
  * *Bueno:* Rápido de escribir inicialmente.
  * *Malo:* Genera código espagueti con altísimo acoplamiento (*content/common coupling*), haciendo casi imposible agregar nuevos transportes en el futuro sin provocar regresiones.
* **Opción 2 (Helpers compartidos):**
  * *Bueno:* Centraliza algunas funciones de mapeo.
  * *Malo:* No encapsula las dependencias tecnológicas ni protege el modelo de dominio.
* **Opción 3 (Hexagonal con ACL):**
  * *Bueno:* Desacoplamiento total, cumplimiento estricto del principio de inversión de dependencias (DIP) y extensibilidad garantizada en $< 4\text{ días-persona}$.
  * *Malo:* Mayor abstracción inicial requerida en el código del prototipo.

### Validación y Cumplimiento
Verificación en código mediante la creación de una prueba unitaria que añade un nuevo adaptador ficticio de transporte (ej. `TrainProviderAdapter`) confirmando que el servicio de itinerarios lo consume de forma transparente a través de la interfaz común sin alterar líneas de código existentes.
