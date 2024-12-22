# Documentación de Hotfixes en SonarCloud

**Realizado por:** Raúl Martín-Romo Sánchez  
**Parte asignada:** API Usuarios  

[Haz clic aquí para acceder al repositorio.](https://github.com/Thander11/proyecto24-gc05_sonar-cloud)  

Este documento describe el proceso de identificación, análisis y corrección de errores detectados en la **API de Usuarios** del proyecto, junto con dos tareas adicionales en el **programa para arrancar la aplicación (runAll.py)** para cumplir el cupo de cuatro hotfixes asignados. Las incidencias se han gestionado a través de SonarCloud y corresponden a tareas específicas dentro del flujo de trabajo del equipo. A continuación, se detalla cada uno de los arreglos (hotfixes) realizados, su relevancia, la forma en que se corrigieron y el resultado final.

---

## Introducción

El proyecto **Streamex** se encuentra dividido en varias APIs y una página web. Cada integrante del equipo se ha responsabilizado de un módulo:  
- **Alejandro Barrena Millán:** API Contenidos  
- **Pedro Moreno Calderón:** API Recomendaciones  
- **Raúl Martín-Romo Sánchez:** API Usuarios  
- **Pablo Natera Muñoz:** Página Web  

Mi tarea principal ha sido abordar los problemas detectados en la **API de Usuarios**, que en mi caso eran relativamente pocos (Únicamente 2). Para completar las cuatro tareas requeridas, también asumí la corrección de dos incidencias en el **programa para arrancar la aplicación (runAll.py)** que estaban pendientes de resolución, relacionadas con la duplicación de literales.

---

## Estado inicial y resultados

Al iniciar el proceso, SonarCloud reportaba dos fallos en la **API de Usuarios** y un par de alertas en el **programa para arrancar la aplicación (runAll.py)**. A continuación, se muestran ejemplos del **antes** y **después** de los problemas en SonarCloud (el enlace y las capturas pueden variar según el repositorio):

![Estado_inicial](https://github.com/user-attachments/assets/931173b9-6dae-47d1-be76-c90a743fe14d)
*Estado inicial con fallos reportados en la API Contenidos y la web.*

![Estado_final](https://github.com/user-attachments/assets/357bb470-cd0c-4207-ad72-8c9bd1da5b33) 
*Estado final tras aplicar los hotfixes.*

---

## Tarea 1: Ocultar `'SECRET_KEY'`

![SECURITY_KEY](https://github.com/user-attachments/assets/dbf04d1e-cf08-418a-85a4-9b232c9b8958)

**Ubicación:** `USERS_API/api_usuarios/settings.py`  
**Descripción del problema:**  
SonarCloud detectó que la `'SECRET_KEY'` era visible en el código, afectando directamente a la seguridad.

**Solución implementada:**  
Configuré un archivo `'.env'` para almacenar la `'SECRET_KEY'` de forma segura y modifiqué `'settings.py'` para usar la biblioteca `'python-decouple'`, que lee esta clave desde el `'.env'`. Además, añadí `'.env'` al `'.gitignore'` para evitar subirlo al repositorio.

**Resultado:**  
Ahora no es posible obtener la SECRET_KEY desde el código, impidiendo su obtención a cualquier persona ajena al equipo de desarrollo, mejorando la seguridad.

---

## Tarea 2: Cambiar la variable `idUsario` por `_idusuario`

![rename_idUsuario](https://github.com/user-attachments/assets/c3ea75f1-0dcd-428d-959a-cd46c0532ca4)

**Ubicación:** `USERS_API/usuarios/views.py`  
**Descripción del problema:**  
La variable original `'idUsario'` usa un estilo similar a `'camelCase'`, más común en lenguajes como JavaScript o Java, pero no en Python.
Python sigue una convención de nomenclatura llamada PEP 8, que recomienda el uso de `'snake_case'` para los nombres de variables y métodos.

**Solución implementada:**  
Cambiar la variable `idUsario` por `_idusuario` en las clases en las que se usa.
1. **PagoViewSet**
2. **PerfilesViewSet**

**Resultado:**  
Ahora el código sigue la convención de nomenclatura PEP 8
 que sigue Python 

---

## Tarea 3: Corregir duplicaciñon de literal `'run.py'`

![variable_run](https://github.com/user-attachments/assets/2e7be61e-50d3-4272-a2cb-f5947e6807fe)

**Ubicación:** `runAll.py`  
**Descripción del problema:**  
Se detectó que se repite el literal `'run.py'` tres veces, aumetnando el porcentaje de duplicación de código.  

**Solución implementada:**  
Se ha creado una variable `'run'` para almacenar la cadena `'run.py'` y usar esa varable en vez de la cadena.

**Resultado:**  
Se ha reducido el procentaje de duplicación de código, y ya solo será necesario cambiar la variable `'run'` en caso de necesitarlo.

---

## Tarea 4: Corregir duplicaciñon de literal `'python.exe'`

![variable_python](https://github.com/user-attachments/assets/e0319d21-f976-4135-8987-a6a6aeb2bc77)

**Ubicación:** `runAll.py`  
**Descripción del problema:**  
Se detectó que se repite el literal `'python.exe'` cuatro veces, aumetnando el porcentaje de duplicación de código.  

**Solución implementada:**  
Se ha creado una variable `'python'` para almacenar la cadena `'python.exe'` y usar esa varable en vez de la cadena.

**Resultado:**  
Se ha reducido el procentaje de duplicación de código, y ya solo será necesario cambiar la variable `'python'` en caso de necesitarlo.

---

## Herramientas empleadas

- **SonarCloud**: Para analizar el código estático y reportar duplicaciones de literales, problemas de seguridad, etc.  
- **Git**: Para gestionar el control de versiones en cada hotfix.  
- **Jira**: Para organizar las tareas asignadas y hacer un seguimiento de su progreso.  

---

## GitFlow

El siguiente diagrama muestra el GitFlow seguido en la corrección de errores:

![arbol](https://github.com/user-attachments/assets/c2653f6a-94f3-433b-b135-1ae152a2e9de)

---

## Gestión de tareas en Jira

Al igual que en otros módulos, cada uno de estos fallos (Tarea 1 a Tarea 4) se creó en Jira como **tareas independientes**, asociadas a mi usuario (Raúl Martín-Romo Sánchez). Este proceso de gestión garantiza:

- **Asignación transparente** de incidencias.  
- **Control de progreso** mediante estados (To Do, In Progress, Done).  
- **Registro de tiempo** invertido y la complejidad de cada incidencia.

---

## Conclusión

Estos hotfixes en la **API de Contenidos** y en el **programa para arrancar la aplicación (runAll.py)** han permitido cumplir las exigencias de SonarCloud, mejorando la mantenibilidad, la claridad y la seguridad del código. Aunque las incidencias detectadas en mi caso no eran tan extensas ni críticas (salvo la de la secret key), resultaba igualmente necesario corregirlas para garantizar la calidad global del proyecto **Streamex**.

Este proceso de documentación deja constancia de las soluciones aplicadas y refuerza la importancia de trabajar siguiendo buenas prácticas de desarrollo, tanto para prevenir riesgos de seguridad como para evitar duplicaciones innecesarias. Cualquier duda o aclaración adicional puede consultarse en el repositorio o contactando conmigo.

---

**Raúl Martín-Romo Sánchez**  
*API Usuarios - Asignatura de GPS*