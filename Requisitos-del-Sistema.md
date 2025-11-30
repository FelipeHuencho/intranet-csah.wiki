

Esta sección define los requisitos necesarios para instalar, ejecutar y mantener el **Proyecto APT – Intranet Académica**, asegurando que funcione correctamente tanto en entornos de desarrollo como en producción.



##  1. Requisitos de Hardware

### **Servidor (Producción)**
- **CPU:** 2–4 núcleos  
- **RAM:** 4–8 GB  
- **Almacenamiento:** 40 GB SSD (mínimo)  
- **Red:** Conexión estable y segura hacia AWS RDS  
- **Recomendación:** Instancia EC2 t3.medium o superior  

### **Equipo de Desarrollo**
- **CPU:** 2 núcleos  
- **RAM:** 4 GB  
- **Almacenamiento:** 10 GB libres  
- **Sistema operativo:** Windows, macOS o Linux



##  2. Requisitos de Software

### **Backend**
- **Python 3.10 o superior**  
- **Django 4.x+**  
- **pip** para gestión de dependencias  
- **venv** o entorno virtual recomendado  

### **Frontend**
- Navegador moderno:  
  - Chrome  
  - Edge  
  - Firefox  
- HTML5, CSS3 y JavaScript

### **Base de Datos**
- **PostgreSQL 14+** (Local o en AWS RDS)
- Herramientas recomendadas:
  - pgAdmin / DBeaver / TablePlus

### **Control de versiones**
- **Git 2.40+**
- Cuenta en GitHub con acceso al repositorio



##  3. Requisitos para Producción (AWS)

### **AWS RDS**
- Motor: PostgreSQL  
- Seguridad:
  - VPC configurada  
  - Acceso permitido solo desde el backend  
  - Parámetros de tiempo de espera ajustados  

### **EC2 / Elastic Beanstalk** (opcional)
- Ubuntu 22.04 LTS o Amazon Linux  
- Nginx o Apache  
- Certificado SSL (Let’s Encrypt recomendado)

### **Variables de entorno necesarias**
- `DB_HOST`
- `DB_PORT`
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
- `SECRET_KEY`
- `DEBUG`
- `ALLOWED_HOSTS`



##  4. Dependencias del Proyecto

Las dependencias se instalan mediante:

```bash
pip install -r requirements.txt
```

Dependencias típicas del proyecto:

- **Django**
- **psycopg2** (conexión PostgreSQL)
- **python-dotenv**
- **Pillow** (si se usan imágenes)
- **django-crispy-forms** (opcional)
- **djangorestframework** (si incluye API REST)


##  5. Requisitos de Seguridad

- Conexiones cifradas mediante **HTTPS**
- Accesos restringidos por roles
- Almacenamiento de contraseñas en formato cifrado (Django PBKDF2)
- Manejo seguro de variables sensibles en `.env`
- Reglas de firewall configuradas para:
  - Puerto 443 (HTTPS)
  - Puerto 80 (solo redirección)
  - Puerto de PostgreSQL accesible solo desde backend



##  6. Requisitos Operacionales

- Automatización de migraciones con:
  ```bash
  python manage.py migrate
  ```
- Backups automáticos en AWS RDS  
- Logs organizados en el servidor (Nginx/Django)  
- Tareas periódicas (cron o Celery) para procesos futuros  
- Acceso administrable mediante el panel `/admin/`



##  7. Requisitos Documentales

- README en el repositorio  
- Wiki del proyecto (este documento)  
- Historial de tareas en Trello u otro gestor  
- Diagramas del modelo de datos y arquitectura  
- Manual para nuevos desarrolladores



Este conjunto de requisitos garantiza que el sistema pueda instalarse, mantenerse y escalar sin problemas en los distintos entornos donde se utilice.
