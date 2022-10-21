### Objetivo
Realizar el diagrama de la interacción de los modelos, controladores y rutas (endpoints) que describa la lógica del negocio.

### Enunciado

- [Conformación de equipos - development teams](https://github.com/codigoc13/pi-c13-back/wiki/Conformaci%C3%B3n-de-equipos) _*por confirmar con los participantes_

- Se usará GitHub como herramienta de administración de proyecto, historias de usuario y la metodología ágil SCRUM, esto implica que tendremos: product owner, scrum master, development teams y algunas de las ceremonias tales como Planning, daily, sprint review o sprint retrospective. _La consulta de las diferentes herramientas que GitHub tiene para esto, es punto a evaluar estipulado en las rúbricas de evaluación._

### Modelos - Entidades
Ver [modelos - entidades](https://github.com/codigoc13/c13-app-back/wiki/Modelos-_-Entidades) y sus características.

### Lógica del negocio _*por escuchar propuestas de los participantes_
- Los usuarios públicos pueden ver noticias generales y artículos en la página web, estos no tienen rol.
- Existirán 2 roles: 'ADMIN_ROLE', 'STUDENT_ROLE' _*por confirmar
- Los usuarios (STUDENT_ROLE) pueden:
  - Hacer login en la app 
  - Visualizar la ruta en la que se encuentran y los módulos de esta.
  - Modificar algunos de sus datos
- Los usuarios administradores pueden:
  - Hacer login en la app
  - Gestionar (CRUD) usuarios (STUDENT_ROLE) 
  - Gestionar (CRUD) usuarios administrativos (ADMIN_ROLE)
  - Gestionar (CRUD) noticias
  - Gestionar (CRUD) artículos
  - Gestionar (CRUD) carreras
  - Gestionar (CRUD) módulos
- Las carreras tienen una lista de cursos
- Los cursos tienen una lista de carreras a las que pertenecen
- _*La eliminación de los documentos será en modo soft delete_

### Endpoints solicitados _- *por completar con los participantes_
Ver [endpoints solicitados](https://github.com/codigoc13/c13-app-back/wiki/Endpoints-solicitados)

### Criterios de aceptación
Los siguientes requisitos son mínimos para que el proyecto sea considerado para la entrega:
- El diagrama debe contener la totalidad de:
  - Los modelos - entidades con sus características
  - Los controladores necesarios modulados lógicamente
  - Las rutas necesarias moduladas lógicamente

- El diagrama debe contener las relaciones entre las entidades - modelos, los controladores y las rutas que describa la lógica del negocio de la app.

### Método de evaluación
Ver [Método de evaluación - Proyecto Integrador Node JS - C13 App Back - Fase 1](https://docs.google.com/spreadsheets/d/1zWAOao4Pb7Mcr6ItC6VkNVdYevrkfBUDkGIPW2Dii0g/edit?usp=sharing)

#### Resumen de criterios de evaluación

Ponderado | Alcance | Emplear los conocimientos adquiridos en el módulo Node JS para crear un diseño de interacción entre los principales nodos de una arquitectura modelo - vista - controlador para planear el funcionamiento y la lógica del negocio del API - REST back de C13 App.
-- | -- | --
30% | C1 | Inferir y esquematizar los diferentes nodos (entidades - modelos, controladores y rutas) necesarios para la correcta implementación del proyecto según las entidades - modelos planteados y los endpoints solicitados.
30% | C2 | Diseñar y trazar la interacción entre los diferentes nodos (entidades - modelos, controladores y rutas) que cumpla eficazmente con la lógica del negocio del proyecto propuesto.
20% | C3 | Investigar y emplear las herramientas y los espacios de GitHub para la elaboración adecuada y estética del trabajo solicitado.
20% | C4 | Desarrollar el hábito de cumplir con los tiempos de entrega de las actividades, trabajos y retos propuestos.

#### Tabla de calificación

La calificación de cada participante será la ponderación de las notas de cada criterio anteriormente descrito, la aprobación se informa en la siguiente tabla:

Cuantitativa | Cualitativa
-- | --
 Ponderado < 3.5 | No aprobado
 Ponderado >= 3.5 | Aprobado
 Ponderado >= 4 | Bueno
 Ponderado >= 4.5 | Muy bueno
 Ponderado = 5 | Excelente

### Recursos
- [Software para diagramación](https://app.diagrams.net/)
- [GitHub](https://github.com/)
