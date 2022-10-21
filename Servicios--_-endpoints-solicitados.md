# Servicios - endpoints
Se recomienda mirar el cuadro resumen [formas de enviar y recibir datos en las peticiones](https://github.com/codigoc13/c13-app-back/wiki/Formas-de-enviar-y-recibir-datos-en-las-peticiones).

### Artículos `/api/articles`
Servicio | Observación |Ruta | Verbo | Parámetro | Consultas | Cuerpo
-- | -- | -- | -- | -- | -- | --
getArticles| Lista los artículos de forma paginada _(5 registros por defecto)_ | `/` | GET | | `from=0` `lot=5`
getArticleById| Obtiene un artículo por id | `/id` | GET | `id` | 
addArticle| Crea un artículo | `/` | POST | | | `bodyAddOrUpdateArticle` | 
updateArticle| Actualiza un artículo por id | `/id` | PUT | `id` | | `bodyAddOrUpdateArticle` |
deleteArticle| Elimina un artículo por id | `/id` | DELETE | `id` |

```json
{
  "bodyAddOrUpdateArticle": {
    "title": "Un título",
    "description": "Una descripción",
    "userId": "Un id válido Mongo de usuario "
  }
}
```
---

### Usuarios `api/users`
Servicio | Observación |Ruta | Verbo | Parámetro | Consultas | Cuerpo
-- | -- | -- | -- | -- | -- | --
getUsers | Lista los usuarios de forma paginada _(10 registros por defecto)_ | `/` | GET | | `from=0` `lot=10`
getCurrentUser | Obtiene el usuario logueado | `/userLogged` | GET |
getUsersById | Obtiene un usuario por id | `/id` | GET | `id`
getUsersByRole | Obtiene un usuario por rol | `/role` | GET | `role`
getUserByDocument | Obtiene un usuario por número de documento | `/documentNumber` | GET | `documentNumber`
getUsersByStatus | Obtiene usuarios activos o incactivos | `/status` | GET | `status`
addUser | Crea un usuario | `/` | POST | | | `bodyAddOrUpdateArticle` | 
updateArticle| Actualiza un artículo por id | `/id` | PUT | `id` | | `bodyAddOrUpdateArticle` |
deleteArticle| Elimina un artículo por id | `/id` | DELETE | `id` |


addUser | `/api/users/` | POST
updateUser | `/api/users/id` | PUT
deleteUser | `/api/novelties/id` | DELETE

### Carreras `career`  
```
/api/careers
```
Servicio | Observación |Ruta | Verbo | Parámetro | Consultas | Cuerpo
-- | -- | -- | -- | -- | -- | --
getCareers | Lista las carreras de forma paginada _(5 registros por defecto)_ | `/` | GET | | `from=0` `lot=5`
getCareerById | Obtiene una carrera por id | `/id` | GET | `id` | 
addCareer | Crea una carrera | `/` | POST | | | `bodyAddOrUpdateCareer` | 
updateCareer | Actualiza una carrera por id | `/id` | PUT | `id` | | `bodyAddOrUpdateCareer` |
deleteCareer | Elimina una carrera por id | `/id` | DELETE | `id` |

```json
{
  "bodyAddOrUpdateCareer": {
    "title": "Un título",
    "description": "Una descripción",
    "imgUrl": "Una URL de una imagen", // confirmar
    "userId": "El id del usuario creador"
  }
}
```

### Noticias - `novelty`
```
/api/novelties/
```
Servicio | Observación |Ruta | Verbo | Parámetro | Consultas | Cuerpo
-- | -- | -- | -- | -- | -- | --
getNovelties | Lista las noticias de forma paginada _(5 registros por defecto)_  | `/` | GET | | `from=0` `lot=5`
getNoveltyById | Obtiene una noticia por id | `/id` | GET | `id`
addNovelty | Crea una carrera | `/` | POST | | | `bodyAddOrUpdateNovelty` | 
updateNovelty | Actualiza una carrera por id | `/id` | PUT | `id` | | `bodyAddOrUpdateNovelty` |
deleteNovelty | Elimina una carrera por id | `/id` | DELETE | `id`


```json
{
  "bodyAddOrUpdateNovelty": {
  
  }
}
```

Cursos - `course`
- getAllCourses
- getCourseById/id
- addCourse
- updateCourse/id
- deleteCourse/id

