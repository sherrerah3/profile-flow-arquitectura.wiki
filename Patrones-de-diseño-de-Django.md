# Normalización y Vistas CRUD en Jobs

## **Normalización**

### **Problema Original**

Inicialmente, el modelo `Job` contenía atributos repetidos como:  

- `company_name`  
- `location_name`  
- `category_name`  

Esto generaba **inconsistencias**: la misma empresa o ubicación podía escribirse de forma distinta en diferentes vacantes, dificultando búsquedas y mantenimiento.

---

### **Solución Aplicada**

Se aplicó el proceso de **normalización de datos**, creando modelos independientes:  

- **Company** → almacena información única de empresas.  
- **Location** → define ubicaciones únicas (ciudad, país).  
- **Category** → clasifica las vacantes.  
- **Job** → ahora tiene **llaves foráneas** hacia Company, Location y Category.  

```python
# jobs/models.py
class Company(models.Model):
    name = models.CharField(max_length=255)

class Location(models.Model):
    city = models.CharField(max_length=100)
    country = models.CharField(max_length=100)

class Category(models.Model):
    name = models.CharField(max_length=100)

class Job(models.Model):
    title = models.CharField(max_length=255)
    description = models.TextField()
    company = models.ForeignKey(Company, on_delete=models.CASCADE)
    location = models.ForeignKey(Location, on_delete=models.CASCADE)
    category = models.ForeignKey(Category, on_delete=models.CASCADE)
````

**Beneficios:**

* Elimina redundancia y errores tipográficos.
* Facilita consultas y estadísticas (ej. “todas las vacantes en Bogotá”).
* Garantiza consistencia de los datos en todo el sistema.

---

## **Vistas CRUD en Jobs**

### **Descripción**

Se implementaron vistas **CRUD (Create, Read, Update, Delete)** para administrar el ciclo de vida de las vacantes.
Estas vistas utilizan **serializers** y el ORM de Django para interactuar con los modelos normalizados.

---

### **Operaciones Soportadas**

#### **1. Crear Vacante (Create)**

```http
POST /vacantes/
{
  "title": "Backend Developer",
  "description": "Experiencia en Django",
  "company": {"name": "TechCorp"},
  "location": {"city": "Bogotá", "country": "Colombia"},
  "category": {"name": "Software"}
}
```

Permite a administradores o reclutadores registrar nuevas vacantes.

---

#### **2. Listar Vacantes (Read)**

```http
GET /vacantes/
```

Devuelve todas las vacantes disponibles con información de empresa, ubicación y categoría.

---

#### **3. Modificar Vacante (Update)**

```http
PUT /vacantes/1/
{
  "title": "Senior Backend Developer"
}
```

Actualiza los detalles de una vacante existente.

---

#### **4. Eliminar Vacante (Delete)**

```http
DELETE /vacantes/1/
```

Elimina definitivamente una vacante de la base de datos.

---

## **Beneficios Obtenidos**

### **1. Mantenibilidad**

* Datos consistentes y organizados en tablas normalizadas.
* Separación clara entre entidades (Job, Company, Location, Category).

### **2. Escalabilidad**

* Fácil agregar nuevos campos o relaciones sin romper el modelo.
* Consultas optimizadas y relaciones reutilizables.

### **3. Flexibilidad**

* API expone operaciones CRUD completas.
* Compatible con cualquier frontend o cliente que consuma `/vacantes/`.

### **4. Testabilidad**

* CRUD probados de manera independiente.
* Validaciones en serializers aseguran integridad de datos.

---

**Conclusión:**
La **normalización** mejoró la consistencia y calidad de los datos, mientras que las **vistas CRUD** proporcionan una API robusta para gestionar vacantes, asegurando un sistema más limpio, escalable y fácil de mantener.