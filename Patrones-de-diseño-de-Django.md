1) **Normalizacion** 

### Problema original
Inicialmente, el modelo Job contenía atributos repetidos como:
- company_name
- location_name  
- category_name

Esto podía generar inconsistencias si el mismo nombre se escribía de forma distinta en diferentes vacantes.

### Solución aplicada
Se crearon modelos independientes:
- Company → almacena información única de empresas.  
- Location → define ubicaciones únicas.  
- Job → ahora tiene llaves foráneas a Company y Location.

2) **Vistas CRUD**

Se implementaron vistas CRUD (Create, Read, Update, Delete) para manejar el ciclo de vida de las vacantes.

### Vistas principales

- Create → permite a administradores o usuarios autorizados registrar nuevas vacantes.  
- Read → listado de vacantes disponibles (`/vacantes/`).  
- Update → modificar detalles de una vacante ya registrada.  
- Delete → eliminar una vacante de la base de datos.