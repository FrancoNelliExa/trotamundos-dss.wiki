# 05. Vistas Arquitectónicas (Views & Beyond)

Siguiendo las directrices del marco **Views and Beyond** de Bass, Clements y Kazman (Cap. 22) y las prácticas de visualización de Keeling (*Design It!*, Cap. 10), la arquitectura de **Trotamundos** se documenta mediante un conjunto coordinado de vistas que cubren las estructuras en tiempo de ejecución (**Componentes y Conectores**), estáticas en tiempo de diseño (**Módulos**), dinámicas (**Comportamiento**) y de mapeo físico (**Despliegue**).

---

## 1. Vista de Componentes y Conectores (C&C)

La vista C&C modela los elementos que tienen presencia en tiempo de ejecución, sus canales de comunicación y los límites entre componentes internos y externos. Incorpora el patrón **BFF (Backend for Frontend)** para Web y Móvil, el clúster de caché en memoria, adaptadores protegidos por **Circuit Breakers** y la segregación de consultas analíticas mediante **CQRS**.

### 1.1. Diagrama C&C del Sistema (Mermaid)

```mermaid
graph TD
    subgraph Clients[" Clientes de Usuario "]
        WebClient["💻 Cliente Web\n(SPA Responsive / React)"]
        MobileClient["📱 Cliente Móvil\n(App iOS/Android con GPS)"]
    end

    subgraph EdgeLayer[" Capa de Borde & BFFs "]
        CDN["🌐 CloudFront CDN\n(Assets estáticos y caché perimetral)"]
        Gateway["🛡️ API Gateway\n(TLS, Rate Limiting, CORS)"]
        WebBFF["⚡ Web-BFF\n(Orquestación & Payloads Web)"]
        MobileBFF["⚡ Mobile-BFF\n(Agregación compacta & GPS)"]
    end

    subgraph CoreServices[" Servicios Backend Core "]
        AuthSvc["🔐 Servicio de Autenticación\n(OAuth2 / JWT / RBAC)"]
        ItinerarySvc["✈️ Servicio de Itinerarios\n(Agregación, Viajes y Reservas)"]
        ChatbotSvc["🤖 Servicio de Chatbot\n(Nivel 1 & Derivación)"]
        ScannerWorker["📬 Email Scanner Worker\n(Polling & Whitelist Filter)"]
        AnalyticsConsumer["📊 Analytics Consumer\n(Procesamiento de Eventos)"]
    end

    subgraph ResilienceLayer[" Capa de Adaptadores & Resiliencia "]
        CB_Agency["⚡ Circuit Breaker & Adapter\n(Agencia de Viajes)"]
        CB_Travel["⚡ Circuit Breaker & ACL\n(Proveedores de Viaje)"]
    end

    subgraph DataLayer[" Capa de Datos & Mensajería "]
        RedisCluster[("⚡ Redis Clúster\n(Cache-Aside & Enlaces TTL)")]
        PrimaryDB[("🗄️ PostgreSQL Primaria\n(OLTP Transaccional)")]
        ReadReplica[("🗄️ PostgreSQL Réplica\n(Lecturas frías)")]
        MessageBroker[("📨 Message Broker\n(Kafka / RabbitMQ Topics)")]
        AnalyticsDB[("📈 Data Mart Analítico\n(OLAP Columnar / Parquet)")]
    end

    subgraph ExternalSystems[" Sistemas Externos "]
        MailServers["📬 Proveedores de Correo\n(Gmail, Outlook)"]
        TravelAPIs["🛫 APIs Proveedores\n(Vuelos, Hoteles, Autos, Trenes)"]
        AgencyAPI["🏢 Agencia Preferida\n(Ticketing Externo)"]
        DataAnalysts["👥 Equipo de Datos\n(Monetización & BI)"]
    end

    %% Conexiones Clientes -> Borde
    WebClient -->|HTTPS| CDN
    WebClient -->|HTTPS / REST| Gateway
    MobileClient -->|HTTPS / REST| Gateway
    Gateway --> WebBFF
    Gateway --> MobileBFF
    Gateway --> AuthSvc

    %% BFFs -> Core
    WebBFF -->|REST / gRPC| ItinerarySvc
    WebBFF -->|REST| ChatbotSvc
    MobileBFF -->|"REST / gRPC (Payloads reducidos)"| ItinerarySvc
    MobileBFF -->|REST| ChatbotSvc

    %% Core -> Capa de Datos
    ItinerarySvc <-->|"TCP RESP (<15ms)"| RedisCluster
    ItinerarySvc -->|SQL Write| PrimaryDB
    PrimaryDB -.->|Replicación asíncrona| ReadReplica
    ItinerarySvc -.->|"SQL Read (Fallback)"| ReadReplica

    %% Flujo Asíncrono de Correo
    ScannerWorker -->|OAuth2 Polling| MailServers
    ScannerWorker -->|Eventos ReservationDetected| MessageBroker
    MessageBroker -->|Consumo asíncrono| ItinerarySvc

    %% Circuit Breakers & Integraciones Externas
    ChatbotSvc --> CB_Agency
    CB_Agency -->|Webhook HTTPS con Ticket| AgencyAPI
    ItinerarySvc --> CB_Travel
    CB_Travel <-->|APIs REST estándar| TravelAPIs

    %% Pipeline Analítico CQRS
    ItinerarySvc -->|"Eventos de Cambio (CDC)"| MessageBroker
    MessageBroker -->|Consumo continuo| AnalyticsConsumer
    AnalyticsConsumer -->|Ingestión por lotes / columnar| AnalyticsDB
    DataAnalysts -.->|Consultas SQL pesadas| AnalyticsDB
```

### 1.2. Clave de Notación (Legend) para la Vista C&C
| Símbolo / Tipo | Descripción | Protocolo / Semántica |
| :--- | :--- | :--- |
| **Rectángulo azul/gris** | Nodo o componente de software en ejecución independiente. | Proceso contenedor Docker / Servicio gestionado. |
| **Cilindro con borde grueso** | Almacén de persistencia o memoria compartida. | SQL (PostgreSQL), Redis (TCP RESP), OLAP (Columnar). |
| **Caja con rayo (⚡)** | Mecanismo de resiliencia o adaptador de borde. | Circuit Breaker con timeout de 2.5s y fallback Outbox. |
| **Línea sólida ($\longrightarrow$)** | Comunicación síncrona cliente-servidor bloqueante/semibloqueante. | HTTPS / REST con tokens JWT y JSON payloads. |
| **Línea punteada ($\dashrightarrow$)** | Comunicación asíncrona desacoplada o replicación en segundo plano. | Eventos Publish-Subscribe (AMQP/Kafka) o replicación de base de datos. |

---

## 2. Vista de Módulos (Organización del Código Fuente y Arquitectura Hexagonal)

Para garantizar la evolucionabilidad del sistema (**QA-06.A**) y aislar las reglas de negocio de proveedores externos, los microservicios core se implementan en **Go** bajo una **Arquitectura Hexagonal (Puertos y Adaptadores)**, cumpliendo con el principio de *Architecturally Evident Coding Style* (Keeling, Cap. 8). Los módulos marcados con *(prototipo 2da entrega)* corresponden al alcance acotado implementado en `trotamundos-dss`.

```text
trotamundos-dss/
├── api/
│   └── openapi.yaml                            # Especificación OpenAPI 3.0.3 (Spec-driven)
├── db/
│   └── init.sql                                # Esquema relacional PostgreSQL + datos semilla
├── pkg/                                        # Paquetes técnicos transversales (Go stdlib)
│   ├── httputil/problem.go                     # Errores RFC 7807, JSON helpers y CORS
│   └── resilience/circuit_breaker.go           # Circuit Breaker (2.5s timeout, 5 fallos/30s -> Open, 30s Half-Open)
├── services/
│   ├── itinerary-service/                      # Servicio de Itinerarios — Arquitectura Hexagonal (prototipo 2da entrega)
│   │   ├── cmd/main.go                         # Punto de entrada y wiring de dependencias
│   │   └── internal/
│   │       ├── domain/                         # Capa de Dominio (reglas puras sin dependencias externas)
│   │       │   ├── models/models.go            # Entidades: Viaje, Reserva, ItinerarioConsolidado
│   │       │   └── ports/                      # Interfaces (Puertos)
│   │       │       ├── in/use_cases.go         # Input Ports (casos de uso del servicio)
│   │       │       └── out/ports.go            # Output Ports (Repository, Cache, EventPublisher, TransportProvider)
│   │       ├── application/services/           # Capa de Aplicación (Orquestación)
│   │       │   └── itinerary_service.go        # Cache-Aside, idempotencia, invalidación y eventos
│   │       └── infrastructure/adapters/        # Capa de Infraestructura (Adaptadores)
│   │           ├── in/                         # Driving Adapters
│   │           │   └── rest_itinerary_controller.go
│   │           └── out/                        # Driven Adapters
│   │               ├── postgres/pg_repository.go   # Adaptador PostgreSQL (pgx/v5)
│   │               ├── redis/redis_cache.go        # Adaptador caché Redis (TTL 15 min)
│   │               ├── kafka/kafka_publisher.go    # Publicador de eventos (Kafka / Redpanda)
│   │               └── transport_acl/              # Extensión ACL por proveedor (Airline, Hotel, Car, TrainRenfe)
│   ├── chatbot-service/                        # Módulo Avanzado Opción B — Chatbot (prototipo 2da entrega)
│   │   ├── cmd/main.go
│   │   └── internal/
│   │       ├── domain/intent_classifier.go     # Motor de intenciones Nivel 1 vs. derivación compleja
│   │       └── infrastructure/
│   │           ├── adapters/
│   │           │   ├── rest_chatbot_controller.go
│   │           │   ├── itinerary_client.go     # Consulta de contexto al servicio de itinerarios
│   │           │   └── agency_webhook_client.go # Cliente HTTP con timeout 2.5s + Circuit Breaker
│   │           └── outbox/
│   │               ├── outbox_repository.go    # Persistencia de tickets PENDIENTE / ENTREGADO
│   │               └── outbox_worker.go        # Reenvío asíncrono con backoff exponencial e Idempotency-Key
│   ├── web-bff/                                # Backend for Frontend Web + JWT RS256 + UI + Swagger (prototipo 2da entrega)
│   │   ├── cmd/main.go
│   │   └── internal/                           # auth.go, router.go
│   ├── agency-mock/                            # Simulador de Agencia Preferida con inyección de fallas (prototipo 2da entrega)
│   │   └── cmd/main.go
│   ├── email-scanner-worker/                   # Worker de escaneo de correo (arquitectura objetivo, fuera del prototipo acotado)
│   ├── analytics-consumer/                     # Consumidor OLAP CQRS sin PII (arquitectura objetivo, fuera del prototipo acotado)
│   └── mobile-bff/                             # BFF Móvil GPS/Payload Shaping (arquitectura objetivo, fuera del prototipo acotado)
└── web/                                        # Frontend web mínimo (HTML, CSS y JS vanilla)
```

---

## 3. Diagramas de Secuencia (Comportamiento Dinámico)

---

### 3.1. Flujo de Consulta de Itinerario con Caché (QA-01.A)

```mermaid
sequenceDiagram
    autonumber
    actor Viajero as Viajero (Web / App)
    participant BFF as BFF (Web / Mobile)
    participant Cache as Redis Clúster
    participant Itinerary as Servicio Itinerarios
    participant DB as PostgreSQL (Read Replica)

    Viajero->>BFF: GET /api/v1/itinerarios/{usuarioId} (Bearer JWT, Accept-Language)
    Note over BFF: Valida JWT, resuelve i18n/GPS y formatea solicitud
    BFF->>Itinerary: ObtenerItinerario(usuarioId)
    Itinerary->>Cache: GET itinerario:{usuarioId}
    
    alt Caso 1: Cache Hit (~88-90% de las consultas)
        Cache-->>Itinerary: Retorna JSON de viajes y reservas (~10ms)
        Itinerary-->>BFF: Payload consolidado
    else Caso 2: Cache Miss (~10-12%)
        Cache-->>Itinerary: Null / Clave no encontrada
        Itinerary->>DB: SELECT * FROM viajes WHERE usuario_id = ... AND estado = 'ACTIVO'
        DB-->>Itinerary: Registros relacionales (~60ms)
        Itinerary->>Cache: SETEX itinerario:{usuarioId} 900 <JSON> (TTL 15m)
        Itinerary-->>BFF: Payload consolidado
    end

    BFF-->>Viajero: 200 OK (P95 250-480ms, cumpliendo SLA <800ms)
```

---

### 3.2. Flujo Asíncrono de Ingesta de Correo (QA-01.C)

```mermaid
sequenceDiagram
    autonumber
    participant Mail as Servidor Correo (Gmail/Outlook/IMAP)
    participant Scanner as Email Scanner Worker
    participant Broker as Message Broker (Kafka)
    participant Itinerary as Servicio Itinerarios
    participant PrimaryDB as PostgreSQL Primaria
    participant Cache as Redis Clúster

    alt Vía Push (Gmail watch / MS Graph ~70% cuentas)
        Mail->>Scanner: Notificación Webhook Push (~5-15s)
    else Vía Polling Adaptativo (cuentas activas sin push ~30%)
        loop Polling cada 120 segundos (cuentas con viajes próximos)
            Scanner->>Mail: Consultar mensajes nuevos desde cursor (OAuth2)
            Mail-->>Scanner: Delta de correos nuevos
        end
    end
    Note over Scanner: Filtra con Whitelist de remitentes seguros (RF-02)
    Note over Scanner: Parsea código de confirmación, fechas UTC+IANA y proveedor
    Scanner->>Broker: Publish(ReservationDetectedEvent {idempotencyKey, usuarioId, datos})
    
    Broker->>Itinerary: Consume(ReservationDetectedEvent)
    Note over Itinerary: Valida clave de idempotencia (Idempotency Key)
    Itinerary->>PrimaryDB: INSERT INTO reservas (...) / UPDATE viajes
    PrimaryDB-->>Itinerary: Confirmación commit
    Itinerary->>Cache: DEL itinerario:{usuarioId} (Invalidar caché obsoleta)
    Itinerary->>Broker: Publish(ItineraryUpdatedEvent {usuarioId})
    Note over Itinerary: Total: ~122s peor caso polling / <20s push (cumple < 5 min)
```

---

### 3.3. Flujo del Chatbot y Derivación Contextual con Circuit Breaker (RF-08 y QA-02.A)

```mermaid
sequenceDiagram
    autonumber
    actor Viajero as Viajero
    participant Chatbot as Servicio Chatbot
    participant Itinerary as Servicio Itinerarios
    participant CB as Circuit Breaker
    participant Agency as Agencia Preferida (API)
    participant Outbox as Outbox Queue

    Viajero->>Chatbot: POST /api/v1/chatbot/consulta ("Quiero reprogramar vuelo cancelado")
    Chatbot->>Itinerary: GET contexto_reserva(reservaId)
    Itinerary-->>Chatbot: Datos del vuelo y estado de cancelación
    Note over Chatbot: Evalúa intención: Complejidad Alta -> Requiere Agencia

    Chatbot->>CB: EjecutarLlamada(DerivarCaso(TicketData))
    
    alt Circuito Cerrado (Agencia Saludable)
        CB->>Agency: POST /api/v1/agencia/derivacion (Payload con Ticket e Historial)
        Agency-->>CB: 200 OK {ticketId: "TCK-88201", estado: "ASIGNADO"}
        CB-->>Chatbot: Éxito en derivación
        Chatbot-->>Viajero: "Caso complejo. Transferido exitosamente a tu agencia (Ticket TCK-88201)."
    else Timeout (>2.5s) o Circuito Abierto (Agencia Inaccesible)
        CB-->>Chatbot: Fallback / Circuito Abierto
        Chatbot->>Outbox: GuardarTicketPendiente(TicketData)
        Chatbot-->>Viajero: "Registramos tu pedido urgente (Ticket TCK-88201). Tu agencia se comunicará a la brevedad."
    end
```

---

## 4. Vista de Despliegue en la Nube (AWS Multi-AZ y Multi-Región)

La vista de despliegue mapea los componentes sobre infraestructura AWS en dos regiones geográficas (**Primaria `us-east-1`** y **Secundaria `eu-west-1`**), cada una distribuida en **dos Zonas de Disponibilidad (Multi-AZ)** para satisfacer la disponibilidad global del **99.988%** (máx. `5 min/mes`, **QA-02.A**), la restricción multi-región (**CON-04**) y baja latencia internacional (**QA-07.A**). Las lecturas se sirven localmente en cada región mediante ElastiCache Global Datastore y réplicas *cross-region*, mientras las escrituras convergen en la región primaria (promovible en `<= 120 s` ante caída regional).

```mermaid
flowchart TD
    subgraph InternetZone[" Tráfico Global / Internet "]
        WebUsers["💻 Navegadores Web (Global)"]
        MobileUsers["📱 Dispositivos Móviles (Global)"]
    end

    subgraph EdgeNetwork[" Capa Perimetral Global "]
        Route53["🌍 Amazon Route 53 (Latency Routing + Health Checks)"]
        CloudFront["⚡ Amazon CloudFront (CDN Assets + Catálogos i18n)"]
        WAF["🛡️ AWS WAF (Web Application Firewall)"]
    end

    subgraph Region1[" Región Primaria AWS: us-east-1 (Multi-AZ) "]
        ALB1["⚖️ Application Load Balancer (Multi-AZ)"]

        subgraph AZ1A[" Zona de Disponibilidad us-east-1a "]
            BFF_A["Web/Mobile BFF (ECS Fargate)"]
            Core_A["Itinerary / Chatbot / Auth (ECS)"]
            Worker_A["Email Scanner Worker"]
            Redis_Master[("⚡ Redis Primario (ElastiCache)")]
            RDS_Primary[("🗄️ PostgreSQL Master (RDS)")]
        end

        subgraph AZ1B[" Zona de Disponibilidad us-east-1b "]
            BFF_B["Web/Mobile BFF (ECS Fargate)"]
            Core_B["Itinerary / Chatbot / Auth (ECS)"]
            Worker_B["Email Scanner Worker"]
            Redis_Replica[("⚡ Redis Réplica AZ-B")]
            RDS_Standby[("🗄️ PostgreSQL Standby Síncrona")]
        end

        subgraph ManagedData[" Mensajería y Analítica OLAP "]
            MSK[("📨 Amazon MSK (Kafka Multi-AZ)")]
            S3_DataLake[("🪣 Amazon S3 (Data Lake Parquet sin PII)")]
            Athena[("📊 Amazon Athena / ClickHouse (OLAP)")]
        end
    end

    subgraph Region2[" Región Secundaria AWS: eu-west-1 (Multi-AZ - Lecturas Activas / Failover) "]
        ALB2["⚖️ Application Load Balancer (Multi-AZ)"]
        Compute_EU["Web/Mobile BFF + Core Services (ECS Multi-AZ)"]
        Redis_EU[("⚡ Redis Global Datastore (Réplica EU)")]
        RDS_EU_Replica[("🗄️ PostgreSQL Cross-Region Read Replica")]
    end

    WebUsers --> Route53
    MobileUsers --> Route53
    Route53 --> CloudFront
    CloudFront --> WAF
    WAF -->|"Tráfico Américas / Escrituras"| ALB1
    WAF -->|"Tráfico EMEA / Failover"| ALB2

    ALB1 --> BFF_A
    ALB1 --> BFF_B
    BFF_A --> Core_A
    BFF_B --> Core_B

    Core_A --> Redis_Master
    Core_B --> Redis_Master
    Redis_Master -.->|"Replicación asíncrona Multi-AZ"| Redis_Replica

    Core_A --> RDS_Primary
    Core_B --> RDS_Primary
    RDS_Primary -.->|"Replicación síncrona Multi-AZ"| RDS_Standby

    Worker_A --> MSK
    Worker_B --> MSK
    Core_A --> MSK
    Core_B --> MSK
    MSK --> S3_DataLake
    Athena --> S3_DataLake

    ALB2 --> Compute_EU
    Compute_EU --> Redis_EU
    Compute_EU -->|"Lecturas locales"| RDS_EU_Replica
    Compute_EU -.->|"Escrituras hacia Primaria"| RDS_Primary
    Redis_Master -.->|"Replicación Global Datastore"| Redis_EU
    RDS_Primary -.->|"Replicación Cross-Region (RPO <= 5s)"| RDS_EU_Replica
```

---

## 5. Modelo de Datos Entidad-Relación (Persistencia y Dominio)

El modelo de datos garantiza la consistencia relacional de los usuarios, sus viajes agrupados, la jerarquía de reservas de transporte y hospedaje, la generación de enlaces temporales de compartición y el registro de sesiones del asistente virtual.

```mermaid
erDiagram
    USUARIO ||--o{ VIAJE : planifica
    USUARIO ||--o{ WHITELIST_REMITENTE : configura
    USUARIO ||--o| ESTADO_POLLING_CORREO : sincroniza
    USUARIO ||--o{ SESION_CHAT : mantiene
    VIAJE ||--o{ RESERVA : agrupa
    VIAJE ||--o{ ENLACE_COMPARTIDO : genera
    SESION_CHAT ||--o{ MENSAJE_CHAT : contiene
    SESION_CHAT ||--o| TICKET_DERIVACION : escala
    RESERVA ||--o| DETALLE_VUELO : especializa
    RESERVA ||--o| DETALLE_HOTEL : especializa
    RESERVA ||--o| DETALLE_TRANSPORTE : especializa

    USUARIO {
        string usuario_id PK
        string email UK
        string nombre
        string token_oauth_cifrado
        string idioma_pref
        string moneda_pref
        datetime creado_en
    }

    ESTADO_POLLING_CORREO {
        string usuario_id PK, FK
        string proveedor_correo "GMAIL, MS365, IMAP"
        string modo_ingesta "PUSH, POLLING_ALTO, POLLING_BAJO"
        string cursor_incremental "historyId / deltaLink / UID"
        datetime proximo_sondeo_utc
        datetime actualizado_en_utc
    }

    VIAJE {
        string viaje_id PK
        string usuario_id FK
        string nombre_viaje
        date fecha_inicio
        date fecha_fin
        string destino_principal
        string estado "ACTIVO, COMPLETADO, ARCHIVADO"
        datetime archivado_en
    }

    RESERVA {
        string reserva_id PK
        string viaje_id FK
        string tipo_reserva "VUELO, HOTEL, AUTO, TREN, BUS"
        string proveedor
        string codigo_confirmacion
        string idempotency_key UK
        string estado "CONFIRMADA, CANCELADA, REPROGRAMADA"
        datetime fecha_inicio_utc
        datetime fecha_fin_utc
        string zona_horaria_origen "IANA TZ ej. America/Argentina/Buenos_Aires"
        string zona_horaria_destino "IANA TZ ej. Asia/Tokyo"
        decimal monto
        string moneda_iso "ISO 4217 ej. USD, EUR"
        boolean agregada_manualmente
    }

    DETALLE_VUELO {
        string reserva_id PK, FK
        string aerolinea
        string numero_vuelo
        string aeropuerto_origen
        string aeropuerto_destino
        string puerta_embarque
    }

    DETALLE_HOTEL {
        string reserva_id PK, FK
        string nombre_hotel
        string direccion
        string tipo_habitacion
        datetime hora_checkin_utc
    }

    DETALLE_TRANSPORTE {
        string reserva_id PK, FK
        string subtipo "AUTO, TREN, AUTOBUS"
        string punto_retiro
        string punto_devolucion
    }

    ENLACE_COMPARTIDO {
        string token_hash PK
        string viaje_id FK
        datetime fecha_expiracion
        boolean revocado
        string permisos "SOLO_LECTURA"
    }

    WHITELIST_REMITENTE {
        string whitelist_id PK
        string usuario_id FK
        string email_remitente
        string descripcion
    }

    SESION_CHAT {
        string sesion_id PK
        string usuario_id FK
        string estado "ABIERTA, CERRADA, DERIVADA"
        datetime inicio_sesion
    }

    MENSAJE_CHAT {
        string mensaje_id PK
        string sesion_id FK
        string emisor "USUARIO, BOT"
        string contenido
        datetime enviado_en
    }

    TICKET_DERIVACION {
        string ticket_id PK
        string sesion_id FK
        string reserva_id FK
        string agencia_destino
        string motivo_derivacion
        string estado "PENDIENTE, ENTREGADO, RESUELTO"
        string idempotency_key UK
        datetime creado_en
    }
```

* **Política de datos, particionamiento y privacidad ([ADR-003](04‐ADRs#adr-003-estrategia-de-polling-adaptativo-e-ingesta-de-correo-electrónico), [ADR-005](04‐ADRs#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos), [ADR-011](04‐ADRs#adr-011-internacionalización-i18n-husos-horarios-y-localización-contextual), [ADR-012](04‐ADRs#adr-012-segregación-de-consultas-analíticas-y-monetización-mediante-cqrs-y-almacén-olap)):** Las tablas `VIAJE` y `RESERVA` se particionan por `fecha_fin` para archivar viajes completados hace $> 7\text{ días}$ (`RF-05`) manteniendo pequeños los índices activos; `RESERVA` garantiza unicidad sobre `(proveedor, codigo_confirmacion)` e `idempotency_key`; `ESTADO_POLLING_CORREO` persiste el cursor incremental de correo; todas las fechas se guardan en **UTC + zona horaria IANA** y las tarifas en **ISO 4217**; y al emitir eventos hacia el Data Lake OLAP el consumidor elimina/hashea toda información personal (PII).

---

## 6. Matriz de Trazabilidad entre Vistas y Decisiones Arquitectónicas

| Componente / Estructura | Vista Principal | ADRs Vinculados | Drivers Satisfechos |
| :--- | :--- | :---: | :--- |
| **Microservicios y Message Broker (EDA)** | C&C y Secuencia 3.2 | [ADR-001](04‐ADRs#adr-001-adopción-del-estilo-arquitectónico-de-microservicios), [ADR-002](04‐ADRs#adr-002-comunicación-asíncrona-con-arquitectura-orientada-a-eventos-eda-y-message-broker) | QA-03.A (Escalabilidad), QA-01.C (Ingesta <5m) |
| **Email Scanner & Polling Adaptativo** | C&C, Secuencia 3.2 y Modelo ER | [ADR-003](04‐ADRs#adr-003-estrategia-de-polling-adaptativo-e-ingesta-de-correo-electrónico) | RF-01, RF-02, QA-01.C (<5m), QA-03.A |
| **BFFs Web y Móvil + Localización (i18n/GPS)** | C&C y Modelo ER | [ADR-004](04‐ADRs#adr-004-patrón-backend-for-frontend-bff-diferenciado-para-web-y-móvil), [ADR-011](04‐ADRs#adr-011-internacionalización-i18n-husos-horarios-y-localización-contextual) | QA-01.A (<800ms), QA-01.B (FCP <1.4s), QA-07.A (i18n/GPS) |
| **PostgreSQL, Réplicas y Ciclo de Vida de Datos** | Modelo ER y Despliegue | [ADR-005](04‐ADRs#adr-005-elección-de-base-de-datos-transaccional-postgresql-réplicas-y-ciclo-de-vida-de-datos) | RF-04, RF-05, QA-01.A, QA-03.A |
| **Redis Clúster (Cache-Aside)** | C&C y Secuencia 3.1 | [ADR-006](04‐ADRs#adr-006-estrategia-de-caché-distribuida-redis-cache-aside) | QA-01.A (Latencia de lectura), QA-03.A (Picos +500%) |
| **Despliegue AWS Multi-AZ y Multi-Región** | Vista de Despliegue | [ADR-007](04‐ADRs#adr-007-despliegue-multi-az-y-estrategia-multi-región-para-disponibilidad-global) | QA-02.A (99.988% / 5 min/mes), CON-04 (Multi-Región) |
| **OAuth 2.0 / JWT y Enlaces Firmados (HMAC)** | Modelo ER y C&C | [ADR-008](04‐ADRs#adr-008-autenticación-y-delegación-de-correo-con-oauth-20-y-jwt), [ADR-009](04‐ADRs#adr-009-compartición-segura-de-itinerarios-mediante-enlaces-temporales-firmados-hmac) | QA-05.A, QA-05.B, CON-02, RF-06 |
| **Arquitectura Hexagonal (ACL)** | Vista de Módulos | [ADR-010](04‐ADRs#adr-010-arquitectura-hexagonal-y-anti-corruption-layer-acl-para-adaptadores-de-transporte) | QA-06.A (Evolucionabilidad), QA-04.A/B (Interoperabilidad) |
| **Data Mart Analítico (CQRS / OLAP)** | C&C y Despliegue | [ADR-012](04‐ADRs#adr-012-segregación-de-consultas-analíticas-y-monetización-mediante-cqrs-y-almacén-olap) | RF-07 (Monetización), CRN-01 (Cero impacto en OLTP) |
| **Chatbot, Circuit Breaker y Outbox** | C&C y Secuencia 3.3 | [ADR-013](04‐ADRs#adr-013-servicio-autónomo-de-chatbot-y-derivación-contextual-con-tickets), [ADR-014](04‐ADRs#adr-014-resiliencia-ante-apis-externas-mediante-circuit-breaker-timeouts-y-cola-outbox) | RF-08 (Chatbot — 2da entrega), QA-02.A (Resiliencia), QA-04.B |
