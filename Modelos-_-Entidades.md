**Importante:** Todos los **modelos - entidades** tienen el campo `id` tipo _ObjectId_ generado por defecto por la librería que se usará, [Mongoose](https://mongoosejs.com/).

La realización de los servicios básicos estará a cargo de cada equipo.

### Usuario `user`  
```js
const { Schema, model } = require('mongoose')

const UserSchema = Schema({
  name: {
    type: String,
    required: [true, 'El nombre es requerido'],
  },
  lastName: {
    type: String,
    required: [true, 'El apellido es requerido'],
  },
  username: {
    type: String,
    required: [true, 'El nombre de usuario - nickname es requerido'],
  },
  avatarUrl: {
    type: String,
  },
  typeDocument: {
    type: String,
    required: [true, 'El tipo de documento es requerido'],
    // enum: ['C.C', 'T.I', 'C.E],
  },
  numberDocument: {
    type: String,
    required: [true, 'El número de documento es requerido'],
    unique: true,
  },
  address: {
    type: String,
    required: [true, 'La dirección es requerida'],
  },
  phoneNumbers: {
    type: [String],
    required: [true, 'Al menos un número de contacto es requerido'],
  },
  email: {
    type: String,
    required: [true, 'El correo electrónico es requerido'],
    unique: true,
  },
  password: {
    type: String,
    required: [true, 'La contraseña es requerida'],
  },
  role: {
    type: String,
    required: [true, 'El rol es requerido'],
    // enum: ['ADMIN_ROLE', 'STUDENT_ROLE'],
  },
  status: {
    type: Boolean,
    required: true,
    default: true,
  },
  createdAt: {
    type: Date,
    required: true,
  },
  updateAt: {
    type: Date,
  },
})

module.exports = model('User', UserSchema)
```
---

### Artículo `article`  
Los artículos son los medios para contar quiénes somos. 

```js
const { Schema, model } = require('mongoose')

const ArticleSchema = Schema({
  title: {
    type: String,
    required: [true, 'El título es requerido'],
  },
  description: {
    type: String,
    required: [true, 'La descripción es requerida'],
  },
  imgUrl: {
    type: String,
  },
  user: {
    type: Schema.Types.ObjectId,
    ref: 'User',
    required: true,
  },
  status: {
    type: Boolean,
    required: true,
    default: true,
  },
  createdAt: {
    type: Date,
    required: true,
  },
  updateAt: {
    type: Date,
  },
})

module.exports = model('Article', ArticleSchema)
```
---

### Noticia `novelty`  
Se le asignó el nombre _novelty_ ya que la palabra [new](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/new) es reservada en el lenguaje `JS`.
```js
const { Schema, model } = require('mongoose')

const NoveltySchema = Schema({
  title: {
    type: String,
    required: [true, 'El título es requerido'],
  },
  description: {
    type: String,
    required: [true, 'La descripción es requerida'],
  },
  imgUrl: {
    type: String,
  },
  user: {
    type: Schema.Types.ObjectId,
    ref: 'User',
    required: true,
  },
  status: {
    type: Boolean,
    required: true,
    default: true,
  },
  createdAt: {
    type: Date,
    required: true,
  },
  updateAt: {
    type: Date,
  },
})

module.exports = model('Novelty', NoveltySchema)
```
---

### Curso `course`
```js
const { Schema, model } = require('mongoose')

const CourseSchema = Schema({
  name: {
    type: String,
    required: [true, 'El nombre es requerido'],
  },
  description: {
    type: String,
    required: [true, 'La descripción es requerida'],
  },
  duration: {
    type: Number,
    required: [true, 'La duración es requerida'],
    // medida de tiempo: semanas
  },
  maxCapacity: {
    type: Number,
    required: [true, 'La capacidad máxima es requerida'],
  },
  minRequired: {
    type: Number,
    required: [true, 'El mínimo es requerido '],
  },
  imgUrl: {
    type: String,
  },
  user: {
    type: Schema.Types.ObjectId,
    ref: 'User',
    required: true,
  },
  status: {
    type: Boolean,
    required: true,
    default: true,
  },
  createdAt: {
    type: Date,
    required: true,
  },
  updateAt: {
    type: Date,
  },
})

module.exports = model('Course', CourseSchema)
```  
---

### Carrera `career`  
```js
const { Schema, model } = require('mongoose')

const CareerSchema = Schema({
  name: {
    type: String,
    required: [true, 'El nombre es requerido'],
  },
  description: {
    type: String,
    required: [true, 'La descripción es requerida'],
  },
  duration: {
    type: Number,
    required: [true, 'La duración es requerida'],
    // medida de tiempo: semanas
  },
  maxCapacity: {
    type: Number,
    required: [true, 'La capacidad máxima es requerida'],
  },
  minRequired: {
    type: Number,
    required: [true, 'El mínimo es requerido '],
  },
  imgUrl: {
    type: String,
  },
  courses: {
    type: [Schema.Types.ObjectId],
    ref: 'Course',
  },
  user: {
    type: Schema.Types.ObjectId,
    ref: 'User',
    required: true,
  },
  status: {
    type: Boolean,
    required: true,
    default: true,
  },
  createdAt: {
    type: Date,
    required: true,
  },
  updateAt: {
    type: Date,
  },
})

module.exports = model('Career', CareerSchema)
```
---
### Cohorte `cohort`  
```js
const { Schema, model } = require('mongoose')

const CohortSchema = Schema({
  code: {
    type: String,
    required: true,
    // Combinación automática de año, carrera, etc. Por afinar.
  },
  description: {
    type: String,
  },
  duration: {
    type: Number,
    required: [true, 'La duración es requerida'],
    // medida de tiempo: semanas
  },
  quantity: {
    type: Number,
    required: [true, 'La cantidad es requerida'],
  },
  imgUrl: {
    type: String,
  },
  careers: {
    type: [Schema.Types.ObjectId],
    ref: 'Career',
  },
  participants: {
    type: [Schema.Types.ObjectId],
    ref: 'User',
  },
  user: {
    type: Schema.Types.ObjectId,
    ref: 'User',
    required: true,
  },
  status: {
    type: Boolean,
    required: true,
    default: true,
  },
  createdAt: {
    type: Date,
    required: true,
  },
  updateAt: {
    type: Date,
  },
})

module.exports = model('Cohort', CohortSchema)
```