# 🐍 CRUD Django 6 + SQLite3 — Guía Paso a Paso

## Requisitos
- Python 3.12.1 ✅
- SQLite3 3.45.3 ✅
- Django 6 (instalar en paso 1)
- `venv` (viene con Python)

## Modelo: `Task`

| Campo | Tipo | Opciones |
|-------|------|----------|
| `title` | `CharField(max_length=200)` | |
| `description` | `TextField()` | `blank=True` |
| `completed` | `BooleanField()` | `default=False` |
| `created_at` | `DateTimeField()` | `auto_now_add=True` |

## Estructura final del proyecto

```
django-contenido-estatico/
├── .gitignore
├── requirements.txt
├── manage.py
├── db.sqlite3
├── mysite/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
└── tasks/
    ├── __init__.py
    ├── admin.py
    ├── apps.py
    ├── models.py
    ├── views.py
    ├── urls.py
    ├── templates/
    │   └── tasks/
    │       ├── task_list.html
    │       ├── task_detail.html
    │       ├── task_form.html
    │       └── task_confirm_delete.html
    └── migrations/
        └── __init__.py
```

---

## Paso 0 — Entorno Virtual (venv)

Aislar dependencias del proyecto del sistema.

**Linux/macOS:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows:**
```bash
python -m venv .venv
.venv\Scripts\activate
```

Verás `(.venv)` en el prompt. Para salir: `deactivate`.

Crear también `.gitignore` y `requirements.txt`:

**.gitignore:**
```
.venv/
*.pyc
__pycache__/
db.sqlite3
.DS_Store
```

**requirements.txt:**
```
django>=6.0,<7.0
```

Congelar dependencias después de instalar:
```bash
pip freeze > requirements.txt
```

**Docs:**
- https://docs.python.org/3/library/venv.html
- https://docs.djangoproject.com/en/6.0/topics/install/#installing-official-release

---

## Paso 1 — Instalar Django

```bash
pip install django
pip freeze > requirements.txt   # guardar dependencia
```

**Docs:** https://docs.djangoproject.com/en/6.0/topics/install/

---

## Paso 2 — Crear el proyecto

```bash
django-admin startproject mysite .
```

Esto crea:
- `manage.py` — utilidad de línea de comandos
- `mysite/` — paquete del proyecto con configuración

**Docs:** https://docs.djangoproject.com/en/6.0/intro/tutorial01/#creating-a-project

**Archivo `mysite/settings.py`** — configuración principal del proyecto.

**DATABASES** por defecto ya usa SQLite3:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}
```

**ALLOWED_HOSTS y CSRF** — IMPORTANTE si usas Codespaces o similar:
```python
ALLOWED_HOSTS = ['*', 'localhost', '127.0.0.1', '.app.github.dev']

CSRF_TRUSTED_ORIGINS = [
    'https://*.app.github.dev',
    'https://localhost:8000',
    'http://localhost:8000',
]

SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
```

**Doc:** https://docs.djangoproject.com/en/6.0/ref/settings/#allowed-hosts
- `ALLOWED_HOSTS` — https://docs.djangoproject.com/en/6.0/ref/settings/#allowed-hosts
- `CSRF_TRUSTED_ORIGINS` — https://docs.djangoproject.com/en/6.0/ref/settings/#csrf-trusted-origins
- `SECURE_PROXY_SSL_HEADER` — https://docs.djangoproject.com/en/6.0/ref/settings/#secure-proxy-ssl-header
- `django.db.backends.sqlite3` — https://docs.djangoproject.com/en/6.0/ref/databases/#sqlite-notes

---

## Paso 3 — Crear la app

```bash
python manage.py startapp tasks
```

**Docs:** https://docs.djangoproject.com/en/6.0/intro/tutorial01/#creating-the-polls-app

---

## Paso 4 — Registrar la app en `INSTALLED_APPS`

Editar `mysite/settings.py`:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'tasks',  # <-- añadir esta línea
]
```

**Docs:** https://docs.djangoproject.com/en/6.0/ref/settings/#std-setting-INSTALLED_APPS

---

## Paso 5 — Modelo `Task` (`tasks/models.py`)

```python
from django.db import models
from django.urls import reverse

class Task(models.Model):
    title = models.CharField(max_length=200)
    description = models.TextField(blank=True)
    completed = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.title

    def get_absolute_url(self):
        return reverse('task_detail', args=[str(self.pk)])
```

**Docs:**
- https://docs.djangoproject.com/en/6.0/topics/db/models/
- https://docs.djangoproject.com/en/6.0/ref/models/fields/
- https://docs.djangoproject.com/en/6.0/ref/models/instances/#get-absolute-url
- https://docs.djangoproject.com/en/6.0/ref/urlresolvers/#reverse

**Explicación campos:**
- `CharField` — texto corto, requiere `max_length`
- `TextField` — texto largo sin límite, `blank=True` permite vacío
- `BooleanField` — verdadero/falso, `default=False`
- `DateTimeField` — fecha+hora, `auto_now_add=True` pone la fecha solo al crear

---

## Paso 6 — Migraciones

```bash
python manage.py makemigrations tasks
python manage.py migrate
```

**Docs:**
- https://docs.djangoproject.com/en/6.0/topics/migrations/
- https://docs.djangoproject.com/en/6.0/ref/django-admin/#makemigrations
- https://docs.djangoproject.com/en/6.0/ref/django-admin/#migrate

---

## Paso 7 — Admin (`tasks/admin.py`)

```python
from django.contrib import admin
from .models import Task

@admin.register(Task)
class TaskAdmin(admin.ModelAdmin):
    list_display = ('title', 'completed', 'created_at')
    list_filter = ('completed',)
    search_fields = ('title',)
```

**Docs:** https://docs.djangoproject.com/en/6.0/ref/contrib/admin/

---

## Paso 8 — Vistas CRUD (`tasks/views.py`)

Usando **Class-Based Views (CBV)** + **ModelForm** con Bootstrap:

```python
from django import forms
from django.views.generic import ListView, DetailView, CreateView, UpdateView, DeleteView
from django.urls import reverse_lazy
from .models import Task

class TaskForm(forms.ModelForm):
    class Meta:
        model = Task
        fields = ['title', 'description', 'completed']
        widgets = {
            'title': forms.TextInput(attrs={'class': 'form-control'}),
            'description': forms.Textarea(attrs={'class': 'form-control', 'rows': 3}),
            'completed': forms.CheckboxInput(attrs={'class': 'form-check-input'}),
        }

class TaskListView(ListView):
    model = Task
    template_name = 'tasks/task_list.html'
    context_object_name = 'tasks'

class TaskDetailView(DetailView):
    model = Task
    template_name = 'tasks/task_detail.html'
    context_object_name = 'task'

class TaskCreateView(CreateView):
    model = Task
    form_class = TaskForm
    template_name = 'tasks/task_form.html'
    success_url = reverse_lazy('task_list')

class TaskUpdateView(UpdateView):
    model = Task
    form_class = TaskForm
    template_name = 'tasks/task_form.html'
    success_url = reverse_lazy('task_list')

class TaskDeleteView(DeleteView):
    model = Task
    template_name = 'tasks/task_confirm_delete.html'
    success_url = reverse_lazy('task_list')
```

**Docs:**
- https://docs.djangoproject.com/en/6.0/topics/class-based-views/
- https://docs.djangoproject.com/en/6.0/ref/class-based-views/generic-display/#listview
- https://docs.djangoproject.com/en/6.0/ref/class-based-views/generic-display/#detailview
- https://docs.djangoproject.com/en/6.0/ref/class-based-views/generic-editing/#createview
- https://docs.djangoproject.com/en/6.0/ref/class-based-views/generic-editing/#updateview
- https://docs.djangoproject.com/en/6.0/ref/class-based-views/generic-editing/#deleteview
- https://docs.djangoproject.com/en/6.0/topics/forms/modelforms/
- https://docs.djangoproject.com/en/6.0/ref/forms/widgets/
- https://docs.djangoproject.com/en/6.0/ref/urlresolvers/#reverse-lazy

**Explicación:**
- `TaskForm` — ModelForm personalizado con widgets de Bootstrap
- `widgets` — define el HTML de cada campo (`form-control`, `form-check-input`)
- `form_class` — reemplaza a `fields` en las vistas para usar el form personalizado
- `ListView`, `DetailView`, `CreateView`, `UpdateView`, `DeleteView` — vistas genéricas

---

## Paso 9 — URLs de la app (`tasks/urls.py`)

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.TaskListView.as_view(), name='task_list'),
    path('<int:pk>/', views.TaskDetailView.as_view(), name='task_detail'),
    path('create/', views.TaskCreateView.as_view(), name='task_create'),
    path('<int:pk>/update/', views.TaskUpdateView.as_view(), name='task_update'),
    path('<int:pk>/delete/', views.TaskDeleteView.as_view(), name='task_delete'),
]
```

**Docs:** https://docs.djangoproject.com/en/6.0/topics/http/urls/

Enlazar en proyecto (`mysite/urls.py`) y agregar redirect de `/` a `/tasks/`:

```python
from django.contrib import admin
from django.urls import path, include
from django.views.generic import RedirectView

urlpatterns = [
    path('', RedirectView.as_view(url='/tasks/'), name='home'),
    path('admin/', admin.site.urls),
    path('tasks/', include('tasks.urls')),
]
```

**Docs:** https://docs.djangoproject.com/en/6.0/ref/urls/#include
- `RedirectView` — https://docs.djangoproject.com/en/6.0/ref/class-based-views/base/#redirectview

---

## Paso 10 — Templates con Bootstrap 5

Crear carpeta: `tasks/templates/tasks/`

Todos los templates usan **Bootstrap 5 vía CDN**:
```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
```

**Docs Bootstrap:** https://getbootstrap.com/docs/5.3/getting-started/introduction/

---

### `tasks/templates/tasks/task_list.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Task List</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">
    <div class="container py-5">
        <div class="d-flex justify-content-between align-items-center mb-4">
            <h1 class="mb-0">Tasks</h1>
            <a href="{% url 'task_create' %}" class="btn btn-primary">+ New Task</a>
        </div>
        <div class="list-group">
            {% for task in tasks %}
                <a href="{% url 'task_detail' task.pk %}" class="list-group-item list-group-item-action d-flex justify-content-between align-items-center">
                    {{ task.title }}
                    {% if task.completed %}
                        <span class="badge bg-success rounded-pill">Done</span>
                    {% else %}
                        <span class="badge bg-warning text-dark rounded-pill">Pending</span>
                    {% endif %}
                </a>
            {% empty %}
                <div class="list-group-item text-center text-muted">No tasks yet.</div>
            {% endfor %}
        </div>
    </div>
</body>
</html>
```

---

### `tasks/templates/tasks/task_detail.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{{ task.title }}</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">
    <div class="container py-5">
        <div class="card shadow-sm">
            <div class="card-header d-flex justify-content-between align-items-center">
                <h2 class="mb-0">{{ task.title }}</h2>
                <span class="badge {% if task.completed %}bg-success{% else %}bg-warning text-dark{% endif %} fs-6">
                    {% if task.completed %}Completed{% else %}Pending{% endif %}
                </span>
            </div>
            <div class="card-body">
                <p class="card-text">{{ task.description|linebreaks }}</p>
                <hr>
                <p class="text-muted mb-0">Created: {{ task.created_at|date:"M d, Y H:i" }}</p>
            </div>
            <div class="card-footer d-flex gap-2">
                <a href="{% url 'task_update' task.pk %}" class="btn btn-primary">Edit</a>
                <a href="{% url 'task_delete' task.pk %}" class="btn btn-danger">Delete</a>
                <a href="{% url 'task_list' %}" class="btn btn-outline-secondary ms-auto">Back</a>
            </div>
        </div>
    </div>
</body>
</html>
```

---

### `tasks/templates/tasks/task_form.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{% if object %}Edit{% else %}New{% endif %} Task</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">
    <div class="container py-5">
        <div class="card shadow-sm">
            <div class="card-header">
                <h2 class="mb-0">{% if object %}Edit{% else %}New{% endif %} Task</h2>
            </div>
            <div class="card-body">
                <form method="post">
                    {% csrf_token %}
                    {% for field in form %}
                        {% if field.name == 'completed' %}
                            <div class="form-check mb-3">
                                {{ field }}
                                <label class="form-check-label" for="{{ field.id_for_label }}">{{ field.label }}</label>
                            </div>
                        {% else %}
                            <div class="mb-3">
                                <label class="form-label" for="{{ field.id_for_label }}">{{ field.label }}</label>
                                {{ field }}
                            </div>
                        {% endif %}
                        {% if field.errors %}
                            <div class="text-danger small mb-2">{{ field.errors }}</div>
                        {% endif %}
                    {% endfor %}
                    <button type="submit" class="btn btn-primary">Save</button>
                    <a href="{% url 'task_list' %}" class="btn btn-outline-secondary">Cancel</a>
                </form>
            </div>
        </div>
    </div>
</body>
</html>
```

---

### `tasks/templates/tasks/task_confirm_delete.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Delete Task</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">
    <div class="container py-5">
        <div class="card shadow-sm border-danger">
            <div class="card-header bg-danger text-white">
                <h2 class="mb-0">Delete Task</h2>
            </div>
            <div class="card-body text-center">
                <p class="fs-5">Are you sure you want to delete <strong>"{{ task }}"</strong>?</p>
                <p class="text-danger">This action cannot be undone.</p>
                <form method="post">
                    {% csrf_token %}
                    <button type="submit" class="btn btn-danger">Yes, delete</button>
                    <a href="{% url 'task_list' %}" class="btn btn-outline-secondary">Cancel</a>
                </form>
            </div>
        </div>
    </div>
</body>
</html>
```

---

**Docs Template Language:**
- https://docs.djangoproject.com/en/6.0/topics/templates/
- https://docs.djangoproject.com/en/6.0/ref/templates/language/
- https://docs.djangoproject.com/en/6.0/ref/templates/builtins/
- https://docs.djangoproject.com/en/6.0/ref/csrf/

**Template tags Bootstrap útiles:**
- `{% url 'name' arg %}` — genera URL por nombre
- `{% csrf_token %}` — protección CSRF (obligatorio en POST)
- `{% for x in list %} ... {% empty %} ... {% endfor %}` — bucles
- `{% if %} ... {% else %} ... {% endif %}` — condicionales
- `{{ var|yesno:"Yes,No" }}` — filtro booleano
- `{{ var|linebreaks }}` — convierte saltos de línea en `<br>` o `<p>`
- `{{ form.as_p }}` — renderiza formulario como párrafos (alternativa)
- `field.name`, `field.label`, `field.errors`, `field.id_for_label` — propiedades del campo

---

## Paso 11 — Crear superusuario

```bash
python manage.py createsuperuser
```

**Docs:** https://docs.djangoproject.com/en/6.0/ref/django-admin/#createsuperuser

---

## Paso 12 — Ejecutar servidor

```bash
python manage.py runserver
```

**Docs:** https://docs.djangoproject.com/en/6.0/ref/django-admin/#runserver

Visitar:
- `http://127.0.0.1:8000/` — redirige a lista de tareas
- `http://127.0.0.1:8000/tasks/` — lista de tareas
- `http://127.0.0.1:8000/admin/` — panel admin

---

## Referencias rápidas

| Concepto | Doc Link |
|----------|----------|
| Django Overview | https://docs.djangoproject.com/en/6.0/ |
| Tutorial completo | https://docs.djangoproject.com/en/6.0/intro/tutorial01/ |
| Model fields reference | https://docs.djangoproject.com/en/6.0/ref/models/fields/ |
| Class-Based Views | https://docs.djangoproject.com/en/6.0/topics/class-based-views/ |
| ModelForms | https://docs.djangoproject.com/en/6.0/topics/forms/modelforms/ |
| Widgets | https://docs.djangoproject.com/en/6.0/ref/forms/widgets/ |
| Built-in template tags | https://docs.djangoproject.com/en/6.0/ref/templates/builtins/ |
| URL dispatcher | https://docs.djangoproject.com/en/6.0/topics/http/urls/ |
| Migrations | https://docs.djangoproject.com/en/6.0/topics/migrations/ |
| QuerySet API | https://docs.djangoproject.com/en/6.0/ref/models/querysets/ |
| Admin site | https://docs.djangoproject.com/en/6.0/ref/contrib/admin/ |
| Form handling | https://docs.djangoproject.com/en/6.0/topics/forms/ |
| Static files | https://docs.djangoproject.com/en/6.0/howto/static-files/ |
| CSRF protection | https://docs.djangoproject.com/en/6.0/ref/csrf/ |
| Bootstrap 5 | https://getbootstrap.com/docs/5.3/getting-started/introduction/ |
| venv (Python) | https://docs.python.org/3/library/venv.html |

---

## Comandos rápidos

```bash
# Entorno virtual
python3 -m venv .venv
source .venv/bin/activate    # Linux/macOS
.venv\Scripts\activate       # Windows

# Instalar
pip install django
pip freeze > requirements.txt

# Crear proyecto
django-admin startproject mysite .

# Crear app
python manage.py startapp tasks

# Migraciones
python manage.py makemigrations
python manage.py migrate

# Superusuario
python manage.py createsuperuser

# Servidor
python manage.py runserver

# Shell interactiva
python manage.py shell
```

---

## Extras para aprender más

- **Django Admin**: personalizar `admin.py`
- **Static files**: CSS/JS, https://docs.djangoproject.com/en/6.0/howto/static-files/
- **Autenticación**: login/logout, https://docs.djangoproject.com/en/6.0/topics/auth/
- **Testing**: https://docs.djangoproject.com/en/6.0/topics/testing/
- **REST API**: Django REST Framework (DRF)
