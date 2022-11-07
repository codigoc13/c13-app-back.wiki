Se recomienda mirar el cuadro resumen [formas de enviar y recibir datos en las peticiones](https://github.com/codigoc13/c13-app-back/wiki/Formas-de-enviar-y-recibir-datos-en-las-peticiones).

### Ruta raíz de cada entidad - modelo:

- Usuarios `/api/users`
- Artículos `/api/articles`
- Noticias - `/api/novelties`
- Cursos `/api/courses`  
- Carreras `/api/careers`  

### Tabla de servicios
Cada una de las anteriores entidades contiene la siguiente tabla de endpoints:

N° | Servicio |Ruta | Verbo | Parámetro | Consultas | Cuerpo
-- | -- | -- | -- | -- | -- | -- 
1 | create | `/` | POST | | | `entity` | 
2 | findAll | `/` | GET | | `from=0` `lot=10`
3 | update | `/id` | PATCH | `id` | | `entity` |
4 | delete | `/id` | DELETE | `id` |
5 | findByTerm | `/term` | GET | `term` | `from=0` `lot=10`

##### _Todas las listas son paginadas con 10 unidades por defecto_
---

### Autenticación `/api/auth`

N° | Servicio |Ruta | Verbo | Parámetro | Consultas | Cuerpo
-- | -- | -- | -- | -- | -- | -- 
1 | login | `/login` | POST | | | `credentials`
---


