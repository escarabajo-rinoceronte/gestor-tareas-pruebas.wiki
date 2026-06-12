# Plan de Pruebas Unitarias

**Proyecto:** HOT OSM Tasking Manager
**Curso:** Pruebas de Software
**Entregable:** Hito 2 - Sprint 2
**Tipo de documento:** Plan de Pruebas Unitarias
**Repositorio de documentación:** GitHub Wiki
**Estándar de referencia:** ISO/IEC/IEEE 29119
**Fecha de entrega:** 10.JUN.2026

---

## Control de versiones

| Versión | Autor(es)         | Descripción                                                  | Fecha       |
| ------- | ----------------- | ------------------------------------------------------------ | ----------- |
| 1.0     | Equipo de Pruebas | Versión inicial del Plan de Pruebas Unitarias para el Hito 2 | 10.JUN.2026 |

---

## Índice

1. [Introducción](#1-introducción)
2. [Objetivo del Plan de Pruebas Unitarias](#2-objetivo-del-plan-de-pruebas-unitarias)
3. [Alcance de las Pruebas Unitarias](#3-alcance-de-las-pruebas-unitarias)
4. [Elementos de Prueba](#4-elementos-de-prueba)
5. [Módulos y Suites Unitarias Cubiertas](#5-módulos-y-suites-unitarias-cubiertas)
6. [Fuera de Alcance](#6-fuera-de-alcance)
7. [Estrategia de Pruebas Unitarias](#7-estrategia-de-pruebas-unitarias)
8. [Entorno de Pruebas](#8-entorno-de-pruebas)
9. [Herramientas y Frameworks](#9-herramientas-y-frameworks)
10. [Datos de Prueba, Mocks y Dependencias Controladas](#10-datos-de-prueba-mocks-y-dependencias-controladas)
11. [Criterios de Entrada y Salida](#11-criterios-de-entrada-y-salida)
12. [Métricas y Cobertura Esperada](#12-métricas-y-cobertura-esperada)
13. [Riesgos y Mitigación](#13-riesgos-y-mitigación)
14. [Trazabilidad con GitHub Issues, Pull Requests, Wiki y Actions](#14-trazabilidad-con-github-issues-pull-requests-wiki-y-actions)
15. [Cronograma del Sprint 2](#15-cronograma-del-sprint-2)
16. [Roles y Responsabilidades](#16-roles-y-responsabilidades)
17. [Entregables del Plan](#17-entregables-del-plan)
18. [Conclusiones del Plan](#18-conclusiones-del-plan)
19. [Referencias](#19-referencias)

---

# 1. Introducción

El presente documento define el Plan de Pruebas Unitarias para el proyecto **HOT OSM Tasking Manager**, seleccionado como producto de software para el trabajo final del curso de Pruebas de Software.

El objetivo principal de este plan es organizar, delimitar y justificar el proceso de pruebas unitarias aplicado al código fuente del proyecto, considerando los módulos críticos del backend, los servicios de negocio, los modelos de dominio, los objetos de transferencia de datos y los servicios relacionados con seguridad, usuarios y comunicación.

Este documento forma parte de los entregables del **Hito 2 - Sprint 2**, donde se solicita la planificación e implementación de pruebas unitarias, el uso de GitHub Actions, GitHub Issues, GitHub Projects y GitHub Wiki, así como la trazabilidad de las actividades realizadas por el equipo.

A diferencia de las pruebas funcionales de caja negra, que se ejecutan manualmente desde la perspectiva del usuario final, las pruebas unitarias se enfocan en validar componentes internos del sistema de manera aislada. Por ello, este plan no busca probar flujos completos de interfaz, sino verificar que funciones, clases, servicios y modelos se comporten correctamente bajo condiciones controladas.

---

# 2. Objetivo del Plan de Pruebas Unitarias

## 2.1 Objetivo general

Definir la estrategia, alcance, entorno, criterios, herramientas y responsabilidades necesarias para ejecutar pruebas unitarias sobre los componentes seleccionados del proyecto **HOT OSM Tasking Manager**, asegurando una cobertura mínima del **85%** en los módulos definidos para el Sprint 2.

## 2.2 Objetivos específicos

* Identificar los módulos y componentes del sistema que serán considerados dentro del alcance unitario.
* Establecer las suites de pruebas unitarias existentes y las pruebas que deben reforzarse o implementarse.
* Definir el entorno técnico necesario para ejecutar las pruebas de forma controlada y repetible.
* Establecer criterios de entrada, criterios de salida y métricas de aceptación.
* Asegurar que las pruebas unitarias no dependan de servicios externos reales, mediante el uso de mocks, fixtures y datos controlados.
* Integrar la ejecución de pruebas unitarias al flujo de trabajo del equipo mediante GitHub Actions.
* Documentar la trazabilidad entre módulos, suites de prueba, issues, pull requests y evidencia de ejecución.
* Diferenciar claramente las pruebas unitarias de las pruebas funcionales manuales y de las pruebas de integración.

---

# 3. Alcance de las Pruebas Unitarias

El alcance de este plan se limita a las pruebas unitarias aplicadas a componentes internos del sistema. Estas pruebas buscan verificar el comportamiento de unidades de código de forma aislada, sin depender directamente de flujos completos de usuario ni de ejecución manual sobre la interfaz.

## 3.1 Alcance incluido

Las pruebas unitarias del Sprint 2 comprenden los siguientes bloques:

| Bloque                              | Descripción                                                                                                                                   |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Seguridad y autenticación           | Validación de generación de tokens, validación de sesiones, enlaces de verificación de correo y comportamiento de servicios de autenticación. |
| Usuarios y OpenStreetMap            | Validación del procesamiento de datos de usuario, transformación de respuestas OSM y manejo de errores ante usuarios inexistentes.            |
| Comunicación y mensajería           | Validación de servicios de mensajería, plantillas, generación de mensajes y componentes asociados al envío o preparación de comunicaciones.   |
| Servicios core de negocio           | Validación de servicios centrales como proyectos, organizaciones, equipos, estadísticas, validadores, búsqueda y recomendaciones.             |
| Modelos de dominio                  | Validación de entidades relacionadas con usuarios, proyectos, tareas, organizaciones, mensajes, banners y otros objetos persistentes.         |
| DTOs                                | Validación de objetos de transferencia de datos usados para serializar, deserializar y validar información del sistema.                       |
| Componentes con datos geoespaciales | Validación de comportamiento asociado a datos PostGIS, geometrías, tareas y proyectos cuando sea posible bajo aislamiento unitario.           |

## 3.2 Tipo de prueba considerada

Este plan considera únicamente:

* Pruebas unitarias automatizadas.
* Pruebas sobre funciones, servicios, modelos y DTOs.
* Pruebas ejecutadas con datos controlados.
* Pruebas con mocks o fixtures para aislar dependencias externas.
* Pruebas integradas al flujo de CI/CD cuando corresponda.

---

# 4. Elementos de Prueba

Los elementos de prueba son los componentes del sistema que serán objeto de análisis y validación unitaria.

## 4.1 Elementos principales del backend

| Elemento                       | Ruta del proyecto                               | Propósito dentro de las pruebas                                                                        |
| ------------------------------ | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Servicios de usuarios          | `backend/services/users/`                       | Validar lógica de autenticación, usuarios y conexión lógica con OSM.                                   |
| Servicios de mensajería        | `backend/services/messaging/`                   | Validar generación de mensajes, plantillas y componentes de comunicación.                              |
| Servicios core                 | `backend/services/`                             | Validar reglas de negocio de proyectos, organizaciones, equipos, estadísticas, validadores y búsqueda. |
| Modelos PostGIS                | `backend/models/postgis/`                       | Validar entidades de dominio, restricciones, relaciones y comportamiento de datos.                     |
| DTOs                           | `backend/models/dtos/`                          | Validar estructuras de intercambio, serialización y reglas de entrada/salida.                          |
| Utilidades y helpers de prueba | `tests/backend/helpers/` y `tests/api/helpers/` | Proveer datos controlados, archivos de prueba y fixtures para ejecución automatizada.                  |

## 4.2 Elementos complementarios

| Elemento                   | Ruta                        | Uso                                                                       |
| -------------------------- | --------------------------- | ------------------------------------------------------------------------- |
| Configuración de cobertura | `.coveragerc`               | Define archivos omitidos, reglas de cobertura y salida HTML de cobertura. |
| Docker Compose             | `docker-compose.yml`        | Permite levantar servicios necesarios para un entorno controlado.         |
| Workflows CI/CD            | `.github/workflows/`        | Ejecutan pruebas y generan reportes en GitHub Actions.                    |
| Documentación de pruebas   | `tests-docs/` o GitHub Wiki | Centraliza el plan, diseño, trazabilidad y evidencias del proceso.        |

---

# 5. Módulos y Suites Unitarias Cubiertas

Las suites unitarias se organizan según el dominio funcional del sistema.

## 5.1 Seguridad, Usuarios y Comunicación

| Dominio        | Suite de prueba                                                    | Componente relacionado                             | Objetivo                                                                       |
| -------------- | ------------------------------------------------------------------ | -------------------------------------------------- | ------------------------------------------------------------------------------ |
| Seguridad      | `tests/backend/unit/services/users/test_authentication_service.py` | `backend/services/users/authentication_service.py` | Validar generación y verificación de tokens, sesiones y enlaces de validación. |
| Usuarios / OSM | `tests/backend/unit/services/users/test_osm_service.py`            | `backend/services/users/osm_service.py`            | Validar transformación de respuestas OSM y manejo de errores.                  |
| Usuarios       | `tests/backend/unit/services/users/test_user_service.py`           | `backend/services/users/user_service.py`           | Validar reglas de gestión y recuperación de información de usuarios.           |
| Comunicación   | `tests/backend/unit/services/messaging/test_messaging_service.py`  | `backend/services/messaging/message_service.py`    | Validar comportamiento de servicios de mensajes.                               |
| Plantillas     | `tests/backend/unit/services/messaging/test_template_service.py`   | `backend/services/messaging/template_service.py`   | Validar procesamiento y renderizado de plantillas.                             |

## 5.2 Servicios Core de Negocio

| Dominio                     | Suite de prueba                                              | Objetivo                                                                             |
| --------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| Proyectos                   | `tests/backend/unit/services/test_project_service.py`        | Validar reglas de creación, búsqueda, consulta y administración de proyectos.        |
| Administración de proyectos | `tests/backend/unit/services/test_project_admin_service.py`  | Validar reglas administrativas asociadas a proyectos.                                |
| Búsqueda de proyectos       | `tests/backend/unit/services/test_project_search_service.py` | Validar filtros, criterios de búsqueda y recuperación de proyectos.                  |
| Organizaciones              | `tests/backend/unit/services/test_organisation_service.py`   | Validar reglas asociadas a organizaciones y entidades vinculadas.                    |
| Equipos                     | `tests/backend/unit/services/test_team_service.py`           | Validar lógica de equipos, miembros y permisos relacionados.                         |
| Estadísticas                | `tests/backend/unit/services/test_stats_service.py`          | Validar cálculo y recuperación de estadísticas.                                      |
| Validadores                 | `tests/backend/unit/services/test_validator_service.py`      | Validar reglas de validación y comportamiento asociado al rol validador.             |
| Recomendaciones             | `tests/backend/unit/services/test_recommendation_service.py` | Validar reglas de recomendación de proyectos o elementos asociados.                  |
| Mapeo                       | `tests/backend/unit/services/test_mapping_service.py`        | Validar lógica relacionada al proceso de mapeo.                                      |
| Grid                        | `tests/backend/unit/services/grid/test_grid_service.py`      | Validar comportamiento de división, grillas y procesamiento espacial cuando aplique. |

## 5.3 Modelos de Dominio y DTOs

| Dominio                  | Suite de prueba                                           | Objetivo                                                                |
| ------------------------ | --------------------------------------------------------- | ----------------------------------------------------------------------- |
| Usuarios                 | `tests/backend/unit/models/postgis/test_user.py`          | Validar modelo de usuario, atributos críticos y reglas de persistencia. |
| Proyectos                | `tests/backend/unit/models/postgis/test_project.py`       | Validar modelo de proyecto y relaciones principales.                    |
| Información de proyectos | `tests/backend/unit/models/postgis/test_project_info.py`  | Validar metadatos y campos descriptivos asociados a proyectos.          |
| Tareas                   | `tests/backend/unit/models/postgis/test_task.py`          | Validar estados, estructura y reglas asociadas a tareas.                |
| Mensajes                 | `tests/backend/unit/models/postgis/test_message.py`       | Validar persistencia y estructura de mensajes.                          |
| Organizaciones           | `tests/backend/unit/models/postgis/test_organisation.py`  | Validar estructura y restricciones de organizaciones.                   |
| Banners                  | `tests/backend/unit/models/postgis/test_banner.py`        | Validar vigencia, visibilidad y estructura de banners.                  |
| Editor personalizado     | `tests/backend/unit/models/postgis/test_custom_editor.py` | Validar configuración de editores personalizados.                       |
| DTO de proyectos         | `tests/backend/unit/models/dtos/test_project_dto.py`      | Validar estructura de datos para proyectos.                             |
| DTO de mapeo             | `tests/backend/unit/models/dtos/test_mapping_dto.py`      | Validar estructura de datos para flujos de mapeo.                       |

---

# 6. Fuera de Alcance

Este plan no cubre los siguientes tipos de prueba:

| Tipo de prueba                    | Motivo de exclusión en este documento                                                                               |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Pruebas funcionales de caja negra | Se documentan en un informe separado de casos funcionales, ejecutados manualmente desde la perspectiva del usuario. |
| Pruebas de integración            | Para el Hito 2 solo se planifican en un documento independiente; su ejecución queda principalmente para el Hito 3.  |
| Pruebas de sistema                | Corresponden a fases posteriores del trabajo.                                                                       |
| Pruebas de aceptación             | Se consideran fuera del alcance del Sprint 2.                                                                       |
| Pruebas de rendimiento            | No forman parte del objetivo del plan unitario.                                                                     |
| Pruebas de seguridad avanzadas    | No se ejecutará pentesting ni análisis ofensivo en este hito.                                                       |
| Pruebas E2E automatizadas         | Se consideran para fases posteriores, no para el plan unitario actual.                                              |
| Validación manual de interfaz     | Pertenece al informe funcional de caja negra, no al plan unitario.                                                  |

---

# 7. Estrategia de Pruebas Unitarias

La estrategia de pruebas unitarias se basa en validar cada componente de manera aislada, controlando sus entradas y verificando sus salidas esperadas.

## 7.1 Principios de la estrategia

Las pruebas unitarias del proyecto seguirán los siguientes principios:

* Cada prueba debe validar una unidad específica de comportamiento.
* Las dependencias externas deben ser simuladas mediante mocks, fixtures o datos controlados.
* Las pruebas no deben depender de servicios externos reales como OpenStreetMap, correo electrónico o APIs públicas.
* Los datos de prueba deben ser reproducibles.
* Las pruebas deben ejecutarse de forma automatizada.
* Las pruebas deben poder ejecutarse localmente y en GitHub Actions.
* Los resultados deben ser trazables mediante reportes y evidencias.
* La cobertura mínima esperada para los módulos seleccionados será de **85%**.

## 7.2 Enfoque de aislamiento

Las pruebas unitarias se ejecutarán aislando la lógica de negocio de sus dependencias externas. Para ello se utilizarán:

* Mocks para servicios externos.
* Fixtures para datos de entrada.
* Archivos de prueba para geometrías, usuarios y proyectos.
* Respuestas controladas para simular APIs externas.
* Bases de datos temporales o transacciones reversibles cuando el componente lo requiera.

Cuando una prueba dependa de una base de datos real, se deberá justificar si sigue siendo un caso unitario con soporte de fixture o si corresponde moverla al plan de integración.

## 7.3 Aislamiento de dependencias en pruebas unitarias

<img src="https://raw.githubusercontent.com/wiki/escarabajo-rinoceronte/gestor-tareas-pruebas/02-diseno-de-pruebas/unitarias/img/estrategia-aislamiento.png" alt="Estrategia de aislamiento de pruebas unitarias" width="900">

*Figura 1. Representación del aislamiento de dependencias externas mediante mocks, fixtures y datos controlados durante la ejecución de pruebas unitarias.*

## 7.4 Niveles de prioridad

| Prioridad | Criterio                                                                                                        |
| --------- | --------------------------------------------------------------------------------------------------------------- |
| Alta      | Componentes relacionados con autenticación, usuarios, permisos, proyectos, tareas y reglas críticas de negocio. |
| Media     | Componentes de mensajería, plantillas, estadísticas, filtros y DTOs.                                            |
| Baja      | Utilidades secundarias, componentes auxiliares o validaciones de bajo impacto.                                  |

## 7.5 Criterio de selección de pruebas

Se priorizarán los módulos que cumplan al menos una de estas condiciones:

* Afectan reglas críticas de negocio.
* Procesan datos sensibles de usuario.
* Interactúan con OpenStreetMap u otro servicio externo.
* Manipulan datos geoespaciales.
* Participan en el ciclo de vida de proyectos o tareas.
* Tienen alta probabilidad de cambio.
* Presentan riesgo de regresión.
* Ya cuentan con pruebas existentes que pueden reforzarse.

---

# 8. Entorno de Pruebas

El entorno de pruebas debe permitir que todos los integrantes ejecuten las pruebas bajo condiciones similares. Esto evita resultados inconsistentes entre máquinas locales y CI/CD.

## 8.1 Entorno local

| Recurso              | Descripción                                                                         |
| -------------------- | ----------------------------------------------------------------------------------- |
| Sistema operativo    | Windows, Linux o entorno compatible con Docker.                                     |
| Contenedores         | Docker y Docker Compose para levantar servicios requeridos.                         |
| Backend              | Python con dependencias del proyecto instaladas en el contenedor o entorno virtual. |
| Base de datos        | PostgreSQL con extensión PostGIS, preferentemente en contenedor.                    |
| Variables de entorno | Archivo `.env` o `tasking-manager.env` estandarizado para el equipo.                |
| Ejecución            | Comandos `pytest` desde entorno local o contenedor backend.                         |

## 8.2 Entorno CI/CD

| Recurso      | Descripción                                                        |
| ------------ | ------------------------------------------------------------------ |
| Plataforma   | GitHub Actions                                                     |
| Disparador   | Pull Request hacia `develop` o ejecución manual cuando corresponda |
| Reportes     | JUnit XML y artifacts generados por workflow                       |
| Contenedores | Docker Compose para servicios necesarios                           |
| Evidencia    | Artifacts descargables desde la ejecución del workflow             |

## 8.3 Separación de ambientes

| Ambiente          | Uso                                                                                                            |
| ----------------- | -------------------------------------------------------------------------------------------------------------- |
| Local / DEV       | Implementación y ejecución inicial de pruebas unitarias por desarrollador o responsable de pruebas.            |
| CI/CD             | Validación automatizada de pruebas unitarias al crear o actualizar Pull Requests.                              |
| QA                | Ambiente de pruebas funcionales manuales de caja negra. No se usa como entorno principal de pruebas unitarias. |
| Staging / Sistema | Reservado para pruebas de sistema, integración completa o aceptación en hitos posteriores.                     |

---

# 9. Herramientas y Frameworks

| Herramienta          | Uso dentro del plan                                              |
| -------------------- | ---------------------------------------------------------------- |
| `pytest`             | Framework principal para ejecución de pruebas unitarias backend. |
| `unittest.mock`      | Simulación de dependencias internas o externas.                  |
| `coverage.py`        | Medición de cobertura de código.                                 |
| `.coveragerc`        | Configuración de cobertura y exclusiones.                        |
| Docker               | Estandarización del entorno de ejecución.                        |
| Docker Compose       | Levantamiento de servicios necesarios para pruebas.              |
| GitHub Actions       | Automatización de pruebas y generación de reportes.              |
| GitHub Issues        | Registro de tareas, defectos y actividades de prueba.            |
| GitHub Projects      | Seguimiento Kanban/Scrum del Sprint 2.                           |
| GitHub Pull Requests | Revisión, validación y trazabilidad de cambios.                  |
| GitHub Wiki          | Repositorio oficial de documentación del proyecto.               |
| JUnit XML            | Formato de reporte automatizado de resultados.                   |

---

# 10. Datos de Prueba, Mocks y Dependencias Controladas

## 10.1 Datos de prueba

Los datos de prueba serán almacenados o referenciados desde las carpetas de helpers y fixtures del proyecto. Estos datos permiten ejecutar pruebas repetibles sin depender de información externa en tiempo real.

Ejemplos de datos controlados:

| Tipo de dato                | Uso                                                            |
| --------------------------- | -------------------------------------------------------------- |
| JSON de proyectos           | Validar creación, consulta o transformación de proyectos.      |
| GeoJSON / MultiPolygon      | Validar comportamiento geoespacial y estructuras de tareas.    |
| Respuestas simuladas de OSM | Validar procesamiento de usuarios externos.                    |
| Usuarios de prueba          | Validar autenticación, perfiles y permisos.                    |
| DTOs de entrada             | Validar serialización, deserialización y reglas de estructura. |

## 10.2 Dependencias simuladas

| Dependencia                     | Estrategia                                                                        |
| ------------------------------- | --------------------------------------------------------------------------------- |
| OpenStreetMap                   | Simular respuestas mediante fixtures o mocks.                                     |
| SMTP / correo                   | Simular envío o generación de contenido sin enviar correos reales.                |
| APIs externas                   | Usar respuestas controladas y no llamadas reales.                                 |
| Base de datos                   | Usar entorno temporal, transacciones reversibles o fixtures cuando sea necesario. |
| Servicios internos relacionados | Mockear cuando no formen parte directa de la unidad bajo prueba.                  |

## 10.3 Reglas de uso de mocks

* Todo servicio externo debe ser simulado.
* No se deben realizar llamadas reales a OpenStreetMap en pruebas unitarias.
* No se deben enviar correos reales.
* No se deben usar credenciales reales.
* Los mocks deben representar escenarios válidos, inválidos y de error.
* Los datos simulados deben documentarse si forman parte de casos críticos.

---

# 11. Criterios de Entrada y Salida

## 11.1 Criterios de entrada

Para iniciar la ejecución formal de pruebas unitarias, deben cumplirse las siguientes condiciones:

| Código | Criterio de entrada                                                                                      |
| ------ | -------------------------------------------------------------------------------------------------------- |
| CE-01  | El repositorio debe estar clonado y actualizado desde la rama de trabajo correspondiente.                |
| CE-02  | El entorno local o contenedor debe poder instalar y ejecutar las dependencias del backend.               |
| CE-03  | Las variables de entorno requeridas deben estar configuradas.                                            |
| CE-04  | Las suites de prueba deben estar ubicadas dentro de las rutas `tests/backend/unit/` o `tests/api/unit/`. |
| CE-05  | Los datos de prueba, fixtures o mocks necesarios deben estar disponibles.                                |
| CE-06  | El componente bajo prueba debe estar identificado y relacionado con su suite correspondiente.            |
| CE-07  | La prueba no debe depender de servicios externos reales.                                                 |
| CE-08  | El Pull Request debe estar asociado a un Issue cuando corresponda.                                       |

## 11.2 Criterios de salida

Las pruebas unitarias se considerarán aceptadas cuando se cumplan las siguientes condiciones:

| Código | Criterio de salida                                                                        |
| ------ | ----------------------------------------------------------------------------------------- |
| CS-01  | Las suites unitarias seleccionadas se ejecutan sin errores inesperados.                   |
| CS-02  | Los casos fallidos se encuentran documentados como defectos, riesgos o tareas pendientes. |
| CS-03  | La cobertura de los módulos seleccionados alcanza como mínimo el **85%**.                 |
| CS-04  | Los reportes de ejecución se generan correctamente.                                       |
| CS-05  | Los resultados son trazables a través de GitHub Actions, Pull Requests o evidencia local. |
| CS-06  | La documentación relacionada se encuentra registrada en GitHub Wiki.                      |
| CS-07  | Las pruebas nuevas o modificadas han sido revisadas mediante Pull Request.                |

---

# 12. Métricas y Cobertura Esperada

## 12.1 Métricas principales

| Métrica             | Descripción                                                    | Criterio esperado                            |
| ------------------- | -------------------------------------------------------------- | -------------------------------------------- |
| Cobertura de código | Porcentaje de líneas o ramas ejecutadas por pruebas unitarias. | Mínimo 85% en módulos seleccionados.         |
| Pruebas ejecutadas  | Cantidad total de pruebas unitarias ejecutadas.                | Debe aumentar o mantenerse según el alcance. |
| Pruebas exitosas    | Casos que finalizan correctamente.                             | 100% de las pruebas críticas deben pasar.    |
| Pruebas fallidas    | Casos que no cumplen el resultado esperado.                    | Deben analizarse y registrarse.              |
| Suites cubiertas    | Número de suites unitarias incluidas en la ejecución.          | Debe cubrir los dominios priorizados.        |
| Defectos detectados | Errores encontrados durante la ejecución.                      | Deben registrarse como Issues.               |
| Evidencia generada  | Reportes XML, capturas o logs de ejecución.                    | Debe estar asociada a PR, Actions o Wiki.    |

## 12.2 Umbral de cobertura

El umbral mínimo de aceptación para este Sprint será:

> **Cobertura mínima requerida: 85%**

Este valor responde al criterio indicado para el Hito 2. Si una suite o módulo no alcanza este porcentaje, se deberá justificar el motivo y registrar una acción correctiva.

## 12.3 Comandos sugeridos de ejecución

Ejecución de pruebas unitarias backend:

```bash
pytest tests/backend/unit
```

Ejecución con reporte JUnit XML:

```bash
pytest tests/backend/unit --junitxml=reports/unit-report.xml
```

Ejecución con cobertura:

```bash
pytest tests/backend/unit --cov=backend --cov-report=term-missing --cov-report=html
```

Ejecución combinada con cobertura y reporte:

```bash
pytest tests/backend/unit --cov=backend --cov-report=term-missing --cov-report=xml --junitxml=reports/unit-report.xml
```

---

# 13. Riesgos y Mitigación

| ID    | Riesgo                                                      | Probabilidad | Impacto | Mitigación                                                                 |
| ----- | ----------------------------------------------------------- | ------------ | ------- | -------------------------------------------------------------------------- |
| RU-01 | Las pruebas dependen de servicios externos reales como OSM. | Alta         | Alto    | Usar mocks, fixtures y respuestas simuladas.                               |
| RU-02 | La cobertura no alcanza el 85%.                             | Media        | Alto    | Priorizar módulos críticos y agregar pruebas sobre funciones no cubiertas. |
| RU-03 | Diferencias entre entorno local y CI/CD.                    | Media        | Medio   | Estandarizar ejecución con Docker y GitHub Actions.                        |
| RU-04 | Pruebas unitarias mezcladas con integración.                | Media        | Medio   | Separar rutas `unit` e `integration` y documentar diferencias.             |
| RU-05 | Datos geoespaciales difíciles de construir manualmente.     | Media        | Medio   | Reutilizar fixtures GeoJSON ya existentes en el repositorio.               |
| RU-06 | Documentación dispersa fuera de la Wiki.                    | Alta         | Alto    | Consolidar documentos oficiales dentro de GitHub Wiki.                     |
| RU-07 | Fallos por configuración de variables de entorno.           | Media        | Medio   | Documentar variables mínimas y usar archivo `.env` estandarizado.          |
| RU-08 | Cambios de código sin pruebas asociadas.                    | Media        | Alto    | Exigir trazabilidad Issue → Rama → PR → Test → Wiki.                       |
| RU-09 | Pruebas frágiles por datos dinámicos o fechas.              | Media        | Medio   | Usar datos estáticos o controlar fechas mediante mocks.                    |
| RU-10 | Falta de tiempo para completar todos los dominios.          | Alta         | Alto    | Priorizar seguridad, usuarios, servicios core y modelos críticos.          |

---

# 14. Trazabilidad con GitHub Issues, Pull Requests, Wiki y Actions

La trazabilidad del proceso de pruebas unitarias se registrará usando las herramientas de GitHub indicadas para el proyecto.

## 14.1 Flujo de trazabilidad

El flujo recomendado es:

1. Crear o identificar un Issue relacionado con una actividad de pruebas.
2. Crear una rama específica desde el Issue.
3. Implementar o actualizar pruebas unitarias.
4. Ejecutar pruebas localmente.
5. Crear Pull Request hacia `develop`.
6. Ejecutar GitHub Actions.
7. Revisar resultados y artifacts.
8. Documentar el avance o resultado en GitHub Wiki.
9. Realizar merge si los criterios de aceptación se cumplen.

## 14.2 Flujo de trabajo en GitHub Projects

<img src="https://raw.githubusercontent.com/wiki/escarabajo-rinoceronte/gestor-tareas-pruebas/01-planificacion-y-gestion/02-plan-pruebas-unitarias/img/flujo-en-github-projects.png" alt="Flujo de trabajo en GitHub Projects" width="900">

*Figura 2. Flujo de trabajo utilizado para organizar tareas, estados, responsables y seguimiento del Sprint 2 mediante GitHub Projects.*

## 14.3 Matriz de trazabilidad unitarias

| ID        | Dominio         | Componente                                       | Suite de prueba                      | Evidencia esperada              |
| --------- | --------------- | ------------------------------------------------ | ------------------------------------ | ------------------------------- |
| TRZ-U-001 | Seguridad       | `authentication_service.py`                      | `test_authentication_service.py`     | Reporte pytest / JUnit XML / PR |
| TRZ-U-002 | Usuarios / OSM  | `osm_service.py`                                 | `test_osm_service.py`                | Reporte pytest / JUnit XML / PR |
| TRZ-U-003 | Usuarios        | `user_service.py`                                | `test_user_service.py`               | Reporte pytest / JUnit XML / PR |
| TRZ-U-004 | Comunicación    | `message_service.py`                             | `test_messaging_service.py`          | Reporte pytest / JUnit XML / PR |
| TRZ-U-005 | Plantillas      | `template_service.py`                            | `test_template_service.py`           | Reporte pytest / JUnit XML / PR |
| TRZ-U-006 | Proyectos       | `project_service.py`                             | `test_project_service.py`            | Reporte pytest / JUnit XML / PR |
| TRZ-U-007 | Organizaciones  | `organisation_service.py`                        | `test_organisation_service.py`       | Reporte pytest / JUnit XML / PR |
| TRZ-U-008 | Equipos         | `team_service.py`                                | `test_team_service.py`               | Reporte pytest / JUnit XML / PR |
| TRZ-U-009 | Estadísticas    | `stats_service.py`                               | `test_stats_service.py`              | Reporte pytest / JUnit XML / PR |
| TRZ-U-010 | Validadores     | `validator_service.py`                           | `test_validator_service.py`          | Reporte pytest / JUnit XML / PR |
| TRZ-U-011 | Modelos PostGIS | `backend/models/postgis/`                        | `tests/backend/unit/models/postgis/` | Reporte pytest / cobertura      |
| TRZ-U-012 | DTOs            | `backend/models/dtos/`                           | `tests/backend/unit/models/dtos/`    | Reporte pytest / cobertura      |
| TRZ-U-013 | CI/CD           | `.github/workflows/generar-reportes-pruebas.yml` | Ejecución automatizada               | Artifact en GitHub Actions      |

## 14.4 Integración con GitHub Actions

Para el Sprint 2, las pruebas unitarias se consideran parte del flujo automatizado de validación. El workflow de reportes debe ejecutar las suites unitarias, generar resultados en formato JUnit XML y publicar los archivos como artifacts.

Los reportes esperados son:

| Reporte                | Descripción                                                            |
| ---------------------- | ---------------------------------------------------------------------- |
| `unit-report.xml`      | Resultado de ejecución de pruebas unitarias.                           |
| `coverage.xml`         | Reporte de cobertura de código.                                        |
| `htmlcov/`             | Reporte HTML de cobertura cuando se genere localmente o como artifact. |
| Logs de GitHub Actions | Evidencia de ejecución en CI/CD.                                       |

---

# 15. Cronograma del Sprint 2

| Fecha                     | Actividad                                                        | Resultado esperado                             |
| ------------------------- | ---------------------------------------------------------------- | ---------------------------------------------- |
| 02.JUN.2026               | Revisión de indicaciones del docente y entregables del Hito 2    | Alcance del Sprint 2 definido.                 |
| 03.JUN.2026 - 05.JUN.2026 | Identificación de módulos críticos y suites unitarias existentes | Inventario inicial de pruebas unitarias.       |
| 05.JUN.2026 - 07.JUN.2026 | Implementación o refuerzo de pruebas unitarias                   | Pruebas unitarias agregadas o corregidas.      |
| 07.JUN.2026 - 08.JUN.2026 | Revisión de entorno, Docker y ejecución local                    | Ambiente controlado documentado.               |
| 08.JUN.2026 - 09.JUN.2026 | Integración con GitHub Actions y generación de reportes          | Reportes automatizados disponibles.            |
| 09.JUN.2026               | Consolidación de documentación en GitHub Wiki                    | Plan actualizado y alineado al Hito 2.         |
| 10.JUN.2026               | Entrega del Hito 2                                               | Plan de pruebas unitarias listo para revisión. |

---

# 16. Roles y Responsabilidades

Aunque la ejecución de pruebas unitarias puede involucrar a varios integrantes, para este plan se consideran responsabilidades generales asociadas al proceso de pruebas.

| Rol                                   | Responsabilidad                                                                                         |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Test Lead                             | Coordinar el proceso, revisar la documentación en Wiki y asegurar la trazabilidad general del Sprint 2. |
| Test Analyst                          | Identificar módulos críticos, riesgos, condiciones de prueba y brechas de cobertura.                    |
| Test Design                           | Diseñar o complementar casos unitarios y criterios de aceptación.                                       |
| Test Architect                        | Definir entorno, herramientas, aislamiento, estructura técnica y CI/CD.                                 |
| Automation Tester / QA                | Ejecutar pruebas, revisar fallos, generar reportes y validar cobertura.                                 |
| Desarrollador / Responsable de módulo | Implementar o ajustar pruebas unitarias asociadas al código modificado.                                 |

## 16.1 Responsabilidad documental

Toda documentación oficial del proceso debe mantenerse en **GitHub Wiki**. Si existen documentos auxiliares en carpetas del repositorio como `tests-docs`, `qa-gestion` o `testsdocs`, estos deben servir como fuente de trabajo, pero la versión final revisada debe estar registrada en la Wiki.

---

# 17. Entregables del Plan

Los entregables asociados a este plan de pruebas unitarias son:

| Entregable                     | Descripción                                    | Ubicación esperada      |
| ------------------------------ | ---------------------------------------------- | ----------------------- |
| Plan de Pruebas Unitarias      | Documento principal de planificación unitaria. | GitHub Wiki             |
| Inventario de suites unitarias | Lista de pruebas existentes por dominio.       | GitHub Wiki             |
| Evidencia de ejecución local   | Resultados de `pytest`, logs o capturas.       | Wiki / PR / Issue       |
| Reporte JUnit XML              | Archivo generado por ejecución automatizada.   | GitHub Actions Artifact |
| Reporte de cobertura           | Reporte `coverage.py` en XML, consola o HTML.  | GitHub Actions / local  |
| Pull Requests asociados        | Cambios de pruebas, CI/CD o documentación.     | GitHub PRs              |
| Issues asociados               | Tareas, defectos o mejoras registradas.        | GitHub Issues           |
| Matriz de trazabilidad         | Relación entre módulo, suite, evidencia y PR.  | GitHub Wiki             |

---

# 18. Conclusiones del Plan

El presente Plan de Pruebas Unitarias establece una estrategia clara y delimitada para validar componentes internos del proyecto **HOT OSM Tasking Manager** durante el Hito 2.

El enfoque propuesto permite diferenciar correctamente las pruebas unitarias de las pruebas funcionales manuales y de integración. Las pruebas unitarias se concentran en componentes aislados del backend, servicios de negocio, modelos, DTOs y lógica relacionada con seguridad, usuarios, comunicación y servicios core.

El criterio mínimo de aceptación se fija en una cobertura igual o superior al **85%** para los módulos seleccionados, de acuerdo con las exigencias del Hito 2. Además, se establece que la ejecución debe ser automatizable, trazable y documentada mediante GitHub Actions, GitHub Issues, Pull Requests, GitHub Projects y GitHub Wiki.

Finalmente, este plan servirá como base para reforzar la implementación de pruebas unitarias, generar evidencia técnica del proceso y sostener la calidad del producto frente a cambios futuros del sistema.

---

# 19. Referencias

* ISO/IEC/IEEE 29119 - Estándar internacional para pruebas de software.
* Repositorio del proyecto HOT OSM Tasking Manager.
* Documentación técnica del proyecto.
* GitHub Wiki del equipo.
* GitHub Issues, GitHub Projects y GitHub Actions del repositorio.
* Plantilla de Plan de Pruebas proporcionada como referencia del curso.