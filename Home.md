# Sistema "Trotamundos" — Diseño de Sistemas de Software (DSS)

Bienvenido a la Wiki de arquitectura del proyecto **Trotamundos**, desarrollado para el Trabajo Práctico Especial de la materia **Diseño de Sistemas de Software** de la **Facultad de Ciencias Exactas - UNICEN**.

---

## 📌 Resumen Ejecutivo del Proyecto

**Trotamundos** es una plataforma en la nube orientada a viajeros frecuentes que centraliza y organiza en un único punto de verdad todas sus reservas de viaje (vuelos, hoteles, autos de alquiler, trenes y autobuses), eliminando la dispersión entre aplicaciones y bandejas de entrada de correo electrónico. 

El sistema soporta una escala de **15 millones de cuentas** y **2 millones de usuarios activos semanales (WAU)**, operando bajo un régimen elástico preparado para absorber picos masivos de tráfico en ventanas temporales clave (domingo-lunes, jueves-viernes) y durante eventos de contingencia global o clima adverso.

---

## 🎯 Objetivo Arquitectónico

Diseñar, documentar y evaluar la arquitectura de software de "Trotamundos" aplicando rigurosamente el método **ADD 3.0 (Attribute-Driven Design)**, capturando formalmente las decisiones de diseño mediante **ADRs en formato MADR**, modelando las **estructuras arquitectónicas (Views and Beyond)** y definiendo contratos mediante **Spec-driven Development**, complementado con un prototipo ejecutable que valida la viabilidad del diseño propuesto.

---

## 🤖 Módulo Avanzado Seleccionado (Implementado en Prototipo Go — 2da Entrega)

* **Opción B — Asistente Virtual (Chatbot):** Se incorpora en la **Iteración 4** y se valida en el prototipo ejecutable en **Go** (`services/chatbot-service`) un agente conversacional autónomo que brinda atención de Nivel 1 para resolver consultas de estado de vuelos/reservas, equipaje y check-in, y deriva de forma contextual y segura los casos complejos a la **Agencia de Viajes Preferida** protegido por **Circuit Breaker (`2.5 s`, 5 fallos)** y **Cola Outbox** idempotente ([ADR-013](04‐ADRs#adr-013-servicio-autónomo-de-chatbot-y-derivación-contextual-con-tickets), [ADR-014](04‐ADRs#adr-014-resiliencia-ante-apis-externas-mediante-circuit-breaker-timeouts-y-cola-outbox)).

---

## 🧭 Estructura y Navegación de la Wiki

La documentación está organizada conforme a las mejores prácticas de la ingeniería de software y la bibliografía de referencia de la cátedra (*Bass, Clements & Kazman; Keeling; Newman*):

1. **[01. Análisis Inicial y Contexto del Sistema](01‐Analisis‐Inicial‐y‐Contexto)**  
   *Alcance, límites del sistema, actores externos, diagrama de contexto y objetivos de negocio.*
2. **[02. Drivers Arquitectónicos y Árbol de Utilidad](02‐Drivers‐Arquitectonicos)**  
   *Requerimientos funcionales (RF), restricciones (CON), preocupaciones (CRN), escenarios canónicos de atributos de calidad del SEI (6 partes) y Árbol de Utilidad con priorización bidimensional.*
3. **[03. Iteraciones del Proceso ADD 3.0](03‐Iteraciones‐ADD)**  
   *Las 4 iteraciones estructuradas en los 7 pasos canónicos de ADD 3.0, con tablas de alternativas, cuentas cuantitativas, Design Kanban acumulado y enlaces a vistas y ADRs.*
4. **[04. Architecture Decision Records (ADRs en formato MADR)](04‐ADRs)**  
   *Decisiones arquitectónicas atómicas en plantilla MADR completa (microservicios, EDA, polling, BFF, base de datos, caché Redis, despliegue multi-región, seguridad, internacionalización, CQRS, chatbot y resiliencia).*
5. **[05. Vistas Arquitectónicas (Views & Beyond)](05‐Vistas‐Arquitectonicas)**  
   *Vista de Componentes y Conectores (C&C), Vista de Módulos (Arquitectura Hexagonal), Diagramas de Secuencia dinámicos, Vista de Despliegue en la Nube (AWS Multi-AZ y Multi-Región), Modelo de Datos ER y claves de notación.*
6. **[06. Especificaciones de API (Spec-driven Development)](06‐Especificaciones‐API)**  
   *Contratos de interfaz REST/JSON, internacionalización (BCP-47 / UTC / IANA / ISO 4217), idempotencia, esquemas de error, manejo de tokens y especificación OpenAPI 3.0.*

---

## 👥 Equipo de Trabajo

* **Nicola Satragni**
* **Franco Nelli**

---

## 📚 Marco Metodológico y Referencias Bibliográficas

* **Bass, Clements, Kazman:** *Software Architecture in Practice (4th Edition)* — Escenarios de 6 partes, tácticas de diseño, vistas arquitectónicas y evaluación ATAM.
* **Cervantes & Kazman:** *Designing Software Architectures: A Practical Approach* — Método ADD versión 3.0.
* **Michael Keeling:** *Design It! From Programmer to Software Architect* — ASRs, diseño guiado por riesgos, toma de decisiones y código arquitectónicamente evidente.
* **Sam Newman:** *Building Microservices (2nd Edition)* — Despliegue independiente, Backend for Frontend (BFF), patrones de resiliencia (Circuit Breaker) y desacoplamiento de datos (CQRS/Sagas).
