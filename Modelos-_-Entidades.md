# Se listan los modelos - entidades y sus características

- **Noticia:** `novelty`  
Se le asignará este nombre ya que la palabra _new_ es reservada en el lenguaje JS.
```js
// novelty
{
  // id generado automáticamente por la BD
  id: { 
    type: ObjectId,
    required: true,
  },
  tittle: {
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
  imgUrl: {
    type: Datetime,
    required: true,
  },
  author: {
    type: String,
    required: true,
  },
  created_at: {
    type: Datetime,
    required: true,
  },
  modified_at: {
    type: Datetime,
    required: true,
  },
}
```

- **Carrera:** `career `  
```js
// career
{
  // Generado automáticamente por la BD
  id: {
    type: ObjectId,
    required: true,
  },
  name: {
    type: String,
    required: true,
  },
  // TODO: confirmar
  idProm: {
    type: String,
  },
  duration: {
    type: Number,
    required: true,
  },
  maxCapacity: {
    type: Number,
    required: true,
  },
  minCapacity: {
    type: Number,
    required: true,
  },
  // Validar, esto sería una consulta
  currentQtyStudents: {
    type: Number,
    required: true,
  },
  coursesList: {
    type: Array,
    required: true,
  },
  created_at: {
    type: Datetime,
    required: true,
  },
  modified_at: {
    type: Datetime,
    required: true,
  },
}
```
- **Usuario:** `user`  
```js
{
  // Generado automáticamente por la BD
  id: {
    type: ObjectId,
    required: true,
  },
  fullname: {
    type: String,
    required: true,
  },
  documentNumber: {
    type: String,
    required: true,
  },
  typeNumber: {
    type: String,
    required: true,
  },
  // Confirmar 
  username: {
    type: String,
    required: true,
    //example: ceo@example.com
  },
  role: {
    type: String,
    required: true,
  },
  address: {
    type: String,
    required: true,
  },
  avatar_url: {
    type: String,
    required: true,
  },
  email: {
    type: String,
    required: true,
  },
  notification_email: {
    type: Booelan,
    required: true,
  },
  status: {
    type: Boolean,
    required: true,
  },
  // ¿A qué nos referimos con esto?
  timezone: {
    type: Datetimeoffset,
    required: true,
  },
  created_at: {
    type: Datetime,
    required: true,
  },
  modified_at: {
    type: Datetime,
    required: true,
  },
}
```
- **Curso - módulo:** `course`

```js
{
  // Generado automáticamente por la BD
  id: {
    type: ObjectId,
    required: true,
  },
  name: {
    type: String,
    required: true,
  },
  idCareer: {
    type: ObjectId,
    required: true,
  },
  // ¿Duración en qué?
  duration: {
    type: Number,
    required: true,
  },
  maxCapacity: {
    type: Number,
    required: true,
  },
  minCapacity: {
    type: Number,
    required: true,
  },
  // Validar, esto sería una consulta
  currentQtyStudents: {
    type: Number,
    required: true,
  },
  created_at: {
    type: Datetime,
    required: true,
  },
  modified_at: {
    type: Datetime,
    required: true,
  },
}
```  
- **Artículo:** `article`

```js
{
  id: {
    type: ObjectId,
    required: true,
  },
  tittle: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
}
