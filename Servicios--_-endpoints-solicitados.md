# Servicios - endpoints
Se recomienda mirar el cuadro resumen [formas de enviar y recibir datos en las peticiones](https://github.com/codigoc13/c13-app-back/wiki/Formas-de-enviar-y-recibir-datos-en-las-peticiones).

### Usuarios `/api/users`
N° | Servicio | Acción |Ruta | Verbo | Parámetro | Consultas (con * son obligatorias) | Cuerpo
-- | -- | -- | -- | -- | -- | -- | --
1 | getUsers | Lista los usuarios de forma paginada _(10 registros por defecto)_ | `/` | GET | | `from=0` `lot=10`
2 | getDeletedUsers | Lista los usuarios borrados _(10 registros por defecto)_ | `/` | GET | | *`status=false` `from=0` `lot=10`
3 | getUsersByRole | Lista los usuarios por rol de forma paginada _(10 registros por defecto)_ | `/role` | GET | `role` | `from=0` `lot=10`
4 | getUsersByCareer | Lista los usuarios por carrera de forma paginada _(10 registros por defecto)_ | `/career` | GET | `career` | `from=0` `lot=10`
5 | getUsersByCourse | Lista los usuarios por curso de forma paginada _(10 registros por defecto)_ | `/course` | GET | `course` | `from=0` `lot=10`
6 | getCurrentUser | Obtiene el usuario logueado | `/userLogged` | GET |
7 | getUserById | Obtiene un usuario por id | `/id` | GET | `id`
8 | getUserByDocument | Obtiene un usuario por número de documento | `/documentNumber` | GET | `documentNumber`
9 | addUser | Crea un usuario | `/` | POST | | | `bodyAddOrUpdateUser` | 
10 | updateUser | Actualiza un usuario por id | `/id` | PUT | `id` | | `bodyAddOrUpdateUser` |
11 | deleteUser | Elimina un usuario por id | `/id` | DELETE | `id` |

```json
{
  "bodyAddOrUpdateUser": {
    "fullName": "Nombres y apellidos",
    "typeDocument": "C.C",
    "documentNumber": "123456789",
    "email": "uncorreovalido@gmail.com",
    "username": "Apodo o nickname",
    "address": "Cr 11 36 22 - Medellín",
    "avatar_url": "Una url de una imagen", // Por validar
    "role": "STUDENT_ROLE"
  }
}
```
---

### Artículos `/api/articles`
N° | Servicio | Acción |Ruta | Verbo | Parámetro | Consultas (con * son obligatorias) | Cuerpo
-- | -- | -- | -- | -- | -- | -- | --
1 | getArticles| Lista los artículos de forma paginada _(5 registros por defecto)_ | `/` | GET | | `from=0` `lot=5`
2 | getDeletedArticles | Lista los artículos borrados _(5 registros por defecto)_ | `/` | GET | | *`status=false` `from=0` `lot=5`
3 | getArticleById| Obtiene un artículo por id | `/id` | GET | `id` | 
4 | addArticle| Crea un artículo | `/` | POST | | | `bodyAddOrUpdateArticle` | 
5 | updateArticle| Actualiza un artículo por id | `/id` | PUT | `id` | | `bodyAddOrUpdateArticle` |
6 | deleteArticle| Elimina un artículo por id | `/id` | DELETE | `id` |

```json
{
  "bodyAddOrUpdateArticle": {
    "title": "Un título",
    "description": "Una descripción",
    "userId": "Un id válido Mongo de usuario"
  }
}
```
---

### Noticias - `/api/novelties`
N° | Servicio | Acción |Ruta | Verbo | Parámetro | Consultas (con * son obligatorias) | Cuerpo
-- | -- | -- | -- | -- | -- | -- | --
1 | getNovelties | Lista las noticias de forma paginada _(5 registros por defecto)_  | `/` | GET | | `from=0` `lot=5`
2 | getDeletedNovelties | Lista las noticias borradas _(5 registros por defecto)_ | `/` | GET | | *`status=false` `from=0` `lot=5`
3 | getNoveltiesByStatus | Lista los noticias por estatus de forma paginada _(10 registros por defecto)_ | `/status` | GET | `status` | `from=0` `lot=5`
4 | getNoveltyById | Obtiene una noticia por id | `/id` | GET | `id`
5 | addNovelty | Crea una carrera | `/` | POST | | | `bodyAddOrUpdateNovelty` | 
6 | updateNovelty | Actualiza una carrera por id | `/id` | PUT | `id` | | `bodyAddOrUpdateNovelty` |

```json
{
  "bodyAddOrUpdateNovelty": {
    "title": "Un título",
    "description": "Una descripción",
    "imgUrl": "Una url de una imagen", // Por validar
    "userId": "Un id válido Mongo de usuario"
  }
}
```
---

### Cursos `/api/courses`  
N° | Servicio | Acción |Ruta | Verbo | Parámetro | Consultas | Cuerpo
-- | -- | -- | -- | -- | -- | -- | --
1 | getCourses | Lista los cursos de forma paginada _(5 registros por defecto)_ | `/` | GET | | `from=0` `lot=5`
2 | getDeletedCourses | Lista los cursos borrados _(5 registros por defecto)_ | `/` | GET | | *`status=false` `from=0` `lot=5`
3 | getCoursesByStatus | Lista los noticias por estatus de forma paginada _(10 registros por defecto)_ | `/status` | GET | `status` | `from=0` `lot=5`
4 | getCourseById| Obtiene un curso por id | `/id` | GET | `id` | 
5 | addCourse| Crea un curso | `/` | POST | | | `bodyAddOrUpdateCourse` | 
6 | updateCourse| Actualiza un curso por id | `/id` | PUT | `id` | | `bodyAddOrUpdateCourse` |
7 | deleteCourse| Elimina un curso por id | `/id` | DELETE | `id` |

```json
{
  "bodyAddOrUpdateCourse": {
    "name": "Un nombre",
    "description": [
      {
        "id": "Un id válido Mongo de usuario"
      }
    ],
    "duration": 3
  }
}
```
---

### Carreras `/api/careers`  
N° | Servicio | Acción |Ruta | Verbo | Parámetro | Consultas | Cuerpo
-- | -- | -- | -- | -- | -- | -- | --
1 | getCareers | Lista las carreras de forma paginada _(5 registros por defecto)_ | `/` | GET | | `from=0` `lot=5`
2 | getDeletedCareers | Lista las carreras borradas _(5 registros por defecto)_ | `/` | GET | | *`status=false` `from=0` `lot=5`
3 | getCareerById | Obtiene una carrera por id | `/id` | GET | `id` | 
4 | addCareer | Crea una carrera | `/` | POST | | | `bodyAddOrUpdateCareer` | 
5 | updateCareer | Actualiza una carrera por id | `/id` | PUT | `id` | | `bodyAddOrUpdateCareer` |
6 | deleteCareer | Elimina una carrera por id | `/id` | DELETE | `id` |

```json
{
  "bodyAddOrUpdateCourse": {
    "name": "Un nombre",
    "cohort": "Año cohorte y número",
    "duration": 16,
    "maxCapacity": 30,
    "minCapacity": 15,
    "coursesList": [
      {
        "id": "Un id válido Mongo de curso"
      }
    ]
  }
}
```
---