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