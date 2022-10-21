## Formas de ingreso de datos en las peticiones

Forma | Palabra clave | Ubicación en la petición `request`| Acceso en el código | Ejemplo
-- | -- | -- | -- | --
Parámetro - Segmento | param | Va después del último slash `/param` | `req.param` | `{{url}}/api/users/id`
Consulta | query | Va después del signo de interrogación `?`. Si va más de uno se divide con andpersand `&` | `req.query` | `{{url}}/api/users?numberDocument=124578`
Cuerpo de la petición | body | JSON que se manda con la petición | `req.body`

---

## Servicios - endpoints

### Carreras - `career`  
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

Artículos - `articles`
- getAllArticles
- getArticleById/id
- addArticle
- updateArticle/id
- deleteArticle/id