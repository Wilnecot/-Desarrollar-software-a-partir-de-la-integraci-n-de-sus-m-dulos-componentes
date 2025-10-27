# Proyecto Web – Evidencia GA8-220501096-AA1-EV01

## 🐝 Sistema de Gestión de Apiarios

Aplicación web completa para la gestión de apiarios, colmenas e inspecciones, desarrollada con arquitectura moderna y patrones de diseño profesionales.

### 🏗️ Arquitectura

Monorepo (npm workspaces) con:
- **Frontend**: React 18 + Vite + React Router
- **Backend**: Node.js + Express + Prisma ORM
- **Base de Datos**: PostgreSQL 16
- **Contenedores**: Docker + Docker Compose
- **CI/CD**: GitHub Actions
- **Testing**: Node.js Test Runner

---

## 📋 Requisitos del Sistema

- Node.js 18+
- Docker Desktop
- Git
- npm 9+

---

## 🚀 Inicio Rápido

### 1. Clonar el repositorio
```bash
git clone <repository-url>
cd plantilla_proyecto_web_ga8_2025-10-27_2230
```

### 2. Configurar variables de entorno
```bash
# Copiar archivos de ejemplo
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env
```

### 3. Instalar dependencias
```bash
npm install
```

### 4. Iniciar base de datos
```bash
docker compose up -d db
```

### 5. Ejecutar migraciones de Prisma
```bash
cd apps/api
npx prisma migrate dev
npx prisma generate
cd ../..
```

### 6. Iniciar servidores de desarrollo
```bash
# Terminal 1 - API
npm run dev:api

# Terminal 2 - Web
npm run dev:web
```

### 7. Acceder a la aplicación
- **Frontend**: http://localhost:5173
- **API**: http://localhost:3000
- **Health Check**: http://localhost:3000/health
- **Prisma Studio**: `npm run prisma:studio` (desde apps/api)

---

## 📁 Estructura del Proyecto

```
.
├── apps/
│   ├── api/                    # Backend (Node.js + Express)
│   │   ├── prisma/
│   │   │   └── schema.prisma   # Esquema de base de datos
│   │   └── src/
│   │       ├── config/         # Configuraciones (DB, JWT)
│   │       ├── controllers/    # Controladores HTTP
│   │       ├── services/       # Lógica de negocio
│   │       ├── repositories/   # Acceso a datos (Repository Pattern)
│   │       ├── middlewares/    # Middlewares (Auth, Validation, Error)
│   │       ├── validators/     # Esquemas Zod (DTOs)
│   │       ├── routes/         # Definición de rutas
│   │       ├── app.js          # Configuración de Express
│   │       └── server.js       # Punto de entrada
│   └── web/                    # Frontend (React + Vite)
│       └── src/
│           ├── components/     # Componentes reutilizables
│           ├── pages/          # Páginas de la aplicación
│           ├── services/       # Servicios API
│           ├── context/        # Context API (Auth)
│           └── main.jsx        # Punto de entrada
├── docs/                       # Documentación
│   ├── hu.md                   # Historias de usuario
│   ├── casos_de_uso.md         # Casos de uso detallados
│   ├── arquitectura.md         # Decisiones arquitectónicas
│   ├── metodologia.md          # Metodología de desarrollo
│   ├── mapa_navegacion.md      # Mapa de navegación
│   ├── ambientes.md            # Configuración de ambientes
│   ├── diagrama_clases.puml    # Diagrama de clases UML
│   ├── diagrama_paquetes.puml  # Diagrama de paquetes UML
│   └── diagrama_componentes.puml # Diagrama de componentes UML
├── .github/
│   └── workflows/
│       └── ci.yml              # Pipeline de CI/CD
├── docker-compose.yml          # Orquestación de contenedores
└── package.json                # Configuración del monorepo
```

---

## 🧪 Testing

### Ejecutar todas las pruebas
```bash
npm test
```

### Pruebas con cobertura
```bash
cd apps/api
npm test
```

### Pruebas en modo watch
```bash
cd apps/api
npm run test:watch
```

### Tipos de pruebas implementadas
- ✅ Pruebas unitarias de servicios
- ✅ Pruebas de validación (Zod schemas)
- ✅ Pruebas de integración de API

---

## 🏛️ Patrones de Diseño Implementados

### Backend
- **Repository Pattern**: Abstracción de acceso a datos
- **Service Layer**: Lógica de negocio separada
- **DTO Pattern**: Validación con Zod
- **Dependency Injection**: Inyección de dependencias
- **Middleware Pattern**: Autenticación, validación, errores
- **Singleton**: Prisma Client

### Frontend
- **Component Pattern**: Componentes reutilizables
- **Context API**: Gestión de estado global (Auth)
- **Custom Hooks**: Lógica reutilizable
- **Protected Routes**: Control de acceso
- **Service Layer**: Abstracción de llamadas API

---

## 🔒 Seguridad

- ✅ **JWT**: Autenticación basada en tokens
- ✅ **RBAC**: Control de acceso basado en roles (ADMIN, TECHNICIAN, READER)
- ✅ **Helmet**: Headers de seguridad HTTP
- ✅ **CORS**: Configuración de orígenes permitidos
- ✅ **Rate Limiting**: Protección contra ataques de fuerza bruta
- ✅ **Bcrypt**: Hash de contraseñas
- ✅ **Validación**: Zod para validación de entrada
- ✅ **SQL Injection**: Prevención con Prisma ORM

---

## 📚 Scripts Disponibles

### Raíz del proyecto
```bash
npm run dev:web          # Iniciar frontend
npm run dev:api          # Iniciar backend
npm run build:web        # Build frontend
npm run build:api        # Build backend
npm test                 # Ejecutar todas las pruebas
npm run lint             # Linting de código
```

### Backend (apps/api)
```bash
npm run dev              # Servidor de desarrollo
npm test                 # Pruebas con cobertura
npm run test:watch       # Pruebas en modo watch
npm run prisma:generate  # Generar cliente Prisma
npm run prisma:migrate   # Ejecutar migraciones
npm run prisma:studio    # Abrir Prisma Studio
```

### Frontend (apps/web)
```bash
npm run dev              # Servidor de desarrollo
npm run build            # Build para producción
npm run preview          # Preview del build
```

---

## 🌐 API Endpoints

### Autenticación
- `POST /api/auth/register` - Registrar usuario
- `POST /api/auth/login` - Iniciar sesión
- `GET /api/auth/profile` - Obtener perfil (requiere auth)

### Apiarios
- `GET /api/apiaries` - Listar apiarios (requiere auth)
- `GET /api/apiaries/:id` - Obtener apiario (requiere auth)
- `POST /api/apiaries` - Crear apiario (solo ADMIN)
- `PUT /api/apiaries/:id` - Actualizar apiario (solo propietario)
- `DELETE /api/apiaries/:id` - Eliminar apiario (solo propietario)

---

## 👥 Roles y Permisos

| Funcionalidad | ADMIN | TECHNICIAN | READER |
|---------------|-------|------------|--------|
| Ver apiarios | ✅ | ✅ | ✅ |
| Crear apiarios | ✅ | ❌ | ❌ |
| Editar apiarios | ✅ (propios) | ❌ | ❌ |
| Eliminar apiarios | ✅ (propios) | ❌ | ❌ |
| Registrar inspecciones | ✅ | ✅ | ❌ |
| Ver inspecciones | ✅ | ✅ | ✅ |

---

## 📊 Modelo de Datos

### Entidades principales
- **User**: Usuarios del sistema
- **Apiary**: Apiarios
- **Hive**: Colmenas
- **Inspection**: Inspecciones de colmenas

### Relaciones
- User 1:N Apiary (un usuario administra múltiples apiarios)
- Apiary 1:N Hive (un apiario contiene múltiples colmenas)
- Hive 1:N Inspection (una colmena tiene múltiples inspecciones)
- User 1:N Inspection (un usuario realiza múltiples inspecciones)

---

## 🔧 Tecnologías y Librerías

### Backend
- Express 4.19 - Framework web
- Prisma 5.9 - ORM
- Zod 3.22 - Validación de esquemas
- JWT - Autenticación
- Bcrypt - Hash de contraseñas
- Helmet - Seguridad HTTP
- CORS - Control de acceso
- Rate Limit - Limitación de peticiones

### Frontend
- React 18 - Librería UI
- Vite 5 - Build tool
- React Router 6 - Enrutamiento
- Axios - Cliente HTTP

### DevOps
- Docker - Contenedores
- PostgreSQL 16 - Base de datos
- GitHub Actions - CI/CD

---

## 📖 Documentación Adicional

- [Historias de Usuario](docs/hu.md)
- [Casos de Uso](docs/casos_de_uso.md)
- [Arquitectura y Patrones](docs/arquitectura.md)
- [Metodología de Desarrollo](docs/metodologia.md)
- [Mapa de Navegación](docs/mapa_navegacion.md)
- [Configuración de Ambientes](docs/ambientes.md)
- [Diagramas UML](docs/) - Ver archivos .puml

---

## 🤝 Contribución

Este proyecto sigue la metodología Scrum y convenciones de Conventional Commits. Ver [metodologia.md](docs/metodologia.md) para más detalles.

---

## 📝 Licencia

Proyecto educativo - SENA 2025
