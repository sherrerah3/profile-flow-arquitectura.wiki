````markdown
# Inversión de Dependencias (DIP) - Aplicación en Jobs

## **Descripción del Principio**

La **Inversión de Dependencias (Dependency Inversion Principle - DIP)** es un principio de la arquitectura de software que establece que:  

- Los **módulos de alto nivel** (lógica de negocio) **no deben depender** directamente de los **módulos de bajo nivel** (implementaciones específicas).  
- Ambos deben depender de **abstracciones** (interfaces, contratos, modelos abstractos).  

En otras palabras: **el código de negocio no debe romperse si cambiamos la implementación de la base de datos, la vista o los controladores.**

---

## **Problema Resuelto**

### **Antes (Código Acoplado):**

```python
# jobs/views.py - ANTES
from django.db import connection

def job_list(request):
    # Dependencia directa de SQL y base de datos
    cursor = connection.cursor()
    cursor.execute("SELECT * FROM jobs_job")
    jobs = cursor.fetchall()
    return JsonResponse({"jobs": jobs})
````

**Problemas:**

* Alto acoplamiento con la base de datos.
* Difícil de testear (requiere siempre DB real).
* Si cambia la estructura de la tabla, todo el código debe modificarse.
* Viola **DIP** (depende de bajo nivel).

---

### **Después (Aplicación DIP con Modelos):**

```python
# jobs/views.py - DESPUÉS
from .models import Job
from .serializers import JobSerializer
from rest_framework.response import Response
from rest_framework.decorators import api_view

@api_view(["GET"])
def job_list(request):
    # Depende de abstracción (ORM/Modelos), no de DB concreta
    jobs = Job.objects.all()
    serializer = JobSerializer(jobs, many=True)
    return Response(serializer.data)
```

**Beneficios:**

* La vista depende de **abstracciones (Modelos)** en lugar de SQL duro.
* Si cambia el motor de base de datos (SQLite → PostgreSQL), el código sigue funcionando.
* Más fácil de testear (mock de `Job.objects`).
* Cumple el principio de **bajo acoplamiento**.

---

## **Casos de Uso Soportados**

### **1. Listar Vacantes**

```http
GET /vacantes/
```

Obtiene todas las vacantes usando `Job.objects.all()` sin tocar la base de datos directamente.

### **2. Crear Vacante**

```http
POST /vacantes/
{
  "title": "Backend Developer",
  "company": "TechCorp",
  "location": {"city": "Bogotá", "country": "Colombia"},
  "category": {"name": "Software"}
}
```

Crea un nuevo registro a través de modelos y serializers, sin SQL manual.

### **3. Modificar Vacante**

```http
PUT /vacantes/1/
{
  "title": "Backend Developer Senior",
  "company": "TechCorp"
}
```

Actualiza campos de la vacante con ORM en lugar de SQL directo.

---

## **Beneficios Obtenidos**

### **1. Mantenibilidad**

* Separación clara entre vistas y almacenamiento de datos.
* Los controladores trabajan con modelos, no con tablas SQL.

### **2. Escalabilidad**

* Posibilidad de cambiar motor de base de datos sin reescribir vistas.
* Reutilización de abstracciones (`Job`, `Category`, `Location`).

### **3. Testabilidad**

* Fácil de mockear consultas (`Job.objects`) en pruebas unitarias.
* No depende de DB real en los tests.

### **4. Flexibilidad**

* Compatible con cualquier backend de Django (SQLite, PostgreSQL, MySQL).
* El sistema evoluciona sin romper la lógica de negocio.

---

**Conclusión:**
La aplicación del **Principio de Inversión de Dependencias (DIP)** en `jobs` desacopló las vistas de la base de datos concreta, haciendo el código más **flexible, escalable y fácil de mantener**, alineado con buenas prácticas de arquitectura de software.
