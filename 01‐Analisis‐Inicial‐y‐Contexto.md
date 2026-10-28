# 01. Análisis Inicial y Contexto del Sistema

## 1. Descripción del Sistema

**"Trotamundos"** es una solución integral y moderna de gestión de itinerarios de viaje orientada a consumidores finales y viajeros corporativos (disponible vía Web responsive y Aplicación Móvil nativa/híbrida). Su premisa fundamental es constituirse como el **único punto de verdad** (*single source of truth*) para todos los arreglos de viaje del usuario (vuelos, hoteles, automóviles de alquiler, trenes y autobuses), unificando reservas dispersas y mitigando la fricción de operar múltiples aplicaciones y monitorear constantes correos electrónicos de confirmación.

---

## 2. Escala, Volumetría y Régimen de Operación

* **Cuentas totales registradas:** 15.000.000 de usuarios.
* **Usuarios activos semanales (WAU):** 2.000.000 de viajeros concurrentes en la plataforma.
* **Patrones temporales de tráfico:** Picos de uso pronunciados y predecibles en los períodos de fin de semana e inicio de semana (**domingo a lunes**) y vísperas de fin de semana (**jueves a viernes**).
* **Tráfico de contingencia:** Multiplicación repentina del tráfico en órdenes de magnitud ante eventos de disrupción masiva (tormentas severas, erupciones volcánicas, huelgas de transporte aéreo o cancelaciones en cadena).
* **Alcance geográfico:** Servicio distribuido globalmente, requiriendo soporte multirregión, internacionalización (idiomas, formatos horarios) y adaptación a monedas locales.

---

## 3. Objetivos de Negocio (Business Goals)

Siguiendo el marco conceptual de Keeling (*Design It!*, Cap. 4) y Bass et al. (*Software Architecture in Practice*, Cap. 2), la arquitectura debe responder directamente a los siguientes objetivos estratégicos de la organización:

1. **BG-01 (Retención y Fidelización):** Brindar una experiencia fluida, inmediata e intuitiva que reduzca a cero el estrés logístico del viajero antes, durante y después de su viaje.
2. **BG-02 (Monetización de Datos):** Capturar y procesar métricas y tendencias de movilidad, destinos populares y patrones de cancelación para su explotación analítica y comercial por parte del equipo interno de datos de la empresa.
3. **BG-03 (Eficiencia Operativa en Soporte):** Resolver de manera automatizada más del 70% de las consultas frecuentes y reprogramaciones menores mediante un asistente conversacional (Chatbot), escalando únicamente a agencias de viaje humanas los incidentes de alta complejidad.
4. **BG-04 (Interoperabilidad Global y Extensibilidad):** Permitir la rápida incorporación de nuevos proveedores turísticos y modalidades de transporte emergentes (trenes de alta velocidad, autobuses interurbanos) con un costo mínimo de desarrollo.

---

## 4. Límites del Sistema (*Boundary*) y Actores Externos

El límite arquitectónico de **Trotamundos** separa los servicios internos gestionados por la plataforma de los siguientes actores y sistemas externos:

1. **Viajero (Usuario Web y Móvil):** Interactúa mediante la interfaz web y la aplicación móvil para consultar su panel de itinerarios agrupados, ingresar reservas manuales, recibir alertas de vuelos y chatear con el Asistente Virtual.
2. **Servidores de Correo Electrónico (Google Workspace, Microsoft 365, IMAP/POP3):** Proveedores externos sobre los cuales el sistema realiza sondeos autorizados periódicos (*polling*) para extraer y parsear correos de confirmación de reservas.
3. **APIs de Proveedores de Transporte y Hospedaje (GDS / Amadeus / Sabre / Aerolíneas / Cadenas Hoteleras / Rentadoras):** Plataformas externas consultadas mediante APIs estándar para validar códigos de reserva, sincronizar cambios de itinerario, demoras y cancelaciones.
4. **Agencia de Viajes Preferida del Usuario:** Sistemas externos de atención y boletaje con los cuales Trotamundos se integra mediante webhooks/APIs para derivar casos complejos no resueltos por el Chatbot, transfiriendo el contexto íntegro del problema.
5. **Plataformas de Redes Sociales y Mensajería:** Servicios externos (WhatsApp, Twitter/X, Enlaces Web) utilizados para compartir itinerarios de forma controlada mediante enlaces efímeros firmados.
6. **Equipo de Datos e Inteligencia de Negocio (Data Team):** Consumidores internos y analistas que ejecutan consultas analíticas masivas sobre el lago de datos/almacén analítico para generar modelos de tendencias y monetización sin afectar el rendimiento transaccional de los usuarios.

---

## 5. Diagrama de Contexto del Sistema

A continuación se modela el diagrama de contexto que establece la frontera del sistema (*System Boundary*) y las interacciones con todos los actores involucrados:

```mermaid
flowchart TD
    subgraph TrotamundosSystem[" Frontera del Sistema: Trotamundos "]
        Core[Plataforma Trotamundos\nCore de Servicios & APIs]
    end

    UserWebMobile["👤 Viajero\n(Web Browser / Mobile App con GPS)"]
    EmailProviders["📬 Servidores de Correo\n(Gmail, Outlook, IMAP OAuth2)"]
    TravelProviders["✈️ APIs de Proveedores de Viaje\n(Aerolíneas, Hoteles, Autos, Trenes)"]
    TravelAgency["🏢 Agencia de Viajes Preferida\n(Mesa de Ayuda Externa / Ticketing)"]
    SocialNetworks["🌐 Redes Sociales y Contactos\n(Visualización de Itinerarios Compartidos)"]
    DataTeam["📊 Equipo de Datos / BI\n(Consultas Analíticas y Monetización)"]

    UserWebMobile <-->|HTTPS / REST / WebSockets\nConsulta itinerarios, gestión manual, chatbot| Core
    EmailProviders <-->|OAuth2 Polling / Webhook\nLectura y parseo de confirmaciones| Core
    Core <-->|APIs REST estándar / Resilient Adapters\nValidación, estado y cancelaciones| TravelProviders
    Core -->|Webhook HTTPS con Contexto y Ticket\nDerivación de casos complejos| TravelAgency
    Core -->|Enlaces temporales firmados con HMAC\nAcceso controlado por permisos| SocialNetworks
    Core -->|Data Pipeline / Eventos CDC\nAlimentación de Almacén Analítico| DataTeam
    DataTeam -.->|Consultas SQL/OLAP pesadas| Core
```

---

## 6. Restricciones Técnicas y de Negocio (Constraints)

En el proceso ADD 3.0, las restricciones actúan como decisiones no negociables impuestas por el entorno:

* **CON-01 (Multiplataforma y Dispositivos):** El sistema debe ofrecer paridad funcional en clientes Web de escritorio y aplicaciones Móviles nativas/híbridas (aprovechando GPS para geolocalización de reservas).
* **CON-02 (Privacidad y Cero Almacenamiento de Credenciales):** Trotamundos no puede almacenar contraseñas de las cuentas de correo de los usuarios. La integración debe efectuarse estrictamente mediante flujos de delegación de autorización **OAuth 2.0 / OpenID Connect**.
* **CON-03 (Metodología Spec-Driven):** Todas las interfaces externas e internas deben diseñarse previamente mediante especificaciones de contrato formales (OpenAPI 3.0 / JSON Schemas) antes de su implementación en el prototipo.
* **CON-04 (Despliegue Multi-Región en Nube):** La infraestructura debe ejecutarse sobre proveedores de nube pública con redundancia geográfica para garantizar tolerancia ante desastres regionales.

---

## 7. Preocupaciones Arquitectónicas (Architectural Concerns)

* **CRN-01 (Desacoplamiento Operacional vs Analítico):** Garantizar que las consultas analíticas pesadas del equipo de monetización jamás degraden los tiempos de respuesta de la experiencia del viajero.
* **CRN-02 (Trazabilidad y Mantenibilidad del Prototipo):** La arquitectura debe presentar una estructura modular clara (ej. Arquitectura Hexagonal) que permita validar conceptos en el prototipo y evolucionar gradualmente hacia producción.
