## Endpoints solicitados por el frontend

Carreras - `career`
Endpoint | Ruta | Verbo
-- | -- | --
getCareers | `/api/careers/` | GET
getCareerById | `/api/careers/id` | GET
addCareer | `/api/careers/` | POST
updateCareer| `/api/careers/id` | PUT
deleteCareer | `/api/careers/id` | DELETE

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