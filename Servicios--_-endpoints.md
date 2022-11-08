Se recomienda mirar el cuadro resumen [formas de enviar y recibir datos en las peticiones](https://github.com/codigoc13/c13-app-back/wiki/Formas-de-enviar-y-recibir-datos-en-las-peticiones).

### Ruta raíz de cada entidad - modelo:

- Usuarios `/api/users`
- Artículos `/api/articles`
- Noticias `/api/novelties`
- Cursos `/api/courses`  
- Carreras `/api/careers`
- Cohortes `/api/cohorts`
- Autenticación `/api/auth`

### Tabla de servicios básicos

N° | Servicio | Verbo | Ruta | Parámetro | Consultas | Cuerpo
-- | -- | -- | -- | -- | -- | -- 
1 | create | POST |`/` | | | `entity` | 
2 | findAll | GET | `/` | | `from=0` `lot=10`
3 | update | PATCH | `/id` | `id` | | `entity` |
4 | delete | DELETE | `/id` | `id` |

##### _Todas las listas son paginadas con 10 unidades por defecto_

### Autenticación 

N° | Servicio | Verbo | Ruta | Parámetro | Consultas | Cuerpo
-- | -- | -- | -- | -- | -- | -- 
1 | login | POST | `/login` | | | `credentials`

### Tabla de servicios de búsqueda

N° | Servicio | Verbo | Ruta | Parámetro | Consultas | Cuerpo
-- | -- | -- | -- | -- | -- | -- 
1 | findByTerm | GET | `/term` | `term` | `from=0` `lot=10`
2 | findByCollectionByTerm | GET | `/collection/term` | `collection` `term` | `from=0` `lot=10`

##### _Todas las listas son paginadas con 10 unidades por defecto_


