# 03. Iteraciones del proceso ADD

## Iteración 1: Estructura general

### Objetivo

Definir una estructura que soporte escalabilidad, baja latencia y procesamiento asíncrono de correo.

### Drivers

- RF-01: procesamiento de correo.
- QA-01: rendimiento y latencia.
- QA-03: escalabilidad.

### Elementos arquitectónicos considerados

- API Gateway.
- Servicios de itinerarios y chatbot.
- Servicio asíncrono de correo.
- Cola de mensajes.

### Decisión

Se selecciona una arquitectura orientada a eventos con servicios desacoplados. Las operaciones pesadas se ejecutan fuera del flujo principal de la interfaz.

### Resultado

Se creó el ADR-001 y se estableció la estructura general de componentes y conectores.

### Verificación

- La interfaz no espera por el procesamiento completo del correo.
- Los servicios pueden escalarse por separado.
- Los eventos pueden ser consumidos nuevamente ante fallas.

---

## Iteración 2: Asistente virtual

### Objetivo

Diseñar el chatbot como primer nivel de soporte y definir su derivación a la agencia preferida.

### Drivers

- RF-07: módulo avanzado de chatbot.
- QA-01: tiempo de respuesta aceptable.
- QA-04: integración con una agencia externa.

### Elementos arquitectónicos considerados

- Servicio chatbot independiente.
- API REST de consultas.
- API o mock de derivación de la agencia.
- Registro de sesión y contexto mínimo.

### Decisión

El chatbot se implementa como un servicio independiente. Las consultas simples se responden internamente; los casos complejos se derivan mediante un ticket.

### Resultado

Se creó el ADR-002.

### Verificación

- Una consulta simple recibe una respuesta sin derivación.
- Una consulta compleja genera un ticket y una respuesta de derivación.
- Solo se transmite el contexto necesario.

---

## Iteración 3: Rendimiento y disponibilidad

### Objetivo

Reducir la latencia de lecturas y mantener disponibilidad ante instancias o servicios fallidos.

### Drivers

- QA-01: respuesta menor a 800 ms.
- QA-02: máximo cinco minutos mensuales de inactividad.
- QA-03: soporte de picos de carga.

### Elementos arquitectónicos considerados

- Caché Redis para lecturas frecuentes.
- Réplicas de servicios.
- Balanceador de carga.
- Autoescalado básico.

### Decisión

Se usa caché Redis para itinerarios frecuentes y múltiples instancias detrás de un balanceador. La base de datos principal mantiene la información autoritativa.

### Resultado

Se creó el ADR-003.

### Verificación

- Las lecturas frecuentes utilizan caché.
- Los cambios invalidan los datos almacenados.
- La caída de una instancia no impide atender consultas.

---

## Iteración 4: Seguridad e interoperabilidad

### Objetivo

Definir acceso seguro al correo, compartir itinerarios con restricciones y preparar integraciones externas.

### Drivers

- QA-04: interoperabilidad.
- QA-05: seguridad y privacidad.
- QA-07: preparación regional.

### Elementos arquitectónicos considerados

- OAuth2 para proveedores externos.
- JWT para identificar al usuario autenticado.
- Scopes mínimos.
- Enlaces temporales firmados.
- Adaptadores para proveedores de viaje.

### Decisión

Se utiliza OAuth2 para integraciones externas, JWT para sesiones internas y enlaces firmados con vencimiento.

### Resultado

Se creó el ADR-004.

### Verificación

- El usuario no puede acceder a reservas ajenas.
- Los enlaces vencidos o revocados son rechazados.
- Los proveedores externos se integran mediante adaptadores.

## Trazabilidad básica

| Driver | Iteración | ADR | Vista o API relacionada |
|---|---|---|---|
| QA-01 | 1 y 3 | ADR-001 y ADR-003 | Componentes, despliegue y API |
| QA-02 | 3 | ADR-003 | Despliegue |
| QA-03 | 1 y 3 | ADR-001 y ADR-003 | Componentes y despliegue |
| QA-04 | 2 y 4 | ADR-002 y ADR-004 | API y componentes externos |
| QA-05 | 4 | ADR-004 | Seguridad, datos y API |
| RF-01 | 1 y 4 | ADR-001 y ADR-004 | Secuencia de correo |
| RF-07 | 2 | ADR-002 | Secuencia del chatbot |