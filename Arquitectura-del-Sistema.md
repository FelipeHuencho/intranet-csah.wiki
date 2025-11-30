#Arquitectura del Sistema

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
