# 02. Drivers Arquitectónicos y Árbol de Utilidad

Los **Drivers Arquitectónicos** (o *Architecturally Significant Requirements - ASRs*) son aquellos requerimientos que moldean profundamente las decisiones estructurales del sistema. Su ausencia o alteración obligaría a un rediseño de fondo de la arquitectura.

---

## 1. Requerimientos Funcionales (RF)

| ID | Requerimiento Funcional | Descripción y Alcance |
| :--- | :--- | :--- |
| **RF-01** | **Procesamiento de Correo** | Sondeo (*polling*) y escaneo periódico de casillas de correo electrónico autorizadas para extraer datos de reservas y agregarlas automáticamente al itinerario. |
| **RF-02** | **Filtros y Whitelists** | Configuración de listas blancas de remitentes seguros y filtros de exclusión para procesar únicamente correos legítimos de viaje. |
| **RF-03** | **Integración con Terceros** | Sincronización continua de reservas, actualizaciones y cancelaciones mediante consumo de APIs estándar de aerolíneas, hoteles, autos y trenes. |
| **RF-04** | **Gestión Manual de Reservas** | Interfaz web y móvil que permite al viajero crear, visualizar, editar y cancelar manualmente sus reservas y detalles de transporte/alojamiento. |
| **RF-05** | **Ciclo de Vida y Agrupación** | Agrupamiento automático de reservas en una entidad "Viaje" según fechas y destinos, con archivado o eliminación automática de la vista principal al concluir el viaje. |
| **RF-06** | **Compartición Segura de Itinerarios** | Capacidad de compartir itinerarios en redes sociales y con contactos mediante enlaces temporales firmados con permisos específicos de visualización. |
| **RF-07** | **Analítica de Datos y Monetización** | Recopilación masiva de datos analíticos (tendencias, destinos, cancelaciones) para la monetización por parte del equipo de datos, soportando consultas analíticas pesadas. |
| **RF-08** | **Módulo Avanzado: Chatbot (Opción B)** | Asistente virtual interactivo integrado que actúa como soporte de Nivel 1 para resolver dudas frecuentes y derivar casos complejos a la agencia de viajes preferida. |

---

## 2. Restricciones (CON) y Preocupaciones (CRN)

* **CON-01:** Paridad funcional entre aplicación Web responsive y aplicación Móvil nativa/híbrida (aprovechando GPS).
* **CON-02:** Integración con cuentas de correo mediante OAuth 2.0 (cero almacenamiento de contraseñas de terceros).
* **CON-03:** Enfoque *Spec-driven Development* para todos los contratos de API internos y externos.
* **CON-04:** Despliegue en infraestructura de Nube pública con redundancia Multi-Región.
* **CRN-01:** Desacoplamiento estricto del tráfico transaccional (OLTP) frente a las consultas analíticas pesadas (OLAP).
* **CRN-02:** Arquitectura modular desacoplada con trazabilidad total mediante ADRs (MADR) y vistas SEI.

---

## 3. Escenarios Canónicos de Atributos de Calidad (Estándar SEI de 6 Partes)

Siguiendo el estándar del *Software Engineering Institute* (Bass, Clements, Kazman) y los lineamientos de la cátedra, cada escenario se especifica en sus seis dimensiones operacionales objetivas y verificables:

---

### QA-01 — Rendimiento y Latencia (Performance)

#### Escenario 1.A: Tiempo de Respuesta en Interfaz Web
* **Formato Estructurado:**
  | Dimensión | Especificación |
  | :--- | :--- |
  | **Fuente del estímulo** | Viajero autenticado desde navegador web de escritorio. |
  | **Estímulo** | Solicitud HTTP `GET /api/v1/itinerarios/{usuarioId}` para consultar su panel de viajes. |
  | **Artefacto** | Web BFF (Backend for Frontend), API Gateway y Servicio de Itinerarios. |
  | **Entorno** | Operación normal y períodos de alta concurrencia (picos de 2 millones de usuarios semanales). |
  | **Respuesta** | El sistema resuelve la solicitud consultando la memoria distribuida de caché (Redis) y retorna el JSON consolidado. |
  | **Medida de respuesta** | **Tiempo de respuesta inferior a 800 ms** en el percentil 95 ($P_{95}$). |

* **Formato Narrativo:**
  > *"Un viajero web autenticado solicita la visualización de su itinerario en condiciones de carga pico; el sistema resuelve la consulta sirviéndola desde la caché Redis a través del Web BFF, respondiendo en menos de 800 ms en el 95% de los casos."*

#### Escenario 1.B: Primer Despliegue de Contenido en App Móvil
* **Formato Estructurado:**
  | Dimensión | Especificación |
  | :--- | :--- |
  | **Fuente del estímulo** | Viajero abriendo la aplicación en un dispositivo móvil con conectividad 4G. |
  | **Estímulo** | Apertura de la aplicación móvil y solicitud inicial de pantalla de inicio. |
  | **Artefacto** | Mobile BFF, CDN distribuido y capa de presentación móvil. |
  | **Entorno** | Inicio en frío (*cold start*) de la aplicación móvil. |
  | **Respuesta** | El Mobile BFF entrega un payload optimizado y reducido, y la aplicación renderiza los elementos visuales primarios. |
  | **Medida de respuesta** | **First Contentful Paint (FCP) menor a 1.4 segundos** en el percentil 95 ($P_{95}$). |

* **Formato Narrativo:**
  > *"Un viajero abre la aplicación móvil Trotamundos en un dispositivo 4G; el sistema entrega un payload optimizado desde el Mobile BFF, logrando el First Contentful Paint en menos de 1.4 segundos en el 95% de los casos."*

#### Escenario 1.C: Latencia de Propagación de Actualizaciones Externas
* **Formato Estructurado:**
  | Dimensión | Especificación |
  | :--- | :--- |
  | **Fuente del estímulo** | Sistema externo (API de aerolínea o servidor de correo de usuario). |
  | **Estímulo** | Generación de una confirmación de reserva o aviso de cancelación/reprogramación de vuelo. |
  | **Artefacto** | Email Scanner Worker, Broker de Eventos y Servicio de Itinerarios. |
  | **Entorno** | Operación continua de escaneo y sondeo asíncrono. |
  | **Respuesta** | El sistema detecta el cambio, parsea la información, actualiza el itinerario en la base de datos y publica la notificación. |
  | **Medida de respuesta** | La actualización queda reflejada y visible en el panel del usuario en **menos de 5 minutos** ($P_{95}$, con $99\%$ de los eventos procesados sin pérdida) desde su emisión por la fuente externa. |

* **Formato Narrativo:**
  > *"Una aerolínea emite un cambio de vuelo o arriba un correo de confirmación; el servicio de escaneo y la cola de eventos procesan el cambio y lo dejan disponible en el itinerario del usuario en menos de 5 minutos ($P_{95}$)."*

---

### QA-02 — Disponibilidad (Availability)

#### Escenario 2.A: Tolerancia ante Caídas de Nodos, Zona o Región
* **Formato Estructurado:**
  | Dimensión | Especificación |
  | :--- | :--- |
  | **Fuente del estímulo** | Falla imprevista de infraestructura (caída de un contenedor, zona de disponibilidad o región de nube). |
  | **Estímulo** | Pérdida súbita de conectividad con una instancia activa, una AZ o la región primaria. |
  | **Artefacto** | DNS Global (Route 53), Application Load Balancer (ALB), Clúster de Contenedores y Clúster de Base de Datos Multi-AZ / Multi-Región. |
  | **Entorno** | Operación continua 24/7 en régimen global de producción. |
  | **Respuesta** | Detección automática mediante sondeos de salud (*health checks*), aislamiento del componente defectuoso (*fault isolation*) y conmutación automática (*failover*) hacia réplicas saludables en otra AZ o región secundaria. |
  | **Medida de respuesta** | **Inactividad no planificada inferior a 5 minutos por mes** (disponibilidad global $\ge \mathbf{99.988\%}$), con RTO $\le 30\text{ s}$ en failover de cómputo/AZ, $\le 60\text{ s}$ en BD Multi-AZ y $\le 120\text{ s}$ en conmutación regional (RPO $\le 5\text{ s}$). |

* **Formato Narrativo:**
  > *"Una falla imprevista de infraestructura genera la pérdida súbita de conectividad de un nodo, zona de disponibilidad o región sobre el balanceador global, cómputo y base de datos en operación 24/7. El sistema detecta el fallo, aísla el recurso y conmuta automáticamente hacia réplicas saludables, acumulando menos de 5 minutos mensuales de inactividad no planificada ($\ge 99.988\%$) con RTO $\le 30\text{ s}$ local y $\le 120\text{ s}$ regional."*

---

### QA-03 — Escalabilidad (Scalability)

#### Escenario 3.A: Absorción de Picos Masivos por Disrupciones Globales
* **Formato Estructurado:**
  | Dimensión | Especificación |
  | :--- | :--- |
  | **Fuente del estímulo** | Viajeros concurrentes (clientes web y móviles) y notificaciones masivas provenientes de proveedores de transporte. |
  | **Estímulo** | Incremento abrupto del tráfico transaccional y consultas de estado de 500% sobre la carga base en un lapso de 10 minutos. |
  | **Artefacto** | Clúster de Microservicios, Cola de Mensajería y Capa de Caché. |
  | **Entorno** | Régimen de alta concurrencia (2 millones de WAU sobre 15 millones de cuentas) durante picos semanales (domingo-lunes / jueves-viernes) o disrupciones climáticas masivas (tormentas, huelgas aéreas). |
  | **Respuesta** | Autoescalado horizontal elástico de instancias de servicios sin estado, amortiguación de eventos pesados en colas de mensajería y absorción de lecturas en Redis. |
  | **Medida de respuesta** | Cero pérdida de eventos de reserva, tasa de errores $5xx < 0.05\%$, provisión de nuevas instancias en $\le 60\text{ s}$ y latencia web mantenida bajo $1.2\text{ segundos}$ en $P_{95}$ durante todo el pico extremo (+500%). |

* **Formato Narrativo:**
  > *"Viajeros concurrentes y alertas de aerolíneas generan un incremento abrupto del 500% en 10 minutos sobre el clúster de microservicios, la cola de mensajería y la caché durante una tormenta masiva (sobre una base de 2M WAU); el sistema escala horizontalmente en $\le 60\text{ s}$ y encola tareas asíncronas, logrando 0% de pérdida de eventos, errores $5xx < 0.05\%$ y latencia web $P_{95} < 1.2\text{ s}$."*

---

### QA-04 — Interoperabilidad e Integrabilidad (Interoperability & Integrability)

#### Escenario 4.A: Integrabilidad de Nuevos Proveedores de Viaje y Transporte (Build-Time)
* **Formato Estructurado:**
  | Dimensión | Especificación |
  | :--- | :--- |
  | **Fuente del estímulo** | Desarrollador / Equipo de Integraciones. |
  | **Estímulo** | Requerimiento de conectar un nuevo intercambio de aerolíneas, cadena hotelera o red ferroviaria con APIs propietarias. |
  | **Artefacto** | Capa de Adaptadores Externos (*Anti-Corruption Layer - ACL*) del Servicio de Itinerarios. |
  | **Entorno** | Tiempo de integración, desarrollo y pruebas de integración. |
  | **Respuesta** | Se implementa un nuevo adaptador que traduce los contratos del proveedor a los modelos canónicos internos de Trotamundos sin modificar el dominio central de reservas. |
  | **Medida de respuesta** | Tiempo total de desarrollo, prueba y puesta en producción del nuevo adaptador **menor a 3 días-persona**, con **0 modificaciones** en el núcleo de dominio ni regresiones en servicios existentes. |

* **Formato Narrativo:**
  > *"El equipo de ingeniería integra un nuevo proveedor de trenes de alta velocidad en tiempo de desarrollo sobre la capa ACL del Servicio de Itinerarios; la integración se completa y prueba en menos de 3 días-persona con 0 modificaciones al dominio central."*

#### Escenario 4.B: Interoperabilidad en Tiempo de Ejecución con Proveedores, Correo y Redes Sociales (Runtime)
* **Formato Estructurado:**
  | Dimensión | Especificación |
  | :--- | :--- |
  | **Fuente del estímulo** | Sistemas externos de terceros (intercambios de aerolíneas/hoteles/autos, servidores de correo Gmail/Microsoft 365/IMAP y plataformas de redes sociales). |
  | **Estímulo** | Envío o recepción de mensajes de reserva, confirmaciones de correo o solicitudes de vista previa compartida en formatos estándar (JSON/REST, RFC 5322/MIME, OpenGraph) o coexistencia con una nueva versión de API de socio. |
  | **Artefacto** | Adaptadores ACL de Proveedores, Email Scanner Worker y Shared Link Handler. |
  | **Entorno** | Operación normal en producción multi-proveedor a través de Internet pública (TLS 1.3). |
  | **Respuesta** | El sistema valida esquemas, traduce los mensajes externos al modelo canónico interno (UTC + IANA + ISO 4217), tolera campos desconocidos y mantiene compatibilidad retroactiva de contratos. |
  | **Medida de respuesta** | **$100\%$ de los mensajes conformes a contrato parseados y convertidos sin pérdida ni truncamiento** de campos obligatorios, y compatibilidad simultánea de versiones $N$ y $N-1$ de APIs durante al menos **6 meses**. |

* **Formato Narrativo:**
  > *"Sistemas externos de aerolíneas, proveedores de correo y redes sociales intercambian mensajes estándar con los adaptadores ACL, el Email Scanner Worker y el Shared Link Handler en producción; el sistema normaliza los datos al modelo canónico logrando 100% de conversión válida sin truncamiento y compatibilidad entre versiones $N$ y $N-1$ por 6 meses."*

---

### QA-05 — Seguridad y Privacidad (Security & Privacy)

#### Escenario 5.A: Control de Acceso y Compartición Segura de Itinerarios
* **Formato Estructurado:**
  | Dimensión | Especificación |
  | :--- | :--- |
  | **Fuente del estímulo** | Usuario no autorizado o atacante externo. |
  | **Estímulo** | Intento de acceder al itinerario privado de un viajero o intentar reutilizar un enlace compartido expirado, revocado o manipulado. |
  | **Artefacto** | API Gateway, Servicio de Autenticación/Autorización y Enlaces Firmados (HMAC). |
  | **Entorno** | Operación habitual expuesta a Internet vía HTTPS/TLS 1.3. |
  | **Respuesta** | Verificación estricta de claims en token JWT; rechazo de enlaces expirados, revocados o con firma HMAC inválida; acceso denegado con código HTTP 403/401; registro del incidente en logs de auditoría inmutables sin exponer datos personales (PII). |
  | **Medida de respuesta** | **$100\%$ de los accesos ilegítimos bloqueados**; **0 accesos indebidos a datos privados de terceros**; registro de auditoría generado en $\le 50\text{ ms}$. |

* **Formato Narrativo:**
  > *"Un usuario no autorizado intenta visualizar un itinerario ajeno utilizando un enlace temporal caducado sobre el API Gateway y el Servicio de Autenticación en operación habitual vía TLS 1.3. El sistema valida la firma HMAC, comprueba la expiración, rechaza la solicitud retornando HTTP 403 Forbidden y audita el intento en $\le 50\text{ ms}$, logrando 100% de bloqueo y 0 accesos indebidos."*

#### Escenario 5.B: Delegación Segura de Correo sin Almacenamiento de Contraseñas
* **Formato Estructurado:**
  | Dimensión | Especificación |
  | :--- | :--- |
  | **Fuente del estímulo** | Viajero autenticado que vincula su casilla de correo personal (Gmail / Microsoft 365). |
  | **Estímulo** | Solicitud de autorización para habilitar el escaneo automático de reservas en su bandeja de entrada. |
  | **Artefacto** | Servicio de Autenticación (Auth Service), Email Scanner Worker y KMS / Almacén de Tokens. |
  | **Entorno** | Operación normal en producción bajo HTTPS/TLS 1.3. |
  | **Respuesta** | El sistema ejecuta un flujo de delegación OAuth 2.0 con *scopes* de solo lectura, cifra el *refresh token* en reposo con AES-256 (KMS) y nunca solicita ni persiste la contraseña del proveedor de correo. |
  | **Medida de respuesta** | **0 contraseñas externas almacenadas**, 100% de tokens OAuth cifrados en reposo (AES-256) y revocación efectiva del acceso en **menos de 60 segundos** desde la solicitud del usuario. |

* **Formato Narrativo:**
  > *"Un viajero autenticado solicita vincular su casilla de correo sobre el Auth Service y el Email Scanner Worker en operación normal bajo TLS 1.3. El sistema delega la autorización vía OAuth 2.0 de solo lectura y cifra los tokens con AES-256, logrando 0 contraseñas almacenadas y revocación efectiva en menos de 60 segundos."*

---

### QA-06 — Evolucionabilidad y Mantenibilidad (Evolvability)

#### Escenario 6.A: Incorporación de Nuevas Modalidades de Transporte
* **Formato Estructurado:**
  | Dimensión | Especificación |
  | :--- | :--- |
  | **Fuente del estímulo** | Equipo de Desarrollo y Arquitectura. |
  | **Estímulo** | Necesidad del negocio de soportar reservas de ferries marítimos o servicios de transporte compartido. |
  | **Artefacto** | Modelo de dominio de reservas (arquitectura hexagonal / puertos y adaptadores). |
  | **Entorno** | Mantenimiento evolutivo del código fuente. |
  | **Respuesta** | Extensión de la jerarquía polimórfica de reservas implementando la interfaz común de transporte y contratos OpenAPI. |
  | **Medida de respuesta** | Incorporación completada en **menos de 4 días-persona**, sin modificaciones a la estructura de la base de datos de viajes existentes y con una cobertura de pruebas unitarias $> 85\%$. |

* **Formato Narrativo:**
  > *"Se requiere agregar soporte para transporte en ferry; el equipo implementa el nuevo subtipo en la capa de dominio en menos de 4 días-persona sin tocar la lógica de agregación de viajes ni quebrar los contratos de API vigentes."*

---

### QA-07 — Usabilidad e Internacionalización (Usability & i18n)

#### Escenario 7.A: Experiencia Internacional, Localización y Contexto Geográfico (Multi-Región / i18n)
* **Formato Estructurado:**
  | Dimensión | Especificación |
  | :--- | :--- |
  | **Fuente del estímulo** | Viajero internacional situado en un país de destino con idioma, huso horario y moneda distintos a los de su origen. |
  | **Estímulo** | Apertura de la aplicación web o móvil (con permiso GPS activo) en tránsito internacional. |
  | **Artefacto** | CloudFront CDN, Mobile/Web BFF y Servicio de Itinerarios (módulo i18n/localización). |
  | **Entorno** | Viajero en tránsito en el extranjero con conectividad 4G/roaming operando sobre despliegue multi-región. |
  | **Respuesta** | El sistema enruta al nodo regional más cercano, resuelve el idioma (`Accept-Language`/perfil), convierte los horarios almacenados en UTC a la zona horaria IANA de origen/destino, formatea importes en moneda ISO 4217 preferida y prioriza por GPS la reserva inmediata. |
  | **Medida de respuesta** | Panel contextual e interfaz localizada presentados en **menos de 1 segundo** ($P_{95}$), con **0 errores de conversión horaria** (incluyendo horario de verano DST) y soporte para agregar un nuevo idioma sin redesplegar servicios core. |

* **Formato Narrativo:**
  > *"Un viajero internacional abre la aplicación móvil con GPS en el extranjero sobre el CDN, Mobile BFF y Servicio de Itinerarios en operación multi-región con roaming 4G. El sistema enruta a la región más cercana y adapta idioma, zona horaria IANA, moneda ISO 4217 y próximo evento de viaje, logrando la presentación localizada en menos de 1 segundo ($P_{95}$) con 0 errores de conversión horaria."*

---

## 4. Árbol de Utilidad (Utility Tree)

El **Árbol de Utilidad** es la herramienta central del método ATAM (*Architecture Tradeoff Analysis Method*) del SEI para traducir los objetivos de alto nivel en escenarios concretos y priorizarlos bidimensionalmente según:
1. **Importancia para el Negocio (Business Value):** **H** (High / Alta), **M** (Medium / Media), **L** (Low / Baja).
2. **Dificultad o Riesgo Técnico (Technical Risk):** **H** (High / Alta), **M** (Medium / Media), **L** (Low / Baja).

Los escenarios calificados con **(H, H)** son formalmente los **Drivers Arquitectónicos Críticos** que conducen las decisiones fundamentales del diseño ADD.

### 4.1. Estructura Jerárquica del Árbol de Utilidad (Mermaid)

```mermaid
graph TD
    Root["🌲 Utilidad General de Trotamundos"] --> QA_Perf["Rendimiento (Performance)"]
    Root --> QA_Avail["Disponibilidad (Availability)"]
    Root --> QA_Scale["Escalabilidad (Scalability)"]
    Root --> QA_Sec["Seguridad y Privacidad (Security)"]
    Root --> QA_Inter["Interoperabilidad (Interoperability)"]
    Root --> QA_Evol["Evolucionabilidad (Evolvability)"]
    Root --> QA_Usab["Usabilidad / i18n (Usability)"]

    QA_Perf --> LatWeb["Latencia Web"]
    QA_Perf --> LatMobile["FCP Móvil"]
    QA_Perf --> LatSync["Latencia Actualizaciones Externas"]
    LatWeb --> ESC_01["QA-01.A: Respuesta Web < 800ms (H, H)"]
    LatMobile --> ESC_02["QA-01.B: FCP Móvil < 1.4s (H, M)"]
    LatSync --> ESC_03["QA-01.C: Sync Externa < 5min (H, M)"]

    QA_Avail --> Failover["Tolerancia a Fallos"]
    Failover --> ESC_04["QA-02.A: Max 5 min/mes caída (99.988%) (H, H)"]

    QA_Scale --> Elasticity["Elasticidad ante Picos"]
    Elasticity --> ESC_05["QA-03.A: Absorber 500% pico por disrupciones (H, H)"]

    QA_Sec --> AuthAccess["Control de Acceso y Enlaces"]
    QA_Sec --> PrivacyData["Privacidad PII / OAuth2"]
    AuthAccess --> ESC_06["QA-05.A: Enlaces compartidos firmados (H, H)"]
    PrivacyData --> ESC_07["QA-05.B: Cero passwords guardadas OAuth2 (H, M)"]

    QA_Inter --> Adapters["Integrabilidad de Proveedores"]
    QA_Inter --> RuntimeInter["Interoperabilidad Estándar (Runtime)"]
    Adapters --> ESC_08["QA-04.A: Nuevo proveedor en < 3 días-persona (M, M)"]
    RuntimeInter --> ESC_08B["QA-04.B: 100% conversión estándar + compat. N/N-1 (H, M)"]

    QA_Evol --> Modularity["Extensibilidad de Transportes"]
    Modularity --> ESC_09["QA-06.A: Nuevo transporte en < 4 días-persona (M, M)"]

    QA_Usab --> GeoContext["Internacionalización (i18n/TZ/Moneda) y GPS"]
    GeoContext --> ESC_10["QA-07.A: Panel localizado i18n/IANA/GPS < 1s (M, M)"]

    classDef critical fill:#ffdddd,stroke:#cc0000,stroke-width:2px;
    class ESC_01,ESC_04,ESC_05,ESC_06 critical;
```

---

### 4.2. Matriz de Priorización Bidimensional

| Atributo de Calidad | Sub-atributo / Refinamiento | ID Escenario | Escenario Resumido | Prioridad (Negocio, Riesgo) | ¿Es Driver Crítico? |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **Rendimiento** | Latencia de lectura Web | **QA-01.A** | Consulta de itinerario web respondida en $< 800\text{ ms}$ ($P_{95}$). | **(H, H)** | ⭐ **SÍ** |
| **Rendimiento** | Latencia de arranque Móvil | **QA-01.B** | First Contentful Paint en app móvil $< 1.4\text{ s}$ ($P_{95}$). | **(H, M)** | No |
| **Rendimiento** | Latencia de ingestión asíncrona | **QA-01.C** | Actualización externa reflejada en $< 5\text{ minutos}$ ($P_{95}$). | **(H, M)** | No |
| **Disponibilidad** | Resiliencia y Failover Multi-AZ / Multi-Región | **QA-02.A** | Máximo $5\text{ min/mes}$ de inactividad no programada ($\ge 99.988\%$). | **(H, H)** | ⭐ **SÍ** |
| **Escalabilidad** | Elasticidad bajo demanda | **QA-03.A** | Absorber picos masivos del $500\%$ por contingencias climáticas ($P_{95} < 1.2\text{ s}$). | **(H, H)** | ⭐ **SÍ** |
| **Seguridad** | Autorización granular y enlaces | **QA-05.A** | Itinerarios compartidos accesibles solo con enlaces firmados válidos ($100\%$ bloqueo). | **(H, H)** | ⭐ **SÍ** |
| **Seguridad** | Privacidad de credenciales | **QA-05.B** | Acceso a correo vía OAuth2 sin persistir passwords externas (revocación $< 60\text{ s}$). | **(H, M)** | No |
| **Interoperabilidad** | Integrabilidad de proveedores (build-time) | **QA-04.A** | Incorporar API de proveedor turístico en $< 3\text{ días-persona}$ sin tocar dominio. | **(M, M)** | No |
| **Interoperabilidad** | Intercambio estándar con terceros (runtime) | **QA-04.B** | $100\%$ de mensajes de proveedores, correo y redes convertidos sin pérdida; compatibilidad $N/N-1$. | **(H, M)** | No |
| **Evolucionabilidad** | Extensibilidad del modelo | **QA-06.A** | Incorporar nuevo medio de transporte (trenes/buses/ferries) en $< 4\text{ días-persona}$. | **(M, M)** | No |
| **Usabilidad / i18n** | Internacionalización (UTC/IANA/ISO 4217) y GPS | **QA-07.A** | Despliegue localizado multi-región (idioma, huso horario, moneda, GPS) en $< 1\text{ s}$ ($P_{95}$) y 0 errores DST. | **(M, M)** | No |

---

## 5. Drivers Críticos Prioritarios para las Iteraciones ADD

Con base en la priorización formal del Árbol de Utilidad y los requerimientos funcionales nucleares, se establecen los siguientes drivers rectores inmutables:

1. **Drivers Críticos de Calidad — Prioridad `(H, H)`:**
   * **QA-01.A:** Latencia de lectura en interfaz web $< 800\text{ ms}$ ($P_{95}$).
   * **QA-02.A:** Disponibilidad $\ge 99.988\%$ (máx. 5 min de inactividad mensual, Multi-AZ y Multi-Región).
   * **QA-03.A:** Escalabilidad y absorción elástica de picos (2M WAU, 15M cuentas, $+500\%$ ante disrupciones).
   * **QA-05.A:** Seguridad en el acceso compartido y aislamiento estricto de datos de usuarios.

2. **Funcionalidad Primaria del Núcleo (1ra Entrega):**
   * **RF-01, RF-02 y RF-03:** Ingesta de correo con whitelists e integración con APIs de terceros.
   * **RF-04 y RF-05:** Gestión manual de reservas, agrupación por viaje y archivado automático.
   * **RF-06 y RF-07:** Compartición segura de itinerarios y analítica desacoplada para monetización.

3. **Drivers Secundarios de Calidad — Prioridad `(H, M)` y `(M, M)`:**
   * **QA-01.B & QA-01.C:** FCP móvil $< 1.4\text{ s}$ ($P_{95}$) e ingestión externa $< 5\text{ min}$ ($P_{95}$).
   * **QA-04.A, QA-04.B & QA-06.A:** Integrabilidad de proveedores, interoperabilidad estándar en producción y extensibilidad a nuevos transportes.
   * **QA-05.B & QA-07.A:** Delegación OAuth 2.0 sin passwords e internacionalización (i18n, UTC/IANA, ISO 4217, GPS).

4. **Módulo Avanzado (Diseño en Iteración 4 — Implementación en 2da Entrega):**
   * **RF-08 (Opción B — Chatbot):** Soporte interactivo Nivel 1 con derivación contextual a la agencia preferida. Se aborda arquitectónicamente una vez resuelto todo el núcleo del sistema.
