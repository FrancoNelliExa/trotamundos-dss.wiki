# 06. Especificaciones de API (Spec-driven Development)

En rigurosa alineación con el enfoque **Spec-driven Development** exigido en el pliego del proyecto (`CON-03`) y las recomendaciones de Newman (*Building Microservices*, Cap. 5), la arquitectura define contratos de interfaz formales y exhaustivos antes de iniciar la implementación del prototipo. Todos los contratos emplean fechas **ISO 8601 en UTC (`Z`)**, zonas horarias **IANA**, monedas **ISO 4217** y negociación de idioma **BCP-47** vía cabecera `Accept-Language` ([ADR-011](04‐ADRs#adr-011-internacionalización-i18n-husos-horarios-y-localización-contextual), [Modelo ER](05‐Vistas‐Arquitectonicas#5-modelo-de-datos-entidad-relación-persistencia-y-dominio)). 

Estos contratos desacoplan el desarrollo del frontend (Web/Mobile) del backend, habilitan la creación de mocks de integración temprana, garantizan la seguridad mediante autenticación basada en tokens JWT y protegen las mutaciones mediante claves de idempotencia.

---

## 1. Módulo de Gestión de Itinerarios y Ciclo de Vida del Viaje

### 1.1. Crear o Agrupar un Viaje (Trip Lifecycle - RF-05)
* **Endpoint:** `POST /api/v1/viajes`
* **Cabeceras:** `Authorization: Bearer <JWT>`, `Idempotency-Key: <UUID>`
* **Descripción:** Crea una nueva entidad de viaje para agrupar reservas relacionadas por fechas y destino.

**Request Body (JSON):**
```json
{
  "usuarioId": "usr_9812a3",
  "nombreViaje": "Gira Europea 2026",
  "destinoPrincipal": "Madrid, España",
  "fechaInicio": "2026-11-10",
  "fechaFin": "2026-11-25"
}
```

**Response (201 Created):**
```json
{
  "viajeId": "vj_5501",
  "nombreViaje": "Gira Europea 2026",
  "estado": "ACTIVO",
  "creadoEn": "2026-10-28T18:00:00Z"
}
```

---

### 1.2. Crear Reserva Manual (RF-04)
* **Endpoint:** `POST /api/v1/reservas`
* **Cabeceras:** `Authorization: Bearer <JWT>`, `Idempotency-Key: <UUID>`, `Accept-Language: es-AR` (BCP-47)
* **Descripción:** Permite al viajero registrar manualmente una reserva de vuelo, hotel, auto, tren o autobús con fechas UTC, zonas horarias IANA y moneda ISO 4217.

**Request Body (JSON):**
```json
{
  "viajeId": "vj_5501",
  "tipoReserva": "VUELO",
  "proveedor": "Iberia",
  "codigoConfirmacion": "IB-7412A",
  "fechaInicioUtc": "2026-11-10T08:30:00Z",
  "fechaFinUtc": "2026-11-10T20:15:00Z",
  "zonaHorariaOrigen": "America/Argentina/Buenos_Aires",
  "zonaHorariaDestino": "Europe/Madrid",
  "monto": 945.50,
  "monedaIso": "USD",
  "detalles": {
    "origen": "EZE",
    "destino": "MAD",
    "numeroVuelo": "IB6844",
    "asiento": "14A",
    "terminal": "T4"
  }
}
```

**Response (201 Created):**
```json
{
  "reservaId": "res_8819",
  "viajeId": "vj_5501",
  "estado": "CONFIRMADA",
  "agregadaManualmente": true,
  "mensaje": "Reserva asociada exitosamente al viaje vj_5501."
}
```

---

### 1.3. Consultar Itinerario Consolidado del Usuario (QA-01.A — Latencia $< 800\text{ ms}$ y QA-07.A — i18n/GPS)
* **Endpoint:** `GET /api/v1/itinerarios/{usuarioId}`
* **Cabeceras:** `Authorization: Bearer <JWT>`, `Accept: application/json`, `Accept-Language: es-AR` (BCP-47), `X-User-Coordinates: -34.8222,-58.5358` *(opcional, usado por Mobile-BFF para priorizar la reserva próxima por GPS)*
* **Descripción:** Retorna todos los viajes activos y sus reservas asociadas localizadas en idioma, zona horaria IANA y moneda preferida, resuelto desde la caché distribuida Redis ($\approx 10\text{ ms}$).

**Response (200 OK):**
```json
{
  "usuarioId": "usr_9812a3",
  "timestamp": "2026-10-28T18:05:00Z",
  "idioma": "es-AR",
  "monedaPreferida": "USD",
  "origenDatos": "CACHE_HIT",
  "viajesActivos": [
    {
      "viajeId": "vj_5501",
      "nombreViaje": "Gira Europea 2026",
      "destinoPrincipal": "Madrid, España",
      "fechaInicio": "2026-11-10",
      "fechaFin": "2026-11-25",
      "estado": "ACTIVO",
      "totalReservas": 1,
      "reservas": [
        {
          "reservaId": "res_8819",
          "tipoReserva": "VUELO",
          "proveedor": "Iberia",
          "codigoConfirmacion": "IB-7412A",
          "estado": "CONFIRMADA",
          "fechaInicioUtc": "2026-11-10T08:30:00Z",
          "fechaFinUtc": "2026-11-10T20:15:00Z",
          "zonaHorariaOrigen": "America/Argentina/Buenos_Aires",
          "zonaHorariaDestino": "Europe/Madrid",
          "monto": 945.50,
          "monedaIso": "USD",
          "detalles": {
            "origen": "EZE",
            "destino": "MAD",
            "numeroVuelo": "IB6844"
          }
        }
      ]
    }
  ]
}
```

---

### 1.4. Archivar o Completar un Viaje (RF-05)
* **Endpoint:** `PUT /api/v1/viajes/{viajeId}/archivar`
* **Cabeceras:** `Authorization: Bearer <JWT>`
* **Descripción:** Archiva el viaje una vez completado, retirándolo de la vista principal del usuario.

**Response (200 OK):**
```json
{
  "viajeId": "vj_5501",
  "estado": "ARCHIVADO",
  "archivadoEn": "2026-10-28T18:10:00Z",
  "mensaje": "El viaje fue archivado y removido del panel principal."
}
```

---

## 2. Módulo de Seguridad y Compartición de Itinerarios (RF-06 & QA-05.A)

### 2.1. Generar Enlace Temporal Firmado para Compartir
* **Endpoint:** `POST /api/v1/viajes/{viajeId}/compartir`
* **Cabeceras:** `Authorization: Bearer <JWT>`
* **Descripción:** Genera una URL efímera firmada con HMAC-SHA256 con fecha de expiración para compartir el itinerario de forma segura con terceros autorizados o redes sociales.

**Request Body (JSON):**
```json
{
  "horasValidez": 72,
  "permisos": "SOLO_LECTURA",
  "ocultarPrecios": true
}
```

**Response (201 Created):**
```json
{
  "viajeId": "vj_5501",
  "enlaceUrl": "https://trotamundos.com/compartido/tk_sec_78a192bfd90e?exp=1793400000&sig=4f1a2...",
  "expiraEn": "2026-10-31T18:00:00Z",
  "token": "tk_sec_78a192bfd90e"
}
```

### 2.2. Visualizar Itinerario Compartido (Acceso Público Autorizado)
* **Endpoint:** `GET /api/v1/compartido/{token}`
* **Descripción:** Permite a una persona externa autorizada consultar el itinerario compartido. Valida que el enlace no esté vencido ni haya sido revocado por el dueño.

**Response (200 OK):**
```json
{
  "nombreViajero": "Nicola",
  "nombreViaje": "Gira Europea 2026",
  "destino": "Madrid, España",
  "vigenciaValida": true,
  "reservas": [
    {
      "tipo": "VUELO",
      "proveedor": "Iberia",
      "salida": "2026-11-10T08:30:00Z",
      "llegada": "2026-11-10T20:15:00Z"
    }
  ]
}
```

---

## 3. Módulo de Filtros y Configuración de Correo (RF-01 & RF-02)

### 3.1. Configurar Whitelist de Remitentes Seguros
* **Endpoint:** `POST /api/v1/usuarios/{usuarioId}/filtros-correo`
* **Cabeceras:** `Authorization: Bearer <JWT>`
* **Descripción:** Establece la lista de remitentes y dominios confiables para procesar confirmaciones de viaje.

**Request Body (JSON):**
```json
{
  "remitentesPermitidos": [
    "reservas@iberia.com",
    "confirmations@booking.com",
    "receipts@airbnb.com"
  ],
  "ignorarPromocionales": true
}
```

**Response (200 OK):**
```json
{
  "usuarioId": "usr_9812a3",
  "totalRemitentesActivos": 3,
  "actualizadoEn": "2026-10-28T18:15:00Z"
}
```

---

## 4. Módulo Avanzado: Asistente Virtual (Chatbot - Opción B)

### 4.1. Interacción con el Chatbot (Nivel 1 y Clasificación de Intenciones)
* **Endpoint:** `POST /api/v1/chatbot/consulta`
* **Cabeceras:** `Authorization: Bearer <JWT>`
* **Descripción:** Recibe consultas del viajero, clasifica la intención mediante motor de reglas y resuelve consultas simples de forma autónoma.

**Request Body (JSON):**
```json
{
  "usuarioId": "usr_9812a3",
  "reservaId": "res_8819",
  "mensajeUsuario": "¿Puedo agregar equipaje de mano a mi vuelo de Iberia?"
}
```

**Response (200 OK — Resolución Nivel 1 Automática):**
```json
{
  "consultaId": "cst_10492",
  "respuestaBot": "Tu tarifa incluye un equipaje de mano de hasta 10 kg y una mochila personal. Si deseas despachar bodega adicional, puedes hacerlo con un 20% de descuento desde el portal de Iberia.",
  "requiereDerivacion": false,
  "agenciaDestino": null
}
```

**Response (200 OK — Derivación por Complejidad Alta):**
```json
{
  "consultaId": "cst_10493",
  "respuestaBot": "Tu solicitud de cancelación con reembolso total requiere autorización especial. Transferimos tu caso a tu agencia de viajes preferida.",
  "requiereDerivacion": true,
  "agenciaDestino": "Agencia Viajes Tandil",
  "ticketDerivacion": "TCK-44102",
  "tiempoEstimadoRespuesta": "15 minutos"
}
```

---

### 4.2. Webhook de Derivación a la Agencia Preferida (Integración Externa)
* **Endpoint:** `POST /api/v1/agencia/derivacion`
* **Cabeceras:** `Authorization: Bearer <SERVICE_TOKEN>`, `Idempotency-Key: <UUID>`
* **Descripción:** Endpoint simulado / webhook consumido por el sistema de soporte externo de la agencia, transfiriendo el ticket y el contexto completo del viajero.

**Request Body (JSON):**
```json
{
  "ticketDerivacion": "TCK-44102",
  "idempotencyKey": "8c42bb12-9238-4e11-a89c-5ef8081234aa",
  "usuario": {
    "usuarioId": "usr_9812a3",
    "nombre": "Nicola Satragni",
    "email": "nicola@example.com",
    "telefono": "+54 9 2494 123456"
  },
  "reservaAfectada": {
    "reservaId": "res_8819",
    "proveedor": "Iberia",
    "codigoConfirmacion": "IB-7412A",
    "tipo": "VUELO"
  },
  "motivoDerivacion": "Cancelación por fuerza mayor con solicitud de reembolso",
  "historialConversacion": [
    {"emisor": "USUARIO", "texto": "Mi vuelo fue reprogramado y coincide con otro evento."},
    {"emisor": "BOT", "texto": "¿Deseas solicitar reembolso o cambio de fecha?"},
    {"emisor": "USUARIO", "texto": "Quiero cancelación con reembolso total a mi tarjeta."}
  ]
}
```

**Response (200 OK):**
```json
{
  "ticketDerivacion": "TCK-44102",
  "estado": "RECIBIDO",
  "agenteAsignado": "Operador_Agencia_04",
  "mensaje": "Ticket registrado en la mesa de ayuda externa con prioridad Alta."
}
```

---

## 5. Módulo de Analítica de Datos y Monetización (RF-07 & CRN-01)

### 5.1. Consulta Analítica de Tendencias y Destinos Populares
* **Endpoint:** `GET /api/v1/analitica/tendencias`
* **Cabeceras:** `Authorization: Bearer <DATA_TEAM_TOKEN>`
* **Descripción:** Consulta agregada OLAP que corre sobre el Data Mart analítico desacoplado, sin impactar el rendimiento de la base transaccional de usuarios.

**Query Parameters:**
* `desde`: `2026-01-01`
* `hasta`: `2026-10-28`
* `metrica`: `CANCELACIONES,DESTINOS_TOP`

**Response (200 OK):**
```json
{
  "rango": "2026-01-01 / 2026-10-28",
  "totalViajesAnalizados": 1420500,
  "destinosMasFrecuentes": [
    {"ciudad": "Madrid", "totalReservas": 340200, "tasaCancelacion": "4.2%"},
    {"ciudad": "Miami", "totalReservas": 289100, "tasaCancelacion": "7.8%"},
    {"ciudad": "Roma", "totalReservas": 195400, "tasaCancelacion": "3.1%"}
  ],
  "patronesClimaticos": {
    "alertaEventosExtremos": 12,
    "picoCancelacionesSemanal": "Jueves-Viernes"
  }
}
```

---

## 6. Estándar de Errores y Códigos HTTP de Respuesta

Todas las respuestas de error respetan el estándar RFC 7807 (*Problem Details for HTTP APIs*):

```json
{
  "tipo": "https://trotamundos.com/errores/validation-error",
  "codigo": "VALIDATION_ERROR",
  "titulo": "Los parámetros enviados no superaron las reglas de validación.",
  "status": 400,
  "detalle": "El campo 'fechaInicio' debe ser una fecha ISO 8601 válida y anterior a 'fechaFin'.",
  "instancia": "/api/v1/reservas",
  "requestId": "req_88192a_99b"
}
```

### Tabla de Códigos de Estado HTTP
| Código HTTP | Significado | Escenario de Aplicación |
| :---: | :--- | :--- |
| **200 OK** | Éxito | Consultas `GET` exitosas, respuestas del Chatbot o derivaciones aceptadas. |
| **201 Created** | Creado | Creación exitosa de Viajes, Reservas manuales o Enlaces Compartidos. |
| **400 Bad Request** | Solicitud Inválida | Payload JSON malformado o campos obligatorios ausentes. |
| **401 Unauthorized** | No Autenticado | Token JWT ausente, expirado o con firma criptográfica inválida. |
| **403 Forbidden** | Acceso Denegado | Usuario intentando acceder al itinerario o reserva de otro usuario (autorización RBAC). |
| **404 Not Found** | No Encontrado | Reserva, viaje o enlace temporal inexistente. |
| **409 Conflict** | Conflicto / Idempotencia | Reutilización de una `Idempotency-Key` previa enviando datos diferentes. |
| **429 Too Many Requests** | Límite de Tasa Excedido | Exceso del rate-limiting configurado en el API Gateway para prevenir abusos. |
| **503 Service Unavailable** | Servicio No Disponible | Dependencia externa (agencia o aerolínea) caída y Circuit Breaker abierto (*fail-fast*). |

---

## 7. Extracto de Contrato OpenAPI 3.0 (YAML)

A continuación se presenta un extracto canónico de la especificación contractual OpenAPI 3.0 que gobierna el prototipo bajo **Spec-driven Development**:

```yaml
openapi: 3.0.3
info:
  title: Trotamundos API Gateway Contracts
  version: 1.0.0
  description: Contratos de interfaz formales para la plataforma de gestión de viajes Trotamundos.
paths:
  /api/v1/itinerarios/{usuarioId}:
    get:
      summary: Obtener itinerario consolidado de un usuario
      security:
        - BearerAuth: []
      parameters:
        - name: usuarioId
          in: path
          required: true
          schema:
            type: string
        - name: Accept-Language
          in: header
          required: false
          description: Idioma preferido en formato BCP-47 (ej. es-AR, en-US)
          schema:
            type: string
            default: en-US
        - name: X-User-Coordinates
          in: header
          required: false
          description: Coordenadas GPS opcionales lat,lon para priorización contextual en Mobile-BFF
          schema:
            type: string
      responses:
        '200':
          description: Itinerario recuperado exitosamente
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ItinerarioConsolidado'
        '401':
          $ref: '#/components/responses/UnauthorizedError'
        '403':
          $ref: '#/components/responses/ForbiddenError'

  /api/v1/chatbot/consulta:
    post:
      summary: Realizar consulta interactiva al Asistente Virtual
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ConsultaChatbotRequest'
      responses:
        '200':
          description: Respuesta del chatbot generada o ticket de derivación emitido
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ConsultaChatbotResponse'

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
  schemas:
    ItinerarioConsolidado:
      type: object
      required:
        - usuarioId
        - idioma
        - monedaPreferida
        - viajesActivos
      properties:
        usuarioId:
          type: string
        idioma:
          type: string
          example: es-AR
        monedaPreferida:
          type: string
          description: Código de moneda ISO 4217
          example: USD
        origenDatos:
          type: string
          enum: [CACHE_HIT, CACHE_MISS]
        viajesActivos:
          type: array
          items:
            type: object
            properties:
              viajeId:
                type: string
              reservas:
                type: array
                items:
                  type: object
                  properties:
                    fechaInicioUtc:
                      type: string
                      format: date-time
                    fechaFinUtc:
                      type: string
                      format: date-time
                    zonaHorariaOrigen:
                      type: string
                      description: Identificador IANA TZ
                    zonaHorariaDestino:
                      type: string
                      description: Identificador IANA TZ
                    monto:
                      type: number
                    monedaIso:
                      type: string
                      description: Código ISO 4217
    ConsultaChatbotRequest:
      type: object
      required:
        - usuarioId
        - mensajeUsuario
      properties:
        usuarioId:
          type: string
        reservaId:
          type: string
        mensajeUsuario:
          type: string
          maxLength: 2000
    ConsultaChatbotResponse:
      type: object
      required:
        - consultaId
        - respuestaBot
        - requiereDerivacion
      properties:
        consultaId:
          type: string
        respuestaBot:
          type: string
        requiereDerivacion:
          type: boolean
        agenciaDestino:
          type: string
          nullable: true
        ticketDerivacion:
          type: string
          nullable: true
```
