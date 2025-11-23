# TRESESENTA - MAPA 360

Red social para descubrir lugares autenticos de Mexico. Los usuarios pueden crear "pins" de lugares que han visitado, dar likes, comentar y compartir ubicaciones.

## Estructura del Proyecto

```
Tresesenta/
├── backend/          # API REST con Node.js + Express
├── frontend/         # App React + Vite
├── database/         # Schema SQL para PostgreSQL
├── mobile/           # (En desarrollo) App movil
├── docs/             # Prototipos HTML originales
└── README.md         # Este archivo
```

## Stack Tecnologico

### Backend
- **Node.js** + **Express.js**
- **PostgreSQL** (DigitalOcean Managed Database)
- **JWT** para autenticacion
- **bcrypt** para hash de passwords
- **Multer** para subida de imagenes

### Frontend
- **React 18** + **Vite**
- **React Router DOM** para navegacion
- **Leaflet** + **React-Leaflet** para mapas
- **Lucide React** para iconos
- **Axios** para peticiones HTTP
- **CSS Custom Properties** (sin frameworks CSS)

### Base de Datos
- PostgreSQL 15+
- Hosted en DigitalOcean

---

## Instalacion y Setup

### Pre-requisitos
- Node.js 18+
- npm o yarn
- Acceso a la base de datos PostgreSQL

### 1. Clonar el repositorio
```bash
git clone <URL_DEL_REPO>
cd Tresesenta
```

### 2. Configurar Backend
```bash
cd backend
npm install
```

Crear archivo `.env` en `/backend`:
```env
# Base de datos PostgreSQL (DigitalOcean)
DB_HOST=tu-host.db.ondigitalocean.com
DB_PORT=25060
DB_NAME=defaultdb
DB_USER=doadmin
DB_PASSWORD=tu-password
DB_SSL=true

# JWT
JWT_SECRET=tu-secret-key-super-segura

# Puerto
PORT=3000
```

Iniciar servidor:
```bash
npm run dev
```
El backend corre en `http://localhost:3000`

### 3. Configurar Frontend
```bash
cd frontend
npm install
npm run dev
```
El frontend corre en `http://localhost:5173`

---

## Arquitectura del Backend

### Estructura de carpetas
```
backend/
├── config/
│   └── db.js              # Conexion a PostgreSQL
├── controllers/
│   ├── authController.js  # Login, register
│   ├── pinsController.js  # CRUD de pins
│   └── ...
├── middleware/
│   └── auth.js            # Verificacion JWT
├── routes/
│   ├── auth.js            # /api/auth/*
│   ├── pins.js            # /api/pins/*
│   ├── categories.js      # /api/categories/*
│   └── ...
├── scripts/
│   ├── setup-database.js  # Crear tablas
│   ├── seedData.js        # Datos de prueba
│   └── clearData.js       # Limpiar BD
└── server.js              # Entry point
```

### Endpoints principales

#### Auth
| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| POST | `/api/auth/register` | Registrar usuario |
| POST | `/api/auth/login` | Iniciar sesion |
| GET | `/api/auth/me` | Obtener usuario actual |

#### Pins
| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| GET | `/api/pins` | Obtener todos los pins |
| GET | `/api/pins/:id` | Obtener pin por ID |
| POST | `/api/pins` | Crear nuevo pin (auth) |
| POST | `/api/pins/:id/like` | Dar like (auth) |
| DELETE | `/api/pins/:id/like` | Quitar like (auth) |
| GET | `/api/pins/:id/comments` | Obtener comentarios |
| POST | `/api/pins/:id/comments` | Crear comentario (auth) |

#### Categories
| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| GET | `/api/categories` | Obtener categorias |

#### Cities
| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| GET | `/api/cities` | Obtener ciudades |

---

## Arquitectura del Frontend

### Estructura de carpetas
```
frontend/
├── public/
├── src/
│   ├── components/
│   │   ├── BottomNav.jsx    # Navegacion inferior
│   │   └── ProtectedRoute.jsx
│   ├── context/
│   │   └── AuthContext.jsx  # Estado de autenticacion
│   ├── pages/
│   │   ├── Auth.jsx         # Login/Register
│   │   ├── Map.jsx          # Mapa principal (Leaflet)
│   │   ├── Create.jsx       # Crear nuevo pin
│   │   ├── Profile.jsx      # Perfil de usuario
│   │   └── Passport.jsx     # Pasaporte/Estados visitados
│   ├── services/
│   │   └── api.js           # Axios config + endpoints
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css            # Estilos globales
└── index.html
```

### Rutas de la App
| Ruta | Componente | Descripcion |
|------|------------|-------------|
| `/` | Auth | Login/Registro |
| `/map` | Map | Mapa con todos los pins |
| `/create` | Create | Formulario para crear pin |
| `/profile` | Profile | Perfil del usuario |
| `/passport` | Passport | Estados visitados |

### Paleta de Colores (CSS Variables)
```css
--arena: #E8DCC8;      /* Beige arena */
--terracota: #C67B5C;  /* Terracota (principal) */
--sage: #8B9B7E;       /* Verde salvia */
--cafe-dark: #4A3A2A;  /* Cafe oscuro */
--cream: #F5F0E8;      /* Crema (fondo) */
```

---

## Base de Datos

### Tablas principales

#### users
- id, username, email, password_hash, full_name, avatar_url
- total_points, level, ranking_position
- created_at, updated_at

#### pins
- id, user_id (FK), category_id (FK), city_id (FK)
- title, description, location_name
- latitude, longitude
- image_urls (array), video_url
- likes_count, comments_count, shares_count
- points_awarded, is_featured
- created_at, updated_at

#### categories
- id, name, name_es, emoji, color, description
- Categorias: Monumentos, Naturaleza, Cafes, Nightlife, Museos, Curiosos

#### cities
- id, name, region, emoji, latitude, longitude
- 10 ciudades principales de Mexico

#### likes
- id, user_id (FK), pin_id (FK), created_at
- UNIQUE(user_id, pin_id)

#### comments
- id, user_id (FK), pin_id (FK), content, created_at

#### badges
- Sistema de logros/medallas

### Scripts de BD
```bash
# Crear todas las tablas
node scripts/setup-database.js

# Llenar con datos de prueba (20 pins, 7 usuarios)
node scripts/seedData.js

# Limpiar todo excepto usuarios
node scripts/clearData.js
```

---

## Features Implementadas

- [x] Autenticacion JWT (login/registro)
- [x] Mapa interactivo con Leaflet
- [x] CRUD de pins
- [x] Sistema de likes
- [x] Sistema de comentarios
- [x] Filtro por categorias
- [x] Marcadores coloridos por categoria
- [x] Compartir a Google Maps
- [x] Vista mapa / vista lista
- [x] Navegacion inferior mobile-first

## Features Pendientes

- [ ] Subida de imagenes a S3/Cloudinary
- [ ] Pagina Passport con estados visitados
- [ ] Sistema de medallas/badges
- [ ] Rutas curadas
- [ ] Notificaciones
- [ ] PWA / App movil

---

## Notas para Desarrollo

### Correr en desarrollo
```bash
# Terminal 1 - Backend
cd backend && npm run dev

# Terminal 2 - Frontend
cd frontend && npm run dev
```

### Variables de entorno
El frontend usa Vite, las variables deben empezar con `VITE_`:
```env
VITE_API_URL=http://localhost:3000/api
```

### Autenticacion
El token JWT se guarda en `localStorage` como `token`.
El `AuthContext` maneja el estado global del usuario.

---

## Credenciales de Prueba

Usuarios creados con el seed:
- Email: `ana@example.com` / Password: `password123`
- Email: `carlos@example.com` / Password: `password123`
- ... (ver seedData.js para todos)

---

## Contacto

Proyecto desarrollado para TRESESENTA.
