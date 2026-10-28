# 06. Especificaciones de API (Spec-driven Development)

## 1. API de Gestión de Reservas

### POST /api/v1/reservas
Permite la carga manual de una nueva reserva de viaje.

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
    "habitacion": "Doble Standar"
  }
}