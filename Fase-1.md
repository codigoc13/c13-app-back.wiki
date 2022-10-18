# Fase 1

## Enunciado
Para la primera fase se realizará el diagrama de la interacción de los modelos, controladores y vistas (endpoints - rutas). 

### Modelos - Entidades

- **Noticia:** `novelty`  
Se le asignará este nombre ya que la palabra _new_ es reservada en el lenguaje JS.
```js
// novelty
{
  // id generado automáticamente por la BD
  id: { 
    type: ObjectId,
    required: true,
  },
  tittle: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
  imgUrl: {
    type: String,
    required: true,
  },
  imgUrl: {
    type: Datetime,
    required: true,
  },
  author: {
    type: String,
    required: true,
  },
  created_at: {
    type: Datetime,
    required: true,
  },
  modified_at: {
    type: Datetime,
    required: true,
  },
}
```

- **Carrera:** `career `  
```js
// career
{
  // Generado automáticamente por la BD
  id: {
    type: ObjectId,
    required: true,
  },
  name: {
    type: String,
    required: true,
  },
  // TODO: confirmar
  idProm: {
    type: String,
  },
  duration: {
    type: Number,
    required: true,
  },
  maxCapacity: {
    type: Number,
    required: true,
  },
  minCapacity: {
    type: Number,
    required: true,
  },
  // Validar, esto sería una consulta
  currentQtyStudents: {
    type: Number,
    required: true,
  },
  coursesList: {
    type: Array,
    required: true,
  },
  created_at: {
    type: Datetime,
    required: true,
  },
  modified_at: {
    type: Datetime,
    required: true,
  },
}
```
- **Usuario:** `user`  
```js
{
  // Generado automáticamente por la BD
  id: {
    type: ObjectId,
    required: true,
  },
  fullname: {
    type: String,
    required: true,
  },
  documentNumber: {
    type: String,
    required: true,
  },
  typeNumber: {
    type: String,
    required: true,
  },
  // Confirmar 
  username: {
    type: String,
    required: true,
    //example: ceo@example.com
  },
  role: {
    type: String,
    required: true,
  },
  address: {
    type: String,
    required: true,
  },
  avatar_url: {
    type: String,
    required: true,
  },
  email: {
    type: String,
    required: true,
  },
  notification_email: {
    type: Booelan,
    required: true,
  },
  status: {
    type: Boolean,
    required: true,
  },
  // ¿A qué nos referimos con esto?
  timezone: {
    type: Datetimeoffset,
    required: true,
  },
  created_at: {
    type: Datetime,
    required: true,
  },
  modified_at: {
    type: Datetime,
    required: true,
  },
}
```
- **Curso - módulo:** `course`

```js
{
  // Generado automáticamente por la BD
  id: {
    type: ObjectId,
    required: true,
  },
  name: {
    type: String,
    required: true,
  },
  idCareer: {
    type: ObjectId,
    required: true,
  },
  // ¿Duración en qué?
  duration: {
    type: Number,
    required: true,
  },
  maxCapacity: {
    type: Number,
    required: true,
  },
  minCapacity: {
    type: Number,
    required: true,
  },
  // Validar, esto sería una consulta
  currentQtyStudents: {
    type: Number,
    required: true,
  },
  created_at: {
    type: Datetime,
    required: true,
  },
  modified_at: {
    type: Datetime,
    required: true,
  },
}
```  
- **Artículo:** `article`

```js
{
  id: {
    type: ObjectId,
    required: true,
  },
  tittle: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
}

```

Este proyecto será realizado en los equipos que se muestran en el siguiente documento. 

Se usará Jira _TODO: Generar proyecto y anexar link acá_ como herramienta de administración de proyecto, historias de usuario y la metodología ágil SCRUM, esto implica que tendremos: Product Owner, Scrum Master, Team developer y algunas de las ceremonias tales como Planning, daily, sprint review, Sprint retrospective.

Criterios de aceptación
Los siguientes requisitos son mínimos para que el proyecto sea considerado para la entrega:
La entrega deberá realizarla el líder del equipo vía GitHub mediante repositorio público con README.md que explique el proyecto.
El modelo de datos debe contar con:


La entidad “Noticias” con los campos: *id (PK), *Título, *descripción, *foto, *fecha, autor. 
La entidad “Usuario” con los campos: *Documento de identidad (PK), *Mail, *Nombre completo, Teléfono de contacto, dirección, *Fecha de nacimiento, foto, *rol y descripción.
La entidad “Carrera” con los campos: *id (PK), *Nombre, *código de cohorte.
La entidad “Modulo” con los campos: *id (PK), *Nombre, *duración, *Carrera a la que pertenece.
La entidad “grupo” cuenta con los campos: *id, *código, *Módulo
Entregar el Diagrama modelo entidad - relación
Código SQL - DDL (Data Definition Language) de la BD
Código SQL - DML (Data Manipulation Language) con registros de prueba
Entregar 5 consultas de prueba uniendo tablas de extremo a extremo

(*) Los campos con * son obligatorios
(**) Todos los campos y nombres de la BD deben ser en inglés
(***) Títulos de campos de las consultas y registros en español
Criterios de evaluación
Menos de 3.5 (No aprobado)
3.5 (Aprobado)
Diagrama MER
Ejecución de los puntos 2 - 6 de la sección “Criterios de aceptación”
4 (Bueno)
Diagrama MER
Ejecución de los puntos 2 - 6 de la sección “Criterios de aceptación”
Implementación de repositorio público en GitHub
4.5 (Muy bueno)
Implementación de repositorio público en GitHub
Implementación de README
Entrega del diagrama MER
Ejecución de los puntos 2 - 6 de la sección “Criterios de aceptación”
5 (Excelente)
Implementación de repositorio público en GitHub
Implementación de README
Entrega del diagrama MER
Ejecución de los puntos 2 - 6 de la sección “Criterios de aceptación”
Nombra los campos y nombres de la BD en inglés
Commits de github con mensajes adecuados.
Método de evaluación
[Método de evaluación - Proyecto integrador SQL](https://drive.google.com/file/d/1YdHS-kWFqd6_Pmj6ThlJ7mTMFV5eqJ1N/view?usp=sharing)

Recursos
[Diagramas Entidad Relación (ER) (platzi.com](https://platzi.com/tutoriales/1566-bd/9341-diagramas-entidad-relacion-er/?utm_source=google&utm_medium=cpc&utm_campaign=17418244234&utm_adgroup=&utm_content=&gclid=CjwKCAjwquWVBhBrEiwAt1KmwuxQQ--5ThiDW0s01fMZjBBWwva0KfwNc3G87DlyfmL04d7RHHF69BoCPEMQAvD_BwE&gclsrc=aw.ds))
[AYUDA TECNOLÓGICA : Crear una Base de datos con HeidiSQL (wmarmend.blogspot.com)](https://wmarmend.blogspot.com/2020/04/crear-una-base-de-datos-con-heidisql.html)
[MySQL :: MySQL Documentation](https://dev.mysql.com/doc/)
[(44) Cómo crear tablas y Registros en MySQL con HeidiSQL - YouTube](https://www.youtube.com/watch?v=_qMpFxxE2m4&ab_channel=TurboC%C3%B3digo)