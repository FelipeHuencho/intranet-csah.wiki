La arquitectura del **Proyecto APT – Intranet Académica** está diseñada para ser **modular, escalable y mantenible**, siguiendo buenas prácticas de desarrollo modernas. El objetivo es asegurar que el sistema pueda crecer, integrarse con nuevas herramientas y soportar un flujo continuo de usuarios sin comprometer rendimiento ni seguridad.


##  Visión General de la Arquitectura

El sistema se compone de tres capas principales:

1. **Frontend (Interfaz)**  
2. **Backend (Lógica de negocio)**  
3. **Base de Datos (Persistencia)**  
4. **Servicios en la nube (AWS)**

Estas capas trabajan juntas para entregar una plataforma estable, segura y flexible para el uso interno del colegio.



##  1. Frontend

La interfaz actual se basa en:

- **HTML / CSS / JavaScript Vanilla**
- Plantillas dinámicas generadas por **Django Templates**
- Formularios seguros usando el sistema de CSRF de Django

Funciones principales:

- Formularios interactivos para alumnos, profesores y administradores  
- Páginas de consulta y edición de información  
- Interfaz clara y optimizada para uso en laboratorio o administración  

Futuras mejoras posibles:

- Migración progresiva a un framework moderno (React, Vue, Svelte)
- Implementación de componentes reutilizables
- PWA para uso desde teléfonos



##  2. Backend (Lógica de Negocio)

El backend está desarrollado en **Django**, utilizando su arquitectura MTV (Model–Template–View).

Componentes principales:

###  **Modelos (M)**
Representan las entidades centrales del proyecto:

- Alumnos  
- Apoderados  
- Profesores  
- Cursos  
- Matrículas  
- Pagos  
- Asignaturas  
- Relaciones alumno–curso–profesor  

###  **Views (V)**
Alojando la lógica de negocio:

- Manejo de peticiones HTTP (GET, POST, PUT, DELETE)
- Validaciones
- Procesos de registro y actualización
- Generación de contraseñas automáticas
- Gestión de permisos (admin – profesor – apoderado)

###  **Templates (T)**
Proveen la capa visual para los usuarios registrados.


##  3. Base de Datos (AWS RDS)

La base de datos está alojada en **AWS lightsail (PostgreSQL)**, proporcionando:

- Alta disponibilidad  
- Backups automáticos  
- Escalabilidad vertical  
- Seguridad en el acceso a datos  
- Integración directa con Django

Esquema general:

- Tablas para usuarios (extendiendo Django Auth)
- Tablas académicas (cursos, asignaturas, alumnos)
- Tablas administrativas (pagos, mensualidades, matrículas)
- Relaciones many-to-many según el modelo escolar


## 4. Servicios en la Nube (AWS)

El proyecto podría incluir o ya utiliza los siguientes servicios:

### **AWS RDS**
Base de datos principal del proyecto.

### **AWS S3** *(opcional/futuro)*
Para almacenar documentos, fotos o respaldos externos.

### **AWS EC2 / Elastic Beanstalk** *(futuro)*
Para el despliegue en producción del backend.

### **AWS IAM**
Control de permisos y accesos seguros a los recursos del proyecto.



##  Seguridad del Sistema

La arquitectura aplica las siguientes prácticas:

- Cifrado de contraseñas con PBKDF2 (Django)
- Tokens únicos para recuperación de contraseñas
- CSP y CSRF activado
- Acceso a datos restringido por roles
- Variables sensibles en `.env` (API keys, credenciales BD)
- Conexiones HTTPS en entornos productivos



##  Flujo General de Datos

1. El usuario (admin/profesor/apoderado) envía una solicitud desde el navegador.  
2. Django recibe la solicitud y ejecuta la lógica correspondiente.  
3. El backend consulta o actualiza la base PostgreSQL en AWS.  
4. La respuesta vuelve al frontend como HTML o JSON.  
5. Se actualiza la interfaz del usuario.  


## 📁 Estructura del Proyecto (Simplificada)

```
project/
│
├── app/
│   ├── models/        # Modelos del sistema
│   ├── views/         # Lógica de negocio
│   ├── templates/     # Interfaz de usuario
│   ├── forms/         # Formularios Django
│   └── urls.py        # Rutas
│
├── static/            # Archivos CSS, JS e imágenes
├── settings.py        # Configuración del proyecto
├── manage.py
└── requirements.txt   # Dependencias
```



##  Escalabilidad Futura

La arquitectura está pensada para ampliarse fácilmente:

- Modularización por aplicaciones (alumnos, pagos, asignaturas, etc.)  
- Microservicios para tareas específicas (por ejemplo, notificaciones)  
- Integración con API externas (correo, reportes)  
- Contenerización con Docker  
- CI/CD para despliegue automatizado  



Esta arquitectura permite que el sistema crezca sin comprometer rendimiento, manteniendo orden, seguridad y claridad en el desarrollo.
