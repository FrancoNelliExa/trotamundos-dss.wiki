# 01. Análisis Inicial y Contexto del Sistema

## Descripción del Sistema
"Trotamundos" es una plataforma de gestión de viajes en línea (Web y App Móvil) orientada a ofrecer un único punto de verdad para todas las reservas de un usuario (hoteles, autos, vuelos, trenes, autobuses)[cite: 2]. El objetivo es eliminar la frustración de buscar en múltiples aplicaciones o casillas de correo[cite: 2].

## Escala y Volumetría
* **Cuentas totales:** 15 millones de cuentas registradas en la plataforma[cite: 2].
* **Usuarios activos:** 2 millones de usuarios activos semanales[cite: 2].
* **Picos de carga:** Picos de tráfico entre domingo-lunes y jueves-viernes, así como incrementos masivos ante disrupciones climáticas o cancelaciones globales[cite: 2].

## Límites del Sistema (*Boundary*) y Diagrama de Contexto
El sistema **Trotamundos** opera interactuando con los siguientes **actores** externos:

1. **Viajero (Cliente Web y Móvil):** Usuario que accede a su panel de itinerarios, realiza cargas manuales y consulta al **Chatbot**[cite: 2].
2. **Servidores de Correo:** Proveedores (Gmail, Outlook) sondeados mediante **polling** para escanear correos de confirmación[cite: 2].
3. **APIs de Proveedores de Viaje:** Integraciones externas con aerolíneas, rentadoras de autos, hoteles y trenes mediante **APIs** estándar para sincronizar reservas[cite: 2, 3].
4. **Agencia de Viajes Preferida:** Plataforma externa a la cual el **Chatbot** transfiere la atención cuando la gestión requiere intervención humana o compleja[cite: 2].
5. **Redes Sociales:** Integración externa para habilitar la opción de compartir itinerarios con contactos designados[cite: 3].

### Diagrama de Contexto (Mermaid)
```mermaid
graph TD
    User[Viajero: Web / App Móvil] -->|Consulta itinerario y Chatbot| Trotamundos[Sistema Trotamundos]
    Trotamundos -->|Polling / Escaneo de correos| Mail[Servidores de Correo External]
    Trotamundos -->|Consumo de APIs estándar| TravelAPIs[APIs de Aerolíneas, Hoteles, Autos]
    Trotamundos -->|Derivación de problemas complejos| Agency[Agencia de Viajes Preferida]
    Trotamundos -->|Compartir itinerarios| Social[Redes Sociales]