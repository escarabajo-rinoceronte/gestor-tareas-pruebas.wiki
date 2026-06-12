# Informe y Diseño de Pruebas Funcionales (Caja Negra)

**Proyecto Evaluado:** HOT OSM Tasking Manager  
**Equipo:** Escarabajo Rinoceronte  
**Test Designers:** Jorge Luis Mamani & Yordano Hernan Boza  
**Test Analysts:** Alexandra Quispe & Jhonatan Arias  
**Fecha:** 10 Junio de 2026  

---

## 1. Introducción y Alcance
El presente informe documenta el diseño y la ejecución de pruebas funcionales de Caja Negra realizadas sobre la interfaz gráfica (Frontend) del Tasking Manager. 

El alcance de estas pruebas abarca exclusivamente los módulos de **Creación de Proyectos (Admin)**, **Mapeo de Tareas (Voluntarios)** y **Validación (Control de Calidad)**. No se evalúan aspectos de código interno o consultas directas a PostGIS, simulando escenarios de uso reales mediante el navegador web.

---

## 2. Metodología y Técnicas de Prueba Aplicadas
Para asegurar una cobertura eficiente, se aplicaron las siguientes técnicas (ISO 29119-4):
* **Partición de Equivalencia (PE):** Aplicada en los formularios de creación de proyectos, dividiendo datos válidos (GeoJSON menores a 1MB) e inválidos (archivos vacíos).
* **Análisis de Valores Límite (AVL):** Enfocado en restricciones de texto y tiempo, como el límite de caracteres en descripciones o el tiempo de bloqueo de una tarea (2 horas).
* **Tablas de Decisión (TD) y Transición de Estados (TE):** Utilizadas para validar el ciclo de vida de una tarea cartográfica (`Ready` ➡️ `Locked` ➡️ `Mapped`) y los permisos de usuario.

---

## 3. Catálogo y Ejecución de Pruebas (Módulos Core)

### 3.1. Módulo: Creación y Gestión de Proyectos (Admin UI)

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CPF-PRJ-001** | Verificar que el sistema impida crear un proyecto si el nombre excede los 100 caracteres. | Manual | Exitoso | No se encontraron defectos |

* **Técnica:** Análisis de Valores Límite (AVL)
* **Resultado Esperado:** El sistema arroja error: "Project name cannot exceed 100 characters".
* **Resultado Obtenido:** El sistema limitó la entrada a 100 caracteres.

#### Evidencia (CPF-PRJ-001)
*(Nota para Test Designers: Reemplazar este texto con la captura de pantalla de la plataforma).*
`<img src="URL_DE_LA_IMAGEN_AQUI" alt="Evidencia Error de Limite">`

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CPF-PRJ-002** | Verificar creación de proyecto con un archivo GeoJSON válido (Partición de Equivalencia). | Manual | Exitoso | No se encontraron defectos |

* **Técnica:** Partición de Equivalencia (PE - Clase Válida)
* **Resultado Esperado:** Proyecto creado y el mapa se divide en cuadrículas (Task Grid).
* **Resultado Obtenido:** Proyecto creado exitosamente y listado en el Dashboard.

#### Evidencia (CPF-PRJ-002)
*(Nota para Test Designers: Insertar captura del proyecto creado).*
`<img src="URL_DE_LA_IMAGEN_AQUI" alt="Evidencia Proyecto Creado">`

---

### 3.2. Módulo: Interfaz de Mapeo y Bloqueo de Tareas (Task Grid UI)

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CPF-MAP-001** | Verificar la transición de estado al bloquear una tarea para mapear. | Manual | Exitoso | No se encontraron defectos |

* **Técnica:** Transición de Estados (TE)
* **Resultado Esperado:** La tarea cambia de estado `READY` a `LOCKED_FOR_MAPPING` y el color en el mapa cambia a Azul.
* **Resultado Obtenido:** La tarea se bloqueó correctamente impidiendo que otros usuarios la seleccionen.

#### Evidencia (CPF-MAP-001)
*(Nota para Test Designers: Insertar captura de la tarea bloqueada en el mapa).*
`<img src="URL_DE_LA_IMAGEN_AQUI" alt="Evidencia Tarea Bloqueada">`

---

### 3.3. Módulo: Validación de Tareas (Validation UI)

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CPF-VAL-001** | Verificar restricción de auto-validación (Tabla de Decisión). | Manual | Exitoso | No se encontraron defectos |

* **Técnica:** Tabla de Decisión (TD)
* **Condición:** ¿Usuario es el mismo que mapeó la tarea? = SÍ.
* **Resultado Esperado:** El sistema bloquea el botón "Validate" o muestra error "Cannot validate your own task".
* **Resultado Obtenido:** Sistema bloquea la acción exitosamente.

#### Evidencia (CPF-VAL-001)
*(Nota para Test Designers: Insertar captura del error o botón deshabilitado).*
`<img src="URL_DE_LA_IMAGEN_AQUI" alt="Evidencia Error Autovalidacion">`

---

## 4. Resultados Generales de Cobertura Funcional

| Módulo de Interfaz | Casos Ejecutados | Casos Exitosos | Casos Fallidos | Tasa de Éxito |
| :--- | :---: | :---: | :---: | :---: |
| Creación de Proyectos | 2 | 2 | 0 | 100% |
| Mapeo de Tareas | 1 | 1 | 0 | 100% |
| Validación de Tareas | 1 | 1 | 0 | 100% |
| **TOTAL GENERAL** | **4** | **4** | **0** | **100%** |

## 5. Conclusiones
El presente diseño y ejecución de casos de prueba asegura una cobertura funcional de las operaciones core del Tasking Manager desde la perspectiva del voluntario y del administrador. A través de técnicas formales de Caja Negra, se estructuró un conjunto de pruebas que garantiza que la interfaz responda correctamente a los límites de datos y a las reglas de negocio de mapeo.