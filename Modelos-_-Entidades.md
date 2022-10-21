## Se listan los modelos - entidades y sus características
**Importante:** Todos los **modelos - entidades** tienen el campo `id` tipo _ObjectId_ generado por defecto por la librería que se usará, [Mongoose](https://mongoosejs.com/).

---

### **Artículo** `article`  
Los artículos son los medios para contar quiénes somos. 

```js
{
  tittle: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
  userId: {
    type: ObjectId,
  },
  status: {
    type: Boolean,
    required: true,
    default: true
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
---

### **Usuario** `user`  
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
  typeDocument: {
    type: String,
    required: true,
  },
  username: {
    type: String,
    required: true,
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
  status: {
    type: Boolean,
    required: true,
    default: true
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
  title: {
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
  userId: { //autor
    type: ObjectId,
    required: true,
  },
  status: {
    type: Boolean,
    required: true,
    default: true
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
  // cohorte
  cohort: {
    type: String,
    required: true,
  },
  // Por semana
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
  coursesList: {
    type: Array,
    required: true,
  },
  status: {
    type: Boolean,
    required: true,
    default: true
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
  listCareer: {
    type: Array, // Lista de objectid career
    required: true,
  },
  // Duración semanas
  duration: {
    type: Number,
    required: true,
  },
  status: {
    type: Boolean,
    required: true,
    default: true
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