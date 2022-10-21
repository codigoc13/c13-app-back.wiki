## Formas de ingreso de datos en las peticiones

Forma | Ubicación en la petición `request`| Acceso en el código | Ejemplo
-- | -- | -- | -- 
Parámetro - Segmento | Va después del último `/` | `req.param` | `url/api/users/id`
Consulta | Después `?`. Varios con `&` | `req.query` | `url/api/users?num=123&sta=true`
Cuerpo de la petición | JSON que se manda con la petición | `req.body` | `{"name": "Andrés", "year": 2022}`

---

## Servicios - endpoints

### Artículos `articles`
```
/api/aticles
```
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

