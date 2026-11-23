# 03. Iteraciones del Proceso ADD 3.0 (Attribute-Driven Design)

El método **Attribute-Driven Design (ADD 3.0)** (Cervantes & Kazman, 2016; Bass et al., 2021, Cap. 20) organiza el diseño arquitectónico en una **ronda** que inicia con el **Paso 1 (Revisión de entradas)** y luego ejecuta sucesivas **iteraciones** repitiendo estrictamente los **Pasos 2 a 7**:

1. **Paso 1 (inicio de ronda):** Revisar entradas, propósito de diseño y conformar el *Design Backlog*.
2. **Paso 2:** Establecer el objetivo de la iteración seleccionando drivers.
3. **Paso 3:** Elegir uno o más elementos del sistema a refinar.
4. **Paso 4:** Elegir conceptos de diseño que satisfagan los drivers (con tabla comparativa de alternativas).
5. **Paso 5:** Instanciar elementos arquitectónicos, asignar responsabilidades y definir interfaces.
6. **Paso 6:** Esbozar vistas y registrar decisiones de diseño (enlazando vistas, tradeoffs y ADRs).
7. **Paso 7:** Analizar el diseño actual, verificar cuantitativamente el cumplimiento y actualizar el **Design Kanban** acumulado (incluyendo *concerns* emergentes).

Siguiendo el principio *let risk be your guide*, el orden de las 4 iteraciones prioriza primero el **núcleo del enunciado** (estructura global, ingesta de correos/APIs, lectura de baja latencia, persistencia, disponibilidad global, seguridad, i18n y analítica) y aborda el módulo avanzado (**Chatbot — Opción B**, previsto para implementación en 2da entrega) una vez resuelto el núcleo transaccional.

---

## Paso 1 (Inicio de Ronda): Revisión de Entradas y Design Backlog

* **Propósito de diseño de la ronda:** Producir una arquitectura *greenfield* verificable y trazable para **Trotamundos** (15 M cuentas, 2 M WAU, picos dom-lun / jue-vie y disrupciones del +500%) que guíe el desarrollo del prototipo bajo *Spec-driven Development* (`CON-03`).
* **Entradas validadas ([01. Contexto](01‐Analisis‐Inicial‐y‐Contexto) y [02. Drivers](02‐Drivers‐Arquitectonicos)):**
  * **Drivers Críticos de Calidad `(H, H)`:** `QA-01.A` (Web `< 800 ms` $P_{95}$), `QA-02.A` (Disponibilidad $\ge 99.988\%$ / máx. `5 min/mes`, Multi-AZ y Multi-Región), `QA-03.A` (Escalabilidad 15M/2M WAU y picos +500%), `QA-05.A` (Seguridad y enlaces compartidos).
  * **Funcionalidad Primaria del Núcleo:** `RF-01` (correo), `RF-02` (whitelists), `RF-03` (APIs de terceros), `RF-04` (gestión manual), `RF-05` (ciclo de vida y archivado), `RF-06` (compartición), `RF-07` (analítica).
  * **Drivers Secundarios de Calidad `(H, M)` / `(M, M)`:** `QA-01.B` (FCP móvil `< 1.4 s` $P_{95}$), `QA-01.C` (Ingesta `< 5 min` $P_{95}$), `QA-04.A` (Integrabilidad `< 3 días-persona`), `QA-04.B` (Interoperabilidad estándar runtime), `QA-05.B` (OAuth2 sin passwords), `QA-06.A` (Nuevos transportes `< 4 días-persona`), `QA-07.A` (i18n/UTC/IANA/ISO 4217/GPS `< 1 s`).
  * **Módulo Avanzado (diseñado en It. 4, implementación en 2da entrega):** `RF-08` (Chatbot — Opción B).
  * **Restricciones y Preocupaciones iniciales:** `CON-01` (Web + Móvil GPS), `CON-02` (OAuth2 sin passwords), `CON-03` (Spec-driven OpenAPI), `CON-04` (Multi-Región), `CRN-01` (desacoplamiento OLTP/OLAP), `CRN-02` (modularidad y trazabilidad).
* **Estado inicial del *Design Backlog*:** Todos los drivers ingresan en `❌ No abordado`.

---

## Iteración 1: Estructura General del Sistema, BFFs e Ingesta Asíncrona

### Paso 2: Establecer el objetivo de la iteración seleccionando drivers
* **Objetivo:** Definir el estilo arquitectónico global de Trotamundos, la capa de borde para clientes heterogéneos y el pipeline de ingesta asíncrona de correos y reservas externas.
* **Drivers seleccionados:**
  * `QA-03.A` (Escalabilidad: 15 M cuentas, 2 M WAU, picos semanales y +500%).
  * `QA-01.C` (Latencia de actualización externa `< 5 minutos` $P_{95}$).
  * `QA-01.B` (FCP móvil `< 1.4 s` — soporte inicial de payload compacto).
  * `RF-01`, `RF-02`, `RF-03` (Escaneo de correos, whitelists e integración inicial con proveedores), `CON-01` (Web + Móvil con GPS), `CON-03` (contratos API) y `CRN-02` (límites modulares claros).

### Paso 3: Elegir elementos del sistema a refinar
* **Elemento a refinar:** Sistema completo **Trotamundos** (descomposición *top-down* desde el [Diagrama de Contexto](01‐Analisis‐Inicial‐y‐Contexto#5-diagrama-de-contexto-del-sistema)).

### Paso 4: Elegir conceptos de diseño (con tabla de alternativas)
* **Conceptos seleccionados:** Estilo **Microservicios**, **Arquitectura Orientada a Eventos (EDA)** con Message Broker (Kafka/MSK), **Polling adaptativo + Webhooks push** para ingesta de correo, y **Backend for Frontend (BFF)** diferenciado para Web y Móvil.
* **Tácticas de Bass aplicadas:** *Increase Available Resources* (escalado horizontal *stateless*), *Manage Event Arrival / Introduce Concurrency* (colas asíncronas y particionamiento de *workers*), *Use an Intermediary* (API Gateway y BFF), *Encapsulate* (*Bounded Contexts*).

| Decisión | Alternativa Evaluada | Ventajas | Desventajas | Costo / Complejidad | Resultado |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Estilo global** | Monolito Modular | Despliegue simple; transacciones ACID locales. | Imposible escalar *workers* de correo separado del tráfico web; riesgo de saturación compartida en picos +500%. | Bajo | Descartada ([ADR-001](04‐ADRs#adr-001-adopción-del-estilo-arquitectónico-de-microservicios)) |
| **Estilo global** | SOA con ESB centralizado | Reutilización empresarial estandarizada. | El ESB se vuelve cuello de botella y punto de acoplamiento central. | Alto | Descartada ([ADR-001](04‐ADRs#adr-001-adopción-del-estilo-arquitectónico-de-microservicios)) |
| **Estilo global** | **Microservicios autónomos** | Escalado granular por carga (lectura vs ingesta) y aislamiento de fallos. | Mayor complejidad operativa y observabilidad distribuida. | Medio-Alto | **Elegida** ([ADR-001](04‐ADRs#adr-001-adopción-del-estilo-arquitectónico-de-microservicios)) |
| **Comunicación interna** | REST síncrono punto a punto | Simplicidad inicial de trazado. | Acoplamiento temporal; ráfagas de correo degradan el servicio de itinerarios. | Bajo | Descartada ([ADR-002](04‐ADRs#adr-002-comunicación-asíncrona-con-arquitectura-orientada-a-eventos-eda-y-message-broker)) |
| **Comunicación interna** | Tablas de cola en BD (*DB Polling*) | Reutiliza la base de datos existente. | Agrega contención de escritura/bloqueo en BD OLTP y no escala para múltiples consumidores. | Medio | Descartada ([ADR-002](04‐ADRs#adr-002-comunicación-asíncrona-con-arquitectura-orientada-a-eventos-eda-y-message-broker)) |
| **Comunicación interna** | **EDA con Message Broker (Kafka/MSK)** | Desacoplamiento temporal, *buffering* ante picos y fan-out (OLTP + caché + analítica). | Consistencia eventual y manejo de idempotencia/DLQ. | Medio-Alto | **Elegida** ([ADR-002](04‐ADRs#adr-002-comunicación-asíncrona-con-arquitectura-orientada-a-eventos-eda-y-message-broker)) |
| **Ingesta de correo** | Polling fijo a las 15 M cuentas | Lógica uniforme sin suscripciones. | Inviable por cuotas OAuth/API: $15\text{ M} / 60\text{ s} = 250.000\text{ req/s}$. | Muy Alto | Descartada ([ADR-003](04‐ADRs#adr-003-estrategia-de-polling-adaptativo-e-ingesta-de-correo-electrónico)) |
| **Ingesta de correo** | Solo Webhooks / Push (sin polling) | Latencia mínima y bajo consumo de CPU. | Proveedores IMAP no soportan webhooks; notificaciones perdidas no se reconcilian. | Medio | Descartada ([ADR-003](04‐ADRs#adr-003-estrategia-de-polling-adaptativo-e-ingesta-de-correo-electrónico)) |
| **Ingesta de correo** | **Híbrido: Push/Webhooks + Polling adaptativo** | Reduce >70% las llamadas de sondeo y cumple `< 5 min` en cuentas activas e IMAP. | Mayor lógica de *scheduler*, cursores incrementales y renovación de suscripciones. | Medio | **Elegida** ([ADR-003](04‐ADRs#adr-003-estrategia-de-polling-adaptativo-e-ingesta-de-correo-electrónico)) |
| **Capa de borde** | API Gateway única genérica | Un solo servicio de borde que mantener. | *Over-fetching* y *chattiness* móvil que comprometen FCP `< 1.4 s`. | Bajo | Descartada ([ADR-004](04‐ADRs#adr-004-patrón-backend-for-frontend-bff-diferenciado-para-web-y-móvil)) |
| **Capa de borde** | GraphQL centralizado compartido | Selección flexible de campos por cliente. | Complejidad de caché HTTP/CDN y riesgo de consultas anidadas costosas. | Medio-Alto | Descartada ([ADR-004](04‐ADRs#adr-004-patrón-backend-for-frontend-bff-diferenciado-para-web-y-móvil)) |
| **Capa de borde** | **Web-BFF y Mobile-BFF dedicados** | Payloads compactos y contexto GPS en móvil; evolución desacoplada por canal. | Dos servicios de borde adicionales por operar. | Medio | **Elegida** ([ADR-004](04‐ADRs#adr-004-patrón-backend-for-frontend-bff-diferenciado-para-web-y-móvil)) |

### Paso 5: Instanciar elementos, asignar responsabilidades y definir interfaces
* **API Gateway + Web-BFF / Mobile-BFF:** Enrutamiento, TLS, *rate limiting*, agregación *server-side* y moldeado de payloads (`HTTPS / REST JSON`).
* **Itinerary Service:** Núcleo autoritativo de viajes y reservas (manuales y automáticas). Expone REST/gRPC interno hacia BFFs y consume eventos del broker.
* **Email Scanner Worker & Polling Scheduler:** Recibe notificaciones *push* (Gmail `watch` / MS Graph) y ejecuta sondeo adaptativo sobre casillas IMAP/OAuth2 usando cursores incrementales (`historyId`/`deltaLink`/`UID`), aplicando el filtro *whitelist* (`RF-02`) y parseando confirmaciones.
* **Message Broker (Kafka / Amazon MSK):** Tópicos `reservation.detected` e `itinerary.updated` con clave de partición `usuarioId` y *Dead-Letter Queue (DLQ)* para fallos de parseo/procesamiento.
* **Interfaces principales:** Clientes $\leftrightarrow$ BFF (`HTTPS/REST`, ver [06. APIs](06‐Especificaciones‐API#1-módulo-de-gestión-de-itinerarios-y-ciclo-de-vida-del-viaje)), Email Scanner $\rightarrow$ Broker (`Kafka Producer`, evento con `idempotencyKey`), Broker $\rightarrow$ Itinerary Service (`Consumer` con *ack* manual).

### Paso 6: Esbozar vistas y registrar decisiones de diseño
* **Vistas generadas/actualizadas:**
  * [Vista de Componentes y Conectores (C&C)](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc) (esqueleto inicial: clientes, borde/BFF, servicios core, broker).
  * [Diagrama de Secuencia — Ingesta Asíncrona de Correo](05‐Vistas‐Arquitectonicas#32-flujo-asíncrono-de-ingesta-de-correo-qa-01c).
* **Decisiones registradas:** [ADR-001](04‐ADRs#adr-001-adopción-del-estilo-arquitectónico-de-microservicios), [ADR-002](04‐ADRs#adr-002-comunicación-asíncrona-con-arquitectura-orientada-a-eventos-eda-y-message-broker), [ADR-003](04‐ADRs#adr-003-estrategia-de-polling-adaptativo-e-ingesta-de-correo-electrónico), [ADR-004](04‐ADRs#adr-004-patrón-backend-for-frontend-bff-diferenciado-para-web-y-móvil).
* **Tradeoffs declarados:** Se gana desacoplamiento temporal y escalado independiente a cambio de mayor complejidad operativa (broker, trazabilidad distribuida) y consistencia eventual entre la llegada del correo y su visualización.

### Paso 7: Análisis del diseño actual, verificación cuantitativa y Design Kanban
* **Cálculo cuantitativo de ingesta y polling (`QA-01.C < 5 min = 300 s`):**
  * Sobre **15 M de cuentas** y **2 M WAU**, las cuentas con viajes activos o próximos ($\le 14\text{ días}$) representan un segmento activo estimado de ~25% de los WAU ($\approx 500.000$ casillas prioritarias).
  * Con ~70% de usuarios en Gmail/Microsoft 365 usando notificaciones *push* (latencia de detección ~5–15 s) y ~30% ($\approx 150.000$ casillas activas) bajo **polling adaptativo cada 120 s**, la tasa de sondeo es $150.000 / 120\text{ s} \approx 1.250\text{ req/s}$ (las cuentas sin viajes próximos se sondean cada 30–60 min o bajo demanda al abrir la app, evitando saturar cuotas OAuth).
  * **Presupuesto de latencia de propagación (peor caso polling):** intervalo de sondeo ($\le 120\text{ s}$) + descarga/whitelist/parseo ($\approx 0.5\text{ s}$) + tránsito en Kafka ($\approx 1\text{ s}$) + escritura e invalidación ($\approx 0.2\text{ s}$) $\approx \mathbf{122\text{ s}}$ ($\approx 2\text{ min} < 5\text{ min}$). En vía *push*, $\approx 7\text{–}17\text{ s}$.
* **Concern emergente identificada:** `CRN-03` (*Garantizar idempotencia y deduplicación de eventos en pipelines asíncronos y reintentos*, derivada de adoptar EDA en `ADR-002` y `ADR-003`).

| Estado del Design Kanban (Cierre It. 1) | Drivers | Evidencia / Pendiente |
| :---: | :--- | :--- |
| ✅ **Completamente abordado** | `QA-01.C`, `RF-01`, `RF-02`, `CON-01` | Presupuesto ingesta $\approx 122\text{ s}$ (polling) / $< 20\text{ s}$ (push); Email Scanner + Whitelist; Web-BFF y Mobile-BFF. |
| 🟡 **Parcialmente abordado** | `QA-03.A`, `QA-01.B`, `RF-03`, `CON-03`, `CRN-02`, `CRN-03` | Servicios *stateless*, broker y contratos iniciales listos; faltan BD/caché/CDN (It. 2), ACL de terceros (It. 3) y resiliencia externa (It. 4). |
| ❌ **No abordado** | `QA-01.A`, `QA-02.A`, `QA-04.A`, `QA-04.B`, `QA-05.A`, `QA-05.B`, `QA-06.A`, `QA-07.A`, `RF-04`, `RF-05`, `RF-06`, `RF-07`, `RF-08`, `CON-02`, `CON-04`, `CRN-01` | Se abordan en Iteraciones 2, 3 y 4. |

---

## Iteración 2: Persistencia, Lectura de Baja Latencia, Alta Disponibilidad Multi-AZ y Multi-Región

### Paso 2: Establecer el objetivo de la iteración seleccionando drivers
* **Objetivo:** Resolver el núcleo de lectura/escritura de itinerarios, la estrategia de base de datos y ciclo de vida de datos, el cumplimiento estricto de latencia Web (`< 800 ms`) y Móvil (`< 1.4 s`), y la disponibilidad global (`99.988%`, Multi-AZ y Multi-Región).
* **Drivers seleccionados:**
  * `QA-01.A` (Latencia Web $< 800\text{ ms}$ en $P_{95}$) y `QA-01.B` (FCP Móvil $< 1.4\text{ s}$ en $P_{95}$).
  * `QA-02.A` (Disponibilidad $\ge 99.988\%$, máx. `5 min/mes`, failover local y regional) y `CON-04` (Despliegue Multi-Región en nube).
  * `QA-03.A` (Absorción de picos +500% ante disrupciones).
  * `RF-04`, `RF-05` (Gestión manual y ciclo de vida/archivado automático de viajes) y `CRN-03` (unicidad e idempotencia en persistencia).

### Paso 3: Elegir elementos del sistema a refinar
* **Elementos a refinar:** Capa de almacenamiento y acceso a datos de **Itinerary Service**, capa perimetral (**CDN / DNS Global**), balanceo de carga y topología de despliegue en la nube.

### Paso 4: Elegir conceptos de diseño (con tabla de alternativas)
* **Conceptos seleccionados:** **PostgreSQL (Amazon RDS/Aurora)** con réplicas de lectura y particionamiento/archivado por estado y fecha (`RF-05`), **Cache-Aside con Redis Cluster (ElastiCache Global Datastore)**, **Despliegue Multi-AZ + Multi-Región Active-Passive (con lecturas locales activas)**, **Route 53 Latency-Based Routing** y **CloudFront CDN**.
* **Tácticas de Bass aplicadas:** *Maintain Multiple Copies of Data (Caching y Read Replicas)*, *Active Redundancy (cómputo Multi-AZ)*, *Passive/Warm Redundancy (región secundaria con réplica continua)*, *Ping/Echo (health checks)*, *Automated Failover*, *Degrade Functionality Deliberately* (*cache miss fallback*).

| Decisión | Alternativa Evaluada | Ventajas | Desventajas | Costo / Complejidad | Resultado |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Base de datos OLTP** | NoSQL documental puro (DynamoDB/MongoDB) | Alta elasticidad horizontal de escritura y esquema libre. | Consultas relacionales cruzadas e integridad referencial (viaje/reservas/enlaces/tickets) más complejas. | Medio | Descartada ([ADR-005](04‐ADRs#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos)) |
| **Base de datos OLTP** | Relacional única sin réplicas (vertical) | Consistencia fuerte inmediata y arquitectura mínima. | Punto único de falla y techo rígido de escalado vertical en picos +500%. | Bajo | Descartada ([ADR-005](04‐ADRs#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos)) |
| **Base de datos OLTP** | **PostgreSQL (Primaria + Read Replicas + particionamiento/archivado)** | Consistencia ACID, unicidad de `idempotency_key`, JSONB flexible y archivado particionado por fecha (`RF-05`). | *Replication lag* mínimo en réplicas; escalar escrituras extremas requerirá *sharding* a futuro. | Medio | **Elegida** ([ADR-005](04‐ADRs#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos)) |
| **Aceleración de lecturas** | Sin caché (solo Read Replicas) | Sin lógica de invalidación. | Mayor latencia base y alto costo de escalar réplicas SQL ante picos +500%. | Medio | Descartada ([ADR-006](04‐ADRs#adr-006-estrategia-de-caché-distribuida-redis-cache-aside)) |
| **Aceleración de lecturas** | Caché local *in-process* | Latencia sub-milisegundo sin salto de red. | Desincronización entre réplicas *stateless* y memoria duplicada. | Bajo | Descartada ([ADR-006](04‐ADRs#adr-006-estrategia-de-caché-distribuida-redis-cache-aside)) |
| **Aceleración de lecturas** | **Redis Cluster distribuido (Cache-Aside + invalidación por eventos)** | Lecturas en `~10 ms`, estado compartido entre réplicas y absorción de picos repetitivos. | Costo gestionado de ElastiCache y riesgo acotado de *stale data* (mitigado con TTL 15 min + eventos). | Medio | **Elegida** ([ADR-006](04‐ADRs#adr-006-estrategia-de-caché-distribuida-redis-cache-aside)) |
| **Topología de nube** | Single-Region Multi-AZ únicamente | Menor costo y cero latencia de replicación interregional. | Incumple `CON-04` y vulnera `QA-02.A` (`5 min/mes`) si cae la región; mayor latencia transoceánica. | Medio | Descartada ([ADR-007](04‐ADRs#adr-007-despliegue-multi-az-y-estrategia-multi-región-para-disponibilidad-global)) |
| **Topología de nube** | Multi-Región Active-Active Multi-Master | Escritura local en cada continente. | Conflictos de escritura concurrente y costo operativo desproporcionado para el ratio 20:1. | Muy Alto | Descartada ([ADR-007](04‐ADRs#adr-007-despliegue-multi-az-y-estrategia-multi-región-para-disponibilidad-global)) |
| **Topología de nube** | **Multi-Región (Primaria Multi-AZ + Secundaria Multi-AZ con lecturas locales activas)** | Cumple `CON-04`, baja latencia global en lecturas y *failover* regional en $\le 120\text{ s}$ sin conflictos multi-master. | Escrituras desde región secundaria pagan 1 salto interregional (~80–120 ms) y mayor costo cloud. | Alto | **Elegida** ([ADR-007](04‐ADRs#adr-007-despliegue-multi-az-y-estrategia-multi-región-para-disponibilidad-global)) |

### Paso 5: Instanciar elementos, asignar responsabilidades y definir interfaces
* **PostgreSQL Primaria + Standby Síncrona (Multi-AZ) + Réplicas de Lectura (Local y Cross-Region):** Persistencia autoritativa de `USUARIO`, `ESTADO_POLLING_CORREO`, `VIAJE`, `RESERVA`, detalles polimórficos y `ENLACE_COMPARTIDO`. Política de ciclo de vida de datos (`RF-05`): particionamiento de `VIAJE`/`RESERVA` por `fecha_fin` y tarea programada diaria que archiva viajes finalizados hace $> 7\text{ días}$ moviéndolos fuera del índice activo.
* **Redis Cluster (ElastiCache Global Datastore):** Almacena itinerarios consolidados (`itinerario:{usuarioId}`, TTL `900 s`, política `allkeys-lru`), invalidados de forma reactiva ante eventos `itinerary.updated` y replicados asíncronamente en Multi-AZ y hacia la región secundaria.
* **Route 53 + CloudFront CDN + WAF + ALB (Multi-AZ por región):** Enrutamiento por latencia (*Latency-Based Routing*) hacia la región más cercana (`us-east-1` Américas / `eu-west-1` Europa-EMEA), caché perimetral de *assets* estáticos y *health checks* cada `5 s`.
* **Interfaces principales:** `ItinerarySvc` $\leftrightarrow$ `Redis` (`TCP RESP`), `ItinerarySvc` $\rightarrow$ `PostgreSQL Primaria` (`SQL Write`, pool PgBouncer/RDS Proxy), `ItinerarySvc` $\rightarrow$ `Read Replicas` (`SQL Read` en *cache miss*), `Broker` $\rightarrow$ `ItinerarySvc` (invalidación de caché). Contratos de lectura/gestión/archivado en [06. APIs](06‐Especificaciones‐API#1-módulo-de-gestión-de-itinerarios-y-ciclo-de-vida-del-viaje).

### Paso 6: Esbozar vistas y registrar decisiones de diseño
* **Vistas generadas/actualizadas:**
  * [Vista C&C refinada con caché y réplicas](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc).
  * [Diagrama de Secuencia — Consulta de Itinerario con Caché](05‐Vistas‐Arquitectonicas#31-flujo-de-consulta-de-itinerario-con-caché-qa-01a).
  * [Vista de Despliegue en la Nube (AWS Multi-AZ y Multi-Región)](05‐Vistas‐Arquitectonicas#4-vista-de-despliegue-en-la-nube-aws-multi-az-y-multi-región).
  * [Modelo de Datos Entidad-Relación](05‐Vistas‐Arquitectonicas#5-modelo-de-datos-entidad-relación-persistencia-y-dominio).
* **Decisiones registradas:** [ADR-005](04‐ADRs#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos), [ADR-006](04‐ADRs#adr-006-estrategia-de-caché-distribuida-redis-cache-aside), [ADR-007](04‐ADRs#adr-007-despliegue-multi-az-y-estrategia-multi-región-para-disponibilidad-global).
* **Tradeoffs declarados:** Replicación *cross-region* asíncrona introduce un RPO acotado ($\le 5\text{ s}$) y mayor costo de nube a cambio de tolerancia a caída regional y baja latencia global; la caché Redis introduce posible obsolescencia breve acotada por invalidación por evento y TTL de 15 min.

### Paso 7: Análisis del diseño actual, verificación cuantitativa y Design Kanban
* **Cálculo de QPS, tamaño de caché y tasa de acierto (*hit rate*):**
  * **Tráfico de lectura:** Con **2 M WAU** y un promedio conservador de ~8 consultas de panel por usuario activo a la semana $\Rightarrow 16\text{ M}$ lecturas/semana. Concentrando 60% en los 4 días pico (dom-lun, jue-vie) $\Rightarrow 2.4\text{ M}$ lecturas/día pico $\approx 28\text{ req/s}$ promedio y ~110–150 req/s en horas punta (factor 4–5×). Ante una disrupción masiva (+500%, es decir 6×) $\Rightarrow \mathbf{660\text{–}900\text{ req/s}}$ (y hasta ~1.500 req/s considerando recargas reiteradas).
  * **Dimensionamiento de Redis (*Working Set*):** Un itinerario activo serializado en JSON (1 viaje activo con 4–6 reservas) ocupa $\approx 10\text{–}15\text{ KB}$. En una ventana concurrente de 15 minutos (TTL = 900 s), el tráfico pico (+500%) involucra ~150.000–300.000 usuarios activos simultáneos ($\approx \mathbf{2.2\text{–}4.5\text{ GB}}$). Como cota superior conservadora, mantener en RAM a **todos los 2 M WAU** simultáneamente requeriría $2 \times 10^6 \times 15\text{ KB} \approx \mathbf{30\text{ GB}}$; dimensionar un clúster de **64 GB** provee amplio margen para picos, réplicas y *denylist* de seguridad.
  * **Justificación del *Hit Rate* (~85–90%):** El patrón de uso es intensivo en lecturas frente a escrituras (ratio estimado ~20:1). Durante una ventana de viaje (check-in, puerta de embarque, llegada a hotel), un usuario realiza ~8–10 consultas en sesiones cortas dentro del TTL de 15 min: la primera consulta genera 1 *miss* que puebla la caché y las ~7–9 siguientes son *hits* $\Rightarrow \frac{8\text{ a }9}{9\text{ a }10} \approx \mathbf{88\text{–}90\%}$ de acierto esperado (aún superior durante tormentas cuando múltiples consultas leen el mismo estado).
* **Presupuesto de latencia Web (`QA-01.A < 800 ms` en $P_{95}$):**
  * **Camino *Cache Hit* (~90%):** Red cliente + CloudFront/ALB (60 ms) + API Gateway/JWT (15 ms) + Web-BFF (20 ms) + Itinerary Service + Redis GET (10 ms) + serialización/transferencia (25 ms) + renderizado SPA (120 ms) $\approx \mathbf{250\text{ ms}}$ (rango 200–350 ms).
  * **Camino *Cache Miss* (~10%):** Mismo camino base (250 ms) + consulta indexada en PostgreSQL Read Replica (60 ms) + `SETEX` Redis (10 ms) $\approx \mathbf{320\text{ ms}}$ (rango 300–480 ms). Ambos escenarios quedan con amplio margen bajo los **800 ms**.
* **Presupuesto FCP Móvil 4G (`QA-01.B < 1.4 s` en $P_{95}$):**
  * 2 RTT en red 4G (TLS reutilizado/HTTP2 + request: ~200 ms) + transferencia de payload compacto del Mobile-BFF (< 15 KB gzip $\approx 30\text{ ms}$) + backend en hit (~45 ms) o miss (~115 ms) + parseo y primer pintado en dispositivo (~450–600 ms) $\approx \mathbf{0.73\text{–}0.95\text{ s}} < 1.4\text{ s}$.
* **Presupuesto de disponibilidad (`QA-02.A >= 99.988%`):**
  * Un mes de 30 días tiene $30 \times 24 \times 60 = 43.200\text{ min}$; tolerar un máximo de `5 min/mes` (`300 s/mes`) exige una disponibilidad de $1 - \frac{5}{43.200} = \mathbf{99.9884\%} \ge 99.988\%$.
  * *Caída de instancia de servicio/AZ:* ALB ejecuta *health checks* cada `5 s` con umbral de 2 fallos $\Rightarrow$ detección en **10 s**; el tráfico se desvía sin corte a las instancias activas en la otra AZ (0 s de indisponibilidad global).
  * *Caída de PostgreSQL Primaria (Multi-AZ):* Promoción automática de la standby síncrona en **30–60 s** (RPO = 0); durante esa ventana, las lecturas siguen operando vía Redis y Read Replicas.
  * *Caída de Región completa:* Route 53 detecta falla en 3 *health checks* × 10 s (**30 s**) + expiración TTL DNS (**30–60 s**) + promoción de réplica regional (**~30 s**) $\Rightarrow$ RTO total **$\approx 90\text{–}120\text{ s}$** (RPO $\le 5\text{ s}$), dentro del presupuesto mensual de **300 s (5 min)**.
* **Concern emergente identificada:** `CRN-04` (*Control de costos operativos y pruebas periódicas de failover Multi-Región*, derivada de adoptar `ADR-007`).

| Estado del Design Kanban (Cierre It. 2) | Drivers | Evidencia / Pendiente |
| :---: | :--- | :--- |
| ✅ **Completamente abordado** | `QA-01.A`, `QA-01.B`, `QA-01.C`, `QA-03.A`, `RF-01`, `RF-02`, `RF-04`, `RF-05`, `CON-01`, `CON-04`, `CRN-03` | Web 250–480 ms; FCP 0.73–0.95 s; picos ~1.500 req/s; PostgreSQL ACID + archivado particionado + unicidad `idempotency_key`; topología Multi-Región. |
| 🟡 **Parcialmente abordado** | `QA-02.A`, `RF-03`, `CON-03`, `CRN-02`, `CRN-04` | Multi-AZ + Multi-Región resueltos (RTO $\le 120\text{ s}$); falta resiliencia ante APIs externas (It. 4), ACL (It. 3) y contratos restantes. |
| ❌ **No abordado** | `QA-04.A`, `QA-04.B`, `QA-05.A`, `QA-05.B`, `QA-06.A`, `QA-07.A`, `RF-06`, `RF-07`, `RF-08`, `CON-02`, `CRN-01` | Se abordan en Iteraciones 3 y 4. |

---

## Iteración 3: Seguridad, Extensibilidad, Internacionalización (i18n) y Segregación de Datos Analíticos

### Paso 2: Establecer el objetivo de la iteración seleccionando drivers
* **Objetivo:** Definir los mecanismos de seguridad y privacidad, la estructura modular para extensibilidad e interoperabilidad con proveedores/transportes, el soporte arquitectónico de internacionalización y la segregación completa del almacenamiento analítico (OLAP).
* **Drivers seleccionados:**
  * `QA-05.A`, `QA-05.B`, `CON-02` y `RF-06` (OAuth 2.0 sin passwords, JWT y enlaces compartidos firmados).
  * `QA-04.A`, `QA-04.B`, `QA-06.A` y `RF-03` (Integrabilidad de proveedores `< 3 días-persona`, interoperabilidad estándar runtime y nuevos medios de transporte `< 4 días-persona`).
  * `QA-07.A` (Internacionalización: idioma BCP-47, husos horarios IANA, monedas ISO 4217 y contexto GPS `< 1 s`).
  * `RF-07`, `CRN-01` (Analítica de datos para monetización sin degradar el tráfico OLTP) y `CON-03` (contratos API i18n/seguridad/analítica).

### Paso 3: Elegir elementos del sistema a refinar
* **Elementos a refinar:** Capa de seguridad (**Auth Service** y **Shared Link Handler**), estructura interna de **Itinerary Service**, capa de presentación/localización en **BFFs**, y pipeline de datos hacia el almacén analítico (**Analytics Consumer + Data Mart**).

### Paso 4: Elegir conceptos de diseño (con tabla de alternativas)
* **Conceptos seleccionados:** **OAuth 2.0 + JWT stateless**, **Enlaces temporales firmados con HMAC-SHA256**, **Arquitectura Hexagonal (Ports & Adapters) + Anti-Corruption Layer (ACL)**, **Modelo de localización UTC + IANA TZ + ISO 4217 + catálogos i18n en CDN/BFF**, y **CQRS con pipeline de eventos CDC hacia almacén columnar OLAP** (con anonimización de PII).
* **Tácticas de Bass aplicadas:** *Authenticate / Authorize / Revoke Access*, *Maintain Data Confidentiality* (AES-256 KMS y TLS 1.3), *Encapsulate / Restrict Dependencies*, *Defer Binding* (catálogos i18n y adaptadores polimórficos), *Separate Concerns / Resource Demand Arbitration* (OLTP vs OLAP).

| Decisión | Alternativa Evaluada | Ventajas | Desventajas | Costo / Complejidad | Resultado |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Acceso a correo y sesión** | Credenciales IMAP cifradas + sesiones en BD | Compatible con servidores legados; revocación directa en BD. | Viola `CON-02`; riesgo crítico de filtración y cuello de botella en sesiones. | Bajo | Descartada ([ADR-008](04‐ADRs#adr-008-autenticación-y-delegación-de-correo-con-oauth-20-y-jwt)) |
| **Acceso a correo y sesión** | OAuth 2.0 + sesiones distribuidas en Redis | Revocación inmediata sin *denylist*. | Dependencia de estado de sesión en cada petición en el borde multi-región. | Medio | Descartada ([ADR-008](04‐ADRs#adr-008-autenticación-y-delegación-de-correo-con-oauth-20-y-jwt)) |
| **Acceso a correo y sesión** | **OAuth 2.0 (tokens AES-256 KMS) + JWT *stateless*** | Cero contraseñas guardadas; validación de sesión en `< 2 ms` sin hit a BD. | Requiere rotación de *refresh tokens* y *denylist* ligera en Redis para revocación anticipada. | Medio | **Elegida** ([ADR-008](04‐ADRs#adr-008-autenticación-y-delegación-de-correo-con-oauth-20-y-jwt)) |
| **Compartición de itinerarios** | URLs con ID secuencial | Implementación inmediata. | Críticamente vulnerable a enumeración (IDOR). | Bajo | Descartada ([ADR-009](04‐ADRs#adr-009-compartición-segura-de-itinerarios-mediante-enlaces-temporales-firmados-hmac)) |
| **Compartición de itinerarios** | Solo cuentas registradas (ACL por email) | Trazabilidad por identidad del destinatario. | Alta fricción en redes sociales y mensajería. | Medio | Descartada ([ADR-009](04‐ADRs#adr-009-compartición-segura-de-itinerarios-mediante-enlaces-temporales-firmados-hmac)) |
| **Compartición de itinerarios** | **Enlaces temporales firmados con HMAC-SHA256 y revocación** | Sin fricción para terceros, no enumerables, expiración verificable y revocación inmediata. | Requiere gestión y rotación del secreto HMAC. | Medio | **Elegida** ([ADR-009](04‐ADRs#adr-009-compartición-segura-de-itinerarios-mediante-enlaces-temporales-firmados-hmac)) |
| **Extensibilidad de proveedores** | Consumo directo en servicios de aplicación | Menos *boilerplate* inicial. | Alto acoplamiento; cambios en APIs externas rompen el dominio central. | Bajo | Descartada ([ADR-010](04‐ADRs#adr-010-arquitectura-hexagonal-y-anti-corruption-layer-acl-para-adaptadores-de-transporte)) |
| **Extensibilidad de proveedores** | Helpers compartidos sin inversión de dependencias | Reutiliza funciones de parseo. | No aísla contratos externos ni desacopla el núcleo. | Bajo | Descartada ([ADR-010](04‐ADRs#adr-010-arquitectura-hexagonal-y-anti-corruption-layer-acl-para-adaptadores-de-transporte)) |
| **Extensibilidad de proveedores** | **Arquitectura Hexagonal + ACL por proveedor** | Dominio aislado; nuevo proveedor o transporte solo agrega un adaptador y *mapper*. | Mayor cantidad inicial de interfaces y clases de mapeo. | Medio | **Elegida** ([ADR-010](04‐ADRs#adr-010-arquitectura-hexagonal-y-anti-corruption-layer-acl-para-adaptadores-de-transporte)) |
| **Internacionalización (i18n)** | Guardar horas locales como texto y traducir en BD | Aparentemente directo por país. | Errores en horario de verano (DST), vuelos transoceánicos y joins pesados de traducción. | Bajo | Descartada ([ADR-011](04‐ADRs#adr-011-internacionalización-i18n-husos-horarios-y-localización-contextual)) |
| **Internacionalización (i18n)** | Solo cliente sin zona IANA ni monedas en backend | Backend más liviano. | Muestra hora del dispositivo en lugar de la hora local del aeropuerto/hotel. | Bajo | Descartada ([ADR-011](04‐ADRs#adr-011-internacionalización-i18n-husos-horarios-y-localización-contextual)) |
| **Internacionalización (i18n)** | **UTC + zona horaria IANA + moneda ISO 4217 + catálogos i18n en CDN/BFF** | Precisión horaria internacional, nuevos idiomas sin redesplegar core y respuesta contextual GPS. | Disciplina en contratos API y actualización periódica de *tzdata* y tasas cacheadas. | Medio | **Elegida** ([ADR-011](04‐ADRs#adr-011-internacionalización-i18n-husos-horarios-y-localización-contextual)) |
| **Analítica (RF-07)** | Consultas en BD Primaria nocturnas | Sin infraestructura adicional. | En operación global 24/7 no existen horarios sin tráfico; alto riesgo de caída OLTP. | Bajo | Descartada ([ADR-012](04‐ADRs#adr-012-segregación-de-consultas-analíticas-y-monetización-mediante-cqrs-y-almacén-olap)) |
| **Analítica (RF-07)** | Consultas sobre Réplica de Lectura OLTP | Protege el nodo de escritura. | Contención de CPU/I/O en motor orientado a filas; compite con *cache misses*. | Medio | Descartada ([ADR-012](04‐ADRs#adr-012-segregación-de-consultas-analíticas-y-monetización-mediante-cqrs-y-almacén-olap)) |
| **Analítica (RF-07)** | **CQRS + Pipeline CDC hacia Data Mart OLAP columnar (S3/Parquet + Athena/ClickHouse)** | Aislamiento 100% del tráfico OLTP y agregaciones columnares rápidas sobre datos anonimizados. | Consistencia eventual (segundos a minutos) e infraestructura analítica adicional. | Medio-Alto | **Elegida** ([ADR-012](04‐ADRs#adr-012-segregación-de-consultas-analíticas-y-monetización-mediante-cqrs-y-almacén-olap)) |

### Paso 5: Instanciar elementos, asignar responsabilidades y definir interfaces
* **Auth Service:** Emite y valida JWT (`RS256`), gestiona flujos OAuth 2.0 con PKCE y cifra *refresh tokens* con AWS KMS (`AES-256`).
* **Shared Link Handler:** Genera y verifica enlaces `GET /api/v1/compartido/{token}` firmados con HMAC-SHA256, comprobando expiración y bandera de revocación en Redis/BD.
* **Transport Provider Adapters (ACL):** Implementan `ExternalTransportProviderPort` (aerolíneas, hoteles, rentadoras, trenes, buses) dentro de la estructura hexagonal de `itinerary-service`, garantizando validación de esquemas y compatibilidad $N/N-1$ (`QA-04.B`).
* **Módulo de Localización (i18n) en CDN y BFFs:** Sirve diccionarios de idioma desde CloudFront (`Accept-Language` BCP-47 / `idioma_pref`), formatea fechas desde `UTC + zona_horaria_iana` y convierte/formatea precios en `moneda_pref` (ISO 4217) con tasas cacheadas en Redis.
* **Analytics Consumer & Data Mart OLAP:** Consume eventos de dominio del broker, **anonimiza campos PII** (eliminando nombre/email y hasheando `usuario_id`) y persiste lotes en formato columnar Parquet sobre S3 consultado vía Athena/ClickHouse.
* **Interfaces principales:** Ver contratos de compartición, i18n y analítica en [06. APIs](06‐Especificaciones‐API#2-módulo-de-seguridad-y-compartición-de-itinerarios-rf-06--qa-05a) y [Sección 5 — Analítica](06‐Especificaciones‐API#5-módulo-de-analítica-de-datos-y-monetización-rf-07--crn-01).

### Paso 6: Esbozar vistas y registrar decisiones de diseño
* **Vistas generadas/actualizadas:**
  * [Vista de Módulos (Arquitectura Hexagonal)](05‐Vistas‐Arquitectonicas#2-vista-de-módulos-organización-del-código-fuente-y-arquitectura-hexagonal).
  * [Vista C&C (seguridad, ACL y pipeline CQRS/OLAP)](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc).
  * [Modelo de Datos ER (con campos i18n, TZ IANA, moneda ISO 4217 y enlaces firmados)](05‐Vistas‐Arquitectonicas#5-modelo-de-datos-entidad-relación-persistencia-y-dominio).
* **Decisiones registradas:** [ADR-008](04‐ADRs#adr-008-autenticación-y-delegación-de-correo-con-oauth-20-y-jwt), [ADR-009](04‐ADRs#adr-009-compartición-segura-de-itinerarios-mediante-enlaces-temporales-firmados-hmac), [ADR-010](04‐ADRs#adr-010-arquitectura-hexagonal-y-anti-corruption-layer-acl-para-adaptadores-de-transporte), [ADR-011](04‐ADRs#adr-011-internacionalización-i18n-husos-horarios-y-localización-contextual), [ADR-012](04‐ADRs#adr-012-segregación-de-consultas-analíticas-y-monetización-mediante-cqrs-y-almacén-olap).
* **Tradeoffs declarados:** CQRS añade latencia de propagación analítica (segundos a minutos) y costo de pipeline, pero elimina por completo el riesgo de degradación sobre los 800 ms transaccionales; Hexagonal aumenta la cantidad de clases iniciales para acotar el esfuerzo evolutivo futuro.

### Paso 7: Análisis del diseño actual, verificación cuantitativa y Design Kanban
* **Verificación cuantitativa:**
  * **Sobrecarga de seguridad (`QA-05.A`/`QA-05.B`):** Validación criptográfica local de JWT (`RS256`) o firma HMAC-SHA256 en Gateway/BFF toma `< 2 ms` en CPU, sin impacto sobre el presupuesto de `800 ms`; la revocación consultada en Redis añade `< 5 ms` y el registro de auditoría asíncrono toma `< 20 ms` ($\le 50\text{ ms}$).
  * **Esfuerzo de extensibilidad (`QA-04.A < 3 días`, `QA-06.A < 4 días`):** Al quedar aislados puerto (`ExternalTransportProviderPort`), modelo canónico (`DETALLE_TRANSPORTE`) y esquema BD, sumar un nuevo proveedor o modalidad se acota a 1 clase adaptador + *mapper* + pruebas unitarias/contrato (~1.5–3 días-persona).
  * **Localización contextual (`QA-07.A < 1 s`):** Catálogos i18n servidos desde borde CDN (`< 30 ms`), resolución de zona horaria IANA en memoria (`< 1 ms`) y filtrado por proximidad GPS sobre el itinerario ya cacheado en Redis (`< 15 ms`), manteniendo el despliegue contextual en `~250–400 ms < 1 s`.
  * **Volumetría analítica (`RF-07` / `CRN-01`):** Con ~15 M cuentas × ~4 viajes/año × ~4 reservas/viaje $\approx 240\text{ M}$ eventos/año; a ~200 bytes/registro comprimido en Parquet (Snappy/Zstd), el crecimiento anual es $240 \times 10^6 \times 200\text{ B} \approx \mathbf{48\text{ GB/año}}$ (~50 GB/año), consultable en Athena/ClickHouse con **0% de impacto de CPU/I/O** sobre PostgreSQL OLTP.

| Estado del Design Kanban (Cierre It. 3) | Drivers | Evidencia / Pendiente |
| :---: | :--- | :--- |
| ✅ **Completamente abordado** | `QA-01.A`, `QA-01.B`, `QA-01.C`, `QA-03.A`, `QA-04.A`, `QA-05.A`, `QA-05.B`, `QA-06.A`, `QA-07.A`, `RF-01`, `RF-02`, `RF-04`, `RF-05`, `RF-06`, `RF-07`, `CON-01`, `CON-02`, `CON-04`, `CRN-01`, `CRN-02`, `CRN-03` | Seguridad OAuth2/JWT/HMAC, Hexagonal + ACL, i18n/UTC/IANA/ISO 4217 y Data Mart OLAP anonimizado completados. |
| 🟡 **Parcialmente abordado** | `QA-02.A`, `QA-04.B`, `RF-03`, `CON-03`, `CRN-04` | Falta aislar fallos de APIs externas/agencias (Circuit Breaker + Bulkhead + Outbox) y cerrar contrato de derivación en It. 4. |
| ❌ **No abordado** | `RF-08` | Módulo avanzado (Chatbot Opción B) se diseña en Iteración 4 (implementación en 2da entrega). |

---

## Iteración 4: Asistente Virtual (Chatbot — Opción B) y Resiliencia ante APIs Externas

### Paso 2: Establecer el objetivo de la iteración seleccionando drivers
* **Objetivo:** Diseñar el módulo avanzado seleccionado (**Opción B: Chatbot de soporte Nivel 1** con derivación contextual a la agencia preferida, preparado para la 2da entrega) y completar la tolerancia a fallos frente a dependencias externas inestables (agencias y proveedores de viaje).
* **Drivers seleccionados:**
  * `RF-08` (Asistente Virtual Nivel 1 y derivación contextual a la agencia preferida — diseño arquitectónico para 2da entrega).
  * `QA-02.A` (Cierre de disponibilidad `99.988%`: evitar fallos en cascada por APIs externas lentas o caídas).
  * `QA-04.B` y `RF-03` (Cierre de interoperabilidad resiliente con agencias externas y proveedores de viaje).
  * `QA-01.A` (Mantener respuestas automáticas del chatbot `< 800 ms`) y `CON-03` (contratos OpenAPI completos).

### Paso 3: Elegir elementos del sistema a refinar
* **Elementos a refinar:** Nuevo componente **Chatbot Service** y capa de conectores salientes hacia **Agencia de Viajes Preferida** y **APIs de Proveedores de Viaje**.

### Paso 4: Elegir conceptos de diseño (con tabla de alternativas)
* **Conceptos seleccionados:** **Servicio Autónomo de Chatbot**, **Circuit Breaker + Timeouts agresivos (2.5 s) + Bulkhead** por proveedor/agencia, y **Cola Outbox con `Idempotency-Key`** para entrega diferida segura.
* **Tácticas de Bass aplicadas:** *Encapsulate* (aislamiento del chatbot), *Detect Faults (Ping/Echo, Exception Monitoring)*, *Prevent Faults (Removal from Service / Circuit Breaker)*, *Bound Execution Time (Timeouts)*, *Degrade Functionality (Fallback a Outbox)*, *Maintain State Consistency (Idempotency Key)*.

| Decisión | Alternativa Evaluada | Ventajas | Desventajas | Costo / Complejidad | Resultado |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Ubicación del Chatbot** | Embebido en `Itinerary Service` | Menos servicios iniciales. | Acoplamiento de carga y sesiones en el core durante tormentas. | Bajo | Descartada ([ADR-013](04‐ADRs#adr-013-servicio-autónomo-de-chatbot-y-derivación-contextual-con-tickets)) |
| **Ubicación del Chatbot** | SaaS externo completo (ej. Zendesk) | Menor desarrollo propio. | Alto costo a escala (2 M WAU), menor control de PII y poca demostrabilidad en prototipo. | Alto | Descartada ([ADR-013](04‐ADRs#adr-013-servicio-autónomo-de-chatbot-y-derivación-contextual-con-tickets)) |
| **Ubicación del Chatbot** | **Microservicio autónomo `Chatbot Service`** | Escala independientemente ante picos de soporte y controla la PII transferida. | 1 salto de red interno (~15–20 ms) hacia `Itinerary Service`. | Medio | **Elegida** ([ADR-013](04‐ADRs#adr-013-servicio-autónomo-de-chatbot-y-derivación-contextual-con-tickets)) |
| **Resiliencia externa** | Timeout HTTP largo (30 s) | Implementación mínima. | *Thread pool exhaustion* y *cascading failure* bajo concurrencia. | Bajo | Descartada ([ADR-014](04‐ADRs#adr-014-resiliencia-ante-apis-externas-mediante-circuit-breaker-timeouts-y-cola-outbox)) |
| **Resiliencia externa** | Reintentos inmediatos en bucle | Recupera microcortes aislados. | *Thundering herd* que agrava la caída de agencias/aerolíneas externas. | Bajo | Descartada ([ADR-014](04‐ADRs#adr-014-resiliencia-ante-apis-externas-mediante-circuit-breaker-timeouts-y-cola-outbox)) |
| **Resiliencia externa** | **Circuit Breaker + Timeouts (2.5 s) + Bulkhead + Cola Outbox idempotente** | Aísla fallas por proveedor, falla rápido (`fail-fast`) y garantiza entrega eventual de tickets sin duplicarlos. | Mayor complejidad de configuración y observabilidad de circuitos/Outbox. | Medio | **Elegida** ([ADR-014](04‐ADRs#adr-014-resiliencia-ante-apis-externas-mediante-circuit-breaker-timeouts-y-cola-outbox)) |

### Paso 5: Instanciar elementos, asignar responsabilidades y definir interfaces
* **Chatbot Service:** Gestiona `SESION_CHAT` y `MENSAJE_CHAT`, clasifica intenciones (motor de reglas / NLP liviano), resuelve consultas de Nivel 1 y genera `TICKET_DERIVACION` para casos complejos.
* **Circuit Breaker & Bulkhead Wrappers (`CB_Agency`, `CB_Travel`):** Encapsulan clientes HTTP hacia agencias y proveedores con timeout de `2.5 s`, pools de conexiones aislados por proveedor, apertura tras `5` fallos consecutivos en `30 s` y estado `Half-Open` tras `30 s`.
* **Agency Outbox Queue:** Persiste tickets no entregados por indisponibilidad de la agencia para reenvío asíncrono con *backoff* exponencial e `Idempotency-Key`.
* **Interfaces principales:** `POST /api/v1/chatbot/consulta` y webhook `POST /api/v1/agencia/derivacion` (ver [06. APIs — Módulo Chatbot](06‐Especificaciones‐API#4-módulo-avanzado-asistente-virtual-chatbot---opción-b)).

### Paso 6: Esbozar vistas y registrar decisiones de diseño
* **Vistas generadas/actualizadas:**
  * [Vista C&C final (con Chatbot, Circuit Breakers y Outbox)](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc).
  * [Vista de Módulos (`chatbot-service` y capa `resilience/`)](05‐Vistas‐Arquitectonicas#2-vista-de-módulos-organización-del-código-fuente-y-arquitectura-hexagonal).
  * [Diagrama de Secuencia — Chatbot y Derivación con Circuit Breaker](05‐Vistas‐Arquitectonicas#33-flujo-del-chatbot-y-derivación-contextual-con-circuit-breaker-rf-08-y-qa-02a).
* **Decisiones registradas:** [ADR-013](04‐ADRs#adr-013-servicio-autónomo-de-chatbot-y-derivación-contextual-con-tickets) *(Propuesto para 2da entrega)*, [ADR-014](04‐ADRs#adr-014-resiliencia-ante-apis-externas-mediante-circuit-breaker-timeouts-y-cola-outbox).
* **Tradeoffs declarados:** Separar el chatbot añade un salto interno de consulta de contexto (~15–20 ms), y la cola Outbox introduce entrega diferida del ticket cuando la agencia cae, pero ambos garantizan que ninguna falla externa o avalancha de soporte afecte el panel principal de viajes.

### Paso 7: Análisis del diseño actual, verificación cuantitativa y cierre del Design Kanban
* **Verificación cuantitativa:**
  * **Latencia Chatbot Nivel 1 (`QA-01.A < 800 ms`):** Red + Gateway/BFF (90 ms) + lectura contexto en Redis vía `Itinerary Service` (15 ms) + clasificación de intención por reglas/NLP liviano (50 ms) + respuesta (25 ms) $\approx \mathbf{180\text{–}250\text{ ms}} < 800\text{ ms}$.
  * **Contención de fallas externas (`QA-02.A`):** Con timeout de `2.5 s` y apertura tras 5 fallos, el máximo bloqueo por incidente queda acotado a `2.5 s` para las primeras 5 peticiones y pasa a **`< 20 ms` (*fail-fast* hacia Outbox)** mientras el circuito permanece abierto, impidiendo el agotamiento del *thread pool* incluso durante tormentas con miles de reprogramaciones simultáneas.
* **Criterio de finalización de ronda (*let risk be your guide*):** Todas las decisiones estructurales del núcleo de la 1ra entrega y la especificación arquitectónica del módulo avanzado para la 2da entrega están cubiertas y trazadas; la siguiente fase es la validación empírica mediante el prototipo.

| Estado del Design Kanban (Cierre de Ronda — It. 4) | Drivers | Evidencia / Cierre |
| :---: | :--- | :--- |
| ✅ **Completamente abordado** | `QA-01.A`, `QA-01.B`, `QA-01.C`, `QA-02.A`, `QA-03.A`, `QA-04.A`, `QA-04.B`, `QA-05.A`, `QA-05.B`, `QA-06.A`, `QA-07.A`, `RF-01` a `RF-07`, `CON-01` a `CON-04`, `CRN-01`, `CRN-02`, `CRN-03` | Presupuestos verificados (Web 250–480 ms, FCP 0.73–0.95 s, Ingesta $\approx 122\text{ s}$, RTO $\le 120\text{ s}$); contratos OpenAPI 3.0 con i18n e idempotencia listos. |
| 🟡 **Parcialmente abordado (seguimiento continuo / 2da entrega)** | `RF-08`, `CRN-04` | `RF-08` diseñado en It. 4 (`ADR-013` en estado *Propuesto* para implementación en 2da entrega); `CRN-04` (costos y simulacros de failover Multi-Región) es una preocupación operativa continua. |
| ❌ **No abordado** | *(Ninguno)* | Todos los drivers del enunciado fueron asignados y analizados. |

---

## Matriz de Trazabilidad Integral del Proceso ADD

| Driver Arquitectónico | Iteración ADD | Tácticas de Bass Aplicadas | Patrones Arquitectónicos | ADRs Asociados | Vistas de Soporte |
| :--- | :---: | :--- | :--- | :---: | :--- |
| **QA-01.A** (Web `< 800 ms`) | **1, 2, 4** | *Maintain Multiple Copies, Reduce Overhead* | Cache-Aside (Redis), BFF, Read Replicas | [ADR-004](04‐ADRs#adr-004-patrón-backend-for-frontend-bff-diferenciado-para-web-y-móvil), [ADR-005](04‐ADRs#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos), [ADR-006](04‐ADRs#adr-006-estrategia-de-caché-distribuida-redis-cache-aside) | [C&C](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc), [Secuencia Caché](05‐Vistas‐Arquitectonicas#31-flujo-de-consulta-de-itinerario-con-caché-qa-01a), [Despliegue](05‐Vistas‐Arquitectonicas#4-vista-de-despliegue-en-la-nube-aws-multi-az-y-multi-región) |
| **QA-01.B** (FCP Móvil `< 1.4 s`) | **1, 2** | *Reduce Overhead, Maintain Multiple Copies* | Mobile-BFF, Payload Shaping, CDN Edge | [ADR-004](04‐ADRs#adr-004-patrón-backend-for-frontend-bff-diferenciado-para-web-y-móvil), [ADR-006](04‐ADRs#adr-006-estrategia-de-caché-distribuida-redis-cache-aside), [ADR-007](04‐ADRs#adr-007-despliegue-multi-az-y-estrategia-multi-región-para-disponibilidad-global) | [C&C](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc), [Despliegue](05‐Vistas‐Arquitectonicas#4-vista-de-despliegue-en-la-nube-aws-multi-az-y-multi-región) |
| **QA-01.C** (Ingesta `< 5 min`) | **1** | *Manage Event Arrival, Introduce Concurrency* | EDA (Kafka), Polling Adaptativo + Push | [ADR-001](04‐ADRs#adr-001-adopción-del-estilo-arquitectónico-de-microservicios), [ADR-002](04‐ADRs#adr-002-comunicación-asíncrona-con-arquitectura-orientada-a-eventos-eda-y-message-broker), [ADR-003](04‐ADRs#adr-003-estrategia-de-polling-adaptativo-e-ingesta-de-correo-electrónico) | [C&C](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc), [Secuencia Correo](05‐Vistas‐Arquitectonicas#32-flujo-asíncrono-de-ingesta-de-correo-qa-01c) |
| **QA-02.A / CON-04** (`99.988%` Multi-Región) | **2, 4** | *Detect Faults, Active/Warm Redundancy, Failover, Removal from Service* | Multi-AZ, Multi-Región, Circuit Breaker, Outbox | [ADR-007](04‐ADRs#adr-007-despliegue-multi-az-y-estrategia-multi-región-para-disponibilidad-global), [ADR-014](04‐ADRs#adr-014-resiliencia-ante-apis-externas-mediante-circuit-breaker-timeouts-y-cola-outbox) | [Despliegue](05‐Vistas‐Arquitectonicas#4-vista-de-despliegue-en-la-nube-aws-multi-az-y-multi-región), [Secuencia Chatbot](05‐Vistas‐Arquitectonicas#33-flujo-del-chatbot-y-derivación-contextual-con-circuit-breaker-rf-08-y-qa-02a) |
| **QA-03.A** (Escalabilidad +500%) | **1, 2** | *Increase Available Resources, Maintain Multiple Copies* | Microservicios *Stateless*, Kafka, Redis, Read Replicas | [ADR-001](04‐ADRs#adr-001-adopción-del-estilo-arquitectónico-de-microservicios), [ADR-002](04‐ADRs#adr-002-comunicación-asíncrona-con-arquitectura-orientada-a-eventos-eda-y-message-broker), [ADR-005](04‐ADRs#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos), [ADR-006](04‐ADRs#adr-006-estrategia-de-caché-distribuida-redis-cache-aside) | [C&C](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc), [Despliegue](05‐Vistas‐Arquitectonicas#4-vista-de-despliegue-en-la-nube-aws-multi-az-y-multi-región) |
| **QA-04.A / QA-04.B / QA-06.A** (Integrabilidad, Interoperabilidad y Evolución) | **3, 4** | *Encapsulate, Use an Intermediary, Restrict Dependencies* | Arquitectura Hexagonal, ACL, Circuit Breaker | [ADR-010](04‐ADRs#adr-010-arquitectura-hexagonal-y-anti-corruption-layer-acl-para-adaptadores-de-transporte), [ADR-014](04‐ADRs#adr-014-resiliencia-ante-apis-externas-mediante-circuit-breaker-timeouts-y-cola-outbox) | [Módulos](05‐Vistas‐Arquitectonicas#2-vista-de-módulos-organización-del-código-fuente-y-arquitectura-hexagonal), [C&C](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc) |
| **QA-05.A / QA-05.B** (Seguridad y Privacidad) | **3** | *Authenticate, Authorize, Revoke Access, Confidentiality* | OAuth 2.0 + KMS, JWT, Enlaces HMAC | [ADR-008](04‐ADRs#adr-008-autenticación-y-delegación-de-correo-con-oauth-20-y-jwt), [ADR-009](04‐ADRs#adr-009-compartición-segura-de-itinerarios-mediante-enlaces-temporales-firmados-hmac) | [Modelo ER](05‐Vistas‐Arquitectonicas#5-modelo-de-datos-entidad-relación-persistencia-y-dominio), [C&C](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc) |
| **QA-07.A** (Usabilidad, i18n y GPS) | **2, 3** | *Defer Binding, Use an Intermediary* | UTC + IANA TZ, ISO 4217, CDN i18n, Mobile-BFF | [ADR-004](04‐ADRs#adr-004-patrón-backend-for-frontend-bff-diferenciado-para-web-y-móvil), [ADR-007](04‐ADRs#adr-007-despliegue-multi-az-y-estrategia-multi-región-para-disponibilidad-global), [ADR-011](04‐ADRs#adr-011-internacionalización-i18n-husos-horarios-y-localización-contextual) | [Modelo ER](05‐Vistas‐Arquitectonicas#5-modelo-de-datos-entidad-relación-persistencia-y-dominio), [Despliegue](05‐Vistas‐Arquitectonicas#4-vista-de-despliegue-en-la-nube-aws-multi-az-y-multi-región) |
| **RF-04 / RF-05** (BD y Ciclo de Vida de Datos) | **2** | *Maintain Data Consistency, Manage Resources* | PostgreSQL ACID, Particionamiento y Archivado | [ADR-005](04‐ADRs#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos) | [Modelo ER](05‐Vistas‐Arquitectonicas#5-modelo-de-datos-entidad-relación-persistencia-y-dominio), [C&C](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc) |
| **RF-07 / CRN-01** (Analítica y Monetización) | **3** | *Separate Concerns, Resource Demand Arbitration* | CQRS, CDC, Data Mart OLAP Columnar (sin PII) | [ADR-002](04‐ADRs#adr-002-comunicación-asíncrona-con-arquitectura-orientada-a-eventos-eda-y-message-broker), [ADR-012](04‐ADRs#adr-012-segregación-de-consultas-analíticas-y-monetización-mediante-cqrs-y-almacén-olap) | [C&C](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc), [Despliegue](05‐Vistas‐Arquitectonicas#4-vista-de-despliegue-en-la-nube-aws-multi-az-y-multi-región) |
| **RF-08** (Chatbot y Derivación — 2da entrega) | **4** | *Encapsulate, Detect Faults, Prevent Faults* | Autonomous Chatbot, Circuit Breaker, Outbox | [ADR-013](04‐ADRs#adr-013-servicio-autónomo-de-chatbot-y-derivación-contextual-con-tickets), [ADR-014](04‐ADRs#adr-014-resiliencia-ante-apis-externas-mediante-circuit-breaker-timeouts-y-cola-outbox) | [Secuencia Chatbot](05‐Vistas‐Arquitectonicas#33-flujo-del-chatbot-y-derivación-contextual-con-circuit-breaker-rf-08-y-qa-02a), [C&C](05‐Vistas‐Arquitectonicas#1-vista-de-componentes-y-conectores-cc) |
