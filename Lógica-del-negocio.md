### Los usuarios públicos _(sin rol)_ pueden:
  - Ver las noticias 
  - Ver los artículos
### Los usuarios estudiantes _(STUDENT_ROLE)_ pueden:
  - Hacer todo lo de los usuarios públicos
  - Hacer login en la app 
  - Hacer logout en la app
  - Visualizar la ruta académica en la que se encuentran 
  - Visualizar los módulos de la ruta académica en la que se encuentran
  - Modificar algunos de sus datos (Todos excepto nombre, tipo de documento y número de documento)
### Los usuarios administradores _(ADMIN_ROLE)_ pueden:
  - Hacer todo lo de los usuarios estudiantes
  - Hacer login en la app
  - Hacer logout en la app
  - Gestionar (CRUD) usuarios (STUDENT_ROLE) 
  - Gestionar (CRUD) usuarios administrativos (ADMIN_ROLE)
  - Gestionar (CRUD) noticias
  - Gestionar (CRUD) artículos
  - Gestionar (CRUD) carreras
  - Gestionar (CRUD) módulos


_*La eliminación de los documentos será en modo soft delete_