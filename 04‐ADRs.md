# 04. Architecture Decision Records (ADRs)

## ADR-001: Selección del Estilo Arquitectónico Principal

* **Estatus:** Aprobado
* **Fecha:** 2026-10-27
* **Drivers:** QA-01 (Escalabilidad 15M usuarios), QA-02 (Latencia < 800ms)
* **Contexto:** El sistema "Trotamundos" debe procesar datos de 15 millones de usuarios con picos impredecibles por clima o cancelaciones, y escanear correos sin congelar la app web/móvil del usuario.

### Decisiones Consideradas
1. Monolito Tradicional
2. Arquitectura Orientada a Eventos y Microservicios

### Decisión Elegida
Se elige la **Opción 2 (Arquitectura Orientada a Eventos y Microservicios)**.

* **Consecuencias Positivas:**
  * Permite escalar solo los componentes con mayor carga (como el escáner de correos durante picos).
  * Mantiene la latencia web en <800ms al desacoplar tareas pesadas en segundo plano.
  * Facilita la división de tareas en el equipo de desarrollo (*Spec-driven Development*).
* **Consecuencias Negativas / Riesgos:**
  * Mayor complejidad en el despliegue e infraestructura inicial.

---

## ADR-002: Arquitectura del Asistente Virtual y Estrategia de Derivación

* **Estatus:** Aprobado
* **Fecha:** 2026-10-27
* **Drivers:** QA-03 (Disponibilidad 99.99%), QA-04 (Interoperabilidad externa)
* **Contexto:** El sistema requiere un Asistente Virtual (Chatbot) que actúe como primer nivel de soporte interactivo y derive a la agencia preferida los casos complejos.

### Decisiones Consideradas
1. Bot monolítico embebido en la aplicación principal.
2. Microservicio conversacional independiente con derivación mediante transferencia de contexto.

### Decisión Elegida
Se elige la **Opción 2 (Microservicio independiente)**.

* **Consecuencias Positivas:**
  * No satura la base de datos ni los servidores principales durante picos de consultas por cancelaciones.
  * Permite simular (*mockear*) la API de la agencia preferida para el prototipo mediante contratos JSON prefijados (*Spec-driven Development*).
* **Consecuencias Negativas / Riesgos:**
  * Requiere gestionar la autenticación y el pase de contexto de forma segura hacia la agencia externa.

---

## ADR-003: Estrategia de Caching y Redundancia para Alta Disponibilidad

* **Estatus:** Aprobado
* **Fecha:** 2026-10-28
* **Drivers:** QA-01 (Latencia < 800ms), QA-03 (Disponibilidad 99.99%)
* **Contexto:** El sistema requiere mantener latencias de respuesta por debajo de los 800ms en web y una disponibilidad del 99.99% ante picos imprevistos de tráfico.

### Decisiones Consideradas
1. Consultas directas a la base de datos relacional sin capa intermedia.
2. Capa de caching distribuido en memoria (Redis) y réplicas desacopladas.

### Decisión Elegida
Se elige la **Opción 2 (Caché en memoria con Redis)**.

* **Consecuencias Positivas:**
  * Reduce drásticamente la latencia de lectura de itinerarios a pocos milisegundos.
  * Protege la base de datos principal durante picos drásticos de tráfico por cancelaciones o clima.
* **Consecuencias Negativas / Riesgos:**
  * Requiere gestionar políticas de invalidación de caché para evitar servir datos desactualizados.

---

## ADR-004: Protocolo de Seguridad y Control de Acceso Granular

* **Estatus:** Aprobado
* **Fecha:** 2026-10-28
* **Drivers:** QA-05 (Seguridad y Privacidad de Datos)
* **Contexto:** La aplicación procesa correos personales y permite compartir itinerarios de viaje únicamente con contactos autorizados de forma segura.

### Decisiones Consideradas
1. Almacenamiento de credenciales de correo en base de datos local y autenticación simple.
2. Integración mediante protocolo OAuth2 y firma de tokens JWT para permisos de visualización.

### Decisión Elegida
Se elige la **Opción 2 (OAuth2 y JWT)**.

* **Consecuencias Positivas:**
  * Cumple estrictamente con los estándares de privacidad al no almacenar contraseñas en plano.
  * Permite revocar o limitar los enlaces de itinerarios compartidos mediante fechas de expiración en los tokens.
* **Consecuencias Negativas / Riesgos:**
  * Mayor complejidad en la gestión y refresco de tokens de acceso.