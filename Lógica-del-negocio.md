### El usuario público _(sin rol)_ puede:
  - Ver las noticias 
  - Ver los artículos
### El usuario estudiante _(STUDENT_ROLE)_ puede:
  - Hacer todo lo del usuario público
  - Hacer login en la app 
  - Hacer logout en la app
  - Visualizar la ruta académica en la que se encuentra
  - Visualizar los módulos de la ruta académica en la que se encuentra
  - Modificar algunos de sus datos (Todos excepto nombre, tipo de documento y número de documento)
### El usuario administrador _(ADMIN_ROLE)_ puede:
  - Hacer todo lo del usuario estudiante
  - Hacer login en la app
  - Hacer logout en la app
  - Gestionar (CRUD) usuarios (STUDENT_ROLE) 
  - Gestionar (CRUD) usuarios administrativos (ADMIN_ROLE)
  - Gestionar (CRUD) noticias
  - Gestionar (CRUD) artículos
  - Gestionar (CRUD) carreras
  - Gestionar (CRUD) módulos
  - Gestionar (CRUD) cohorte



_*La eliminación de los documentos será en modo soft delete_