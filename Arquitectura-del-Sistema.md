#  Arquitectura del Sistema

La arquitectura del **Proyecto APT – Intranet Académica** está diseñada para ser **modular, escalable y mantenible**, siguiendo buenas prácticas de desarrollo modernas. Su objetivo es asegurar que el sistema pueda crecer, integrarse con nuevas herramientas y soportar un flujo continuo de usuarios sin comprometer rendimiento ni seguridad.



##  Visión General de la Arquitectura

El sistema se compone de **cuatro capas principales**:

1. **Frontend (Interfaz)**  
2. **Backend (Lógica de negocio)**  
3. **Base de Datos (Persistencia)**  
4. **Servicios en la nube (AWS)**  

Todas estas capas trabajan juntas para entregar una plataforma estable, segura y flexible para el uso interno del colegio.



##  1. Frontend

La interfaz actual está construida mediante:

- **HTML / CSS / JavaScript Vanilla**
- Plantillas dinámicas generadas por **Django Templates**
- Formularios seguros usando protección **CSRF**

Funciones principales:

- Formularios para alumnos, profesores y administradores  
- Páginas para consulta y edición de información  
- Interfaz clara y optimizada para uso administrativo  

Posibles mejoras futuras:

- Migración progresiva a React, Vue o Svelte  
- PWA para acceso desde dispositivos móviles  
- Componentes reutilizables  



##  2. Backend (Lógica de Negocio)

El backend está desarrollado en **Django**, siguiendo la arquitectura **MTV (Model–Template–View)**.

### **Modelos**
Representan las entidades principales del sistema:

- Alumnos  
- Apoderados  
- Profesores  
- Cursos  
- Asignaturas  
- Matrículas  
- Pagos  
- Relaciones alumno–curso–profesor  

### **Views**
Manejan la lógica central:

- Peticiones HTTP (GET, POST, PUT, DELETE)  
- Validaciones  
- Registro y edición de información  
- Generación de contraseñas automáticas  
- Control de permisos por rol  

### **Templates**
Responsables de la capa visual del sistema.


##  3. Base de Datos (AWS Lightsail – PostgreSQL)

La base de datos se aloja en **AWS Lightsail (instancia PostgreSQL)**, entregando:

- Alta disponibilidad  
- Backups automáticos  
- Buen rendimiento para carga académica  
- Integración estable con Django  
- Acceso seguro mediante parámetros de red  

Estructura general:

- Tablas de usuarios (basadas en Django Auth)
- Tablas académicas (alumnos, profesores, cursos, asignaturas)
- Tablas administrativas (pagos, mensualidades, matrículas)
- Relaciones many-to-many ajustadas al modelo escolar


##  4. Servicios en la Nube (AWS)

Servicios actuales y proyectados:

### **AWS Lightsail**
- Hospedaje del backend  
- Hospedaje de la base de datos PostgreSQL  
- Firewall y políticas de red  
- DNS opcional

### **AWS S3 (opcional/futuro)**
Para almacenamientos de documentos, imágenes o respaldos.

### **AWS IAM**
Roles y permisos para acceder a los recursos del proyecto.



##  Seguridad del Sistema

Medidas aplicadas:

- Cifrado de contraseñas con PBKDF2 (Django)
- Tokens únicos para recuperación de claves
- CSRF y CSP activados
- Control de acceso por roles (admin, profesor, apoderado)
- Variables sensibles gestionadas en `.env`
- Conexiones HTTPS en producción
- Firewall configurado en Lightsail



##  Flujo General de Datos

1. El usuario envía una solicitud desde su navegador.  
2. Django recibe la petición y ejecuta la lógica correspondiente.  
3. El backend consulta o modifica datos en PostgreSQL (Lightsail).  
4. Se envía la respuesta al navegador (HTML o JSON).  
5. La interfaz se actualiza según el resultado.  



##  Estructura del Proyecto (Simplificada)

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

La arquitectura permite crecer sin complicaciones:

- Modularización por aplicaciones (alumnos, pagos, matrículas, etc.)  
- Microservicios en el futuro (por ejemplo, notificaciones)  
- API REST para más integración  
- Docker + contenedores  
- CI/CD para despliegues automatizados  
- Uso de S3 o CloudFront para archivos estáticos  



Esta arquitectura garantiza estabilidad, seguridad y capacidad de crecimiento para el sistema académico del colegio.
