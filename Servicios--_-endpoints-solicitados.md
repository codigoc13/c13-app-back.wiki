# Servicios - endpoints
Se recomienda mirar el cuadro resumen [formas de enviar y recibir datos en las peticiones](https://github.com/codigoc13/c13-app-back/wiki/Formas-de-enviar-y-recibir-datos-en-las-peticiones).

### Usuarios `/api/users`

N° | Servicio | Acción |Ruta | Verbo | Parámetro | Consultas (con * son obligatorias) | Cuerpo
-- | -- | -- | -- | -- | -- | -- | --
1 | getUsers | Lista los usuarios | `/` | GET | | `from=0` `lot=10`
2 | getDeletedUsers | Lista los usuarios borrados | `/` | GET | | *`status=false` `from=0` `lot=10`
3 | getUsersByRole | Lista los usuarios por rol | `/role` | GET | `role` | `from=0` `lot=10`
4 | getUsersByCareer | Lista los usuarios por carrera | `/career` | GET | `career` | `from=0` `lot=10`
5 | getUsersByCourse | Lista los usuarios por curso | `/course` | GET | `course` | `from=0` `lot=10`
6 | getCurrentUser | Obtiene el usuario logueado | `/logged` | GET |
7 | getUserById | Obtiene un usuario por id | `/id` | GET | `id`
8 | getUserByDocNum | Obtiene un usuario por número de documento | `/docNum` | GET | `docNum`
9 | addUser | Crea un usuario | `/` | POST | | | `user` | 
10 | updateUser | Actualiza un usuario por id | `/id` | PUT | `id` | | `user` |
11 | deleteUser | Elimina un usuario por id | `/id` | DELETE | `id` |

_* Todas las listas son paginadas con 10 unidades por defecto_

```json
{
  "user": {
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
1 | getArticles| Lista los artículos | `/` | GET | | `from=0` `lot=5`
2 | getDeletedArticles | Lista los artículos borrados | `/` | GET | | *`status=false` `from=0` `lot=5`
3 | getArticleById| Obtiene un artículo por id | `/id` | GET | `id` | 
4 | addArticle| Crea un artículo | `/` | POST | | | `article` | 
5 | updateArticle| Actualiza un artículo por id | `/id` | PUT | `id` | | `article` |
6 | deleteArticle| Elimina un artículo por id | `/id` | DELETE | `id` |

_* Todas las listas son paginadas con 5 unidades por defecto_

```json
{
  "article": {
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
1 | getNovelties | Lista las noticias  | `/` | GET | | `from=0` `lot=5`
2 | getDeletedNovelties | Lista las noticias borradas | `/` | GET | | *`status=false` `from=0` `lot=5`
3 | getNoveltyById | Obtiene una noticia por id | `/id` | GET | `id`
4 | addNovelty | Crea una carrera | `/` | POST | | | `novelty` | 
5 | updateNovelty | Actualiza una carrera por id | `/id` | PUT | `id` | | `novelty` |

_* Todas las listas son paginadas con 5 unidades por defecto_

```json
{
  "novelty": {
    "title": "Un título",
    "description": "Una descripción",
    "imgUrl": "Una url de una imagen", // Por validar
    "userId": "Un id válido Mongo de usuario"
  }
}
```
---

### Cursos `/api/courses`  
N° | Servicio | Acción |Ruta | Verbo | Parámetro | Consultas (con * son obligatorias) | Cuerpo
-- | -- | -- | -- | -- | -- | -- | --
1 | getCourses | Lista los cursos | `/` | GET | | `from=0` `lot=5`
2 | getDeletedCourses | Lista los cursos borrados | `/` | GET | | *`status=false` `from=0` `lot=5`
3 | getCourseById | Obtiene un curso por id | `/id` | GET | `id` |
4 | addCourse| Crea un curso | `/` | POST | | | `course` | 
5 | updateCourse| Actualiza un curso por id | `/id` | PUT | `id` | | `course` |
6 | deleteCourse| Elimina un curso por id | `/id` | DELETE | `id` |

_* Todas las listas son paginadas con 5 unidades por defecto_

```json
{
  "course": {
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
N° | Servicio | Acción |Ruta | Verbo | Parámetro | Consultas (con * son obligatorias) | Cuerpo
-- | -- | -- | -- | -- | -- | -- | --
1 | getCareers | Lista las carreras | `/` | GET | | `from=0` `lot=5`
2 | getDeletedCareers | Lista las carreras borradas | `/` | GET | | *`status=false` `from=0` `lot=5`
3 | getCareerById | Obtiene una carrera por id | `/id` | GET | `id` | 
4 | addCareer | Crea una carrera | `/` | POST | | | `career` | 
5 | updateCareer | Actualiza una carrera por id | `/id` | PUT | `id` | | `career` |
6 | addUsersToCareerById | Agrega usuarios a una carrera por id | `/addUsers/id` | PATCH | `id` | | `users` |
7 | removeUsersToCareerById | Remueve usuarios de una carrera por id | `/removeUsers/id` | PATCH | `id` | | `users` |
8 | addCoursesToCareerById | Agrega cursos a una carrera por id | `/addCourses/id` | PATCH | `id` | | `courses` |
9 | removeCoursesToCareerById | Remueve cursos de una carrera por id | `/removeCourses/id` | PATCH | `id` | | `courses` |
10 | deleteCareer | Elimina una carrera por id | `/id` | DELETE | `id` |

_* Todas las listas son paginadas con 5 unidades por defecto_

```json
{
  "career": {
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
```json
{
  "users": [
    {
      "id": "Un id válido Mongo de usuario"
    },
    {
      "id": "Otro id válido Mongo de usuario"
    }
  ]
}
```
```json
{
  "courses": [
    {
      "id": "Un id válido Mongo de curso"
    },
    {
      "id": "Otro id válido Mongo de curso"
    }
  ]
}
```

---