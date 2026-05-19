# Migraciones en Django

## ¿Qué son las migraciones?

Las migraciones son archivos Python que Django genera automáticamente para reflejar los cambios que haces en `models.py` en la base de datos SQLite3 (o cualquier otra).

Son el equivalente a un **control de versiones para tu base de datos**.

---

## Ciclo de vida de una migración

```
Editas models.py
      ↓
python manage.py makemigrations
      ↓
Se crea un archivo en tasks/migrations/XXXX_initial.py
      ↓
python manage.py migrate
      ↓
Se ejecuta el SQL en la base de datos
```

---

## Comandos principales

### `makemigrations` — preparar los cambios

```bash
python manage.py makemigrations
```

Escanea `models.py` de todas las apps y crea archivos con los cambios detectados.

```bash
python manage.py makemigrations tasks
```

Solo escanea la app `tasks`.

```bash
python manage.py makemigrations --dry-run
```

Muestra lo que haría sin crear los archivos.

**Docs:** https://docs.djangoproject.com/en/6.0/ref/django-admin/#makemigrations

---

### `migrate` — aplicar los cambios

```bash
python manage.py migrate
```

Aplica todas las migraciones pendientes a la base de datos.

```bash
python manage.py migrate tasks
```

Solo aplica migraciones de la app `tasks`.

**Docs:** https://docs.djangoproject.com/en/6.0/ref/django-admin/#migrate

---

### `showmigrations` — ver estado

```bash
python manage.py showmigrations
```

Muestra todas las migraciones con `[X]` (aplicadas) o `[ ]` (pendientes).

```
admin
 [X] 0001_initial
 [X] 0002_logentry_remove_auto_add
auth
 [X] 0001_initial
 [X] 0002_alter_permission_name_max_length
tasks
 [X] 0001_initial
contenttypes
 [X] 0001_initial
sessions
 [X] 0001_initial
```

**Docs:** https://docs.djangoproject.com/en/6.0/ref/django-admin/#showmigrations

---

### `sqlmigrate` — ver el SQL

```bash
python manage.py sqlmigrate tasks 0001
```

Muestra el código SQL real que se ejecutará:

```sql
BEGIN;
--
-- Create model Task
--
CREATE TABLE "tasks_task" (
    "id" integer NOT NULL PRIMARY KEY AUTOINCREMENT,
    "title" varchar(200) NOT NULL,
    "description" text NOT NULL,
    "completed" bool NOT NULL,
    "created_at" datetime NOT NULL
);
COMMIT;
```

**Docs:** https://docs.djangoproject.com/en/6.0/ref/django-admin/#sqlmigrate

---

## Anatomía de un archivo de migración

`tasks/migrations/0001_initial.py`:

```python
from django.db import migrations, models

class Migration(migrations.Migration):
    initial = True

    dependencies = [
    ]

    operations = [
        migrations.CreateModel(
            name='Task',
            fields=[
                ('id', models.BigAutoField(...)),
                ('title', models.CharField(max_length=200)),
                ('description', models.TextField(blank=True)),
                ('completed', models.BooleanField(default=False)),
                ('created_at', models.DateTimeField(auto_now_add=True)),
            ],
        ),
    ]
```

- `initial = True` — es la primera migración de esta app
- `dependencies` — migraciones de otras apps que deben ejecutarse antes
- `operations` — lista de cambios (crear modelo, añadir campo, etc.)

**Docs:** https://docs.djangoproject.com/en/6.0/topics/migrations/#migration-files

---

## Escenarios comunes

### 1. Primer modelo

```bash
python manage.py makemigrations tasks
python manage.py migrate
```

### 2. Agregar un campo nuevo

Editas `models.py`:
```python
class Task(models.Model):
    title = models.CharField(max_length=200)
    description = models.TextField(blank=True)
    completed = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    priority = models.IntegerField(default=0)  # <-- nuevo campo
```

```bash
python manage.py makemigrations tasks
python manage.py migrate
```

Django te preguntará qué valor poner a los registros existentes (elige `1` para valor por defecto ahora, o `2` para salir y agregar `default=...`).

### 3. Eliminar un campo

Solo lo borras de `models.py` y corres `makemigrations` + `migrate`. Django elimina la columna.

### 4. Cambiar el tipo de un campo

Cambias `CharField` a `TextField`, Django genera una migración `AlterField`.

---

## Tabla de operaciones

| Operación | Qué hace | Código en models.py |
|-----------|----------|---------------------|
| `CreateModel` | Crea tabla | Nuevo modelo |
| `DeleteModel` | Elimina tabla | Borras la clase |
| `AddField` | Agrega columna | Nuevo campo |
| `RemoveField` | Elimina columna | Borras el campo |
| `AlterField` | Cambia tipo/opciones | Cambias el campo |
| `RenameField` | Renombra columna | Cambias el nombre |
| `RenameModel` | Renombra tabla | Cambias el nombre de la clase |
| `AddIndex` | Agrega índice | `db_index=True` |

**Docs:** https://docs.djangoproject.com/en/6.0/ref/migration-operations/

---

## Migraciones y SQLite3

SQLite3 tiene limitaciones con `ALTER TABLE`:
- No puede renombrar columnas
- No puede eliminar columnas (Django lo maneja recreando la tabla)
- No puede cambiar el tipo de una columna

Django maneja esto automáticamente.

**Docs:** https://docs.djangoproject.com/en/6.0/ref/databases/#sqlite-notes

---

## Buenas prácticas

1. **Siempre correr `makemigrations` después de editar `models.py`**
2. **Siempre correr `migrate` después de `makemigrations`**
3. **Nunca borrar archivos de migración** que ya fueron aplicados
4. **Commitear migraciones en git** (son parte del código)
5. Si borras la DB, puedes recrearla con:
   ```bash
   rm db.sqlite3
   python manage.py migrate
   python manage.py createsuperuser
   ```

---

## Revertir una migración

```bash
python manage.py migrate tasks 0001
```

Vuelve a la migración `0001` (deshace la `0002` y posteriores).

```bash
python manage.py migrate tasks zero
```

Deshace TODAS las migraciones de `tasks`.

**Docs:** https://docs.djangoproject.com/en/6.0/topics/migrations/#reversing-migrations

---

## Problemas comunes

| Problema | Causa | Solución |
|----------|-------|----------|
| `No changes detected` | No hay cambios en models.py | Verifica que guardaste el archivo |
| `Table already exists` | La migración ya fue aplicada | `python manage.py migrate --fake` |
| `django.db.utils.OperationalError: no such table` | No migraste | `python manage.py migrate` |
| `Field ... not found` | El campo no existe en la DB | `makemigrations` + `migrate` |
| Conflictos de migraciones | Dos branches con migraciones | Fusionar manualmente |

**Resolución de conflictos:**
```bash
python manage.py makemigrations --merge
```

---

## Resumen visual

```
models.py ──→ makemigrations ──→ 0001_initial.py ──→ migrate ──→ SQLite3 (.db)
   │                                    │                        │
   │ Cambias el modelo                  │ Archivo Python         │ CREATE TABLE
   │                                    │                        │
   └──→ makemigrations ──→ 0002_xxx.py ──→ migrate ──→ ALTER TABLE
```

---

## Enlaces útiles

- Documentación oficial: https://docs.djangoproject.com/en/6.0/topics/migrations/
- Referencia de operaciones: https://docs.djangoproject.com/en/6.0/ref/migration-operations/
- Comando `makemigrations`: https://docs.djangoproject.com/en/6.0/ref/django-admin/#makemigrations
- Comando `migrate`: https://docs.djangoproject.com/en/6.0/ref/django-admin/#migrate
- Comando `sqlmigrate`: https://docs.djangoproject.com/en/6.0/ref/django-admin/#sqlmigrate
- Comando `showmigrations`: https://docs.djangoproject.com/en/6.0/ref/django-admin/#showmigrations
