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