# Skill: migrate-sqlserver-pg
Trigger: `/migrate-sqlserver-pg`

Migración completa de una Web API .NET (EF Core) de SQL Server a PostgreSQL en Cloud SQL (GCP).
Cubre: cambios de código, esquema Flyway, script Python de datos, CI/CD y runbook operacional.

---

## REGLAS ABSOLUTAS — nunca violar

1. **No cambiar nombres de proyectos, namespaces, soluciones ni carpetas.**
2. **No usar `AppContext.SetSwitch` para Npgsql** (deprecated desde Npgsql 9).
3. **No hardcodear credenciales en ningún archivo.** Siempre usar variables de entorno.
4. **No usar `RETURNS SETOF RECORD` en funciones PG** — usar `RETURNS TABLE(...)`.
5. **No concatenar input del usuario en queries** — CA2100/CA3001. Siempre parámetros.
6. **No agregar `GRANT <rol> TO <usuario>`** en migraciones Flyway. Es paso manual del DBA con superusuario.
6b. **No crear migraciones de grants** (`V00N__grant_permissions.sql` y parecidas). Los permisos los resuelven el archivo de roles (default privileges) y el bloque final de `V001`; una migración extra es una tercera copia del mismo bloque, corriendo además como `db_creator` y no como superusuario. El caso que pretende cubrir (ambiente con baseline) es paso manual del DBA — ver 2.6. Excepción: `GRANT EXECUTE` en repeatables (ver 2.5), porque la función nace en el `R__`.
7. **NO cambiar `DateTime.Now` a `DateTime.UtcNow`** en el código de negocio.
8. **Todo archivo repeatable (`R__*.sql`) que cree una función o procedimiento PL/pgSQL debe terminar con `GRANT EXECUTE` explícito a `usr_app_role`.**
   Flyway corre con `SET ROLE db_creator` (vía `initSql`), así que los objetos quedan bajo ese owner. El usuario de la API pertenece a `usr_app_role`, no a `db_creator` — sin el grant no puede ejecutar las funciones.

---

## Fase 1 — Cambios EF Core (.NET)

### 1.1 NuGet packages

En el `.csproj` del proyecto `ServiceImplementation`:
- **Quitar**: `Microsoft.Data.SqlClient`, `Microsoft.EntityFrameworkCore.SqlServer`
- **Agregar**: `Npgsql.EntityFrameworkCore.PostgreSQL`, `EFCore.NamingConventions`

### 1.2 DbContext — DI registration

```csharp
// En Program.cs / Startup.cs
builder.Services.AddDbContext<SuiteDbContext>(options =>
    options.UseNpgsql(builder.Configuration.GetConnectionString("DBSuite"))
           .UseSnakeCaseNamingConvention());
```

No usar `AppContext.SetSwitch("Npgsql.EnableLegacyTimestampBehavior", true)`.

### 1.3 ConfigureConventions — mapeo global de DateTime

```csharp
protected override void ConfigureConventions(ModelConfigurationBuilder configurationBuilder)
{
    configurationBuilder.Properties<DateTime>()
        .HaveColumnType("timestamp without time zone")
        .HaveConversion<UnspecifiedKindDateTimeConverter>();
    configurationBuilder.Properties<DateTime?>()
        .HaveColumnType("timestamp without time zone")
        .HaveConversion<UnspecifiedKindDateTimeConverter>();
}
```

Esto evita el error `Cannot write DateTime with Kind=Local to PostgreSQL type 'timestamp with time zone'`.

**El convertidor es obligatorio**, no opcional: sin él, cualquier `DateTime` con `Kind=Utc` revienta al
guardar o al usarse como parámetro de un `Where` (`Cannot write DateTime with Kind=UTC to PostgreSQL type
'timestamp without time zone'`). Llega así, por ejemplo, toda fecha que el frontend manda en JSON con `Z`
(`JSON.stringify` de un `Date`) y que Newtonsoft/System.Text.Json deserializa. SqlClient ignoraba el `Kind`,
por eso en SQL Server nunca falló. El convertidor conserva la hora tal cual (lo mismo que guardaba SQL Server):

```csharp
using Microsoft.EntityFrameworkCore.Storage.ValueConversion;

/// <summary>Para columnas 'timestamp without time zone': conserva la hora y quita el Kind.</summary>
public sealed class UnspecifiedKindDateTimeConverter : ValueConverter<DateTime, DateTime>
{
    public UnspecifiedKindDateTimeConverter()
        : base(
            value => DateTime.SpecifyKind(value, DateTimeKind.Unspecified),
            value => value)
    {
    }
}
```

No resolverlo modificando el ChangeTracker: EF ignora asignar un `DateTime` que solo difiere en `Kind`
(`DateTime.Equals` no compara `Kind`), así que el valor UTC llega intacto a Npgsql.

### 1.3.1 Zona horaria: `GETDATE()` vs PostgreSQL

Verificar la zona del SQL Server origen antes de portar cualquier SP, default o función que use la hora del servidor:

```sql
SELECT GETDATE(), GETUTCDATE(), CURRENT_TIMEZONE();   -- en el SQL Server origen
```

Si el SQL Server corre en hora local (ej. `(UTC-06:00) Guadalajara, Mexico City, Monterrey`) y Cloud SQL
PostgreSQL en UTC (su default), `now()`/`localtimestamp`/`current_timestamp` en PL/pgSQL quedan desfasados.
Fijar la zona explícitamente en lugar de depender del timezone del servidor:

```sql
v_fecha_act timestamp := (now() at time zone 'America/Mexico_City')::timestamp;  -- equivalente a GETDATE()
```

`DateTime.Now` en la API depende del `TZ` del contenedor (`ENV TZ=America/Mexico_City` en el Dockerfile);
la imagen debe traer `tzdata` (verificar con `docker run --rm -e TZ=America/Mexico_City --entrypoint date <imagen>`).

### 1.4 IEntityTypeConfiguration<T>

Toda la configuración va en clases `Configuration/`. No usar anotaciones en entidades.
`UseSnakeCaseNamingConvention()` ya mapea nombres automáticamente; solo agregar overrides explícitos donde el algoritmo falla (ej. columnas todo-minúsculas como `fechafin`).

### 1.5 Owned types

Si alguna entidad usa `OwnsOne(...)`, EF Core Npgsql la mapea a `jsonb` en lugar de columnas planas.
Estas tablas **no se pueden migrar con el script Python** — requieren construcción manual del JSON.
Agregar el nombre SQL Server a `SKIP_SQL_TABLES` en el script.

---

## Fase 2 — Roles y esquema Flyway

### 2.1 Estructura de directorios

```
.gitlab/
  CODEOWNERS                   # revision obligatoria del DBA (ver 2.7)
db/
  flyway.conf
  roles/
    00_roles_y_permisos.sql      # roles + TODOS los grants (ver 2.3)
  migrations/
    V001__baseline_schema.sql    # solo esquema, sin grants
    repeatable/
      procedures/R__*.sql         # procedimientos/funciones PL/pgSQL (ver 2.5)
```

### 2.2 flyway.conf

```properties
flyway.locations=filesystem:db/migrations
flyway.schemas=public
flyway.defaultSchema=public
flyway.baselineOnMigrate=false
flyway.validateMigrationNaming=true
flyway.initSql=SET ROLE db_creator;
```

`initSql=SET ROLE db_creator` hace que Flyway ejecute cada migración como ese rol, garantizando que las tablas queden owned por `db_creator`.

### 2.3 Roles — 00_roles_y_permisos.sql (idempotente)

Lo corre el DBA con superusuario **antes** de la primera migración. Lleva la creación
de roles y los default privileges; no lleva `GRANT ... ON ALL TABLES` (ver 2.6).

```sql
DO $$ BEGIN
  IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'db_creator') THEN
    CREATE ROLE db_creator NOLOGIN;
  END IF;
  IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'usr_app_role') THEN
    CREATE ROLE usr_app_role NOLOGIN;
  END IF;
  IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'dev_team') THEN
    CREATE ROLE dev_team NOLOGIN;
  END IF;
  IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'usr_dba_role') THEN
    CREATE ROLE usr_dba_role NOLOGIN;
  END IF;
END $$;

-- Permisos sobre schema public
GRANT USAGE ON SCHEMA public TO usr_app_role, dev_team, usr_dba_role;

-- Flyway corre con SET ROLE db_creator (ver 2.2). Desde PostgreSQL 15 el schema
-- public ya no trae CREATE para PUBLIC, solo para el dueño de la BD, así que
-- db_creator lo necesita explícito o ni la tabla de historial puede crear.
GRANT CREATE ON SCHEMA public TO db_creator;

-- Auto-grants para tablas futuras creadas por db_creator
ALTER DEFAULT PRIVILEGES FOR ROLE db_creator IN SCHEMA public
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO usr_app_role;
ALTER DEFAULT PRIVILEGES FOR ROLE db_creator IN SCHEMA public
  GRANT SELECT ON TABLES TO dev_team, usr_dba_role;

-- Auto-grants para secuencias futuras (las columnas identity las necesitan)
ALTER DEFAULT PRIVILEGES FOR ROLE db_creator IN SCHEMA public
  GRANT USAGE, SELECT ON SEQUENCES TO usr_app_role;

-- NOTA: GRANT usr_app_role TO <usuario> es paso MANUAL del DBA. NO va aquí.
```

`ALTER DEFAULT PRIVILEGES` solo alcanza objetos **futuros**. Cubre lo que Flyway cree
después, que es el caso normal; lo que ya existía se resuelve en 2.6.

**El `GRANT CREATE` a `db_creator` no es opcional en PG 15+.** Sin él el job falla antes
de la primera migración, creando la tabla de historial:

```
ERROR: Failed to execute script
SQL State  : 42501
Message    : ERROR: permission denied for schema public
```

Engaña porque Flyway conecta con un usuario que sí puede crear (`postgres` en el CI,
el usuario de migración en Cloud SQL), pero `initSql` baja la sesión a `db_creator`,
que no hereda nada de él. Verificarlo en cualquier ambiente:

```sql
SELECT has_schema_privilege('db_creator', 'public', 'CREATE');  -- tiene que dar true
```

### 2.4 V001 — convenciones de esquema

- Columnas identity: `generated by default as identity`
- Timestamps: `timestamp without time zone` (nunca `timestamptz`)
- Nombres: snake_case (generado por `UseSnakeCaseNamingConvention`)
- FKs explícitas con `CONSTRAINT fk_... FOREIGN KEY (...) REFERENCES ...`
- Al final, el bloque de grants sobre lo que acaba de crear:

```sql
-- Permisos sobre tablas y secuencias recien creadas
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO usr_app_role;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO dev_team, usr_dba_role;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO usr_app_role;
```

Esto repite los default privileges del archivo de roles, y es a propósito: V001 es el
único punto donde el proyecto sabe que esas tablas ya existen. **Las migraciones
posteriores no llevan grants** — para ellas los default privileges ya bastan.

### 2.5 Migraciones repeatables — GRANT EXECUTE obligatorio

Cada archivo `R__*.sql` que cree una función o procedimiento debe terminar con el grant correspondiente, inmediatamente después del `$$;` de cierre:

```sql
-- Función
CREATE OR REPLACE FUNCTION mi_funcion(variadic text[])
RETURNS ... LANGUAGE plpgsql AS $$
BEGIN
  ...
END;
$$;

GRANT EXECUTE ON FUNCTION mi_funcion(variadic text[]) TO usr_app_role;

-- Procedimiento
CREATE OR REPLACE PROCEDURE mi_procedimiento(variadic text[])
LANGUAGE plpgsql AS $$
BEGIN
  ...
END;
$$;

GRANT EXECUTE ON PROCEDURE mi_procedimiento(variadic text[]) TO usr_app_role;
```

Aplica **solo a repeatables** (`R__*.sql`). Los versioned (`V__*.sql`) de tablas/secuencias ya tienen sus grants en el baseline.

### 2.6 Ambientes con V001 como baseline — grant manual del DBA

Cuando el esquema ya existía y se registró con `baseline-*-db`, V001 nunca se ejecutó,
así que su bloque de grants tampoco. Y los `ALTER DEFAULT PRIVILEGES` del archivo de
roles solo alcanzan tablas futuras. Resultado: las tablas existentes se quedan sin
permisos y la API falla con `permission denied for table ...`.

**No se arregla con una migración de grants** (`V002__grant_permissions.sql` y
parecidas): sería una tercera copia del bloque, dentro de Flyway, que corre como
`db_creator` y no como superusuario. Es paso manual del DBA, como el `GRANT
usr_app_role TO <usuario>`:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO usr_app_role;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO dev_team, usr_dba_role;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO usr_app_role;
```

Orden en un ambiente con esquema preexistente: roles → `baseline-*-db` → grants de
arriba → `migrate-*-db`. Documentarlo en el `db/README.md` del proyecto; no meterlo al
archivo de roles, que describe el estado inicial y no el remiendo de un baseline.

Si un proyecto ya tiene en el repo una migración de grants aplicada en algún ambiente,
se puede borrar: la plantilla de CI corre `flyway repair` antes de `migrate`, que
reconcilia el historial cuando falta un archivo. Verificar con `flyway info` después.

### 2.7 CODEOWNERS — revisión obligatoria del DBA

Todo proyecto migrado lleva `.gitlab/CODEOWNERS` (misma ruta que `auth` y `suite`) con exactamente este contenido:

```
# Todo cambio de esquema de base de datos requiere revision del equipo DBA.

[Base de datos] @human-groups/DBA
/db/migrations/
/db/flyway.conf
```

Así cualquier MR que toque migraciones (incluidos los `R__` de `db/migrations/repeatable/`) o `flyway.conf`
requiere aprobación de `@human-groups/DBA`. Crear el archivo en la misma rama de la migración, no después.

---

## Fase 3 — Script Python de migración de datos

### 3.0 Antes de nada: confirmar instancias y acceso real

**Verificar el motor de cada instancia antes de apuntarle nada.** Los nombres
engañan: una instancia llamada `<proyecto>-pre` puede ser la de SQL Server (el
origen) y no la de PostgreSQL. Apuntar Flyway ahí falla de forma confusa, en el
handshake, sin decir que del otro lado hay otro motor.

```bash
gcloud sql instances describe <instancia> --project=<proyecto> \
  --format="value(connectionName,databaseVersion,state)"
```

**Separar tres cosas que se confunden al pedir accesos:**

| Capa | Cómo se ve que falta |
|------|----------------------|
| IAM / red (`cloudsql.instances.connect`) | el proxy no levanta o no autoriza |
| Login del motor | el proxy sí conecta y el motor responde, pero rechaza el usuario |
| Permisos dentro de la BD | entra, pero no ve tablas o no puede insertar |

En SQL Server el segundo caso da `Login failed for user '...' (Error 18456)`.
Eso **no** es un problema de IAM: el proxy ya conectó. Pedir "acceso a la
instancia" cuando lo que falta es un login del motor manda el ticket al equipo
equivocado. Un `describe` que funciona mientras `sql instances list` da 403
indica un permiso dado sobre esa instancia en concreto, no sobre el proyecto.

**Permisos que el usuario de migración necesita en PostgreSQL:**

| Permiso | Para qué | Si falta |
|---------|----------|----------|
| `INSERT` en las tablas | la carga | no hay migración |
| `UPDATE` en las secuencias | `setval()` | revienta al reposicionar (ver 3.12) |
| `TRUNCATE` | solo `--fresh` | no se puede rehacer la carga |
| Miembro de `db_creator` | `ALTER TABLE` de 3.6 y del owner | revienta ahí |

Ojo con la segunda: **`setval()` requiere `UPDATE` sobre la secuencia, con
`USAGE` no basta.** Es el permiso que el archivo de roles no otorga, porque los
default privileges dan `USAGE, SELECT`.

Y las dos últimas pueden no hacer falta: si V001 declara las columnas de
auditoría como `NULL` y las tablas ya son de `db_creator`, los `ALTER TABLE` de
3.6 y del paso de owner no encuentran filas que tocar y no se emiten. Conviene
comprobarlo en lugar de suponerlo:

```sql
SELECT count(*) FROM information_schema.columns
 WHERE table_schema='public' AND is_nullable='NO'
   AND column_name = ANY(ARRAY['id_usuario_act','fecha_act','ip_act','mac_address_act','fecha_fin']);
SELECT count(*) FROM pg_tables WHERE schemaname='public' AND tableowner <> 'db_creator';
```

Ambos en cero, el script corre sin ser miembro de `db_creator`.

### 3.1 Requisitos

```
# db/scripts/requirements.txt
pymssql==2.4.1          # 2.3.x roto en macOS ARM (universal2 wheel sin arm64 FreeTDS)
psycopg2-binary==2.9.10
```

**Python 3.13** — no usar 3.14 (pymssql sin wheel todavía).

```bash
python3.13 -m venv db/scripts/.venv
source db/scripts/.venv/bin/activate
pip install -r db/scripts/requirements.txt
```

Agregar `db/scripts/.venv/` y `db/scripts/setup_env.sh` a `.gitignore`.

### 3.2 Credenciales — setup_env.sh

```bash
#!/usr/bin/env bash
# Uso: source db/scripts/setup_env.sh
# ADVERTENCIA: no subir a control de versiones.

export MSSQL_SERVER="127.0.0.1"
export MSSQL_PORT="1435"   # Cloud SQL Proxy para SQL Server usa 1435, no 1433
export MSSQL_DB="NOMBRE_BD"
export MSSQL_USER="usuario"
export MSSQL_PWD="password"

export PG_HOST="127.0.0.1"
export PG_PORT="5432"
export PG_DB="NOMBRE_BD"
export PG_USER="usuario"
export PG_PWD="password"

export ConnectionStrings__DBSuite="Host=${PG_HOST};Port=${PG_PORT};Database=${PG_DB};Username=${PG_USER};Password=${PG_PWD};SSL Mode=Prefer;Trust Server Certificate=true"
```

### 3.3 Algoritmo snake_case — to_snake()

El algoritmo de Humanizer necesita una corrección para el prefijo `id`:

```python
import re

def to_snake(name: str) -> str:
    # PRIMERO: idusuarioAct → id_usuarioAct (prefijo id + minúscula)
    s = re.sub(r"^id([a-z])", r"id_\1", name)
    # Luego: separaciones estándar camelCase/PascalCase
    s = re.sub(r"([A-Z]+)([A-Z][a-z])", r"\1_\2", s)
    s = re.sub(r"([a-z\d])([A-Z])", r"\1_\2", s)
    s = re.sub(r"[-\s]", "_", s)
    return s.lower()
```

Sin el primer `re.sub`, `idusuarioAct` → `idusuario_act` (incorrecto), cuando PG espera `id_usuario_act`.

### 3.4 Overrides de columnas todo-minúsculas

Columnas que `to_snake()` no puede separar (ya son todo minúsculas en SQL Server):

```python
COLUMN_OVERRIDES: dict[str, dict[str, str]] = {
    "bannerTbl": {"fechafin": "fecha_fin"},
    # Agregar más según se descubran en el proyecto
}
```

### 3.5 Tablas a omitir

```python
SKIP_SQL_TABLES: set[str] = {
    "sysdiagrams",
    "__EFMigrationsHistory",
    "flyway_schema_history",
    # Tablas de owned types que no existen como tabla plana en PG:
    "segConfigTipoOperacionMarcaTbl",  # → jsonb en PG, migración manual
}
```

El script omite con un mensaje las tablas que no existen en PostgreSQL, así que
una tabla del origen que V001 no cubra **se queda fuera en silencio**. Antes del
corte hay que revisar si alguna de esas trae datos:

```sql
-- En el origen. Comparar contra las tablas que crea V001.
SELECT TABLE_SCHEMA, TABLE_NAME FROM INFORMATION_SCHEMA.TABLES
 WHERE TABLE_TYPE='BASE TABLE' ORDER BY 1,2;
```

Calificar siempre el esquema: las tablas de herramienta suelen vivir fuera de
`dbo` (p. ej. un esquema `flyway`), y un `SELECT` sin esquema devuelve
`Invalid object name`, que se confunde con falta de permisos.

### 3.6 Columnas de auditoría — relajar NOT NULL antes de migrar

Filas históricas en SQL Server pueden tener NULL en columnas de auditoría incluso si el esquema PG las define NOT NULL.

```python
AUDIT_COLS = {"id_usuario_act", "fecha_act", "ip_act", "mac_address_act", "fecha_fin"}

def _relax_audit_not_null(pg_conn) -> None:
    cur = pg_conn.cursor()
    cur.execute("""
        SELECT table_name, column_name
        FROM information_schema.columns
        WHERE table_schema = 'public'
          AND is_nullable = 'NO'
          AND column_name = ANY(%s)
    """, (list(AUDIT_COLS),))
    for table, col in cur.fetchall():
        cur.execute(f'ALTER TABLE "{table}" ALTER COLUMN "{col}" DROP NOT NULL')
    cur.close()
    pg_conn.commit()
```

Llamar esto **antes** de comenzar la migración de datos.

### 3.7 Coerción de tipos bool → int

pymssql devuelve `bit` de SQL Server como `bool` de Python. Si la columna PG es `integer/smallint/bigint` (ej. `id_estatus` en algunas tablas), hay que castear. Si la columna PG es `boolean`, NO castear.

```python
def pg_column_types(cur, table: str) -> dict[str, str]:
    cur.execute("""
        SELECT column_name, data_type
        FROM information_schema.columns
        WHERE table_schema = 'public' AND table_name = %s
    """, (table,))
    return {r[0]: r[1] for r in cur.fetchall()}

# Al migrar cada tabla:
col_types = pg_column_types(pg_cur, pg_table)
int_cols = {col for col, dtype in col_types.items() if dtype in ("integer", "smallint", "bigint")}

def _coerce(v, pg_col: str = ""):
    if isinstance(v, uuid.UUID):
        return str(v)
    if isinstance(v, bool) and pg_col in int_cols:
        return int(v)
    return v
```

### 3.8 psycopg2 y PL/pgSQL — `%I` vs `%%I`

psycopg2 solo procesa `%s`/`%I` cuando se pasa el segundo argumento `params`.
Sin `params`, envía el SQL verbatim — por eso usar `%I` directo (no `%%I`) dentro de bloques `DO $$`:

```python
pg_cur.execute("""
    DO $body$
    DECLARE r record;
    BEGIN
        FOR r IN SELECT tablename FROM pg_tables
                 WHERE schemaname = 'public' AND tableowner != 'db_creator'
        LOOP
            EXECUTE format('ALTER TABLE public.%I OWNER TO db_creator', r.tablename);
        END LOOP;
    END $body$;
""")
# Sin segundo argumento → psycopg2 no toca el string → %I llega a PG correcto
```

### 3.9 Flags del script

| Flag | Descripción |
|------|-------------|
| `--list-tables` | Lista tablas SQL Server sin conectar a ninguna BD |
| `--dry-run` | Conecta, verifica columnas, pero no inserta datos |
| `--verify` | Post-migración: compara conteo SQL Server vs PG |
| `--create-schema` | Aplica roles y V001 si PG no tiene tablas |
| `--fresh` | TRUNCATE RESTART IDENTITY CASCADE en PG antes de migrar |

**`--verify` tiene que respetar `SKIP_SQL_TABLES`.** Si no, cada tabla omitida a
propósito se reporta como discrepancia, la verificación termina siempre en rojo
y deja de servir como semáforo — que es justo para lo que existe:

```python
for sql_table in TABLE_ORDER:
    if sql_table in SKIP_SQL_TABLES:
        print(f"  OMITIDA    {sql_table:<34} (en SKIP_SQL_TABLES)")
        continue
```

### 3.10 Orden de ejecución típico (primera vez)

```bash
# 1. Levantar Cloud SQL Auth Proxy (dos instancias si necesario)
./cloud-sql-proxy --address 127.0.0.1 --port 1435 <proyecto>:<region>:<instancia-mssql> &
./cloud-sql-proxy --address 127.0.0.1 --port 5432 <proyecto>:<region>:<instancia-pg> &

# 2. Exportar credenciales
source db/scripts/setup_env.sh

# 3. Activar venv
source db/scripts/.venv/bin/activate

# 4. Dry-run primero para validar mapeo
python db/scripts/migrate_data.py --dry-run --create-schema

# 5. Migración real
python db/scripts/migrate_data.py --create-schema

# 6. Verificar conteos
python db/scripts/migrate_data.py --verify

# 7. Si hay que re-migrar desde cero
python db/scripts/migrate_data.py --fresh
python db/scripts/migrate_data.py --verify
```

### 3.11 Tablas con discrepancias esperadas

- **`rel_usuarios_perfil_movil_tbl`**: SQL=68, PG=66 — 2 filas huérfanas de FK (esperado).
- Tablas con owned types en `SKIP_SQL_TABLES`: requieren construcción manual del JSON para `jsonb`.

### 3.12 Secuencias: lo que `--verify` no puede ver

La carga conserva los identificadores del origen, o sea que inserta con id
explícito. Eso **no avanza la secuencia**: se queda en su valor inicial. El
primer alta de la API pide el siguiente id, recibe uno ocupado y choca contra la
PK.

**Cotejar conteos no lo detecta**, porque los números cuadran igual. El síntoma
aparece después, en el primer uso real del ambiente. Por eso la verificación de
secuencias va aparte de `--verify` y no se puede dar por hecha.

Consulta de diagnóstico, de solo lectura:

```sql
WITH identidades AS (
    SELECT c.relname AS tabla,
           a.attname AS columna,
           split_part(pg_get_serial_sequence(c.relname, a.attname), '.', 2) AS secuencia,
           (xpath('/row/max/text()', query_to_xml(
               format('SELECT COALESCE(MAX(%I),0) AS max FROM public.%I', a.attname, c.relname),
               false, true, '')))[1]::text::bigint AS max_id
    FROM   pg_class c
    JOIN   pg_attribute a ON a.attrelid = c.oid AND a.attidentity <> ''
    WHERE  c.relkind = 'r' AND c.relnamespace = 'public'::regnamespace
)
SELECT i.tabla, i.columna, i.max_id,
       COALESCE(s.last_value + 1, s.start_value) AS siguiente_id,
       CASE WHEN COALESCE(s.last_value + 1, s.start_value) > i.max_id
            THEN 'OK' ELSE 'CHOCA CON LA PK' END AS estado
FROM   identidades i
JOIN   pg_sequences s ON s.schemaname='public' AND s.sequencename = i.secuencia
ORDER  BY i.tabla;
```

`pg_sequences` **no expone `is_called`**; `last_value` viene `NULL` si la
secuencia nunca se usó, de ahí el `COALESCE` con `start_value`.

Conviene dejarlo como un solo script que diagnostica **y** corrige, idempotente,
en lugar de uno para revisar y otro para arreglar: evita un segundo ticket
cuando algo sale mal. La corrección es `setval()`, con dos casos:

```sql
-- tabla con filas: el siguiente sera v_max + 1
PERFORM setval(secuencia, v_max, true);
-- tabla vacia: is_called = false para que entregue el primero
PERFORM setval(secuencia, 1, false);
```

**`setval()` no es transaccional: un `ROLLBACK` no lo deshace.** Por eso un
script que corrige secuencias se prueba contra una BD desechable (un
`postgres:15` en Docker con V001 aplicada y filas insertadas con id explícito),
nunca contra el ambiente real "a ver si funciona". Hay que ejercitar los tres
caminos: secuencia atrasada que se corrige, segunda corrida que no escribe nada,
y tabla vacía.

---

## Fase 4 — CI/CD GitLab

### 4.1 validate-migrations (stage: test, con postgres efímero)

```yaml
validate-migrations:
  stage: test
  image:
    name: flyway/flyway:11
    entrypoint: [""]
  services:
    - name: postgres:15
      alias: postgres
  # POSTGRES_* va a nivel de job, NO dentro del service (ver nota abajo)
  variables:
    POSTGRES_DB: NombreDB
    POSTGRES_USER: postgres
    POSTGRES_PASSWORD: postgres
    FLYWAY_CONFIG_FILES: db/flyway.conf
    FLYWAY_URL: "jdbc:postgresql://postgres:5432/NombreDB"
    FLYWAY_USER: postgres
    FLYWAY_PASSWORD: "postgres"
  only:
    changes:
      - db/migrations/**/*
      - db/flyway.conf
      - db/roles/**/*
  before_script:
    - apt-get update -qq && apt-get install -y -qq postgresql-client
    - PGPASSWORD="$FLYWAY_PASSWORD" psql -h postgres -U "$FLYWAY_USER" -d "$POSTGRES_DB"
        -v ON_ERROR_STOP=1 -f db/roles/00_roles_y_permisos.sql
  script:
    - flyway -connectRetries=15 migrate
    - flyway validate
    - flyway info
```

**`POSTGRES_DB` tiene que ser variable del job, no del service.** Las de
`services[].variables` solo existen dentro del contenedor de postgres; el
`before_script` corre en el contenedor del job, donde `$POSTGRES_DB` queda
**vacío**. Y `psql -d ""` no falla: conecta a la BD por defecto, que es el nombre
del usuario (`postgres`). Resultado: los roles se aplican a la BD `postgres`
mientras Flyway migra la otra, y el job muere con

```
SQL State  : 42501
Message    : ERROR: permission denied for schema public
```

Engaña el doble, porque el `psql` imprime `GRANT` y `ALTER DEFAULT PRIVILEGES`
como si todo hubiera salido bien, y el `SET ROLE db_creator` de Flyway tampoco
falla: **los roles son del cluster, pero los permisos sobre un schema son por
base de datos**. Declaradas a nivel de job, las ve el `before_script` y además
las hereda el service. Para comprobarlo desde el job:

```bash
psql ... -c "SELECT current_database(), has_schema_privilege('db_creator','public','CREATE');"
```

### 4.2 Plantilla Flyway + Cloud SQL Auth Proxy (stage: migrate)

```yaml
.flyway-cloudsql:
  stage: migrate
  image:
    name: flyway/flyway:11
    entrypoint: [""]
  variables:
    PROXY_VERSION: v2.14.1
    PROXY_URL: https://storage.googleapis.com/cloud-sql-connectors/cloud-sql-proxy/${PROXY_VERSION}/cloud-sql-proxy.linux.amd64
    FLYWAY_CONFIG_FILES: db/flyway.conf
    FLYWAY_URL: "jdbc:postgresql://127.0.0.1:1435/${DB_NAME}?sslmode=disable"
  before_script:
    - echo "$SA_KEY" > /tmp/sa.json
    - curl -sSLo /tmp/cloud-sql-proxy "$PROXY_URL"
    - chmod +x /tmp/cloud-sql-proxy
    - /tmp/cloud-sql-proxy --credentials-file /tmp/sa.json --port 1435 "$CLOUDSQL_INSTANCE" &
  script:
    - flyway -user="$DB_USER" -password="$DB_PASSWORD" -connectRetries=20 info
    - flyway -user="$DB_USER" -password="$DB_PASSWORD" repair
    - flyway -user="$DB_USER" -password="$DB_PASSWORD" -connectRetries=20 migrate
```

Cada job hijo inyecta `DB_NAME: $DEV_DB_NAME` / `$PRE_DB_NAME` / `$PROD_DB_NAME`.

**El `repair` antes de `migrate` tiene un costo que conviene decidir a conciencia.**
Sirve para que el pipeline no se atore cuando se retira una migración del repo
(la marca como borrada en `flyway_schema_history`), pero en la misma pasada
**realinea los checksums**: si alguien edita una migración ya aplicada, Flyway la
acepta en silencio en vez de fallar. O sea, la protección de checksum que
justifica la regla «no se edita una migración aplicada» queda desactivada en los
despliegues. Dos posturas válidas, pero hay que elegir una:

- **Dejarlo** (lo de arriba): despliegues que no se atoran, a cambio de que el
  checksum no proteja. Exige disciplina y revisión del DBA en el MR (ver 2.7).
- **Quitarlo**: `migrate` falla ante cualquier migración editada o faltante, y el
  `repair` se corre a mano cuando de verdad se quiso retirar algo.

### 4.2.1 Elegir la versión de una migración nueva

Una versión aplicada en cualquier ambiente queda **ocupada para siempre**, aunque
su archivo ya no esté en el repo. Mirar solo `db/migrations/` no alcanza: si se
retiró un archivo, el repo sugiere una versión que el historial ya usó.

La siguiente libre es `max(versiones del repo, versiones aplicadas en el ambiente
más adelantado) + 1`. Para verlo:

```bash
flyway -url="jdbc:postgresql://127.0.0.1:5432/$PG_DB" -user=$PG_USER -password=$PG_PWD info
```

Conviene dejarlo como script en `db/scripts/` que compare las dos listas y falle
con código 1, para poder usarlo en un hook o en CI. Casos que tiene que detectar:
versión aplicada sin archivo en el repo, archivo que reusa una versión ocupada,
dos archivos con la misma versión, y una migración sin aplicar por debajo de la
última aplicada (Flyway la ignora como *out of order*).

Nota: el proxy usa puerto `1435` para Cloud SQL PostgreSQL en CI (evita conflictos con postgres local). La `FLYWAY_URL` lleva ese puerto.

### 4.3 baseline-*-db (solo primera vez por ambiente)

```yaml
.flyway-baseline:
  extends: .flyway-cloudsql
  allow_failure: true
  script:
    - flyway -user="$DB_USER" -password="$DB_PASSWORD" -connectRetries=20
        -baselineVersion=1 -baselineDescription="baseline esquema existente" baseline
```

Ejecutar `baseline-dev-db` / `baseline-pre-db` / `baseline-prod-db` manualmente una sola vez cuando el esquema ya existe y se quiere registrar V001 sin ejecutarlo.

### 4.4 Variables de CI necesarias

Variables que deben existir en **GitLab → Settings → CI/CD → Variables**:

**Pre-existentes** (del proyecto original):

| Variable | Descripción |
|----------|-------------|
| `GCP_SERVICE_ACCOUNT` | SA JSON dev |
| `GCP_Project_id_dev` | Project ID dev |
| `DEV_CLOUDSQL_INSTANCE` | `proyecto:region:instancia` dev |
| `DEV_BD_SUITE` | Connection string .NET dev |
| `DEV_VPC_CONNECTOR` | VPC connector dev |
| `DEV_DB_MIGRATION_USER` | Usuario Flyway dev |
| `DEV_DB_MIGRATION_PASSWORD` | Password Flyway dev |
| (ídem para `PRE_*` y `PROD_*`) | |

**Nuevas — agregar al migrar a PostgreSQL:**

| Variable | Valor | Scope |
|----------|-------|-------|
| `DEV_DB_NAME` | nombre real de la BD en Cloud SQL | dev |
| `PRE_DB_NAME` | nombre real de la BD en Cloud SQL | pre |
| `PROD_DB_NAME` | nombre real de la BD en Cloud SQL | prod |

Para verificar el nombre real de la BD antes de configurar la variable:
```bash
psql -h 127.0.0.1 -p 5432 -U $PG_USER -l
```

**Importante**: GitLab enmascara valores de variables en los logs (`[MASKED]`), por eso no se ve si el valor es incorrecto — el error aparece como `database "[MASKED]" does not exist`. Verificar siempre con `psql -l` antes de configurar.

---

## Checklist de migración completa

- [ ] `.csproj` con Npgsql, sin SqlServer packages
- [ ] `UseNpgsql().UseSnakeCaseNamingConvention()` en DI
- [ ] `ConfigureConventions` mapeando DateTime a `timestamp without time zone`
- [ ] `db/roles/00_roles_y_permisos.sql` idempotente, con los default privileges, sin GRANT rol a usuario
- [ ] `GRANT CREATE ON SCHEMA public TO db_creator` presente (`has_schema_privilege('db_creator','public','CREATE')` da true) — sin esto Flyway falla en PG 15+
- [ ] `db/flyway.conf` con `initSql=SET ROLE db_creator`
- [ ] `V001__baseline_schema.sql` con identity, timestamp without tz, FK, y grants al final
- [ ] Ninguna migración de grants aparte de V001; migraciones posteriores sin `GRANT` sobre tablas
- [ ] En ambientes con baseline: grants sobre tablas existentes corridos a mano por el DBA (2.6) y documentados en `db/README.md`
- [ ] `db/scripts/requirements.txt` con pymssql==2.4.1
- [ ] `db/scripts/setup_env.sh` en `.gitignore`
- [ ] `to_snake()` con fix de prefijo `id`
- [ ] `COLUMN_OVERRIDES` para columnas todo-minúsculas
- [ ] `SKIP_SQL_TABLES` con owned-type tables
- [ ] `_relax_audit_not_null()` ejecutado antes de datos
- [ ] `pg_column_types()` para coerción bool→int selectiva
- [ ] `--verify` pasa con 0 discrepancias (excepto huérfanos FK conocidos) y respeta `SKIP_SQL_TABLES`
- [ ] Motor de cada instancia confirmado con `gcloud sql instances describe` (la de origen suele tener un nombre que parece la de destino)
- [ ] Usuario de migración con `UPDATE` sobre las secuencias, no solo `USAGE`
- [ ] Tablas del origen que V001 no cubre: revisadas, y confirmado que las que traen datos quedan fuera a propósito
- [ ] Secuencias verificadas **después** de cargar (3.12); el cotejo de conteos no las cubre
- [ ] Build .NET pasa (dotnet build, dotnet test)
- [ ] validate-migrations en CI pasa (Flyway contra postgres efímero)
- [ ] No hay stored procedures en el proyecto (verificar: `grep -r "CREATE PROCEDURE" source/`)
- [ ] Cada `R__*.sql` con función/procedimiento termina con `GRANT EXECUTE ON FUNCTION/PROCEDURE ... TO usr_app_role`
- [ ] Variables `DEV_DB_NAME` / `PRE_DB_NAME` / `PROD_DB_NAME` definidas en GitLab CI/CD
- [ ] `.gitlab/CODEOWNERS` con la sección `[Base de datos] @human-groups/DBA` para `/db/migrations/` y `/db/flyway.conf`
- [ ] `UnspecifiedKindDateTimeConverter` aplicado en `ConfigureConventions` (fechas `Kind=Utc` no revientan)
- [ ] Zona de `GETDATE()` del SQL Server origen verificada; PL/pgSQL usa `now() at time zone '<zona>'`, no `localtimestamp`
