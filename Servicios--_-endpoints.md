Se recomienda mirar el cuadro resumen [formas de enviar y recibir datos en las peticiones](https://github.com/codigoc13/c13-app-back/wiki/Formas-de-enviar-y-recibir-datos-en-las-peticiones).

### Usuarios `/api/users`

N° | Servicio |Ruta | Verbo | Parámetro | Consultas | Cuerpo
-- | -- | -- | -- | -- | -- | -- 
1 | findAll | `/` | GET | | `from=0` `lot=10`
2 | findByTerm | `/term` | GET | `term` | `from=0` `lot=10`
2 | create| `/` | POST | | | `user` | 
3 | update | `/id` | PATCH | `id` | | `user` |
4 | delete | `/id` | DELETE | `id` |

##### _Todas las listas son paginadas con 10 unidades por defecto_
---

### Autenticación `/api/auth`

N° | Servicio |Ruta | Verbo | Parámetro | Consultas | Cuerpo
-- | -- | -- | -- | -- | -- | -- 
1 | login | `/login` | POST | | | `credentials`
---

### Artículos `/api/articles`

N° | Servicio |Ruta | Verbo | Parámetro | Consultas | Cuerpo
-- | -- | -- | -- | -- | -- | -- 
1 | findAll| `/` | GET | | `from=0` `lot=5`
2 | findByTerm | `/term` | GET | `term` | `from=0` `lot=5`
3 | create | `/` | POST | | | `article` | 
4 | aupdate| `/id` | PUT | `id` | | `article` |
5 | delete| `/id` | DELETE | `id` |

##### _* Todas las listas son paginadas con 5 unidades por defecto_
---

### Noticias - `/api/novelties`
N° | Servicio |Ruta | Verbo | Parámetro | Consultas | Cuerpo
-- | -- | -- | -- | -- | -- | --
1 | findAll | `/` | GET | | `from=0` `lot=5`
2 | findByTerm| `/term` | GET | `term` | `from=0` `lot=5`
3 | add | `/` | POST | | | `novelty` | 
4 | update | `/id` | PUT | `id` | | `novelty` |
5 | delete | `/id` | DELETE | `id` | | `novelty` |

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
```json
{
  "returnedNovelty": {
    "created_at": 123246543213,
    "description": "Una descripción",
    "id": "un id válido de Mongo",
    "imgUrl": "La url de la imagen en cloudinary",
    "modified_at": 456132465462,
    "title": "Un título",
    "userId": "Un id válido Mongo de usuario"
  }
}
```
---

### Cursos `/api/courses`  
N° | Servicio |Ruta | Verbo | Parámetro | Consultas (con * son obligatorias) | Cuerpo
-- | -- | -- | -- | -- | -- | --
1 | findAll| `/` | GET | | `from=0` `lot=5`
2 | findById | `/term` | GET | `term` | `from=0` `lot=5`
3 | create| `/` | POST | | | `course` | 
4 | update| | `/id` | PUT | `id` | | `course` |
5 | delete | | `/id` | DELETE | `id` |

##### _* Todas las listas son paginadas con 5 unidades por defecto_
---

### Carreras `/api/careers`  
N° | Servicio |Ruta | Verbo | Parámetro | Consultas (con * son obligatorias) | Cuerpo
-- | -- | -- | -- | -- | -- | --
1 | findAll | `/` | GET | | `from=0` `lot=5`
2 | findByterm | `/term` | GET | `term` | 
3 | create | `/` | POST | | | `career` | 
4 | update | `/id` | PUT | `id` | | `career` |
5 | delete | `/id` | DELETE | `id` |

##### _* Todas las listas son paginadas con 5 unidades por defecto_
