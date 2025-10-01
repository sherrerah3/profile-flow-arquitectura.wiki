# Factory Pattern - Documentación de Implementación

## **Descripción del Patrón**

El **Factory Pattern** es un patrón de diseño creacional que proporciona una interfaz para crear objetos sin especificar sus clases concretas. En nuestro caso, lo utilizamos para crear diferentes estrategias de autenticación de forma dinámica.

## **Problema Resuelto**

### **Antes (Código Hardcodeado):**

```python
# users/views.py - ANTES
class LoginView(APIView):
    def post(self, request):
        # Estrategia hardcodeada
        auth_strategy = UsernamePasswordAuthStrategy()
        # ...
```

**Problemas:**

- Viola el principio Abierto/Cerrado
- Difícil agregar nuevas estrategias
- Código poco flexible
- Acoplamiento fuerte

### **Después (Factory Pattern):**

```python
# users/views.py - DESPUÉS
class LoginView(APIView):
    def post(self, request):
        # Estrategia dinámica via Factory
        auth_type = request.data.get('auth_type', 'username_password')
        auth_strategy = AuthStrategyFactory.create_strategy(auth_type)
        # ...
```

**Beneficios:**

- Cumple principio Abierto/Cerrado
- Fácil agregar nuevas estrategias
- Código flexible y extensible
- Bajo acoplamiento

## **Casos de Uso Soportados**

### **1. Autenticación por Username**

```json
{
  "auth_type": "username",
  "username": "usuario123",
  "password": "mi_contraseña"
}
```

### **2. Autenticación por Email**

```json
{
  "auth_type": "email",
  "email": "usuario@email.com",
  "password": "mi_contraseña"
}
```

### **3. Estrategia por Defecto**

```json
{
  "username": "usuario123",
  "password": "mi_contraseña"
}
```

## **Beneficios Obtenidos**

### **1. Mantenibilidad:**

- Código más limpio y organizado
- Responsabilidades bien separadas
- Fácil de entender y modificar

### **2. Escalabilidad:**

- Agregar nuevas estrategias sin breaking changes
- Soporte futuro para OAuth, JWT, 2FA, etc.
- API consistente independiente de la estrategia

### **3. Testabilidad:**

- Factory fácil de mockear en tests
- Tests independientes por estrategia
- Validación completa del patrón

### **4. Flexibilidad:**

- Cliente decide qué estrategia usar
- Configuración dinámica
- Soporte para múltiples autenticaciones

---

**Conclusión:** El Factory Pattern ha mejorado significativamente la flexibilidad y mantenibilidad del sistema de autenticación, permitiendo evolución futura sin impacto en código existente.


# Observer Pattern - Sistema de Notificaciones de Likes

## **Descripción del Patrón**

El **Observer Pattern** es un patrón de diseño comportamental que define una dependencia uno-a-muchos entre objetos, de modo que cuando un objeto cambia de estado, todos sus observadores son notificados automáticamente.

En nuestro caso, lo utilizamos para notificar automáticamente cuando ocurren eventos relacionados con likes.

## **Problema Resuelto**

### **Antes (Código Acoplado):**

```python
# interactions/views.py - ANTES
def perform_create(self, serializer):
    interaction = serializer.save(user=self.request.user)

    # Lógica hardcodeada y acoplada
    if interaction.interaction_type == 'like':
        send_notification(...)  # Acoplado
        update_statistics(...)  # Acoplado
        invalidate_cache(...)   # Acoplado
```

**Problemas:**

- Alto acoplamiento entre componentes
- Difícil agregar nuevas funcionalidades
- Viola principio de responsabilidad única
- Código difícil de testear

### **Después (Observer Pattern):**

```python
# interactions/views.py - DESPUÉS
def perform_create(self, serializer):
    interaction = serializer.save(user=self.request.user)

    if interaction.interaction_type == 'like':
        # Observer Pattern - Desacoplado
        like_subject = get_like_subject()
        like_subject.notify_like_created(like_data)
```

**Beneficios:**

- Bajo acoplamiento entre componentes
- Fácil agregar nuevos observadores
- Cada observador tiene una responsabilidad única
- Código fácil de testear y mantener

## **Casos de Uso Implementados**

### **1. Notificaciones a Reclutadores**

```python
class NotificationObserver(LikeObserver):
    def on_like_created(self, like_data):
        # Notifica al reclutador cuando alguien da like
        user_name = like_data['user_name']
        job_title = like_data['job_title']
        print(f" ¡{user_name} le dio like a '{job_title}'!")
```

### **2. Estadísticas en Tiempo Real**

```python
class StatisticsObserver(LikeObserver):
    def on_like_created(self, like_data):
        total_likes = like_data['total_likes']
        if total_likes >= 5:
            print(f" ¡Vacante POPULAR! ({total_likes} likes)")
```

### **3. Cache de Recomendaciones**

```python
class RecommendationObserver(LikeObserver):
    def on_like_created(self, like_data):
        user_id = like_data['user_id']
        print(f"Actualizando recomendaciones para usuario {user_id}")
```

## **Beneficios Obtenidos**

### **1. Desacoplamiento:**

- Views no conocen implementaciones específicas
- Observadores independientes entre sí
- Fácil testing por separado

### **2. Escalabilidad:**

- Agregar nuevos observadores sin breaking changes
- Soporte futuro para webhooks, emails, analytics
- Arquitectura preparada para microservicios

### **3. Mantenibilidad:**

- Cada observador tiene una responsabilidad
- Fácil debug y monitoreo
- Código limpio y organizado

### **4. Extensibilidad:**

- Diferentes tipos de eventos (views, applications, etc.)
- Observadores condicionales
- Prioridades y filtros

---

**Conclusión:** El Observer Pattern ha desacoplado efectivamente el sistema de likes, permitiendo que múltiples componentes reaccionen automáticamente a eventos sin conocerse entre sí, facilitando el mantenimiento y la extensión futura del sistema.
