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
| **Caja con rayo (⚡)** | Mecanismo de resiliencia o adaptador de borde. | Circuit Breaker con timeout de 3s y fallback Outbox. |
| **Línea sólida ($\longrightarrow$)** | Comunicación síncrona cliente-servidor bloqueante/semibloqueante. | HTTPS / REST con tokens JWT y JSON payloads. |
| **Línea punteada ($\dashrightarrow$)** | Comunicación asíncrona desacoplada o replicación en segundo plano. | Eventos Publish-Subscribe (AMQP/Kafka) o replicación de base de datos. |

---

## 2. Vista de Módulos (Organización del Código Fuente y Arquitectura Hexagonal)

Para garantizar la evolucionabilidad del sistema (**QA-06.A**) y aislar las reglas de negocio de proveedores externos, los microservicios core se estructuran bajo una **Arquitectura Hexagonal (Puertos y Adaptadores)**, cumpliendo con el principio de *Architecturally Evident Coding Style* (Keeling, Cap. 8).

```text
trotamundos-backend/
├── services/
│   ├── itinerary-service/                      # Servicio de Itinerarios (Core Domain)
│   │   ├── src/
│   │   │   ├── domain/                         # Capa de Dominio (Pure business rules)
│   │   │   │   ├── models/                     # Entidades: Viaje, Reserva, Segmento
│   │   │   │   ├── ports/                      # Interfaces (Puertos)
│   │   │   │   │   ├── in/                     # Input Ports (Casos de uso del servicio)
│   │   │   │   │   │   ├── CreateReservationUseCase.ts
│   │   │   │   │   │   ├── GetConsolidatedItineraryUseCase.ts
│   │   │   │   │   │   └── ShareItineraryUseCase.ts
│   │   │   │   │   └── out/                    # Output Ports (Persistencia y Adaptadores)
│   │   │   │   │       ├── ReservationRepositoryPort.ts
│   │   │   │   │       ├── CachePort.ts
│   │   │   │   │       ├── EventPublisherPort.ts
│   │   │   │   │       └── ExternalTransportProviderPort.ts
│   │   │   ├── application/                    # Capa de Aplicación (Orquestación)
│   │   │   │   └── services/
│   │   │   │       ├── ItineraryApplicationService.ts
│   │   │   │       └── SharedLinkService.ts
│   │   │   └── infrastructure/                 # Capa de Infraestructura (Adaptadores)
│   │   │       ├── adapters/
│   │   │       │   ├── in/                     # Driving Adapters (Controladores REST)
│   │   │       │   │   ├── RestItineraryController.ts
│   │   │       │   │   └── EventReservationConsumer.ts
│   │   │       │   └── out/                    # Driven Adapters
│   │   │       │       ├── postgres/           # Adaptador de persistencia relacional
│   │   │       │       ├── redis/              # Adaptador de caché distribuida
│   │   │       │       ├── kafka/              # Adaptador de publicación de eventos
│   │   │       │       └── transport-acl/      # Anti-Corruption Layer para proveedores
│   │   │       │           ├── AirlineAmadeusAdapter.ts
│   │   │       │           ├── HotelExpediaAdapter.ts
│   │   │       │           ├── CarRentalAvisAdapter.ts
│   │   │       │           └── TrainRenfeAdapter.ts (Futura extensión QA-06)
│   │   │       └── resilience/                 # Circuit Breakers, Retries & Timeouts
│   ├── chatbot-service/                        # Servicio Autónomo de Asistente Virtual
│   │   ├── domain/                             # Motor de intención y clasificación de dudas
│   │   └── infrastructure/
│   │       ├── adapters/
│   │       │   ├── RestChatbotController.ts
│   │       │   └── AgencyWebhookClient.ts      # Cliente HTTP hacia la agencia externa
│   │       └── outbox/                         # Buffer de contingencia ante caídas de agencia
│   ├── email-scanner-worker/                   # Worker de escaneo periódico
│   │   ├── polling/                            # Cron & Polling Engine
│   │   ├── oauth/                              # Manejo seguro de tokens OAuth2
│   │   ├── parser/                             # Extractor de confirmaciones con whitelist
│   │   └── publisher/                          # Emisor de eventos a la cola
│   ├── web-bff/                                # Backend for Frontend Web
│   └── mobile-bff/                             # Backend for Frontend Móvil (GPS y Payload Shaping)
```

---

## 3. Diagramas de Secuencia (Comportamiento Dinámico)

---

### 3.1. Flujo de Consulta de Itinerario con Caché (QA-01.A — Latencia $< 800\text{ ms}$)

```mermaid
sequenceDiagram
    autonumber
    actor Viajero as Viajero (Web / App)
    participant BFF as BFF (Web / Mobile)
    participant Cache as Redis Clúster
    participant Itinerary as Servicio Itinerarios
    participant DB as PostgreSQL (Read Replica)

    Viajero->>BFF: GET /api/v1/itinerarios/{usuarioId} (Bearer JWT)
    Note over BFF: Valida JWT y formatea solicitud
    BFF->>Itinerary: ObtenerItinerario(usuarioId)
    Itinerary->>Cache: GET itinerario:{usuarioId}
    
    alt Caso 1: Cache Hit (90% de las consultas)
        Cache-->>Itinerary: Retorna JSON de viajes y reservas (<15ms)
        Itinerary-->>BFF: Payload consolidado
    else Caso 2: Cache Miss
        Cache-->>Itinerary: Null / Clave no encontrada
        Itinerary->>DB: SELECT * FROM viajes WHERE usuario_id = ...
        DB-->>Itinerary: Registros relacionales
        Itinerary->>Cache: SETEX itinerario:{usuarioId} 900 <JSON> (TTL 15m)
        Itinerary-->>BFF: Payload consolidado
    end

    BFF-->>Viajero: 200 OK (Respuesta en <350ms, cumpliendo SLA <800ms)
```

---

### 3.2. Flujo Asíncrono de Ingesta de Correo (QA-01.C — Sincronización $< 5\text{ minutos}$)

```mermaid
sequenceDiagram
    autonumber
    participant Mail as Servidor Correo (Gmail/Outlook)
    participant Scanner as Email Scanner Worker
    participant Broker as Message Broker (Queue)
    participant Itinerary as Servicio Itinerarios
    participant PrimaryDB as PostgreSQL Primaria
    participant Cache as Redis Clúster

    loop Polling cada 60 segundos
        Scanner->>Mail: Consultar mensajes no leídos (OAuth2 token)
        Mail-->>Scanner: Lista de correos nuevos
    end
    Note over Scanner: Filtra con Whitelist de remitentes seguros (RF-02)
    Note over Scanner: Parsea código de confirmación, fechas y proveedor
    Scanner->>Broker: Publish(ReservationDetectedEvent {id, usuarioId, datos})
    
    Broker->>Itinerary: Consume(ReservationDetectedEvent)
    Note over Itinerary: Valida clave de idempotencia (Idempotency Key)
    Itinerary->>PrimaryDB: INSERT INTO reservas (...) / UPDATE viajes
    PrimaryDB-->>Itinerary: Confirmación commit
    Itinerary->>Cache: DEL itinerario:{usuarioId} (Invalidar caché obsoleta)
    Itinerary->>Broker: Publish(ItineraryUpdatedEvent {usuarioId})
    Note over Itinerary: Total transcurrido < 2 minutos (cumple < 5 min)
```

---

### 3.3. Flujo del Chatbot y Derivación Contextual con Circuit Breaker (RF-08 & QA-02.A)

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
    else Timeout (>3s) o Circuito Abierto (Agencia Inaccesible)
        CB-->>Chatbot: Fallback / Circuito Abierto
        Chatbot->>Outbox: GuardarTicketPendiente(TicketData)
        Chatbot-->>Viajero: "Registramos tu pedido urgente (Ticket TCK-88201). Tu agencia se comunicará a la brevedad."
    end
```

---

## 4. Vista de Despliegue en la Nube (AWS Multi-AZ Allocation View)

La vista de despliegue mapea los componentes de software sobre la infraestructura física y virtual en la nube (AWS), distribuidos en dos **Zonas de Disponibilidad (Multi-AZ)** para satisfacer el requerimiento de disponibilidad del **99.988%** (máximo 5 minutos mensuales de indisponibilidad no planificada — **QA-02.A**).

```mermaid
flowchart TD
    subgraph InternetZone[" Tráfico Público / Internet "]
        WebUsers["💻 Navegadores Web"]
        MobileUsers["📱 Dispositivos Móviles"]
    end

    subgraph EdgeNetwork[" Capa Perimetral Global "]
        Route53["🌍 Amazon Route 53 (DNS con Latency Routing)"]
        CloudFront["⚡ Amazon CloudFront (CDN perimetral)"]
        WAF["🛡️ AWS WAF (Web Application Firewall)"]
    end

    subgraph VPC[" Virtual Private Cloud (VPC: 10.0.0.0/16) "]
        ALB["⚖️ Application Load Balancer (Multi-AZ)"]

        subgraph AZ1[" Zona de Disponibilidad A (us-east-1a) "]
            subgraph PublicSubnetA[" Subred Pública A "]
                NAT_A["NAT Gateway A"]
            end
            subgraph PrivateSubnetA[" Subred Privada A (Cómputo) "]
                BFF_A["Contenedores Web/Mobile BFF (ECS Fargate)"]
                Core_A["Contenedores Itinerary / Chatbot (ECS Fargate)"]
                Worker_A["Contenedor Email Scanner"]
            end
            subgraph DataSubnetA[" Subred de Datos A "]
                Redis_Master[("⚡ Redis Primario (ElastiCache)")]
                RDS_Primary[("🗄️ PostgreSQL Master (Amazon RDS)")]
            end
        end

        subgraph AZ2[" Zona de Disponibilidad B (us-east-1b) "]
            subgraph PublicSubnetB[" Subred Pública B "]
                NAT_B["NAT Gateway B"]
            end
            subgraph PrivateSubnetB[" Subred Privada B (Cómputo) "]
                BFF_B["Contenedores Web/Mobile BFF (ECS Fargate)"]
                Core_B["Contenedores Itinerary / Chatbot (ECS Fargate)"]
                Worker_B["Contenedor Email Scanner"]
            end
            subgraph DataSubnetB[" Subred de Datos B "]
                Redis_Replica[("⚡ Redis Réplica (ElastiCache)")]
                RDS_Standby[("🗄️ PostgreSQL Standby Replicada")]
            end
        end

        subgraph ManagedData[" Servicios Gestionados Transversales "]
            MSK[("📨 Amazon MSK (Managed Apache Kafka Cluster)")]
            S3_DataLake[("🪣 Amazon S3 (Data Lake Analítico / Parquet)")]
            Athena[("📊 Amazon Athena / ClickHouse (Consultas OLAP)")]
        end
    end

    %% Flujos de Red
    WebUsers --> Route53
    MobileUsers --> Route53
    Route53 --> CloudFront
    CloudFront --> WAF
    WAF --> ALB

    ALB --> BFF_A
    ALB --> BFF_B
    BFF_A --> Core_A
    BFF_B --> Core_B

    Core_A --> Redis_Master
    Core_B --> Redis_Master
    Redis_Master -.->|Replicación síncrona| Redis_Replica

    Core_A --> RDS_Primary
    Core_B --> RDS_Primary
    RDS_Primary -.->|Replicación síncrona Multi-AZ| RDS_Standby

    Worker_A --> NAT_A
    Worker_B --> NAT_B
    Worker_A --> MSK
    Worker_B --> MSK
    Core_A --> MSK
    Core_B --> MSK

    MSK --> S3_DataLake
    Athena --> S3_DataLake
```

---

## 5. Modelo de Datos Entidad-Relación (Persistencia y Dominio)

El modelo de datos garantiza la consistencia relacional de los usuarios, sus viajes agrupados, la jerarquía de reservas de transporte y hospedaje, la generación de enlaces temporales de compartición y el registro de sesiones del asistente virtual.

```mermaid
erDiagram
    USUARIO ||--o{ VIAJE : planifica
    USUARIO ||--o{ WHITELIST_REMITENTE : configura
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

    VIAJE {
        string viaje_id PK
        string usuario_id FK
        string nombre_viaje
        date fecha_inicio
        date fecha_fin
        string destino_principal
        string estado "ACTIVO, COMPLETADO, ARCHIVADO"
    }

    RESERVA {
        string reserva_id PK
        string viaje_id FK
        string tipo_reserva "VUELO, HOTEL, AUTO, TREN, BUS"
        string proveedor
        string codigo_confirmacion
        string estado "CONFIRMADA, CANCELADA, REPROGRAMADA"
        datetime fecha_inicio
        datetime fecha_fin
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
        datetime hora_checkin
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

---

## 6. Matriz de Trazabilidad entre Vistas y Decisiones Arquitectónicas

| Componente / Estructura | Vista Principal | ADR Vinculado | Drivers Satisfechos |
| :--- | :--- | :---: | :--- |
| **BFFs Web y Móvil** | C&C y Despliegue | ADR-005 | QA-01.A (Web <800ms), QA-01.B (FCP <1.4s), QA-07 (GPS Móvil) |
| **Redis Clúster (Cache-Aside)** | C&C y Secuencia 3.1 | ADR-003 | QA-01.A (Latencia de lectura), QA-03.A (Escalabilidad de picos) |
| **Email Scanner & Message Broker** | C&C y Secuencia 3.2 | ADR-001 | RF-01 (Escaneo), QA-01.C (Actualización <5m), QA-03.A |
| **Chatbot & Circuit Breaker** | C&C y Secuencia 3.3 | ADR-002, ADR-007 | RF-08 (Chatbot), QA-02.A (Disponibilidad 99.988%), QA-04.A |
| **Arquitectura Hexagonal (ACL)** | Vista de Módulos | ADR-008 | QA-06.A (Evolucionabilidad transportes), QA-04.A (Interoperabilidad) |
| **Enlaces Firmados (HMAC)** | Modelo de Datos y C&C | ADR-004 | QA-05.A (Seguridad y privacidad en compartición) |
| **Data Mart Analítico (CQRS)** | C&C y Despliegue | ADR-006 | RF-07 (Monetización), CRN-01 (Cero impacto en OLTP) |
| **Despliegue Multi-AZ y ALB** | Vista de Despliegue | ADR-003 | QA-02.A (Tolerancia a fallos y failover transparente) |
