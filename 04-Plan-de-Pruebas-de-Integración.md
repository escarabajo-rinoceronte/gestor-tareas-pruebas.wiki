# Plan de Pruebas de Integración: API Backend y Base de Datos PostGIS
**Estándar de Referencia:** ISO/IEC/IEEE 29119-3

## 1. Propósito y Alcance
Este plan define la estrategia para verificar la correcta comunicación e integridad de datos entre la API en FastAPI (Capa de Servicios) y la base de datos PostgreSQL con extensión espacial PostGIS. Se busca garantizar que las transacciones y consultas de datos geográficos se ejecuten sin pérdida de información ni corrupción de coordenadas.

## 2. Elementos de Prueba (SUT de Integración)
*   **Integración API-Base de Datos:** Verificación de las operaciones CRUD de proyectos y persistencia de geometría GeoJSON en tablas espaciales.
*   **Integración de Autenticación:** Comunicación entre el servicio de usuarios del backend y la API externa de OpenStreetMap (OSM OAuth2).

## 3. Estrategia de Pruebas de Integración
Las pruebas de integración se ejecutarán de manera automatizada utilizando el framework `pytest` y contenedores Docker aislados.

### 3.1. Casos de Integración Críticos a Planificar (Hito 3)
*   **INT-PRJ-01:** Persistencia de Proyectos con Geometría Compleja. (Verificar que un GeoJSON enviado por el frontend se almacene correctamente en la tabla PostGIS y mantenga su sistema de referencia espacial EPSG:4326).
*   **INT-TSK-02:** Concurrencia en Bloqueo de Tareas. (Verificar que dos peticiones HTTP simultáneas al endpoint `/tasks/{task_id}/lock` sean gestionadas correctamente por la base de datos evitando condiciones de carrera).