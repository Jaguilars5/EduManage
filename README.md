# EduManage

Plataforma integral de gestión académica, seguimiento estudiantil y analítica predictiva de riesgo escolar. Este repositorio actúa como punto de entrada unificado para los tres proyectos del ecosistema, integrados mediante submódulos de Git.

---

## Arquitectura del ecosistema

```mermaid
flowchart LR
    WEB["EduManage_WEB\nReact 19 · Vite · Tailwind CSS\nPuerto 5173"]
    APP["EduManage_APP\nExpo · React Native · SQLite\nOffline-First · Puerto 8081"]
    BACK["EduManage_BACK\nDjango 4.2 · DRF · ASGI · Socket.IO\nCelery · ML · Puerto 8000"]
    DB[("PostgreSQL 15\nPuerto 5432")]
    REDIS[("Redis 7\nBroker · Caché · Pub/Sub")]

    WEB -- "REST API / JWT + Socket.IO" --> BACK
    APP -- "REST API / JWT + Sync Bidireccional" --> BACK
    BACK --> DB
    BACK --> REDIS
```

---

## Proyectos incluidos

| Proyecto | Rol en la plataforma | Stack principal | Puerto / Entorno |
| :--- | :--- | :--- | :--- |
| [**EduManage_WEB**](https://github.com/Jaguilars5/EduManage_WEB/blob/main/README.md) | Aplicación web administrativa y académica con vistas por rol (`RECTOR`, `DIRECTOR`, `DECE`, `DOCENTE`, `ESTUDIANTE`, `REPRESENTANTE`). | React 19, TypeScript, Vite 8, Tailwind CSS 4, Redux Toolkit, Socket.IO | `http://localhost:5173` |
| [**EduManage_APP**](https://github.com/Jaguilars5/EduManage_APP/blob/main/README.md) | Aplicación móvil **offline-first** para docentes: toma de asistencia, calificaciones, conducta, horarios y actividades con sincronización automática. | Expo SDK 56, React Native, NativeWind v5, Zustand v5, `expo-sqlite` | Metro `:8081` (Android / iOS) |
| [**EduManage_BACK**](https://github.com/Jaguilars5/EduManage_BACK/blob/main/README.md) | API REST, tiempo real (Socket.IO), tareas asíncronas y motor de riesgo académico con Machine Learning. | Django 4.2, DRF, Uvicorn/ASGI, Celery, scikit-learn, PostgreSQL 15, Redis 7 | `http://localhost:8000` |

---

## Capacidades principales

- **Gestión institucional y curricular:** años lectivos, niveles, subniveles, grados, secciones, asignaturas, ofertas académicas, asignación docente y horarios.
- **Expediente estudiantil y comunidad educativa:** registro de estudiantes, representantes legales, parentescos, matrículas y necesidades educativas especiales.
- **Seguimiento académico diario:** bloques de evaluación, actividades, calificaciones numéricas y escalas cualitativas, asistencia diaria e incidentes conductuales.
- **Operación móvil offline-first:** almacenamiento local en SQLite con cola de sincronización idempotente para trabajo en entornos con conectividad intermitente.
- **Analítica y alertas tempranas:** cálculo de riesgo estudiantil (heurístico + modelo de Machine Learning), simulador de escenarios y notificaciones en tiempo real.
- **Seguridad y control de acceso (IAM):** autenticación JWT con renovación automática, control granular por roles/permisos y borrado lógico en dos fases.

---

## Inicio rápido

### 1. Clonar el ecosistema completo

```bash
git clone --recurse-submodules https://github.com/Jaguilars5/EduManage.git
cd EduManage
```

Si ya clonaste el repositorio padre sin los submódulos, inicialízalos con:

```bash
git submodule update --init --recursive
```

### 2. Levantar los servicios en orden recomendado

1. **Backend (`EduManage_BACK`)** — Levanta PostgreSQL, Redis, API ASGI, Celery y Flower con Docker Compose:
   ```bash
   cd EduManage_BACK
   cp .env.example .env
   docker compose up --build
   ```
   Consulta [EduManage_BACK/README.md](https://github.com/Jaguilars5/EduManage_BACK/blob/main/README.md) para ejecutar los seeds iniciales y crear el superusuario.

2. **Aplicación Web (`EduManage_WEB`)** — Instala dependencias y levanta el servidor de desarrollo:
   ```bash
   cd EduManage_WEB
   cp .env.example .env
   pnpm install
   pnpm run dev
   ```
   Consulta [EduManage_WEB/README.md](https://github.com/Jaguilars5/EduManage_WEB/blob/main/README.md) para más opciones (incluido Docker).

3. **Aplicación Móvil (`EduManage_APP`)** — Configura la URL del backend y arranca Expo:
   ```bash
   cd EduManage_APP
   cp .env.example .env
   pnpm install
   pnpm start
   ```
   Consulta [EduManage_APP/README.md](https://github.com/Jaguilars5/EduManage_APP/blob/main/README.md) para detalles de emuladores Android/iOS y configuración de red LAN.

---

## Estructura del repositorio

```text
EduManage/
├── .gitmodules        # Definición y ramas de los submódulos
├── README.md          # Documentación general del ecosistema
├── EduManage_BACK/    # Submódulo: API Django, Celery, Socket.IO y ML
├── EduManage_WEB/     # Submódulo: Frontend Web (React + Vite)
└── EduManage_APP/     # Submódulo: App Móvil Docente (Expo + SQLite)
```

---

## Flujo de trabajo con submódulos Git

Cada proyecto mantiene su propio repositorio, historial de commits y ciclo de dependencias. El repositorio padre fija la revisión exacta de cada submódulo para asegurar entornos reproducibles.

### Actualizar tu copia local tras un `git pull`

```bash
git pull
git submodule update --init --recursive
```

### Traer los últimos commits de `main` de todos los submódulos

```bash
git submodule update --remote --merge
```

### Publicar cambios correctamente (evitar punteros rotos)

1. Confirma y sube tus cambios **primero** dentro del submódulo correspondiente:
   ```bash
   cd EduManage_WEB   # (o EduManage_BACK / EduManage_APP)
   git add .
   git commit -m "feat: descripción del cambio"
   git push origin main
   ```
2. Regresa al repositorio padre y actualiza el puntero del submódulo:
   ```bash
   cd ..
   git add EduManage_WEB
   git commit -m "chore: update EduManage_WEB submodule pointer"
   git push origin main
   ```

> **Importante:** nunca registres en el repositorio padre un commit de submódulo que no haya sido subido previamente (`git push`) a su repositorio remoto, ya que impedirá clonar o actualizar los submódulos en otros equipos.
