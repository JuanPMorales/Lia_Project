<p align="center">
  <img src="LIA/static/images/logo-lia-chat.png" alt="LIA Logo" width="200"/>
</p>

<h1 align="center">LIA - Asistente de Inteligencia Artificial</h1>

<p align="center">
  <strong>Proyecto Final - Tecnología en Análisis y Desarrollo de Software</strong><br>
  Servicio Nacional de Aprendizaje (SENA) - Colombia
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Django-5.2-092E20?style=flat-square&logo=django&logoColor=white" alt="Django"/>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/MySQL-8.x-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>
  <img src="https://img.shields.io/badge/Ollama-Latest-000000?style=flat-square" alt="Ollama"/>
</p>

---

## Tabla de Contenidos

- [Descripción General](#descripción-general)
- [Características Principales](#características-principales)
- [Stack Tecnológico](#stack-tecnológico)
- [Arquitectura del Proyecto](#arquitectura-del-proyecto)
- [Requisitos del Sistema](#requisitos-del-sistema)
- [Guía de Instalación](#guía-de-instalación)
- [Configuración](#configuración)
- [Manual de Uso](#manual-de-uso)
- [Equipo de Desarrollo](#equipo-de-desarrollo)
- [Información Académica](#información-académica)

---

## Descripción General

**LIA** (Asistente de Inteligencia Artificial) es una aplicación web conversacional desarrollada como proyecto de grado para el programa de Tecnología en Análisis y Desarrollo de Software del SENA.

La plataforma implementa un chatbot inteligente que utiliza modelos de inteligencia artificial para proporcionar respuestas contextualizadas y precisas. Entre sus capacidades destacan:

- **Procesamiento de Lenguaje Natural:** Comprensión y generación de respuestas en español de manera contextualizada.
- **Visión por Computadora:** Análisis e interpretación de imágenes mediante el modelo LLaVA.
- **Contexto Conversacional:** Persistencia del historial para mantener coherencia en las interacciones.
- **Respuestas en Tiempo Real:** Implementación de streaming para visualización progresiva de respuestas.

---

## Características Principales

### Sistema de Autenticación
- Registro de usuarios con validación de datos
- Autenticación segura mediante correo electrónico
- Recuperación de contraseña por email
- Gestión de perfil con imagen personalizable

### Motor de Conversación
- Generación de respuestas en tiempo real mediante streaming
- Historial de conversaciones categorizado cronológicamente
- Funcionalidades de gestión: renombrar y eliminar conversaciones
- Renderizado de código con resaltado de sintaxis

### Procesamiento de Imágenes
- Carga y análisis de imágenes adjuntas
- Descripción automática del contenido visual
- Compatibilidad con múltiples formatos de imagen

### Interfaz de Usuario
- Diseño responsivo adaptable a múltiples dispositivos
- Panel lateral con navegación por historial
- Experiencia de usuario optimizada para interacciones conversacionales

---

## Stack Tecnológico

### Backend

| Componente | Versión | Función |
|------------|---------|---------|
| Python | 3.x | Lenguaje de programación |
| Django | 5.2.1 | Framework web |
| MySQL | 8.x | Base de datos relacional |
| Ollama | Latest | Servidor de modelos de IA |

### Modelos de Inteligencia Artificial

| Modelo | Aplicación |
|--------|------------|
| OpenChat | Generación de respuestas textuales |
| LLaVA | Análisis y comprensión de imágenes |

### Frontend

| Tecnología | Función |
|------------|---------|
| HTML5 | Estructura semántica |
| CSS3 | Estilos y diseño responsivo |
| JavaScript | Lógica de cliente y comunicación asíncrona |
| Font Awesome | Sistema de iconografía |
| Prism.js | Resaltado de sintaxis |

### Dependencias

```
asgiref==3.8.1
Django==5.2.1
mysqlclient==2.2.7
pillow==11.2.1
sqlparse==0.5.3
tzdata==2025.2
wheel==0.45.1
whitenoise==6.9.0
requests==2.31.0
beautifulsoup4==4.12.3
```

---

## Arquitectura del Proyecto

```
LIA_Project/
│
├── LIA/
│   ├── chat/                       # Módulo de conversación
│   │   ├── migrations/
│   │   ├── models.py               # Modelos: Conversation, Message
│   │   ├── views.py                # Controladores del chat
│   │   ├── urls.py                 # Enrutamiento
│   │   └── ollama_client.py        # Cliente API de Ollama
│   │
│   ├── users/                      # Módulo de usuarios
│   │   ├── migrations/
│   │   ├── models.py               # Modelo de usuario extendido
│   │   ├── views.py                # Controladores de autenticación
│   │   ├── forms.py                # Formularios
│   │   └── urls.py                 # Enrutamiento
│   │
│   ├── LIA/                        # Configuración del proyecto
│   │   ├── settings.py
│   │   ├── urls.py
│   │   ├── wsgi.py
│   │   └── asgi.py
│   │
│   ├── static/                     # Recursos estáticos
│   │   ├── css/
│   │   ├── js/
│   │   └── images/
│   │
│   ├── templates/                  # Plantillas HTML
│   │   ├── home.html
│   │   ├── login.html
│   │   ├── register.html
│   │   └── profile.html
│   │
│   ├── media/                      # Archivos de usuario
│   │
│   └── manage.py
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Requisitos del Sistema

| Requisito | Versión Mínima | Enlace de Descarga |
|-----------|----------------|-------------------|
| Python | 3.8+ | [python.org](https://www.python.org/downloads/) |
| MySQL Server | 8.x | [mysql.com](https://dev.mysql.com/downloads/) |
| Ollama | Latest | [ollama.ai](https://ollama.ai/) |
| Git | 2.x | [git-scm.com](https://git-scm.com/downloads) |

---

## Guía de Instalación

### 1. Clonar el Repositorio

```bash
git clone https://github.com/josueSerna/LIA_Project.git
cd LIA_Project
```

### 2. Configurar Entorno Virtual

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux/macOS
source venv/bin/activate
```

### 3. Instalar Dependencias

```bash
pip install -r requirements.txt
```

### 4. Configurar Base de Datos

Ejecutar en MySQL:

```sql
CREATE DATABASE lia CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 5. Descargar Modelos de IA

```bash
ollama pull openchat
ollama pull llava
```

### 6. Ejecutar Migraciones

```bash
cd LIA
python manage.py migrate
```

### 7. Crear Usuario Administrador (Opcional)

```bash
python manage.py createsuperuser
```

### 8. Iniciar Servidor de Desarrollo

```bash
python manage.py runserver
```

Acceder a la aplicación en: `http://localhost:8000`

---

## Configuración

### Base de Datos

Archivo: `LIA/LIA/settings.py`

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'lia',
        'USER': 'usuario',
        'PASSWORD': 'contraseña',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

### Cliente de Ollama

Archivo: `LIA/chat/ollama_client.py`

```python
OLLAMA_API_URL = "http://localhost:11434/api/generate"
OLLAMA_MODEL = "openchat"
```

---

## Manual de Uso

1. **Registro:** Crear cuenta con correo electrónico y contraseña.
2. **Autenticación:** Iniciar sesión con las credenciales registradas.
3. **Nueva Conversación:** Seleccionar "Nuevo chat" en el panel lateral.
4. **Envío de Mensajes:** Escribir consulta y presionar Enter o el botón de envío.
5. **Análisis de Imágenes:** Adjuntar imagen mediante el botón correspondiente.
6. **Navegación:** Acceder al historial de conversaciones desde el panel lateral.
7. **Gestión:** Utilizar las opciones de renombrar o eliminar conversaciones.

---

## Equipo de Desarrollo

| Integrante | Rol |
|------------|-----|
| **Juan Pablo Morales Salazar** | Desarrollador Full Stack |
| **Josue Serna** | Desarrollador Full Stack |
| **Aldis Santamaria** | Desarrollador Full Stack |

---

## Información Académica

**Institución:** Servicio Nacional de Aprendizaje (SENA)

**Programa:** Tecnología en Análisis y Desarrollo de Software

**Tipo:** Proyecto de Grado

**Año:** 2025

**País:** Colombia

### Competencias Demostradas

- Desarrollo de aplicaciones web con arquitectura MVC
- Integración de servicios de inteligencia artificial
- Diseño de interfaces responsivas
- Administración de bases de datos relacionales
- Implementación de sistemas de autenticación
- Control de versiones con Git

---

<p align="center">
  <strong>Servicio Nacional de Aprendizaje - SENA</strong><br>
  Colombia, 2025
</p>
