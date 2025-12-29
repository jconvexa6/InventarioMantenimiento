# Hola Mundo - Flask App

Aplicación web simple "Hola Mundo" creada con Flask.

## 🚀 Ejecutar Localmente

```bash
# Instalar dependencias
pip install -r requirements.txt

# Ejecutar aplicación
python app.py
```

La aplicación estará disponible en: http://localhost:5000

## 🌐 Desplegar en Render

1. Sube tu código a GitHub/GitLab/Bitbucket
2. Ve a [Render Dashboard](https://dashboard.render.com/)
3. Crea un nuevo **Web Service**
4. Conecta tu repositorio
5. Configura:
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `gunicorn app:app`
6. ¡Listo! Render desplegará automáticamente tu aplicación

## 📁 Estructura

```
.
├── app.py              # Aplicación Flask
├── templates/
│   └── index.html     # Template HTML
├── requirements.txt    # Dependencias
├── Procfile           # Para Render
└── render.yaml        # Configuración de Render

```

