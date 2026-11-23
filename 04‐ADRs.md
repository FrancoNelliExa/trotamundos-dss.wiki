# 04. Architecture Decision Records (ADRs en Formato MADR)

Este documento registra las decisiones arquitectónicas atómicas adoptadas para el sistema **Trotamundos**, documentadas bajo la plantilla completa **MADR (Markdown Architectural Decision Records)**, con enlaces cruzados entre decisiones, iteraciones ADD y vistas arquitectónicas.

> **Convención de estados MADR:** Todas las decisiones arquitectónicas del núcleo y del módulo avanzado implementado en el prototipo Go de la 2da entrega ([ADR-013](#adr-013-servicio-autónomo-de-chatbot-y-derivación-contextual-con-tickets) y [ADR-014](#adr-014-resiliencia-ante-apis-externas-mediante-circuit-breaker-timeouts-y-cola-outbox)) se encuentran en estado **Aceptado**, verificadas mediante pruebas unitarias y ejecución end-to-end sobre Docker Compose (PostgreSQL + Redis + Redpanda/Kafka).

---

## Índice de ADRs

* [ADR-001: Adopción del Estilo Arquitectónico de Microservicios](#adr-001-adopción-del-estilo-arquitectónico-de-microservicios)
* [ADR-002: Comunicación Asíncrona con Arquitectura Orientada a Eventos (EDA) y Message Broker](#adr-002-comunicación-asíncrona-con-arquitectura-orientada-a-eventos-eda-y-message-broker)
* [ADR-003: Estrategia de Polling Adaptativo e Ingesta de Correo Electrónico](#adr-003-estrategia-de-polling-adaptativo-e-ingesta-de-correo-electrónico)
* [ADR-004: Patrón Backend for Frontend (BFF) Diferenciado para Web y Móvil](#adr-004-patrón-backend-for-frontend-bff-diferenciado-para-web-y-móvil)
* [ADR-005: Elección de Base de Datos Transaccional (PostgreSQL), Réplicas y Ciclo de Vida de Datos](#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos)
* [ADR-006: Estrategia de Caché Distribuida Redis (Cache-Aside)](#adr-006-estrategia-de-caché-distribuida-redis-cache-aside)
* [ADR-007: Despliegue Multi-AZ y Estrategia Multi-Región para Disponibilidad Global](#adr-007-despliegue-multi-az-y-estrategia-multi-región-para-disponibilidad-global)
* [ADR-008: Autenticación y Delegación de Correo con OAuth 2.0 y JWT](#adr-008-autenticación-y-delegación-de-correo-con-oauth-20-y-jwt)
* [ADR-009: Compartición Segura de Itinerarios mediante Enlaces Temporales Firmados (HMAC)](#adr-009-compartición-segura-de-itinerarios-mediante-enlaces-temporales-firmados-hmac)
* [ADR-010: Arquitectura Hexagonal y Anti-Corruption Layer (ACL) para Adaptadores de Transporte](#adr-010-arquitectura-hexagonal-y-anti-corruption-layer-acl-para-adaptadores-de-transporte)
* [ADR-011: Internacionalización (i18n), Husos Horarios y Localización Contextual](#adr-011-internacionalización-i18n-husos-horarios-y-localización-contextual)
* [ADR-012: Segregación de Consultas Analíticas y Monetización mediante CQRS y Almacén OLAP](#adr-012-segregación-de-consultas-analíticas-y-monetización-mediante-cqrs-y-almacén-olap)
* [ADR-013: Servicio Autónomo de Chatbot y Derivación Contextual con Tickets](#adr-013-servicio-autónomo-de-chatbot-y-derivación-contextual-con-tickets)
* [ADR-014: Resiliencia ante APIs Externas mediante Circuit Breaker, Timeouts y Cola Outbox](#adr-014-resiliencia-ante-apis-externas-mediante-circuit-breaker-timeouts-y-cola-outbox)

---

## ADR-001: Adopción del Estilo Arquitectónico de Microservicios

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-27
* **Historia Técnica:** [Iteración ADD 1](03‐Iteraciones‐ADD#iteración-1-estructura-general-del-sistema-bffs-e-ingesta-asíncrona) — Definición del estilo arquitectónico global

### Contexto y Planteo del Problema
Trotamundos gestiona 15 millones de cuentas y 2 millones de usuarios activos semanales (WAU), combinando cargas muy distintas: consultas interactivas de panel (`< 800 ms`), escaneo continuo de correos en segundo plano, atención conversacional (Chatbot) y procesamiento analítico. En un despliegue único, un pico del +500% en una capacidad o una falla de memoria en el parseo de correos comprometería el resto del sistema. ¿Qué estilo arquitectónico permite aislar y escalar independientemente cada capacidad de negocio?

### Drivers de Decisión
* **QA-03.A (Escalabilidad):** Soportar 15 M cuentas, 2 M WAU y picos del +500%.
* **QA-02.A (Disponibilidad):** Aislamiento de fallas entre subsistemas para cumplir `99.988%`.
* **CRN-02 (Modularidad):** Límites de contexto claros para evolución y despliegue independiente.

### Opciones Consideradas
1. **Monolito Modular:** Una sola unidad desplegable con módulos internos separados por paquetes.
2. **Arquitectura Orientada a Servicios (SOA) con ESB centralizado:** Servicios separados orquestados por un bus empresarial central.
3. **Estilo de Microservicios autónomos:** Servicios pequeños alineados a *Bounded Contexts* con despliegue y escalado independientes.

### Decisión
Opción elegida: **Opción 3 (Microservicios autónomos)**, porque permite escalar cada carga según su perfil (cómputo de lectura vs *workers* de correo vs chatbot) y aislar fallos operativos.

### Consecuencias
* **Positivas:**
  * Escalado horizontal granular por servicio según picos de demanda.
  * Aislamiento de fallas y despliegue independiente por dominio.
* **Negativas:**
  * Mayor complejidad de infraestructura, observabilidad distribuida y despliegues coordinados.
* **Neutrales:**
  * Exige gobernanza estricta de contratos de interfaz (*Spec-driven Development*).

### Pros y Contras de las Opciones
* **Opción 1 (Monolito Modular):**
  * *Bueno:* Simplicidad operativa y transacciones locales ACID.
  * *Malo:* No permite escalar independientemente el escáner de correos frente a las consultas web; un pico o fuga de recursos impacta toda la plataforma.
* **Opción 2 (SOA con ESB):**
  * *Bueno:* Reutilización empresarial estandarizada.
  * *Malo:* El ESB se convierte en cuello de botella y punto de acoplamiento central.
* **Opción 3 (Microservicios):**
  * *Bueno:* Elasticidad independiente, límites claros y alta tolerancia a fallos parciales.
  * *Malo:* Sobrecarga de red entre servicios y mayor costo de operación.

### Validación y Cumplimiento
Prueba de carga donde el escalado automático de `email-scanner-worker` y `itinerary-service` responde de manera independiente sin afectar tiempos de respuesta de servicios no involucrados.

### Más información
* **ADRs relacionados:** Habilita [ADR-002](#adr-002-comunicación-asíncrona-con-arquitectura-orientada-a-eventos-eda-y-message-broker), [ADR-004](#adr-004-patrón-backend-for-frontend-bff-diferenciado-para-web-y-móvil) y [ADR-013](#adr-013-servicio-autónomo-de-chatbot-y-derivación-contextual-con-tickets).
* **Trazabilidad:** [Iteración ADD 1](03‐Iteraciones‐ADD#iteración-1-estructura-general-del-sistema-bffs-e-ingesta-asíncrona) · [Vista C&C](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc) · Newman (*Building Microservices*, 2da Ed., Cap. 1).

---

## ADR-002: Comunicación Asíncrona con Arquitectura Orientada a Eventos (EDA) y Message Broker

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-27
* **Historia Técnica:** [Iteración ADD 1](03‐Iteraciones‐ADD#iteración-1-estructura-general-del-sistema-bffs-e-ingesta-asíncrona) — Desacoplamiento temporal entre servicios

### Contexto y Planteo del Problema
La arquitectura de microservicios ([ADR-001](#adr-001-adopción-del-estilo-arquitectónico-de-microservicios)) requiere propagar eventos de reservas detectadas por correo (`RF-01`), actualizaciones de proveedores (`RF-03`), invalidación de caché y cambios hacia el almacén analítico (`RF-07`). Si estas interacciones se ejecutan mediante llamadas HTTP síncronas encadenadas, las ráfagas masivas de tráfico (+500%) provocarían saturación en cascada. ¿Cómo coordinar la comunicación entre productores de eventos y consumidores sin acoplamiento temporal?

### Drivers de Decisión
* **QA-01.C (Latencia de sincronización):** Propagación de actualizaciones externas en `< 5 minutos`.
* **QA-03.A (Escalabilidad):** Absorber picos repentinos (+500%) sin perder eventos de reserva.
* **CRN-01:** Propagar cambios hacia analítica sin bloquear el flujo transaccional.

### Opciones Consideradas
1. **Comunicación REST síncrona punto a punto:** Cada productor invoca directamente a los servicios consumidores por HTTP.
2. **Base de datos compartida con tablas de cola (*DB Polling*):** Escribir eventos en una tabla relacional consultada periódicamente.
3. **Arquitectura Orientada a Eventos (EDA) con Message Broker distribuido (Apache Kafka / Amazon MSK):** Tópicos particionados Publish-Subscribe con retención durable y *Dead-Letter Queues*.

### Decisión
Opción elegida: **Opción 3 (EDA con Message Broker distribuido)**, porque actúa como amortiguador natural ante ráfagas y permite que múltiples consumidores independientes procesen el mismo evento (OLTP, invalidación de caché y analítica).

### Consecuencias
* **Positivas:**
  * Desacoplamiento temporal y absorción de ráfagas sin pérdida de mensajes.
  * Extensibilidad: nuevos consumidores (ej. notificaciones push o analítica) se suscriben sin modificar al productor.
* **Negativas:**
  * Consistencia eventual entre la emisión del evento y su reflejo en consumidores.
  * Necesidad de operar un clúster de mensajería (gestionado con Amazon MSK) y gestionar DLQs.
* **Neutrales:**
  * Todos los eventos deben llevar `eventId` / `idempotencyKey` y particionarse por `usuarioId` para preservar orden por viajero.

### Pros y Contras de las Opciones
* **Opción 1 (REST síncrono):**
  * *Bueno:* Flujo lineal y depuración directa.
  * *Malo:* Efecto cascada ante lentitud de un consumidor; pérdida de eventos si un destino está reiniciando.
* **Opción 2 (Tablas de cola en BD):**
  * *Bueno:* Reutiliza la base de datos existente.
  * *Malo:* Agrega carga de escritura/bloqueo a la base OLTP en picos y no escala bien para múltiples consumidores.
* **Opción 3 (EDA con Kafka/MSK):**
  * *Bueno:* Alto throughput, durabilidad, *replay* de eventos y fan-out limpio.
  * *Malo:* Mayor complejidad de monitoreo (*consumer lag*) y contratos de esquema de eventos.

### Validación y Cumplimiento
Inyección simulada de 10.000 eventos `ReservationDetected` en ráfaga verificando 0% de mensajes perdidos, procesamiento idempotente y latencia de lectura web mantenida `< 800 ms`.

### Más información
* **ADRs relacionados:** Complementa [ADR-001](#adr-001-adopción-del-estilo-arquitectónico-de-microservicios); soporta [ADR-003](#adr-003-estrategia-de-polling-adaptativo-e-ingesta-de-correo-electrónico), [ADR-006](#adr-006-estrategia-de-caché-distribuida-redis-cache-aside) (invalidación) y [ADR-012](#adr-012-segregación-de-consultas-analíticas-y-monetización-mediante-cqrs-y-almacén-olap) (pipeline OLAP).
* **Trazabilidad:** [Iteración ADD 1](03‐Iteraciones‐ADD#iteración-1-estructura-general-del-sistema-bffs-e-ingesta-asíncrona) · [Vista C&C](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc) · [Secuencia Correo](05‐Vistas‐Arquitectonicas#32-flujo-asíncrono-de-ingesta-de-correo-qa-01c).

---

## ADR-003: Estrategia de Polling Adaptativo e Ingesta de Correo Electrónico

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-27
* **Historia Técnica:** [Iteración ADD 1](03‐Iteraciones‐ADD#iteración-1-estructura-general-del-sistema-bffs-e-ingesta-asíncrona) — Ingesta escalable de reservas desde casillas de correo

### Contexto y Planteo del Problema
Trotamundos debe sondear y escanear las casillas de correo de sus usuarios (`RF-01`), aplicando listas blancas de remitentes (`RF-02`), para reflejar nuevas reservas o cambios en **menos de 5 minutos** (`QA-01.C`). Con 15 millones de cuentas registradas, realizar un *polling* uniforme cada 60 segundos implicaría 250.000 consultas/segundo contra Gmail y Microsoft 365, lo cual excedería inmediatamente las cuotas de API (*rate limits*) y generaría costos desproporcionados. ¿Cómo diseñar el mecanismo de ingesta de correos para cumplir `< 5 min` de forma escalable y respetando cuotas externas?

### Drivers de Decisión
* **QA-01.C (Latencia de actualización):** Cambios reflejados en `< 5 minutos`.
* **QA-03.A (Escalabilidad):** Operar sobre 15 M cuentas y 2 M WAU sin agotar cuotas de terceros.
* **RF-01 y RF-02:** Escaneo automático de correos y filtrado por *whitelist* de remitentes seguros.
* **CON-02 / QA-05.B:** Acceso exclusivamente vía OAuth 2.0 de solo lectura.

### Opciones Consideradas
1. **Polling uniforme a intervalo fijo (cada 60 s para las 15 M cuentas):** Sondeo constante sin distinción de actividad.
2. **Solo Webhooks / Push de proveedores (sin polling):** Depender exclusivamente de notificaciones push de cada servidor de correo.
3. **Estrategia Híbrida (Push/Webhooks + Polling Adaptativo por prioridad):** Usar notificaciones push nativas en Gmail (`users.watch`) y Microsoft Graph (`subscriptions`) donde estén disponibles, y un *scheduler* de *polling* adaptativo (cada 2 min para usuarios con viajes activos/próximos, 30–60 min para cuentas sin viajes en curso y disparo bajo demanda al abrir la app) para proveedores IMAP/sin push y como red de seguridad.

### Decisión
Opción elegida: **Opción 3 (Híbrida: Push/Webhooks + Polling Adaptativo)**, reduciendo drásticamente el volumen de llamadas contra proveedores mientras garantiza el SLA de `< 5 minutos` para los viajeros activos.

### Consecuencias
* **Positivas:**
  * Reduce >70% el tráfico de sondeo al aprovechar notificaciones *push* en Gmail/Outlook.
  * El peor caso para casillas activas en *polling* (120 s + ~2 s de procesamiento) queda holgadamente en ~2 min (`< 5 min`).
  * El filtrado temprano por *whitelist* (`RF-02`) descarta correos no relevantes antes de invocar al parser, ahorrando CPU y minimizando exposición de datos privados.
* **Negativas:**
  * Mayor complejidad en el *scheduler* (gestión de ventanas de prioridad, renovación automática de suscripciones push y manejo de `429 Too Many Requests` con *backoff*).
* **Neutrales:**
  * Requiere persistir un cursor incremental (`historyId` / `deltaLink` / `UID`) por cuenta para leer solo mensajes nuevos.

### Pros y Contras de las Opciones
* **Opción 1 (Polling fijo global):**
  * *Bueno:* Implementación trivial.
  * *Malo:* Inviable a escala de 15 M cuentas por cuotas de Gmail/Microsoft y costo de cómputo ocioso.
* **Opción 2 (Solo Push/Webhooks):**
  * *Bueno:* Latencia mínima (~segundos) y bajo consumo de CPU.
  * *Malo:* Proveedores IMAP genéricos no ofrecen webhooks; una notificación perdida sin sondeo de reconciliación dejaría reservas sin detectar.
* **Opción 3 (Híbrida Push + Polling Adaptativo):**
  * *Bueno:* Cumple `< 5 min`, soporta proveedores heterogéneos (OAuth y IMAP) y protege las cuotas de API.
  * *Malo:* Requiere mantener tanto receptores de webhook como colas de sondeo priorizado.

### Validación y Cumplimiento
Simulación de carga sobre el *scheduler* con 500.000 cuentas activas (70% push / 30% polling cada 120 s) comprobando latencia de propagación $P_{95} < 3\text{ minutos}$ y 0 violaciones de cuota por manejo de *backoff*.

### Más información
* **ADRs relacionados:** Publica eventos sobre [ADR-002](#adr-002-comunicación-asíncrona-con-arquitectura-orientada-a-eventos-eda-y-message-broker); utiliza tokens delegados definidos en [ADR-008](#adr-008-autenticación-y-delegación-de-correo-con-oauth-20-y-jwt).
* **Trazabilidad:** [Iteración ADD 1](03‐Iteraciones‐ADD#iteración-1-estructura-general-del-sistema-bffs-e-ingesta-asíncrona) · [Secuencia Correo](05‐Vistas‐Arquitectonicas#32-flujo-asíncrono-de-ingesta-de-correo-qa-01c) · [API Filtros de Correo](06‐Especificaciones‐API#3-módulo-de-filtros-y-configuración-de-correo-rf-01--rf-02).

---

## ADR-004: Patrón Backend for Frontend (BFF) Diferenciado para Web y Móvil

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-27
* **Historia Técnica:** [Iteración ADD 1](03‐Iteraciones‐ADD#iteración-1-estructura-general-del-sistema-bffs-e-ingesta-asíncrona) y [Iteración ADD 2](03‐Iteraciones‐ADD#iteración-2-persistencia-lectura-de-baja-latencia-alta-disponibilidad-multi-az-y-multi-región) — Optimización de canales de cliente

### Contexto y Planteo del Problema
Trotamundos atiende dos canales con perfiles técnicos dispares: una aplicación Web de escritorio (`< 800 ms`) y una App Móvil en redes 4G/5G que debe lograr un **First Contentful Paint (FCP) menor a 1.4 segundos** (`QA-01.B`) y explotar capacidades nativas como GPS (`QA-07.A`). Exponer una única API genérica provocaría *over-fetching* y múltiples viajes de ida y vuelta (*chattiness*) en dispositivos móviles.

### Drivers de Decisión
* **QA-01.B (Rendimiento Móvil):** FCP inferior a `1.4 segundos` en 4G.
* **QA-01.A (Rendimiento Web):** Tiempo de respuesta inferior a `800 ms`.
* **QA-07.A (Usabilidad e i18n):** Adaptación contextual por GPS, idioma y moneda.
* **CON-01:** Paridad funcional Web y Móvil.

### Opciones Consideradas
1. **API Gateway Única y Genérica (*One-size-fits-all*):** Los mismos endpoints y payloads para Web y Móvil.
2. **Capa GraphQL Centralizada Compartida:** Un endpoint GraphQL único donde cada cliente selecciona campos.
3. **Patrón Backend for Frontend (BFF) con compuertas dedicadas (`Web-BFF` y `Mobile-BFF`):** Un servicio de borde adaptado a cada experiencia.

### Decisión
Opción elegida: **Opción 3 (BFF Diferenciado para Web y Móvil)**, siguiendo el principio *one experience, one BFF*.

### Consecuencias
* **Positivas:**
  * `Mobile-BFF` agrega llamadas en el servidor y entrega payloads compactos (`< 15 KB` gzip), cumpliendo FCP `< 1.4 s`.
  * Encapsula la lógica contextual de coordenadas GPS y formato localizado por dispositivo.
  * Permite evolucionar contratos Web y Móvil sin bloqueos cruzados.
* **Negativas:**
  * Mantenimiento y despliegue de dos servicios de borde adicionales.
* **Neutrales:**
  * Los BFFs no contienen lógica de dominio; solo orquestación, agregación y presentación.

### Pros y Contras de las Opciones
* **Opción 1 (API Gateway Única):**
  * *Bueno:* Un solo componente que desplegar.
  * *Malo:* Compromete el FCP móvil por payloads inflados o múltiples llamadas secuenciales.
* **Opción 2 (GraphQL Centralizado):**
  * *Bueno:* Flexibilidad de consulta por cliente.
  * *Malo:* Complejidad de caché HTTP/CDN, riesgo de consultas anidadas costosas y mayor curva operativa.
* **Opción 3 (BFFs Diferenciados):**
  * *Bueno:* Optimización específica por canal, caché HTTP limpia y soporte directo a GPS/i18n.
  * *Malo:* Duplicación controlada de código de enrutamiento/orquestación.

### Validación y Cumplimiento
Auditoría con Lighthouse y emulación 4G verificando payload inicial móvil `< 15 KB` y FCP `< 1.4 s`.

### Más información
* **ADRs relacionados:** Se apoya en [ADR-001](#adr-001-adopción-del-estilo-arquitectónico-de-microservicios), consume lecturas cacheadas de [ADR-006](#adr-006-estrategia-de-caché-distribuida-redis-cache-aside) y resuelve presentación localizada de [ADR-011](#adr-011-internacionalización-i18n-husos-horarios-y-localización-contextual).
* **Trazabilidad:** [Iteración ADD 1](03‐Iteraciones‐ADD#iteración-1-estructura-general-del-sistema-bffs-e-ingesta-asíncrona) · [Vista C&C](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc) · Newman (*Building Microservices*, Cap. 14).

---

## ADR-005: Elección de Base de Datos Transaccional (PostgreSQL), Réplicas y Ciclo de Vida de Datos

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-28
* **Historia Técnica:** [Iteración ADD 2](03‐Iteraciones‐ADD#iteración-2-persistencia-lectura-de-baja-latencia-alta-disponibilidad-multi-az-y-multi-región) — Persistencia autoritativa y gestión del ciclo de vida de datos

### Contexto y Planteo del Problema
Trotamundos almacena 15 millones de cuentas, viajes agrupados, reservas heterogéneas (vuelos, hoteles, autos, trenes, buses), listas blancas de correo y enlaces compartidos. El sistema requiere garantías ACID en mutaciones manuales/automáticas (`RF-04`), consultas consistentes por usuario/viaje, archivado automático al finalizar cada viaje (`RF-05`) y escalabilidad para picos de lectura sin degradar escrituras. ¿Qué motor de persistencia transaccional y estrategia de gestión de datos adoptar?

### Drivers de Decisión
* **RF-04 y RF-05:** Consistencia en creación/edición de reservas y archivado automático de viajes completados.
* **QA-01.A y QA-03.A:** Soportar 15 M cuentas, 2 M WAU y lecturas frías en *cache miss* sin saturar el nodo de escritura.
* **QA-06.A:** Extensibilidad del modelo para futuros medios de transporte sin migraciones disruptivas.
* **CRN-01:** Separar almacenamiento transaccional (OLTP) de las cargas analíticas pesadas (OLAP).

### Opciones Consideradas
1. **Base de datos NoSQL Documental pura (MongoDB / DynamoDB):** Guardar cada viaje como un documento autocontenido sin esquema fijo.
2. **Base de datos relacional única sin réplicas (escalado vertical):** Un solo nodo PostgreSQL creciendo en CPU/RAM.
3. **PostgreSQL (Amazon RDS / Aurora) con Réplicas de Lectura, columnas JSONB para extensiones y particionamiento/archivado por fecha:** Modelo relacional normalizado para entidades núcleo, réplicas de lectura dedicadas a *cache misses* y particionamiento temporal de viajes finalizados.

### Decisión
Opción elegida: **Opción 3 (PostgreSQL con Réplicas de Lectura y particionamiento/archivado)**, porque combina integridad referencial ACID, flexibilidad controlada (`JSONB` / tablas de especialización) y separación limpia entre escrituras y lecturas frías.

### Consecuencias
* **Positivas:**
  * Integridad ACID y unicidad estricta de `idempotency_key` y `codigo_confirmacion` por proveedor.
  * El particionamiento por `fecha_fin` y el archivado automático (`RF-05`, moviendo viajes finalizados hace `> 7 días` a particiones históricas) mantienen pequeños los índices activos de consulta.
  * Las réplicas de lectura absorben *cache misses* y descartan contención con escrituras.
* **Negativas:**
  * Replicación asíncrona hacia réplicas de lectura introduce un *lag* mínimo (milisegundos) entre escritura y lectura fría.
  * Si el volumen de escrituras creciera un orden de magnitud adicional, requeriría *sharding* por `usuario_id`.
* **Neutrales:**
  * El acceso se realiza mediante pool de conexiones (`PgBouncer` / RDS Proxy) para evitar agotamiento de conexiones desde microservicios efímeros.

### Pros y Contras de las Opciones
* **Opción 1 (NoSQL Documental pura):**
  * *Bueno:* Flexibilidad de esquema y escalado horizontal nativo.
  * *Malo:* Mayor complejidad para relaciones cruzadas (enlaces compartidos, tickets de chatbot, integridad de reservas) y migraciones de documentos ante cambios de consulta.
* **Opción 2 (Relacional única sin réplicas):**
  * *Bueno:* Consistencia fuerte inmediata y arquitectura simple.
  * *Malo:* Punto único de falla y límite rígido de escalado vertical ante picos del +500%.
* **Opción 3 (PostgreSQL + Réplicas + Particionamiento):**
  * *Bueno:* Equilibrio óptimo entre consistencia ACID, rendimiento predecible de índices activos y madurez operativa en AWS.
  * *Malo:* Exige gestionar política de particionamiento/archivado y monitoreo de *replication lag*.

### Validación y Cumplimiento
Benchmark sobre 15 M de filas de usuarios y 50 M de reservas particionadas verificando consultas indexadas por `usuario_id` + `estado = 'ACTIVO'` en `< 60 ms` ($P_{95}$) y ejecución diaria del archivado automático sin bloqueo de tablas activas.

### Más información
* **ADRs relacionados:** Protegida en lectura por [ADR-006](#adr-006-estrategia-de-caché-distribuida-redis-cache-aside), replicada globalmente en [ADR-007](#adr-007-despliegue-multi-az-y-estrategia-multi-región-para-disponibilidad-global), y descargada de consultas pesadas por [ADR-012](#adr-012-segregación-de-consultas-analíticas-y-monetización-mediante-cqrs-y-almacén-olap).
* **Trazabilidad:** [Iteración ADD 2](03‐Iteraciones‐ADD#iteración-2-persistencia-lectura-de-baja-latencia-alta-disponibilidad-multi-az-y-multi-región) · [Modelo ER](05‐Vistas‐Arquitectonicas#5-modelo-de-datos-entidad-relación-persistencia-y-dominio) · [Vista de Despliegue](05‐Vistas‐Arquitectonicas#4-vista-de-despliegue-en-la-nube-aws-multi-az-y-multi-región).

---

## ADR-006: Estrategia de Caché Distribuida Redis (Cache-Aside)

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-28
* **Historia Técnica:** [Iteración ADD 2](03‐Iteraciones‐ADD#iteración-2-persistencia-lectura-de-baja-latencia-alta-disponibilidad-multi-az-y-multi-región) — Optimización de latencia de lectura

### Contexto y Planteo del Problema
Las consultas al panel de itinerarios superan a las escrituras en un ratio estimado de 20:1 y deben responder en `< 800 ms` ($P_{95}$, `QA-01.A`) incluso ante picos del +500% (`QA-03.A`). Impactar directamente a PostgreSQL ([ADR-005](#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos)) en cada apertura del panel saturaría las réplicas durante tormentas o cancelaciones masivas. ¿Qué estrategia de caché permite acelerar lecturas de manera consistente entre réplicas *stateless*?

### Drivers de Decisión
* **QA-01.A:** Tiempo de respuesta web `< 800 ms` ($P_{95}$).
* **QA-01.B:** FCP móvil `< 1.4 s`.
* **QA-03.A:** Absorber hasta ~1.500 req/s en picos disruptivos.

### Opciones Consideradas
1. **Sin caché (consultas directas a Read Replicas):** Delegar todas las lecturas a PostgreSQL.
2. **Caché en memoria local (*In-Process* en cada contenedor):** Almacenar itinerarios en RAM del proceso del microservicio.
3. **Clúster Distribuido Redis con patrón *Cache-Aside*, TTL 15 min e invalidación por eventos:** Caché compartida en memoria replicada entre AZs y regiones.

### Decisión
Opción elegida: **Opción 3 (Redis Cluster con patrón Cache-Aside e invalidación reactiva)**, dimensionado en 64 GB para alojar el *working set* de los 2 M WAU (~30 GB).

### Consecuencias
* **Positivas:**
  * Lectura de itinerarios en `< 10 ms` en la capa de datos, permitiendo $P_{95}$ total web de 250–450 ms (`< 800 ms`).
  * Protege a PostgreSQL frente a ráfagas repetitivas de consulta.
  * Sirve también para *denylist* efímera de JWT/enlaces revocados y tasas de cambio cacheadas.
* **Negativas:**
  * Costo adicional de infraestructura gestionada (ElastiCache).
  * Posibilidad acotada de *stale data* si falla un evento de invalidación (acotada por TTL de 15 min).
* **Neutrales:**
  * Ante una caída total de Redis, el sistema degrada controladamente hacia las Read Replicas de PostgreSQL (*cache-miss fallback*).

### Pros y Contras de las Opciones
* **Opción 1 (Solo Read Replicas):**
  * *Bueno:* Sin lógica de invalidación.
  * *Malo:* Mayor latencia base y costo elevado de escalar réplicas SQL para absorber picos del +500%.
* **Opción 2 (Caché local *in-process*):**
  * *Bueno:* Latencia sub-milisegundo sin salto de red.
  * *Malo:* Inconsistencia entre contenedores detrás del balanceador y desperdicio de memoria duplicada.
* **Opción 3 (Redis distribuido):**
  * *Bueno:* Estado compartido entre réplicas, ultra baja latencia y failover automático de nodos.
  * *Malo:* Exige disciplina en claves de invalidación y reconexiones.

### Validación y Cumplimiento
Prueba de carga sostenida a 1.500 req/s verificando *hit rate* $\ge 85\%$ en sesiones de consulta repetida y latencia $P_{95} < 450\text{ ms}$.

### Más información
* **ADRs relacionados:** Acelera lecturas sobre [ADR-005](#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos), se invalida vía [ADR-002](#adr-002-comunicación-asíncrona-con-arquitectura-orientada-a-eventos-eda-y-message-broker), se replica globalmente según [ADR-007](#adr-007-despliegue-multi-az-y-estrategia-multi-región-para-disponibilidad-global) y atiende a [ADR-004](#adr-004-patrón-backend-for-frontend-bff-diferenciado-para-web-y-móvil).
* **Trazabilidad:** [Iteración ADD 2](03‐Iteraciones‐ADD#iteración-2-persistencia-lectura-de-baja-latencia-alta-disponibilidad-multi-az-y-multi-región) · [Secuencia Caché](05‐Vistas‐Arquitectonicas#31-flujo-de-consulta-de-itinerario-con-caché-qa-01a).

---

## ADR-007: Despliegue Multi-AZ y Estrategia Multi-Región para Disponibilidad Global

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-28
* **Historia Técnica:** [Iteración ADD 2](03‐Iteraciones‐ADD#iteración-2-persistencia-lectura-de-baja-latencia-alta-disponibilidad-multi-az-y-multi-región) — Redundancia geográfica y disponibilidad global

### Contexto y Planteo del Problema
El enunciado exige operación global con un máximo de **5 minutos mensuales de inactividad no planificada** (`99.988%`, `QA-02.A`) y preparación arquitectónica para el mercado internacional (**Multi-Región**, `CON-04`). Un despliegue confinado a una única región (incluso Multi-AZ) queda expuesto a interrupciones regionales completas y penaliza con alta latencia de red a viajeros en otros continentes. ¿Qué topología de despliegue global equilibra disponibilidad, latencia, consistencia y complejidad?

### Drivers de Decisión
* **QA-02.A:** Disponibilidad $\ge 99.988\%$ (máx. 300 s/mes de inactividad).
* **CON-04:** Despliegue Multi-Región en nube pública con tolerancia a desastres regionales.
* **QA-01.A / QA-01.B / QA-07.A:** Baja latencia para viajeros internacionales en distintos continentes.

### Opciones Consideradas
1. **Single-Region Multi-AZ:** Dos o más Zonas de Disponibilidad dentro de una única región AWS (`us-east-1`).
2. **Multi-Región Active-Active con escritura Multi-Master:** Escrituras y lecturas activas simultáneas en múltiples regiones con replicación bidireccional.
3. **Multi-Región Active-Passive (escrituras) con Lecturas Locales Activas (Multi-AZ en cada región):** Región Primaria (`us-east-1`, 2 AZs) para escrituras y lecturas + Región Secundaria (`eu-west-1`, 2 AZs) sirviendo lecturas locales desde ElastiCache Global Datastore y PostgreSQL Cross-Region Read Replica, lista para promoción ante caída regional vía Route 53.

### Decisión
Opción elegida: **Opción 3 (Multi-Región con Lecturas Locales Activas y *Failover* Regional Automatizado)**, porque cumple `CON-04` y `QA-02.A` sin introducir los conflictos de escritura concurrente de un esquema *multi-master*.

### Consecuencias
* **Positivas:**
  * Caída de instancia o AZ: RTO `0–10 s` en cómputo y `30–60 s` en BD Multi-AZ (RPO = 0).
  * Caída de Región completa: Route 53 (`health checks` 30 s + TTL 30–60 s) + promoción de réplica regional logran RTO $\approx 90\text{–}120\text{ s}$ (dentro de los `300 s/mes`), con RPO $\le 5\text{ s}$.
  * Viajeros europeos/EMEA resuelven lecturas localmente sin latencia transatlántica.
* **Negativas:**
  * Costo de mantener cómputo cálido y réplicas de datos en una segunda región.
  * Las escrituras originadas en la región secundaria tienen 1 salto interregional (~80–120 ms) hacia la primaria (aceptable frente al ratio 20:1 de lecturas).
* **Neutrales:**
  * Sienta la base para habilitar residencia regional de datos (ej. cumplimiento GDPR) asignando *shards* regionales a futuro.

### Pros y Contras de las Opciones
* **Opción 1 (Single-Region Multi-AZ):**
  * *Bueno:* Menor costo y operación más simple.
  * *Malo:* Incumple `CON-04`; una caída regional excede fácilmente el presupuesto de 5 min/mes.
* **Opción 2 (Multi-Región Active-Active Multi-Master):**
  * *Bueno:* Latencia mínima también en escrituras globales.
  * *Malo:* Alta complejidad de resolución de conflictos en reservas y costo operativo desproporcionado para el volumen de escritura.
* **Opción 3 (Multi-Región con Lecturas Locales + Failover):**
  * *Bueno:* Baja latencia global en lecturas (95% del tráfico), consistencia clara en escrituras y RTO regional `< 2 min`.
  * *Malo:* RPO de pocos segundos ante desastre regional súbito.

### Validación y Cumplimiento
Simulacro de *Chaos Engineering* bloqueando el endpoint de salud de la región primaria y midiendo conmutación de Route 53 + promoción de réplica en `< 120 segundos` con pérdida de datos $\le 5\text{ s}$.

### Más información
* **ADRs relacionados:** Extiende la topología física de [ADR-005](#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos) y [ADR-006](#adr-006-estrategia-de-caché-distribuida-redis-cache-aside); complementa la tolerancia a fallos externos de [ADR-014](#adr-014-resiliencia-ante-apis-externas-mediante-circuit-breaker-timeouts-y-cola-outbox) y la operación internacional de [ADR-011](#adr-011-internacionalización-i18n-husos-horarios-y-localización-contextual).
* **Trazabilidad:** [Iteración ADD 2](03‐Iteraciones‐ADD#iteración-2-persistencia-lectura-de-baja-latencia-alta-disponibilidad-multi-az-y-multi-región) · [Vista de Despliegue Multi-Región](05‐Vistas‐Arquitectonicas#4-vista-de-despliegue-en-la-nube-aws-multi-az-y-multi-región).

---

## ADR-008: Autenticación y Delegación de Correo con OAuth 2.0 y JWT

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-29
* **Historia Técnica:** [Iteración ADD 3](03‐Iteraciones‐ADD#iteración-3-seguridad-extensibilidad-internacionalización-i18n-y-segregación-de-datos-analíticos) — Autenticación sin estado y privacidad de correo

### Contexto y Planteo del Problema
Trotamundos accede a casillas personales para leer confirmaciones (`RF-01`) y protege los itinerarios privados de 15 millones de usuarios (`QA-05.A`, `QA-05.B`). La restricción `CON-02` prohíbe almacenar contraseñas de correo de terceros, y la escala distribuida multi-región dificulta mantener sesiones *stateful* centralizadas en base de datos.

### Drivers de Decisión
* **CON-02 y QA-05.B:** Cero almacenamiento de contraseñas de correo externas; revocación en `< 60 s`.
* **QA-05.A:** Control de acceso estricto por usuario en API Gateway y microservicios.
* **QA-01.A / QA-03.A:** Validación rápida de sesión sin sobrecargar la base de datos.

### Opciones Consideradas
1. **Credenciales IMAP cifradas en BD + Sesiones *stateful*:** Persistir contraseñas externas cifradas y validar cada petición en BD.
2. **OAuth 2.0 para correo + Sesiones distribuidas en Redis:** Delegar correo por OAuth pero consultar sesión en Redis en cada request.
3. **Delegación OAuth 2.0 (PKCE + tokens cifrados AES-256 en KMS) + Tokens JWT *stateless* (`RS256`):** Validación criptográfica local de JWT en Gateway/BFF y revocación selectiva vía *denylist* en Redis.

### Decisión
Opción elegida: **Opción 3 (OAuth 2.0 + KMS + JWT *stateless*)**, garantizando cero almacenamiento de passwords y validación perimetral en `< 2 ms`.

### Consecuencias
* **Positivas:**
  * Cumplimiento estricto de `CON-02`: nunca se solicitan ni persisten contraseñas de correo.
  * Validación de identidad sin consultas a BD en cada petición HTTP, compatible con múltiples regiones.
* **Negativas:**
  * Gestión del ciclo de vida y rotación de *refresh tokens* OAuth 2.0.
  * Revocación inmediata de un JWT antes de su expiración (15 min) requiere consultar una *denylist* ligera en Redis.
* **Neutrales:**
  * Claves de cifrado de tokens OAuth gestionadas y rotadas por AWS KMS.

### Pros y Contras de las Opciones
* **Opción 1 (Credenciales IMAP + Sesiones BD):**
  * *Bueno:* Revocación trivial en servidor.
  * *Malo:* Viola `CON-02`, expone riesgo catastrófico de filtración y crea cuello de botella de sesiones.
* **Opción 2 (OAuth + Sesiones Redis):**
  * *Bueno:* Revocación inmediata sin *denylist*.
  * *Malo:* Agrega dependencia de estado de sesión en cada petición incluso en borde.
* **Opción 3 (OAuth 2.0 + JWT *stateless*):**
  * *Bueno:* Estándar de industria, escalabilidad multi-región y mínima latencia perimetral.
  * *Malo:* Exige manejo cuidadoso de tiempos de expiración cortos y rotación de llaves `JWKS`.

### Validación y Cumplimiento
Pruebas de seguridad automatizadas verificando rechazo `401/403` ante tokens vencidos, manipulados o de otro usuario, y auditoría de BD comprobando 0 contraseñas externas persistidas.

### Más información
* **ADRs relacionados:** Provee autorización a [ADR-003](#adr-003-estrategia-de-polling-adaptativo-e-ingesta-de-correo-electrónico), se complementa con [ADR-009](#adr-009-compartición-segura-de-itinerarios-mediante-enlaces-temporales-firmados-hmac) y usa [ADR-006](#adr-006-estrategia-de-caché-distribuida-redis-cache-aside) para *denylist*.
* **Trazabilidad:** [Iteración ADD 3](03‐Iteraciones‐ADD#iteración-3-seguridad-extensibilidad-internacionalización-i18n-y-segregación-de-datos-analíticos) · [Vista C&C](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc) · [Especificación OpenAPI](06‐Especificaciones‐API#7-extracto-de-contrato-openapi-30-yaml).

---

## ADR-009: Compartición Segura de Itinerarios mediante Enlaces Temporales Firmados (HMAC)

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-29
* **Historia Técnica:** [Iteración ADD 3](03‐Iteraciones‐ADD#iteración-3-seguridad-extensibilidad-internacionalización-i18n-y-segregación-de-datos-analíticos) — Compartición controlada en redes sociales y con contactos

### Contexto y Planteo del Problema
El requerimiento `RF-06` y el escenario crítico `QA-05.A` exigen permitir que un viajero comparta un itinerario en redes sociales o con contactos elegidos asegurando que solo personas designadas accedan, con permisos de solo lectura, expiración controlada y revocación inmediata, sin obligar al destinatario a registrarse en Trotamundos.

### Drivers de Decisión
* **QA-05.A (Seguridad — Driver H, H):** 0 accesos indebidos y bloqueo del 100% de enlaces vencidos, revocados o manipulados.
* **RF-06:** Compartición fluida en redes sociales y mensajería.
* **QA-05 (Privacidad):** Ocultar datos sensibles opcionales (precios, códigos de reserva) al tercero.

### Opciones Consideradas
1. **URLs públicas con ID del viaje (`GET /viajes/5501`):** Enlace directo por identificador interno.
2. **Compartición exclusiva entre cuentas registradas (ACL por email):** Exigir creación de cuenta al contacto invitado.
3. **Enlaces temporales firmados con HMAC-SHA256, token opaco no enumerable, TTL y registro de revocación:** URL efímera con firma criptográfica, fecha de expiración y estado revocable en `ENLACE_COMPARTIDO` / Redis.

### Decisión
Opción elegida: **Opción 3 (Enlaces Temporales Firmados con HMAC-SHA256)**, balanceando máxima seguridad criptográfica y cero fricción de acceso para familiares o contactos.

### Consecuencias
* **Positivas:**
  * Elimina ataques de enumeración (IDOR) y adulteración de parámetros (`exp`, `permisos`).
  * Permite revocación inmediata por parte del viajero y ocultamiento opcional de precios/PII.
* **Negativas:**
  * Quien posea la URL válida puede reenviarla a un tercero antes de su expiración (riesgo inherente al modelo *capability URL*, mitigado con TTL corto y revocación en 1 clic).
* **Neutrales:**
  * Requiere almacenar metadatos del enlace (`token_hash`, `fecha_expiracion`, `revocado`) y rotar periódicamente la clave HMAC.

### Pros y Contras de las Opciones
* **Opción 1 (IDs secuenciales):**
  * *Bueno:* Implementación inmediata.
  * *Malo:* Críticamente vulnerable a enumeración de itinerarios privados.
* **Opción 2 (Solo cuentas registradas):**
  * *Bueno:* Trazabilidad por identidad del receptor.
  * *Malo:* Alta fricción en redes sociales y mensajería.
* **Opción 3 (Enlaces firmados HMAC):**
  * *Bueno:* Seguro contra manipulación/enumeración, revocable y sin fricción de registro.
  * *Malo:* Gestión de secreto criptográfico y estado de revocación.

### Validación y Cumplimiento
Pruebas automatizadas alterando 1 carácter del token o firma, o consultando un enlace vencido/revocado, verificando respuesta `403 Forbidden` en el 100% de los casos.

### Más información
* **ADRs relacionados:** Complementa [ADR-008](#adr-008-autenticación-y-delegación-de-correo-con-oauth-20-y-jwt); persiste metadatos en [ADR-005](#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos) y cachea revocaciones en [ADR-006](#adr-006-estrategia-de-caché-distribuida-redis-cache-aside).
* **Trazabilidad:** [Iteración ADD 3](03‐Iteraciones‐ADD#iteración-3-seguridad-extensibilidad-internacionalización-i18n-y-segregación-de-datos-analíticos) · [Modelo ER](05‐Vistas‐Arquitectonicas#5-modelo-de-datos-entidad-relación-persistencia-y-dominio) · [API Compartición](06‐Especificaciones‐API#2-módulo-de-seguridad-y-compartición-de-itinerarios-rf-06--qa-05a).

---

## ADR-010: Arquitectura Hexagonal y Anti-Corruption Layer (ACL) para Adaptadores de Transporte

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-29
* **Historia Técnica:** [Iteración ADD 3](03‐Iteraciones‐ADD#iteración-3-seguridad-extensibilidad-internacionalización-i18n-y-segregación-de-datos-analíticos) — Extensibilidad y mantenibilidad del dominio

### Contexto y Planteo del Problema
Trotamundos integra proveedores heterogéneos (aerolíneas, hoteles, rentadoras) y debe incorporar a futuro trenes, autobuses y ferries (`QA-06.A`, `< 4 días-persona`). Cada proveedor expone esquemas XML/JSON propietarios. Acoplar el modelo interno del dominio a formatos externos provocaría erosión arquitectónica y regresiones al agregar proveedores.

### Drivers de Decisión
* **QA-06.A (Evolucionabilidad):** Incorporar nueva modalidad de transporte en `< 4 días-persona`.
* **QA-04.A / QA-04.B (Integrabilidad e Interoperabilidad):** Integrar nuevo proveedor en `< 3 días-persona` y garantizar conversión estándar del 100% de mensajes válidos con compatibilidad $N/N-1$.
* **CRN-02:** Estructura modular clara y trazable del prototipo a producción.

### Opciones Consideradas
1. **Consumo directo de APIs externas en servicios de aplicación:** Mapear respuestas propietarias dentro de la lógica de negocio.
2. **Capa de utilidades / *helpers* compartidos:** Funciones sueltas de conversión sin inversión de dependencias.
3. **Arquitectura Hexagonal (Puertos y Adaptadores) con Anti-Corruption Layer (ACL):** El dominio define puertos polimórficos (`ExternalTransportProviderPort`) y cada proveedor reside en un adaptador aislado que traduce al modelo canónico.

### Decisión
Opción elegida: **Opción 3 (Arquitectura Hexagonal con ACL)**, protegiendo el dominio central frente a cambios en APIs de terceros.

### Consecuencias
* **Positivas:**
  * Sumar un proveedor o medio de transporte solo implica agregar un adaptador y su *mapper*, sin tocar lógica de viajes.
  * Pruebas unitarias rápidas del dominio mockeando los puertos de salida.
* **Negativas:**
  * Mayor cantidad de interfaces, DTOs y clases de mapeo.
* **Neutrales:**
  * Requiere disciplina estricta de paquetes (*architecturally evident coding style*, Keeling Cap. 8).

### Pros y Contras de las Opciones
* **Opción 1 (Consumo directo):**
  * *Bueno:* Rápido inicialmente.
  * *Malo:* Alto acoplamiento; cualquier cambio de un proveedor rompe el núcleo.
* **Opción 2 (Helpers compartidos):**
  * *Bueno:* Reutiliza funciones de parseo.
  * *Malo:* No invierte dependencias ni aísla contratos externos.
* **Opción 3 (Hexagonal + ACL):**
  * *Bueno:* Bajo acoplamiento, alta testeabilidad y cumplimiento del objetivo de `< 3–4 días-persona`.
  * *Malo:* Mayor abstracción inicial en el código.

### Validación y Cumplimiento
Prueba de evolución en el prototipo incorporando `TrainRenfeAdapter` implementando `ExternalTransportProviderPort` sin modificar ninguna línea del paquete `domain/` ni de la base de datos.

### Más información
* **ADRs relacionados:** Protegida en ejecución por los Circuit Breakers de [ADR-014](#adr-014-resiliencia-ante-apis-externas-mediante-circuit-breaker-timeouts-y-cola-outbox) y persistida sobre el modelo polimórfico de [ADR-005](#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos).
* **Trazabilidad:** [Iteración ADD 3](03‐Iteraciones‐ADD#iteración-3-seguridad-extensibilidad-internacionalización-i18n-y-segregación-de-datos-analíticos) · [Vista de Módulos](05‐Vistas‐Arquitectonicas#2-vista-de-módulos-organización-del-código-fuente-y-arquitectura-hexagonal) · Keeling (*Design It!*, Cap. 7 y 8).

---

## ADR-011: Internacionalización (i18n), Husos Horarios y Localización Contextual

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-29
* **Historia Técnica:** [Iteración ADD 3](03‐Iteraciones‐ADD#iteración-3-seguridad-extensibilidad-internacionalización-i18n-y-segregación-de-datos-analíticos) — Operación internacional y experiencia localizada

### Contexto y Planteo del Problema
Trotamundos opera en el mercado internacional atendiendo viajeros que cruzan múltiples husos horarios, idiomas y monedas (`QA-07.A`). Un vuelo que despega en Buenos Aires y aterriza en Tokio involucra dos zonas horarias con reglas distintas de horario de verano (*DST*), tarifas en distintas divisas e interfaz en el idioma del viajero. Guardar fechas en hora local sin zona o acoplar textos a los microservicios backend genera errores de horario y dificulta expandirse a nuevos mercados.

### Drivers de Decisión
* **QA-07.A (Usabilidad e i18n):** Interfaz y próximo evento de viaje localizados por GPS, idioma, zona horaria y moneda en `< 1 segundo`, con `0` errores de conversión horaria.
* **QA-06.A (Evolucionabilidad):** Incorporar nuevos idiomas sin redesplegar microservicios de dominio.
* **CON-01 / CON-04:** Operación global Web/Móvil sobre múltiples regiones.

### Opciones Consideradas
1. **Almacenar horas locales como *strings* y traducir textos en la base de datos:** Persistir fechas tal como las envía cada aerolínea y tablas de traducción SQL.
2. **Delegar toda la localización al cliente (frontend/app) sin soporte de zona IANA ni monedas en backend:** Enviar solo *timestamps* UTC crudos y resolver todo en el dispositivo.
3. **Estrategia canónica UTC + Zona Horaria IANA + Moneda ISO 4217 + Catálogos i18n en CDN/BFF:** Persistir todos los instantes en **UTC** acompañados del identificador **IANA** (`America/Argentina/Buenos_Aires`, `Asia/Tokyo`) y códigos **ISO 4217** (`USD`, `EUR`, `ARS`); servir diccionarios de idioma versionados desde CloudFront CDN y aplicar formato/contextualización GPS en los BFFs.

### Decisión
Opción elegida: **Opción 3 (UTC + IANA TZ + ISO 4217 + Catálogos i18n en CDN/BFF)**, garantizando precisión horaria en vuelos transoceánicos e independencia total entre dominio e idiomas.

### Consecuencias
* **Positivas:**
  * Elimina ambigüedades por horario de verano (DST) y cruces de línea de fecha al comparar horarios en UTC y renderizar con la zona IANA explícita del aeropuerto/hotel.
  * Permite agregar nuevos idiomas publicando nuevos JSON de traducción en S3/CloudFront sin tocar los microservicios core.
  * El `Mobile-BFF` cruza la posición GPS con las coordenadas y horarios UTC del itinerario cacheado para priorizar la tarjeta del próximo paso en `< 1 s`.
* **Negativas:**
  * Exige mantener actualizada la base `tzdata` en los entornos de ejecución y refrescar periódicamente tasas de cambio referenciales en Redis.
* **Neutrales:**
  * Los contratos API ([06. Especificaciones API](06‐Especificaciones‐API)) emplean exclusivamente ISO 8601 UTC (`Z`), códigos BCP-47 (`es-AR`, `en-US`) vía cabecera `Accept-Language` y códigos ISO 4217.

### Pros y Contras de las Opciones
* **Opción 1 (Horas locales en BD y traducciones SQL):**
  * *Bueno:* Aparentemente directo al parsear correos.
  * *Malo:* Falla al ordenar cronológicamente segmentos en distintas zonas y sobrecarga la BD con joins de traducción.
* **Opción 2 (Solo cliente sin zona IANA):**
  * *Bueno:* Backend más liviano.
  * *Malo:* Sin la zona IANA del destino/origen en el modelo, el cliente muestra la hora del dispositivo en lugar de la hora local del aeropuerto de embarque.
* **Opción 3 (UTC + IANA + ISO 4217 + CDN/BFF):**
  * *Bueno:* Estándar robusto de la industria aérea/turística, extensible a nuevos idiomas sin despliegue de backend.
  * *Malo:* Requiere que los adaptadores ACL normalicen las zonas horarias al ingerir reservas.

### Validación y Cumplimiento
Suite de pruebas automatizadas con itinerarios transoceánicos cruzando cambios DST y distintos idiomas (`Accept-Language`), verificando 0 desfases horarios y renderizado contextual en `< 1 segundo`.

### Más información
* **ADRs relacionados:** Se integra en [ADR-004](#adr-004-patrón-backend-for-frontend-bff-diferenciado-para-web-y-móvil) (BFFs), amplía el esquema de [ADR-005](#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos), normaliza entradas en [ADR-010](#adr-010-arquitectura-hexagonal-y-anti-corruption-layer-acl-para-adaptadores-de-transporte) y opera sobre [ADR-007](#adr-007-despliegue-multi-az-y-estrategia-multi-región-para-disponibilidad-global).
* **Trazabilidad:** [Iteración ADD 3](03‐Iteraciones‐ADD#iteración-3-seguridad-extensibilidad-internacionalización-i18n-y-segregación-de-datos-analíticos) · [Modelo ER](05‐Vistas‐Arquitectonicas#5-modelo-de-datos-entidad-relación-persistencia-y-dominio) · [QA-07.A](02‐Drivers‐Arquitectonicos#qa-07--usabilidad-e-internacionalización-usability--i18n).

---

## ADR-012: Segregación de Consultas Analíticas y Monetización mediante CQRS y Almacén OLAP

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-29
* **Historia Técnica:** [Iteración ADD 3](03‐Iteraciones‐ADD#iteración-3-seguridad-extensibilidad-internacionalización-i18n-y-segregación-de-datos-analíticos) — Arquitectura de datos analíticos

### Contexto y Planteo del Problema
El requerimiento `RF-07` establece que el equipo de datos ejecutará consultas analíticas pesadas (tendencias, destinos, tasas de cancelación) para monetización. Correr barridos históricos sobre PostgreSQL OLTP ([ADR-005](#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos)) provocaría contención de CPU/I/O y degradaría la latencia de `800 ms` de los viajeros (`CRN-01`). Además, los datos monetizados deben estar desvinculados de PII directa.

### Drivers de Decisión
* **RF-07:** Consultas analíticas pesadas sobre tendencias, destinos y cancelaciones.
* **CRN-01:** Cero impacto de la carga analítica sobre el rendimiento OLTP.
* **QA-01.A / QA-02.A:** Preservar `< 800 ms` y disponibilidad del núcleo operacional.
* **QA-05:** Privacidad de datos personales (anonimización previa a explotación comercial).

### Opciones Consideradas
1. **Consultas analíticas en la BD Primaria en horario nocturno:** Restringir reportes a ventanas de baja demanda.
2. **Consultas analíticas sobre una Réplica de Lectura OLTP:** Apuntar BI a una réplica PostgreSQL.
3. **CQRS + Pipeline de Eventos CDC hacia Almacén OLAP Columnar (S3/Parquet + Athena/ClickHouse) con anonimización PII:** Segregar físicamente el modelo analítico alimentado de forma asíncrona.

### Decisión
Opción elegida: **Opción 3 (CQRS + Almacén OLAP Columnar anonimizado)**, aislando por completo la infraestructura de monetización del núcleo operacional.

### Consecuencias
* **Positivas:**
  * 0% de impacto sobre CPU, memoria o bloqueos de la base OLTP.
  * El formato columnar Parquet acelera agregaciones sobre cientos de millones de registros históricos.
  * La capa consumidora elimina/hashea PII antes de escribir al Data Lake.
* **Negativas:**
  * Consistencia eventual de segundos a minutos en reportes analíticos.
  * Costo operativo del pipeline de ingesta y almacenamiento OLAP.
* **Neutrales:**
  * En el prototipo académico el patrón puede validarse con un almacén/tabla analítica desacoplada alimentada por eventos.

### Pros y Contras de las Opciones
* **Opción 1 (BD Primaria nocturna):**
  * *Bueno:* Costo de infraestructura nulo.
  * *Malo:* En operación global 24/7 no existen "horarios nocturnos" sin tráfico; alto riesgo de caída.
* **Opción 2 (Réplica de lectura OLTP):**
  * *Bueno:* Protege el nodo de escritura.
  * *Malo:* Los motores orientados a filas son ineficientes para barridos analíticos masivos y compiten con *cache misses*.
* **Opción 3 (CQRS + OLAP Columnar):**
  * *Bueno:* Aislamiento total, rendimiento óptimo para agregaciones y gobernanza de privacidad.
  * *Malo:* Requiere mantener el consumidor de eventos y esquemas analíticos.

### Validación y Cumplimiento
Benchmark ejecutando agregaciones sobre 1 millón de reservas en el almacén OLAP concurrentemente con carga transaccional, verificando variación `< 2%` en latencia OLTP.

### Más información
* **ADRs relacionados:** Consume eventos de [ADR-002](#adr-002-comunicación-asíncrona-con-arquitectura-orientada-a-eventos-eda-y-message-broker) y descarga a [ADR-005](#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos).
* **Trazabilidad:** [Iteración ADD 3](03‐Iteraciones‐ADD#iteración-3-seguridad-extensibilidad-internacionalización-i18n-y-segregación-de-datos-analíticos) · [Vista C&C](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc) · [API Analítica](06‐Especificaciones‐API#5-módulo-de-analítica-de-datos-y-monetización-rf-07--crn-01).

---

## ADR-013: Servicio Autónomo de Chatbot y Derivación Contextual con Tickets

* **Estado:** Aceptado *(validado en prototipo ejecutable Go — 2da entrega)*
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-30
* **Historia Técnica:** [Iteración ADD 4](03‐Iteraciones‐ADD#iteración-4-asistente-virtual-chatbot--opción-b-y-resiliencia-ante-apis-externas) — Módulo avanzado de soporte conversacional

### Contexto y Planteo del Problema
Para el alcance avanzado obligatorio se seleccionó la **Opción B: Asistente Virtual (Chatbot)** (`RF-08`). El bot resuelve consultas frecuentes de Nivel 1 y escala casos complejos (reembolsos, reclamos) a la agencia de viajes preferida transfiriendo el contexto completo. Se requiere evitar acoplar la carga conversacional al servicio nuclear de itinerarios y controlar estrictamente la información personal enviada a terceros.

### Drivers de Decisión
* **RF-08:** Resolución Nivel 1 y derivación contextual a la agencia preferida.
* **QA-01.A:** Respuestas automáticas en `< 800 ms`.
* **QA-03.A / QA-02.A:** Escalar soporte independientemente durante tormentas masivas sin afectar consultas de itinerarios.
* **QA-05.A:** Mínima divulgación de PII al derivar a la agencia.

### Opciones Consideradas
1. **Módulo de chat embebido en `Itinerary Service`:** Procesar sesiones conversacionales dentro del servicio nuclear.
2. **Delegación total a un SaaS externo de soporte (ej. Zendesk):** Tercerizar completamente conversación y contexto.
3. **Microservicio autónomo `Chatbot Service` con protocolo formal de derivación por tickets:** Servicio independiente que consulta contexto de solo lectura y emite tickets idempotentes a la agencia.

### Decisión
Opción elegida: **Opción 3 (Microservicio Autónomo de Chatbot)**, aislando tráfico y estado de sesiones conversacionales del núcleo de viajes.

### Consecuencias
* **Positivas:**
  * Una avalancha de consultas en el chat ante cancelaciones climáticas no degrada el panel principal.
  * Control preciso del payload enviado a la agencia y facilidad para simular/reemplazar agencias.
* **Negativas:**
  * Salto de red interno (~15–20 ms) hacia `Itinerary Service` para obtener contexto de reserva.
* **Neutrales:**
  * Obliga a usar `Idempotency-Key` en cada ticket derivado para evitar duplicados ante reintentos.

### Pros y Contras de las Opciones
* **Opción 1 (Embebido):**
  * *Bueno:* Menos servicios iniciales.
  * *Malo:* Fuerte acoplamiento de recursos entre chat y gestión de reservas.
* **Opción 2 (SaaS externo):**
  * *Bueno:* Menor desarrollo propio.
  * *Malo:* Alto costo por volumen (2 M WAU), menor control de privacidad y difícil demostración en prototipo.
* **Opción 3 (Servicio Autónomo):**
  * *Bueno:* Escalado independiente, responsabilidad única y alta trazabilidad contractual.
  * *Malo:* Requiere gestionar sesiones propias (`SESION_CHAT`) y comunicación interna.

### Validación y Cumplimiento
Pruebas funcionales y de carga verificando resolución Nivel 1 en `< 300 ms` y generación de `ticketDerivacion` con estado `RECIBIDO` e idempotencia ante envíos duplicados.

### Más información
* **ADRs relacionados:** Sigue el estilo de [ADR-001](#adr-001-adopción-del-estilo-arquitectónico-de-microservicios) y se protege ante caídas de la agencia mediante [ADR-014](#adr-014-resiliencia-ante-apis-externas-mediante-circuit-breaker-timeouts-y-cola-outbox).
* **Trazabilidad:** [Iteración ADD 4](03‐Iteraciones‐ADD#iteración-4-asistente-virtual-chatbot--opción-b-y-resiliencia-ante-apis-externas) · [Secuencia Chatbot](05‐Vistas‐Arquitectonicas#33-flujo-del-chatbot-y-derivación-contextual-con-circuit-breaker-rf-08-y-qa-02a) · [API Chatbot](06‐Especificaciones‐API#4-módulo-avanzado-asistente-virtual-chatbot---opción-b).

---

## ADR-014: Resiliencia ante APIs Externas mediante Circuit Breaker, Timeouts y Cola Outbox

* **Estado:** Aceptado
* **Decisores:** Nicola Satragni, Franco Nelli
* **Fecha:** 2026-10-30
* **Historia Técnica:** [Iteración ADD 4](03‐Iteraciones‐ADD#iteración-4-asistente-virtual-chatbot--opción-b-y-resiliencia-ante-apis-externas) — Tolerancia a fallos de dependencias externas

### Contexto y Planteo del Problema
Trotamundos depende de APIs de terceros fuera de su control operativo: aerolíneas, hoteles, rentadoras y sistemas de ticketing de agencias preferidas. Durante disrupciones climáticas masivas, estas APIs sufren latencias extremas o caídas. Llamadas HTTP síncronas sin acotación agotarían los hilos de los microservicios locales (*thread pool exhaustion*), provocando fallos en cascada que violarían `QA-02.A` (`99.988%`).

### Drivers de Decisión
* **QA-02.A (Disponibilidad `99.988%`):** Contener fallos externos sin propagar caídas internas.
* **QA-04.A (Interoperabilidad):** Integración robusta con proveedores turísticos y agencias.
* **RF-08:** Garantizar que ningún ticket de derivación del Chatbot se pierda si la agencia está temporalmente caída.

### Opciones Consideradas
1. **Llamadas HTTP directas con timeout largo por defecto (30 s):** Esperar respuesta estándar del cliente HTTP.
2. **Reintentos inmediatos en bucle cerrado (*Immediate Retries*):** Reintentar al instante ante cada error.
3. **Circuit Breaker + Timeouts agresivos (2.5 s) + Bulkhead + Cola Outbox idempotente:** Cortar llamadas al superar el umbral de fallos, aislar pools por proveedor y persistir envíos fallidos en Outbox para entrega diferida con *backoff* exponencial.

### Decisión
Opción elegida: **Opción 3 (Circuit Breaker + Timeouts + Bulkhead + Cola Outbox)**, combinando contención rápida (*fail-fast*) y entrega eventual garantizada.

### Consecuencias
* **Positivas:**
  * Si una aerolínea o agencia se cuelga, tras 5 fallos el circuito abre y las peticiones subsiguientes fallan rápido en `< 20 ms`, protegiendo los recursos locales.
  * Los *Bulkheads* evitan que la falla de un proveedor de vuelos afecte a hoteles o trenes.
  * Los tickets del chatbot quedan resguardados en la cola Outbox hasta que la agencia recupere servicio.
* **Negativas:**
  * Mayor complejidad de configuración y observabilidad (métricas de estado `Closed / Open / Half-Open` y profundidad de Outbox).
* **Neutrales:**
  * Requiere `Idempotency-Key` obligatoria en toda escritura saliente hacia terceros.

### Pros y Contras de las Opciones
* **Opción 1 (Timeouts largos):**
  * *Bueno:* Trivial de implementar.
  * *Malo:* Bloquea hilos y provoca caída en cascada bajo concurrencia moderada.
* **Opción 2 (Reintentos inmediatos):**
  * *Bueno:* Recupera microcortes aislados.
  * *Malo:* Agrava la caída del servicio externo (*thundering herd*) y multiplica latencia.
* **Opción 3 (Circuit Breaker + Bulkhead + Outbox):**
  * *Bueno:* Estabilidad comprobada, degradación elegante y cero pérdida de tickets.
  * *Malo:* Exige calibrar umbrales y probar escenarios de caos.

### Validación y Cumplimiento
Prueba de inyección de latencia (5 s) y errores HTTP `500` en mock de agencia/aerolínea comprobando apertura del circuito tras 5 fallos consecutivos, *fail-fast* en `< 20 ms` y entrega automática posterior desde la cola Outbox sin duplicar tickets.

### Más información
* **ADRs relacionados:** Protege a los adaptadores de [ADR-010](#adr-010-arquitectura-hexagonal-y-anti-corruption-layer-acl-para-adaptadores-de-transporte) y al flujo de derivación de [ADR-013](#adr-013-servicio-autónomo-de-chatbot-y-derivación-contextual-con-tickets); complementa la disponibilidad de infraestructura de [ADR-007](#adr-007-despliegue-multi-az-y-estrategia-multi-región-para-disponibilidad-global).
* **Trazabilidad:** [Iteración ADD 4](03‐Iteraciones‐ADD#iteración-4-asistente-virtual-chatbot--opción-b-y-resiliencia-ante-apis-externas) · [Secuencia Chatbot](05‐Vistas‐Arquitectonicas#33-flujo-del-chatbot-y-derivación-contextual-con-circuit-breaker-rf-08-y-qa-02a) · Newman (*Building Microservices*, Cap. 12).
