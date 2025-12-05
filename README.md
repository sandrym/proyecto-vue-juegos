### 1. Requisitos previos
- Vue 3 + Vite
- Python 3.10+
- Node 18+ (para Vite/Vue)
- PostgreSQL 14+ levantado en localhost:5432

### 2. Backend (`Flask`)
Crear y activar entorno virtual + instalar dependencias:

```
cd src/backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

#### Variables de entorno (`.env`)

Crea src/backend/.env como este:

```
FLASK_ENV=development
FLASK_DEBUG=1
PORT=5000

PG_HOST=localhost
PG_PORT=5432
PG_DB=juegosdb
PG_USER=postgres
PG_PASSWORD=jueguitos

CORS_ORIGINS=http://localhost:5173
```

#### BASE DE DATOS
Crear BD (si no existe):
```
psql -h 127.0.0.1 -U postgres -c "CREATE DATABASE juegosdb;"
```

Crear tablas/indices/trigger
```
psql -h 127.0.0.1 -U postgres -d juegosdb -f ./db.sql
```

db.sql define:

- games(id, nombre, descripcion, anio, plataforma, imagen_url, created_at, updated_at)

- índices por nombre y plataforma

- trigger para actualizar updated_at

- tabla users(id, username UNIQUE, password_hash, role)

#### Usuario admin(semilla)
Genera hash de “admin123” (o la que quieras):
```
source .venv/bin/activate
python3 - << 'PY'
from werkzeug.security import generate_password_hash
print(generate_password_hash("admin123"))
PY
```

Copia el hash y crea el usuario:
```
-- dentro de psql a juegosdb
INSERT INTO users (username, password_hash, role)
VALUES ('admin', 'PEGAR_AQUI_HASH', 'admin')
ON CONFLICT (username) DO NOTHING;
```

#### Ejecutar el backend
```
source .venv/bin/activate
python3 servidor.py
```
- Salud: GET http://127.0.0.1:5000/api/health
- API base: http://127.0.0.1:5000/api

#### Endpoints principales
- POST /api/auth/login : inicia sesión (cookie de sesión)
- POST /api/auth/logout : cierra sesión
- GET /api/auth/me : devuelve usuario autenticado {username, role}
- GET /api/games?limit&offset : lista juegos (público)
- GET /api/games/:id : juego por id (público)
- POST /api/games (ADMIN) : crear
- PUT /api/games/:id (ADMIN) : editar
- DELETE /api/games/:id (ADMIN) : eliminar

#### Test rápido sin frontend
```
python3 test_api.py
```
o con curl (sesión por cookies):
```
# login (guarda cookie)
curl -i -c cookiejar -X POST http://127.0.0.1:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin123"}'

# crear juego (requiere admin autenticado)
curl -i -b cookiejar -X POST http://127.0.0.1:5000/api/games \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Tetris", "anio":1984}'
```

### 3. Frontend (`Vue3 + Vite`)
#### Instalar y arrancar
```
cd src/frontend
npm install
npm run dev
```
La app queda en http://localhost:5173/.

#### Config en axios (cookies y baseURL)
En src/services/axiosInstance.js:
```
import axios from 'axios'

const instance = axios.create({
  baseURL: 'http://127.0.0.1:5000/api',
  withCredentials: true, // importante para cookies de sesión
})

export default instance
```

#### Rutas(router)
- / : pag_principal.vue (listado de juegos con buscador)
- /pages : GamesPage.vue (CRUD). Protegido por:
    - guard 1: requiere sesión
    - guard 2: requiere role === 'admin' (si no, alerta “Debes ser admin…” y vuelve a /)
- /pages : LoginPage.vue
- /pages : RegisterPage.vue


#### Roles y UI
- Usuarios autenticados no admin: ven el listado (público) y pueden navegar, pero no ven el formulario CRUD.
- Admin: ve además el formulario para crear/editar/borrar.
- En GamesPage.vue, el formulario está envuelto con:
```
<form v-if="user?.role === 'admin'" class="card" @submit.prevent="onSubmit">
  <!-- ... -->
</form>
```

### 4. Subidas de imágenes (opciones propuestas)
- URL externa: el admin añade en imagen_url un enlace (rápido y simple).