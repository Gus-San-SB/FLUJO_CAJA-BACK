# 🚀 Backend - Sistema de Flujo de Caja

Backend API REST desarrollado con **FastAPI** para el sistema de Flujo de Caja de Bolívar.

> **📦 Repositorio independiente** - Este es el repositorio del backend. El frontend está disponible en un repositorio separado.

## 🏗️ Estructura del Proyecto

```
BACKEND-FLUJO-DE_CAJA/
├── app/                    # 🚀 Aplicación principal
│   ├── api/               # REST endpoints
│   ├── core/              # Configuración y database
│   ├── models/            # Modelos SQLAlchemy
│   ├── schemas/           # Esquemas Pydantic
│   └── services/          # Lógica de negocio
├── tests/                 # 🧪 Tests organizados
│   ├── unit/             # Tests unitarios
│   ├── integration/      # Tests de integración
│   └── test_*.py         # Tests diversos
├── scripts/              # 🛠️ Scripts organizados
│   ├── setup/            # Configuración inicial
│   ├── maintenance/      # Mantenimiento y correcciones
│   ├── trm/              # Sistema TRM
│   ├── utils/            # Utilidades generales
│   ├── migrations/       # Migraciones de DB
│   └── tests/            # Scripts de prueba
├── tools/                # 🔧 Herramientas de verificación
├── docs/                 # 📚 Documentación técnica
├── config/               # ⚙️ Configuración Docker
│   └── docker-compose.yml
├── backups/              # 💾 Backups de base de datos
├── requirements.txt      # Dependencias Python
└── Dockerfile            # 🐳 Configuración Docker
```

## 🚀 Inicio Rápido

### Prerequisitos
- **Python** 3.8 o superior
- **PostgreSQL** 15 o superior
- **pip** para gestión de dependencias

### Instalación

```bash
# Clonar repositorio
git clone https://github.com/Gus-San-SB/FLUJO_CAJA-BACK.git
cd FLUJO_CAJA-BACK

# Crear entorno virtual
python -m venv .venv

# Activar entorno virtual
# Windows:
.venv\Scripts\activate
# Linux/Mac:
source .venv/bin/activate

# Instalar dependencias
pip install -r requirements.txt

# Configurar variables de entorno
cp .env.example .env
# Editar .env con tus credenciales

# Iniciar servidor
python run_server.py
```

El servidor estará disponible en `http://localhost:8000`

## 🧪 Ejecutar Tests

```bash
# Todos los tests
pytest

# Solo unitarios
pytest tests/unit/

# Con coverage
pytest --cov=app tests/

# Tests específicos
pytest tests/test_gmf_all.py
pytest tests/test_trm_manual.py
```

## 🐳 Docker

### Usando Docker Compose

```bash
cd config
docker-compose up -d
```

Esto iniciará:
- **PostgreSQL** en el puerto 5432
- **Backend API** en el puerto 8000

### Usando Docker directamente

```bash
docker build -t flujo-caja-backend .
docker run -p 8000:8000 flujo-caja-backend
```

## 📚 Documentación de API

Una vez iniciado el servidor, la documentación interactiva está disponible en:
- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`

## 🔧 Tecnologías Utilizadas

- **FastAPI** - Framework web moderno y rápido
- **SQLAlchemy** - ORM para Python
- **PostgreSQL** - Base de datos relacional
- **Pydantic** - Validación de datos
- **JWT** - Autenticación basada en tokens
- **Pytest** - Framework de testing
- **Alembic** - Migraciones de base de datos

## 📋 Características Principales

### 💰 Sistema TRM Automático
- Actualización diaria a las 19:00 (7 PM) hora Colombia
- Múltiples fuentes de datos
- Almacenamiento histórico con precisión DECIMAL(18,6)
- API REST para consulta por fecha, rango y valor actual

### 🔐 Autenticación y Autorización
- JWT tokens con roles diferenciados
- Middleware de autorización por endpoints
- Gestión segura de sesiones

### 🔍 Auditoría Completa
- Log detallado de todas las operaciones
- Trazabilidad de cambios con valores antes/después
- Filtros por usuario, fecha, módulo y acción

### 📊 Gestión de Flujo de Caja
- CRUD completo de transacciones
- Cálculo automático de GMF (4x1000)
- Proyecciones de saldo
- Conciliación contable
- Consolidado diario

## 🔗 Repositorio Relacionado

- **Frontend**: [FLUJO_CAJA-FRONT](https://github.com/Gus-San-SB/FLUJO_CAJA-FRONT)

## 📝 Variables de Entorno

Crea un archivo `.env` basado en `.env.example`:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/flujo_caja_db
SECRET_KEY=your-secret-key-here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

## 🤝 Contribuir

1. Fork el repositorio
2. Crea una rama para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. Commit tus cambios (`git commit -m 'feat: agregar nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](../LICENSE) para más detalles.

## 👤 Autor

**Gus-San-SB**
- Email: gustavo.sandoval@segurosbolivar.com

---

**Versión:** 1.0.0  
**Última actualización:** Diciembre 2025
