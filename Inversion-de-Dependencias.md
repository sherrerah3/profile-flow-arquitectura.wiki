La **Inversión de Dependencias** es un principio de la arquitectura de software que establece que:
- Los **módulos de alto nivel** (lógica de negocio) **no deben depender** directamente de los **módulos de bajo nivel** (implementaciones específicas).
- Ambos deben depender de **abstracciones** (interfaces, contratos, modelos abstractos).

### Aplicación en Jobs
En el contexto de **Jobs**:
- Las vistas y controladores no acceden directamente a la base de datos.  
- Se usan **Modelos** como abstracciones (`Job`, `Company`, `Keywords`, `Location`), de manera que si cambia el motor de base de datos o la estructura interna, las vistas siguen funcionando.
- Ejemplo: una vista que lista vacantes depende del modelo `Job` y no de consultas SQL directas.