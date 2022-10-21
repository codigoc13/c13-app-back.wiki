## Cuadro resumen de las formas de ingreso de datos en las peticiones

Forma | Ubicación en la petición `request`| Acceso en el código | Ejemplo
-- | -- | -- | -- 
Parámetro - Segmento | Va después del último `/` | `req.param` | `url/api/users/id`
Consulta | Después `?`. Varios con `&` | `req.query` | `url/api/users?num=123&sta=true`
Cuerpo de la petición | JSON que se manda con la petición | `req.body` | `{"name": "Andrés", "year": 2022}`