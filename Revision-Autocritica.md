# Actividad 2 — Revisión autocrítica (Análisis Detallado)

---

## Usabilidad (UX)

### Aspectos que Cumplen
* **Navegación Intuitiva:** El sistema de rutas está bien estructurado y utiliza `PrivateRoute` para proteger el acceso a secciones restringidas.
* **Feedback Visual:** Hay interacciones claras para el usuario, como el sistema de "likes" en `VacanteDetalle.js`.
* La **paleta de colores y la tipografía** son elementos clave que aportan una estética limpia y profesional a la interfaz, lo que resulta en una experiencia de usuario más **agradable y cohesiva**.

### Aspectos a Mejorar
* **Falta de Validación en Tiempo Real:** Los formularios no validan los datos de entrada a medida que el usuario escribe, esperando hasta el envío (`submit`).
* **Sin Indicadores de Carga:** No se muestran `spinners` o `skeleton screens` durante las operaciones asíncronas, lo que puede dar la sensación de que la aplicación no responde.
* **Falta Breadcrumbs:** En vistas profundas, el usuario no tiene una guía visual (`breadcrumbs`) que le indique su ubicación dentro de la jerarquía del sitio.
* **Sin Sistema de Notificaciones:** Las acciones importantes (como postularse a una vacante) no generan notificaciones para confirmar el resultado.

### Aplicación de Inversión de Dependencias
* Se podrían crear **interfaces abstractas para los validadores de formularios**, permitiendo intercambiar reglas de validación (ej. validación en tiempo real vs. validación al `submit`) sin modificar los componentes del formulario.

---

## Compatibilidad

### Aspectos que Cumplen
* **Separación Backend/Frontend:** La arquitectura cliente-servidor con una API REST permite que múltiples clientes (web, móvil, etc.) consuman los datos.
* **Serializers DRF:** El uso de `serializers` en Django Rest Framework garantiza un formato de datos consistente (JSON) en las respuestas de la API.
* **Autenticación por Tokens:** El sistema de autenticación basado en tokens es un estándar compatible con una amplia variedad de tecnologías de frontend.

### Aspectos a Mejorar
* **Sin Versionado de API:** Las URLs de la API no incluyen un número de versión (ej. `/api/v1/`), lo que dificultará la introducción de cambios no retrocompatibles en el futuro.
* **Sin Documentación de API:** No existe una documentación generada automáticamente, lo que obliga a los desarrolladores de frontend a revisar el código del backend.
* **Dependencias Hardcodeadas:** Algunas URLs de la API están escritas directamente en el código del frontend en lugar de usar variables de entorno, dificultando el cambio entre entornos.

### Aplicación de Inversión de Dependencias
* Implementar **adaptadores que transformen la respuesta de la API**, de modo que si el formato de los datos cambia en el futuro, solo se modifica el adaptador y no todos los componentes que consumen esa información.

---

## Rendimiento

### Aspectos que Cumplen
* **Arquitectura Modular:** La separación del backend en `apps` de Django permite optimizar cada parte de forma aislada.
* **Sistema de Recomendaciones Eficiente:** El `TFIDFRecommender` utiliza algoritmos de procesamiento de texto optimizados para calcular las recomendaciones de manera rápida.

### Aspectos a Mejorar
* **Sin Paginación:** El componente `Vacantes.js` carga todas las vacantes de la base de datos en una sola petición, lo que es ineficiente y no escalable.
* **Queries N+1:** Es probable que algunas consultas al ORM no estén optimizadas con `select_related` o `prefetch_related`, generando múltiples consultas a la base de datos donde una sola sería suficiente.
* **Sin Índices de BD:** Las columnas de la base de datos que se usan frecuentemente para búsquedas o filtros pueden no tener índices, resultando en consultas lentas.
* **Sin Lazy Loading:** Los componentes de React se cargan todos al inicio en lugar de usar carga diferida (`lazy loading`) para las rutas o componentes que no son visibles inmediatamente.

### Aplicación de Inversión de Dependencias
* Implementar una **abstracción para la paginación**, permitiendo cambiar entre diferentes tipos de paginación (por número de página, por cursor) según las necesidades del endpoint.

---

## Seguridad

### Aspectos que Cumplen
* **Autenticación por Token:** Se utiliza un sistema robusto definido en `auth_strategies.py` para gestionar el acceso de los usuarios.
* **Control de Permisos:** La lógica de negocio valida correctamente los roles; por ejemplo, solo los reclutadores pueden crear vacantes.
* **Ownership Validation:** En `VacanteDetalle.js` se verifica que un usuario solo pueda editar las vacantes que le pertenecen.
* **Rutas Protegidas:** El componente `PrivateRoute` en el frontend controla eficazmente el acceso a las vistas que requieren autenticación.

### Aspectos a Mejorar
* **Tokens Sin Expiración:** Los tokens de acceso no tienen una fecha de caducidad, o esta es muy larga, y no hay un sistema de `refresh tokens`.
* **Falta CSRF Protection:** Los formularios que realizan acciones de estado (POST, PUT, DELETE) podrían no estar protegidos contra ataques de falsificación de solicitudes entre sitios.
* **Sin Sanitización de Entrada:** Los datos enviados por los usuarios no se están limpiando (`sanitizing`), lo que podría permitir ataques de Cross-Site Scripting (XSS).
* **Passwords Sin Política:** No se exigen requisitos mínimos de complejidad para las contraseñas de los usuarios.
* **Sin Logging de Seguridad:** No se registran eventos de seguridad importantes, como intentos de inicio de sesión fallidos, lo que dificulta la auditoría.

### Aplicación de Inversión de Dependencias
* Implementar **validadores de seguridad como componentes inyectables**, permitiendo añadir o quitar reglas (sanitización, validación de permisos) de forma desacoplada.

---
