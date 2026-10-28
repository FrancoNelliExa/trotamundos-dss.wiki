# 06. Especificaciones de API (Spec-driven Development)

En alineación con la metodología **Spec-driven Development**, este documento consolida los contratos de datos en formato JSON para el prototipo. Estos esquemas permiten desacoplar el desarrollo del backend y frontend, facilitando la integración del equipo.

---

## 1. Módulo de Gestión de Itinerarios y Reservas

### 1.1. Crear Reserva Manual
* **Endpoint:** `POST /api/v1/reservas`
* **Descripción:** Registrar manualmente una reserva de vuelo, hotel o transporte en el sistema.

**Request Body (JSON):**
```json
{
  "usuarioId": "usr_12345",
  "tipoReserva": "HOTEL",
  "proveedor": "Hotel Plaza",
  "codigoConfirmacion": "HP-99812",
  "fechaInicio": "2026-11-01T15:00:00Z",
  "fechaFin": "2026-11-05T11:00:00Z",
  "detalles": {
    "ciudad": "Buenos Aires",
    "habitacion": "Doble Standard",
    "direccion": "Av. Corrientes 1234"
  }
}
```

**Response (201 Created):**
```json
{
  "reservaId": "res_9901",
  "estado": "CONFIRMADA",
  "mensaje": "Reserva agregada exitosamente al itinerario."
}
```

### 1.2. Obtener Itinerario Consolidado
* **Endpoint:** `GET /api/v1/itinerarios/{usuarioId}`
* **Descripción:** Consulta la lista de viajes y reservas agrupadas del usuario.

**Response (200 OK):**
```json
{
  "usuarioId": "usr_12345",
  "viajes": [
    {
      "viajeId": "vj_789",
      "nombreViaje": "Vacaciones Buenos Aires",
      "fechaInicio": "2026-11-01",
      "fechaFin": "2026-11-05",
      "reservas": [
        {
          "reservaId": "res_9901",
          "tipo": "HOTEL",
          "proveedor": "Hotel Plaza",
          "estado": "CONFIRMADA"
        }
      ]
    }
  ]
}
```

---

## 2. Módulo Avanzado: Asistente Virtual (Chatbot)

### 2.1. Interacción con el Chatbot
* **Endpoint:** `POST /api/v1/chatbot/consulta`
* **Descripción:** Recibe las preguntas del viajero para resolver dudas de Nivel 1 o escalar situaciones complejas.

**Request Body (JSON):**
```json
{
  "usuarioId": "usr_12345",
  "reservaId": "res_9901",
  "mensajeUsuario": "¿Puedo cambiar la fecha de mi check-in?"
}
```

**Response (200 OK - Atención Nivel 1 Automática):**
```json
{
  "consultaId": "cst_4401",
  "respuestaBot": "Puedes modificar la fecha de check-in hasta 24 horas antes sin costo desde la sección de Gestión Manual.",
  "requiereDerivacion": false,
  "agenciaDestino": null
}
```

**Response (200 OK - Derivación por Caso Complejo):**
```json
{
  "consultaId": "cst_4402",
  "respuestaBot": "Tu solicitud de reembolso parcial requiere atención personalizada. Redirigiendo sesión a tu agencia...",
  "requiereDerivacion": true,
  "agenciaDestino": "Agencia Central de Viajes",
  "ticketDerivacion": "TCK-88201"
}
```

### 2.2. Webhook / Mock de Integración con Agencia
* **Endpoint:** `POST /api/v1/agencia/derivacion`
* **Descripción:** Endpoint simulado que recibe la transferencia del contexto del usuario para ser atendido por la agencia externa.

**Request Body (JSON):**
```json
{
  "ticketDerivacion": "TCK-88201",
  "usuarioId": "usr_12345",
  "reservaId": "res_9901",
  "historialBot": [
    "Usuario: Quiero cancelar con reembolso",
    "Bot: Derivando caso a la agencia"
  ]
}
```

**Response (200 OK):**
```json
{
  "estado": "RECIBIDO",
  "mensaje": "Caso asignado exitosamente a un agente de la agencia externa."
}
```