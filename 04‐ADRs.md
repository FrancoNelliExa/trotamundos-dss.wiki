# 04. Architecture Decision Records

## ADR-001: Arquitectura orientada a eventos y microservicios

- Estado: Aprobado
- Fecha: 2026-10-27
- Responsables: Grupo Trotamundos
- Drivers: QA-01, QA-03, RF-01

### Contexto

El sistema debe manejar 15 millones de cuentas, cargas variables y procesamiento de correo sin bloquear las consultas habituales.

### Opciones consideradas

1. Monolito.
   - Ventaja: menor complejidad inicial.
   - Desventaja: acopla servicios con cargas muy distintas.
2. Arquitectura orientada a eventos con microservicios.
   - Ventaja: permite escalar componentes por separado.
   - Desventaja: agrega complejidad de despliegue y comunicación.

### Decisión

Se adopta una arquitectura orientada a eventos con servicios desacoplados para correo, itinerarios y chatbot.

### Consecuencias

- Positivas:
  - Permite escalar el procesamiento de correo sin afectar el resto.
  - Evita bloquear la interfaz con operaciones largas.
- Negativas:
  - Requiere colas, monitoreo y manejo de eventos duplicados.
- Neutrales:
  - Los componentes deben mantener contratos y identificadores de correlación.

### Verificación

- Escanear correo sin afectar una consulta de itinerario.
- Consumir y procesar nuevamente un evento fallido.
- Registrar latencia de consultas y profundidad de la cola.

### Riesgos

- Consistencia eventual entre reservas y vistas.
- Complejidad operativa.
- Mitigación: claves de idempotencia, monitoreo y reconciliación periódica.

---

## ADR-002: Microservicio de chatbot y derivación

- Estado: Aprobado
- Fecha: 2026-10-27
- Responsables: Grupo Trotamundos
- Drivers: RF-07, QA-01, QA-04

### Contexto

El chatbot debe resolver consultas de nivel uno y derivar casos complejos a la agencia preferida sin afectar al servicio principal de itinerarios.

### Opciones consideradas

1. Bot integrado a la aplicación.
   - Ventaja: menor cantidad de servicios.
   - Desventaja: acopla la lógica conversacional al resto del sistema.
2. Servicio chatbot independiente.
   - Ventaja: permite escalar, evolucionar y aislar la atención.
   - Desventaja: requiere autenticación y transferencia de contexto.

### Decisión

Se implementa el chatbot como servicio independiente. Los casos simples se responden localmente y los complejos generan una derivación.

### Consecuencias

- Positivas:
  - Evita acoplar la atención conversacional al núcleo.
  - Permite simular o reemplazar la API de la agencia.
- Negativas:
  - Agrega comunicaciones y manejo de sesiones.
- Neutrales:
  - El contexto compartido debe estar definido contractualmente.

### Verificación

- Consulta simple sin derivación.
- Consulta compleja con ticket de derivación.
- Timeout o falta de respuesta de la agencia.
- Acceso únicamente a datos necesarios para el caso.

### Riesgos

- Transferencia de datos personales.
- Derivaciones duplicadas ante reintentos.
- Mitigación: mínimo privilegio, cifrado en tránsito y clave de idempotencia.

---

## ADR-003: Caché Redis y redundancia

- Estado: Aprobado
- Fecha: 2026-10-28
- Responsables: Grupo Trotamundos
- Drivers: QA-01, QA-02, QA-03

### Contexto

Las consultas frecuentes deben mantenerse por debajo de 800 ms durante carga normal y picos. Una instancia fallida no debe dejar el sistema fuera de servicio.

### Opciones consideradas

1. Consultas directas a la base de datos.
   - Ventaja: menor complejidad y datos siempre actualizados.
   - Desventaja: mayor carga sobre la base.
2. Caché Redis y servicios replicados.
   - Ventaja: mejora la latencia y absorbe carga.
   - Desventaja: requiere invalidación y tolerancia a fallas.

### Decisión

Se usa Redis para consultas frecuentes y múltiples instancias detrás de un balanceador. La base principal continúa siendo la fuente autoritativa.

### Consecuencias

- Positivas:
  - Mejora la velocidad de lecturas frecuentes.
  - Permite continuar con una réplica disponible.
- Negativas:
  - Puede entregar datos desactualizados temporalmente.
  - Introduce otra dependencia operativa.
- Neutrales:
  - Ante fallos de caché se lee desde la fuente principal.

### Verificación

- Medir respuesta web menor a 800 ms en carga normal.
- Invalidar caché al modificar una reserva.
- Simular la caída de Redis sin impedir las consultas.
- Simular la caída de una instancia.

### Riesgos

- Caché obsoleta por una invalidación fallida.
- Redis no disponible.
- Mitigación: TTL corto, eventos de invalidación y fallback a la base.

---

## ADR-004: OAuth2, JWT y enlaces temporales

- Estado: Aprobado
- Fecha: 2026-10-28
- Responsables: Grupo Trotamundos
- Drivers: QA-04, QA-05, RF-01

### Contexto

La aplicación accede a correo personal y permite compartir itinerarios. No debe almacenar contraseñas externas ni conceder acceso permanente no controlado.

### Opciones consideradas

1. Credenciales propias y autenticación simple.
   - Ventaja: implementación sencilla.
   - Desventaja: guarda secretos y eleva el riesgo ante una filtración.
2. OAuth2 para proveedores externos, JWT para sesiones y enlaces firmados temporales.
   - Ventaja: acceso granular y revocable.
   - Desventaja: requiere renovar tokens y gestionar permisos.

### Decisión

Se utiliza OAuth2 para proveedores de correo, JWT para sesiones y enlaces firmados con vencimiento para compartir itinerarios.

### Consecuencias

- Positivas:
  - No se almacenan contraseñas de proveedores externos.
  - El acceso compartido puede vencerse o revocarse.
- Negativas:
  - Mayor complejidad al renovar tokens.
- Neutrales:
  - El acceso debe validar usuario autenticado, permisos y vencimiento.

### Verificación

- Acceso denegado ante reserva ajena.
- Enlace vencido rechazado.
- Renovación de autorización OAuth.
- Verificación de que secretos no se muestran en logs.

### Riesgos

- Vencimiento o pérdida de tokens.
- Obtención de scopes excesivos.
- Mitigación: solicitar permisos mínimos, renovar antes del vencimiento y almacenar tokens cifrados.