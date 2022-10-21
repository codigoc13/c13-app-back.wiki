### Formas de ingreso de datos en las peticiones
- **Parámetro - Segmento:** Va después del último slash '/'. `req.param`
- **Consulta:** Va después del signo de interrogación '?'. Si va más de uno se divide con andpersand '&'. `req.query`
- **Cuerpo de la petición:** JSON que se manda con la petición. `req.body`

### Servicios - endpoints

Carreras - `career`  
```
/api/careers
```
Servicio | Observación |Ruta | Verbo | Parámetro | Consultas | Cuerpo
-- | -- | -- | -- | -- | -- | --
getCareers | Lista las carreras de forma paginada _(5 registros por defecto)_ | `/` | GET | | `from=0` `lot=5`
getCareerById | Obtiene una carrera por id | `/id` | GET | `id` | 
addCareer | Crea una carrera | `/` | POST | | | 
updateCareer | Actualiza una carrera por id | `/id` | PUT | `id` | |
deleteCareer | Elimina una carrera por id | `/id` | DELETE | `id` | |

Cuerpo - add Career
```js
{
  "tit"
}

title: {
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
  userId: { //autor
    type: ObjectId,
    required: true,
  },
  status: {
    type: Boolean,
    required: true,
    default: true
  },
  created_at: {
    type: Datetime,
    required: true,
  },
  modified_at: {
    type: Datetime,
    re
```

Noticias - `novelty`
Endpoint | Ruta | Verbo
-- | -- | --
getNovelties | `/api/novelties/` | GET
getNoveltyById | `/api/novelties/id` | GET
addNovelty | `/api/novelties/` | POST
updateNovelty | `/api/novelties/id` | PUT
deleteNovelty | `/api/novelties/id` | DELETE

Usuarios - `user`
Endpoint | Ruta | Verbo
-- | -- | --
getUsers | `/api/users/` | GET
getCurrentUser | `/api/users/id` | GET
getUsersByRole | `/api/users?role='role'` | GET
getUserByDocument | `/api/user?document='documentNumber'` | GET
getUsersByStatus | `/api/users?status='status'` | GET
addUser | `/api/users/` | POST
updateUser | `/api/users/id` | PUT
deleteUser | `/api/novelties/id` | DELETE

Cursos - `course`
- getAllCourses
- getCourseById/id
- addCourse
- updateCourse/id
- deleteCourse/id

Artículos - `articles`
- getAllArticles
- getArticleById/id
- addArticle
- updateArticle/id
- deleteArticle/id