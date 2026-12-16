# Setup Aplicación

## Requisitos del entorno

- Python `3.12` o superior.
- PostgreSQL `16` a `18`<br/><small>(si no se define {==__DB_ENGINE__==} en el `.env`, el proyecto levanta automáticamente con SQLite local)</small>.
- Dependencias en `requirements.txt`: `Django==6.1.3`, `gunicorn==27.0.1`, `psycopg[binary]`, `pymongo`, `python-dotenv`, `pytest`, `pytest-django`.

## Instalación paso a paso

- [instalación estándar de Python en Windows](https://speakerdeck.com/player/bc729009adbc4ca78c81dfade6b9133b){ data-dialog="iframe" data-dialog-title="Instalación de Python" }
- [instalación estándar de Postgres en Windows](https://speakerdeck.com/player/2218dba173a64f4d9edad55ad098aa0c){ data-dialog="iframe" data-dialog-title="Instalación de Postgres" }

### 1. Clonar el repositorio y crear el entorno virtual

=== ":fontawesome-brands-windows: Windows"

    ```powershell
    git clone https://github.com/PathFinder2408/Gestor-calficaciones-tributarias--NUAM.git
    cd Gestor-calficaciones-tributarias--NUAM
    python -m venv .venv
    .\.venv\Scripts\Activate.ps1
    pip install -r requirements.txt
    ```

=== ":fontawesome-brands-linux: Linux / macOS"

    ```bash
    git clone https://github.com/PathFinder2408/Gestor-calficaciones-tributarias--NUAM.git
    cd Gestor-calficaciones-tributarias--NUAM
    python3 -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    ```

![Clonar repo e instalar dependencias](../../assets/nuam/clonar-repo-e-instalar-dependencias.gif)
/// caption
Clonar repositorio e instalación de las dependencias
///

### 2. Crear la base de datos y el rol en PostgreSQL

Conectarse a PostgreSQL (`psql` o pgAdmin 4) y ejecutar:

<div id="command-create-role"></div>

**1. Crear el rol y la base de datos:**

```sql title="SQL ( postgres )"
CREATE ROLE nuam_app WITH LOGIN PASSWORD 'TuPasswordSegura2026' NOSUPERUSER NOCREATEDB NOCREATEROLE;
CREATE DATABASE nuam_calificaciones OWNER nuam_app ENCODING 'UTF8';
```

**2. Conectarse a la nueva base de datos:**

```sql title="Metacomando psql"
\c nuam_calificaciones
```

**3. Otorgar permisos sobre el esquema `public` al rol creado:**

```sql title="SQL ( postgres )"
GRANT ALL ON SCHEMA public TO nuam_app;
```

![Configurar DB y ROLE](../../assets/nuam/configurar-db-y-role.gif)
/// caption
Crear base de datos y rol en Postgres
///

### 3. Configurar variables de entorno (`.env`)

Copiar `.env.example` a `.env` (excluido en `.gitignore`):

=== ":fontawesome-brands-windows: Windows  ( powershell )"

    ```powershell
    Copy-Item .env.example .env
    ```

=== ":fontawesome-brands-linux: Linux / macOS"

    ```bash
    cp .env.example .env
    ```

Editar `.env` ingresando una clave para `DJANGO_SECRET_KEY` ( obligatorio en producción ) y la contraseña definida `DB_PASSWORD` debe ser la configurada en el [comando de creación del rol](#command-create-role){data-preview}. Si se desea replicar el log hacia MongoDB Atlas, completar `MONGO_URI`.

!!! info "Generar una clave"

    Para producción, genera una clave criptográfica única ejecutando el siguiente comando con el entorno virtual activado:

    ```bash
    python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
    ```

!!! warning "Seguridad"
    Copia el resultado generado y guárdalo en tu archivo `.env` como `SECRET_KEY="tu_clave_generada"`. **Nunca** subas esta clave al repositorio.


### 4. Aplicar migraciones y poblar datos iniciales

```bash title="Terminal ( con el entorno virtual activado )"
(.venv) python manage.py migrate
(.venv) python manage.py seed_nuam
```

![Migración y seed de datos](../../assets/nuam/migrate-y-seed.gif)
/// caption
Ejecución de migraciones y poblamiento inicial de la base de datos.
///

### 5. Levantar el servidor local

```bash title="Terminal ( con el entorno virtual activado )"
(.venv) python manage.py runserver
```

Abrir en el navegador: `http://127.0.0.1:8000/login/`

![Levantar el servidor en local](../../assets/nuam/levantar-servidor-en-local.gif)
/// caption
Levantar la aplicación con el servidor de desarrollo.
///

## Cuentas de prueba configuradas por `seed_nuam`

| Usuario | Contraseña | Rol | Corredora asociada | Alcance de acceso |
|---|---|---|---|---|
| `corredor1` | `#NuamCorredor1!` | `CORREDOR` | Corredora Andina S.A. | Calificaciones propias de Andina S.A. y oficiales de la Bolsa. |
| `corredor2` | `#NuamCorredor2!` | `CORREDOR` | Corredora Pacífico Ltda. | Calificaciones propias de Pacífico Ltda. y oficiales de la Bolsa. |
| `admin_nuam` | `#NuamAdmin2026!` | `ADMINISTRADOR` | Sin corredora | Gestión de cuentas, desbloqueos y vista de metadatos de auditoría. |

## Ejecución del protocolo de pruebas

Para ejecutar las **29 pruebas automatizadas** (funcionales, seguridad, sincronización Outbox, valores de borde y estrés):

```bash title="Terminal ( con el entorno virtual activado )"
(.venv) python manage.py test -v 2
```

Para reintentar manualmente o mediante tarea programada (`cron`) el envío de eventos pendientes desde `outbox_log` hacia MongoDB Atlas:

```bash title="Terminal ( con el entorno virtual activado )"
python manage.py procesar_outbox --limite 100
```

Archivos CSV incluidos en `datos_prueba/` para validación manual:
- `datos_prueba/carga_valida_3_filas.csv`: 3 registros válidos para verificar carga y recarga sin duplicar.
- `datos_prueba/carga_masiva_prueba_nuam.csv`: 33 registros (21 válidos y 12 con errores de formato o negocio en las filas 23 a 34).

El registro completo de pruebas, discrepancias detectadas y mejoras aplicadas se encuentra en [`docs/MATRIZ_RESULTADOS_PRUEBAS_U3.md`](docs/MATRIZ_RESULTADOS_PRUEBAS_U3.md).

## Despliegue en servidor Linux con Gunicorn (AWS EC2)

```bash
source .venv/bin/activate
python manage.py migrate --noinput
python manage.py collectstatic --noinput
python manage.py seed_nuam
gunicorn --bind 0.0.0.0:8000 --workers 3 _site.wsgi:application
```

Los eventos de auditoría de negocio se almacenan en `outbox_log` (y en `log_auditoria` si `MONGO_URI` está activo), mientras que los errores técnicos del servidor se escriben por separado en `logs/nuam_errores.log`.
