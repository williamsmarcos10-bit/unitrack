# UniTrack — Gestión Universitaria con Estructuras de Datos

> Proyecto Final — Estructura de Datos | Universidad Regional de Guatemala  
> Fase 1 de 2 | Lista Enlazada Simple + Lista Doblemente Enlazada

---

## 📋 Descripción

UniTrack es una aplicación web full-stack que implementa manualmente (sin librerías externas) estructuras de datos fundamentales:

| Módulo | Estructura | Estado |
|--------|-----------|--------|
| Gestión de Estudiantes | Lista Enlazada Simple | ✅ Fase 1 |
| Historial de Inscripciones | Lista Doblemente Enlazada | ✅ Fase 1 |
| Cursos | BST / AVL Tree | 🚧 Fase 2 |
| Catedráticos | Tabla Hash | 🚧 Fase 2 |
| Pensum | Grafos | 🚧 Fase 2 |

---

## 🛠️ Tecnologías

- **Backend:** Node.js + Express.js (JavaScript)
- **Base de datos:** MongoDB + Mongoose
- **Frontend:** Angular 17 (standalone components, TypeScript estricto)

---

## ⚙️ Instalación y configuración

### Prerrequisitos

- Node.js >= 18.x
- npm >= 9.x
- MongoDB (local o Atlas)
- Angular CLI: `npm install -g @angular/cli`

---

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env
```

Editar `.env`:
```
PORT=3000
MONGODB_URI=mongodb://localhost:27017/unitrack
```

**Ejecutar en desarrollo:**
```bash
npm run dev
```

**Ejecutar en producción:**
```bash
npm start
```

El servidor arranca en `http://localhost:3000`.  
Al iniciar, reconstruye la lista enlazada desde MongoDB automáticamente.

---

### 2. Frontend

```bash
cd frontend
npm install
ng serve
```

La aplicación estará disponible en `http://localhost:4200`.  
El proxy Angular redirige `/api/*` → `http://localhost:3000/api/*`.

---

## 📡 Endpoints del API

### Estudiantes

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET` | `/api/estudiantes` | Listar todos |
| `GET` | `/api/estudiantes/estructura` | Estructura de nodos para visualización |
| `GET` | `/api/estudiantes/:carnet` | Buscar por carnet |
| `POST` | `/api/estudiantes` | Insertar (body: `{ posicion: 'inicio'|'final', ...datos }`) |
| `POST` | `/api/estudiantes/insertar-en-posicion` | Insertar en índice específico |
| `POST` | `/api/estudiantes/invertir` | Invertir lista in-place |
| `PUT` | `/api/estudiantes/:carnet` | Actualizar datos |
| `DELETE` | `/api/estudiantes/:carnet` | Eliminar |

### Historial de Inscripciones

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET` | `/api/estudiantes/:carnet/historial` | Obtener historial |
| `GET` | `/api/estudiantes/:carnet/historial/ordenado?criterio=semestre\|nota` | Historial ordenado |
| `POST` | `/api/estudiantes/:carnet/historial` | Agregar inscripción |
| `DELETE` | `/api/estudiantes/:carnet/historial/:codigoCurso` | Eliminar inscripción |

### Health Check

```
GET /api/health
```

---

## 📦 Ejemplo de cuerpos JSON

### Crear estudiante
```json
{
  "carnet": "2024001",
  "nombre": "María",
  "apellido": "González",
  "email": "maria@universidad.edu.gt",
  "carrera": "Ingeniería en Sistemas",
  "posicion": "final"
}
```

### Insertar en posición
```json
{
  "carnet": "2024002",
  "nombre": "Carlos",
  "apellido": "Pérez",
  "email": "carlos@universidad.edu.gt",
  "carrera": "Ingeniería en Sistemas",
  "indice": 1
}
```

### Agregar inscripción
```json
{
  "codigoCurso": "MAT101",
  "nombreCurso": "Matemática Discreta",
  "semestre": "2024-1",
  "nota": 88,
  "creditos": 4,
  "estado": "aprobado",
  "alInicio": false
}
```

---

## 🗂️ Estructura del proyecto

```
unitrack/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   └── db.js                    # Conexión MongoDB
│   │   ├── models/
│   │   │   └── Estudiante.js            # Schema Mongoose
│   │   ├── services/
│   │   │   ├── EstudiantesLinkedList.js  # Lista Enlazada Simple (manual)
│   │   │   ├── HistorialInscripcionesDLL.js # Lista Doblemente Enlazada (manual)
│   │   │   └── ListaManager.js          # Singleton — sincroniza memoria ↔ MongoDB
│   │   ├── controllers/
│   │   │   └── estudiantesController.js
│   │   ├── routes/
│   │   │   ├── estudiantes.js
│   │   │   └── placeholder.js           # Fase 2 (501 Not Implemented)
│   │   ├── middleware/
│   │   │   └── errorHandler.js
│   │   └── index.js
│   ├── .env.example
│   └── package.json
│
└── frontend/
    └── src/
        └── app/
            ├── core/services/
            │   ├── models.ts             # Interfaces TypeScript
            │   └── estudiantes.service.ts
            ├── modules/
            │   ├── estudiantes/
            │   │   ├── components/
            │   │   │   ├── lista/        # Módulo principal + formulario
            │   │   │   ├── historial/    # Visualización DLL + navegación
            │   │   │   └── visualizador/ # SVG Lista Enlazada Simple
            │   │   └── estudiantes.routes.ts
            │   ├── cursos/               # Placeholder Fase 2
            │   ├── catedraticos/         # Placeholder Fase 2
            │   └── pensum/               # Placeholder Fase 2
            ├── app.component.ts
            ├── app.config.ts
            └── app.routes.ts
```

---

## 🔑 Decisiones técnicas

- **Persistencia:** MongoDB con rehidratación al arranque. Al iniciar el servidor, se consultan todos los estudiantes y se reconstruye la lista enlazada en memoria. Cada mutación se persiste inmediatamente.
- **Singleton ListaManager:** Mantiene la lista en memoria RAM para operaciones O(1)/O(n) sin consultas repetidas a la BD.
- **Frontend standalone:** Angular 17 con componentes standalone para lazy-loading por módulo.

---

## 📝 Commits recomendados para el historial Git

```
feat: init backend structure (express + mongoose)
feat: implement EstudiantesLinkedList (simple linked list)
feat: implement HistorialInscripcionesDLL (doubly linked list)
feat: add ListaManager singleton with MongoDB sync
feat: add estudiantes REST endpoints
feat: add historial REST endpoints
feat: add error handling middleware
test: verify edge cases (empty list, single node, invalid index)
feat: init Angular 17 frontend with routing
feat: add EstudiantesService HTTP client
feat: add linked list SVG visualizer component
feat: add estudiantes lista component with CRUD
feat: add historial DLL component with navigation
feat: add placeholder routes for Fase 2 modules
docs: add README and Big-O analysis document
```

---

## 👥 Autores

Universidad Regional de Guatemala — Administracion en Sistemas Informáticos  
Curso: Estructura de Datos
