# 🤝 Sistema de Gestión de Voluntarios

Sistema de administración de voluntarios y eventos comunitarios desarrollado con Django, con interfaz cyberpunk dark en tonos verde lima.

![Screenshot del Sistema]([screenshot.png](https://github.com/CR-Rivcon/M7_AE6_ABPRO_Cristopher_Rivera/blob/main/static/images/SistemaVol.png))

## 📋 Características

- ✅ Registro y gestión de voluntarios
- ✅ Creación y administración de eventos
- ✅ Asignación de voluntarios a eventos
- ✅ CRUD completo para voluntarios y eventos
- ✅ Interfaz moderna con tema cyberpunk
- ✅ Panel de administración de Django

## 🚀 Tecnologías

- Python 3.x
- Django 5.2.8
- SQLite
- HTML/CSS

## 📦 Instalación

1. Clonar el repositorio:
```bash
git clone https://github.com/CR-Rivcon/M7_AE6_ABPRO_Cristopher_Rivera.git
cd M7_AE6_ABPRO_Cristopher_Rivera
```

2. Crear y activar entorno virtual:
```bash
python -m venv .venv
.venv\Scripts\Activate.ps1  # Windows PowerShell
```

3. Instalar dependencias:
```bash
pip install -r requirements.txt
```

4. Ejecutar migraciones:
```bash
python manage.py migrate
```

5. Crear superusuario (opcional):
```bash
python manage.py createsuperuser
```

6. Iniciar servidor:
```bash
python manage.py runserver
```

7. Abrir en navegador: `http://127.0.0.1:8000`

## 📁 Estructura del Proyecto

```
M7_AE6_ABPRO_Cristopher_Rivera/
├── config/              # Configuración del proyecto Django
├── voluntarios/         # Aplicación principal
│   ├── models.py       # Modelos Voluntario y Evento
│   ├── views.py        # Vistas CRUD
│   ├── urls.py         # Rutas de la aplicación
│   └── admin.py        # Configuración del admin
├── templates/          # Plantillas HTML
│   ├── base.html      # Template base
│   ├── index.html     # Dashboard
│   ├── eventos/       # Templates de eventos
│   └── voluntarios/   # Templates de voluntarios
├── static/            # Archivos estáticos
│   └── images/
├── db.sqlite3         # Base de datos
└── manage.py          # Script de gestión Django
```

## 🎨 Características de la Interfaz

- Tema dark cyberpunk con tonos verde lima (#00ff88)
- Tipografía monospace para look técnico
- Bordes neón y efectos visuales
- Responsive design
- Navegación intuitiva

## 📝 Modelos

### Voluntario
- Nombre
- Email (único)
- Teléfono
- Fecha de registro

### Evento
- Título
- Descripción
- Fecha
- Voluntarios asignados (ManyToMany)

## 👤 Autor

**Cristopher Rivera**

## 📄 Licencia

Este proyecto fue desarrollado como parte de una actividad educativa.
