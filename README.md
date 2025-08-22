# FastAPI User Management API

API REST para gestión de usuarios desarrollada con FastAPI y PostgreSQL.

## Características

- ✅ CRUD completo para usuarios
- ✅ Conexión a PostgreSQL con SQLAlchemy
- ✅ Validación de datos con Pydantic
- ✅ Documentación automática con Swagger UI
- ✅ Manejo de errores HTTP

## Requisitos Previos

- Python 3.8+
- PostgreSQL 12+
- pip (gestor de paquetes de Python)

## Instalación

### 1. Clonar o descargar el proyecto

```bash
cd JUAN_CARABALI_AA5_EV05
```

### 2. Crear entorno virtual (recomendado)

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 4. Configurar PostgreSQL

1. Crear una base de datos en PostgreSQL:
```sql
CREATE DATABASE fastapi_db;
```

2. Editar la URL de conexión en `database.py`:
```python
DATABASE_URL = "postgresql://tu_usuario:tu_contraseña@localhost:5432/fastapi_db"
```

## Ejecución

### Iniciar el servidor

```bash
uvicorn main:app --reload
```

El servidor estará disponible en: http://localhost:8000

### Documentación API

- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

## Endpoints API

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/users` | Obtener todos los usuarios |
| GET | `/api/users/{id}` | Obtener usuario por ID |
| POST | `/api/users` | Crear nuevo usuario |
| PUT | `/api/users/{id}` | Actualizar usuario |
| DELETE | `/api/users/{id}` | Eliminar usuario |

## Ejemplos de Uso

### Crear usuario
```bash
curl -X POST "http://localhost:8000/api/users" \
     -H "Content-Type: application/json" \
     -d '{"name": "Juan Pérez", "email": "juan@example.com"}'
```

### Obtener todos los usuarios
```bash
curl -X GET "http://localhost:8000/api/users"
```

### Obtener usuario por ID
```bash
curl -X GET "http://localhost:8000/api/users/1"
```

### Actualizar usuario
```bash
curl -X PUT "http://localhost:8000/api/users/1" \
     -H "Content-Type: application/json" \
     -d '{"name": "Juan Carlos Pérez"}'
```

### Eliminar usuario
```bash
curl -X DELETE "http://localhost:8000/api/users/1"
```

## Estructura del Proyecto