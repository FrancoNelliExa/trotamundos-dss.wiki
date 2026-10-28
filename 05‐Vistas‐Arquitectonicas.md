# 05. Vistas Arquitectónicas

Este documento presenta las vistas estructurales y dinámicas del sistema "Trotamundos" necesarias para guiar la implementación y verificar el cumplimiento de los atributos de calidad.

---

## 1. Vista de Componentes y Conectores (C&C)

Representa la estructura en tiempo de ejecución del sistema, mostrando los microservicios, capas de datos y comunicaciones externas.

```mermaid
graph TD
    ClientWeb[App Web] -->|HTTP / REST| Gateway[API Gateway]
    ClientMobile[App Móvil] -->|HTTP / REST| Gateway
    
    Gateway -->|HTTP| AuthSvc[Servicio Autenticación]
    Gateway -->|HTTP| ItinerarySvc[Servicio Itinerarios]
    Gateway -->|HTTP| ChatbotSvc[Servicio Chatbot]
    
    ItinerarySvc --> Cache[(Caché Redis)]
    ItinerarySvc --> DB[(Base de Datos Principal)]
    
    EmailSvc[Servicio Escáner Correo] -->|Eventos| Queue[Cola de Mensajes]
    Queue --> ItinerarySvc
    
    ChatbotSvc -->|Derivación / Webhook| AgencyAPI[API Agencia Preferida]
```

---

## 2. Vista de Módulos (Organización del Código)

Define la estructura de carpetas y organización del código fuente en el repositorio para el prototipo.

```text
src/
├── api/             # Controladores y Endpoints REST (Spec-driven)
├── chatbot/         # Lógica del Asistente Virtual y reglas de derivación
├── itinerarios/     # Gestión de viajes, agrupamiento y reservas
├── email_scanner/   # Integración asíncrona y polling de correos
├── config/          # Autenticación OAuth2, tokens JWT y variables
└── database/        # Conexiones, modelos y capa de persistencia
```

---

## 3. Diagrama de Secuencia: Flujo de Consulta y Derivación del Chatbot

Muestra la interacción dinámica cuando un usuario realiza una consulta compleja al Asistente Virtual y este transfiere el contexto a la agencia de viajes preferida.

```mermaid
sequenceDiagram
    autonumber
    actor Viajero
    participant ChatbotSvc as Servicio Chatbot
    participant AgencyAPI as Agencia Preferida

    Viajero->>ChatbotSvc: POST /api/v1/chatbot/consulta ("Quiero cancelar con reembolso")
    Note over ChatbotSvc: Evalúa intención y reglas de negocio
    ChatbotSvc-->>Viajero: Respuesta: "Caso complejo. Redirigiendo a tu agencia..."
    ChatbotSvc->>AgencyAPI: POST /api/v1/agencia/derivacion (Transferir ticket y contexto)
    AgencyAPI-->>ChatbotSvc: 200 OK (Confirmación de recepción y Ticket ID)
```

---

## 4. Vista de Despliegue

```mermaid
flowchart LR
    Web[Cliente Web] --> Gateway[API Gateway]
    Mobile[Cliente Móvil] --> Gateway

    Gateway --> Auth[Servicio de autenticación]
    Gateway --> Itinerary[Servicio de itinerarios]
    Gateway --> Chatbot[Servicio chatbot]

    Itinerary --> Redis[(Redis)]
    Itinerary --> DB[(Base de datos principal)]

    Mail[Proveedor de correo] --> Scanner[Escáner de correo]
    Scanner --> Queue[(Cola de eventos)]
    Queue --> Itinerary

    Chatbot --> Agency[API de la agencia]
```

Los servicios se ejecutan detrás del gateway y pueden tener más de una instancia. Redis es una optimización de lectura; la base de datos mantiene la fuente principal de datos.

La cola permite desacoplar el escaneo de correo del flujo web. Los mensajes deben incluir identificador de correlación y clave de idempotencia.

---

## 5. Modelo de Datos Básico

```mermaid
erDiagram
    USUARIO ||--o{ VIAJE : posee
    VIAJE ||--o{ RESERVA : agrupa
    USUARIO ||--o{ ENLACE : comparte
    USUARIO ||--o{ SESION_CHAT : inicia
    SESION_CHAT ||--o{ MENSAJE : contiene

    USUARIO {
        string usuario_id PK
        string nombre
        string idioma
    }

    VIAJE {
        string viaje_id PK
        string usuario_id FK
        string nombre
        date fecha_inicio
        date fecha_fin
    }

    RESERVA {
        string reserva_id PK
        string viaje_id FK
        string tipo
        string proveedor
        string estado
    }

    ENLACE {
        string token PK
        string viaje_id FK
        datetime vencimiento
    }

    SESION_CHAT {
        string sesion_id PK
        string usuario_id FK
        string estado
    }
```

---

## 6. Procesamiento de Correo

```mermaid
sequenceDiagram
    actor Usuario
    participant Scanner as Escáner
    participant Mail as Servidor de correo
    participant Queue as Cola
    participant Itinerary as Servicio de itinerarios
    participant Provider as API proveedor

    Usuario->>Scanner: Autoriza acceso
    Scanner->>Mail: Consulta mensajes nuevos
    Mail-->>Scanner: Mensajes encontrados
    Scanner->>Scanner: Valida remitente y extrae datos
    Scanner->>Queue: Publica evento ReservationDetected
    Queue->>Itinerary: Entrega evento
    Itinerary->>Provider: Solicita datos de reserva
    Provider-->>Itinerary: Datos normalizados
    Itinerary->>Itinerary: Crea o actualiza reserva
```

Los mensajes duplicados deben detectarse mediante una clave de idempotencia. Los errores temporales pueden reintentarse; los mensajes que no se puedan procesar deben quedar registrados.

---

## 7. Trazabilidad entre Vistas

| Elemento | Vista principal | Decisión relacionada |
|---|---|---|
| Servicios independientes | Componentes y despliegue | ADR-001 |
| Chatbot y agencia | Componentes y secuencia | ADR-002 |
| Caché y réplicas | Componentes y despliegue | ADR-003 |
| OAuth2, JWT y enlaces | Datos y despliegue | ADR-004 |
| Procesamiento de correo | Secuencia y despliegue | ADR-001 y ADR-004 |