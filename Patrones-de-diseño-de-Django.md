1) La normalización es un proceso de diseño de base de datos que elimina redundancias y asegura integridad referencial.  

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