# 04. Architecture Decision Records (ADRs)

## ADR-001: Selección del Estilo Arquitectónico Principal

* **Estatus:** Aprobado
* **Fecha:** 2026-10-27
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