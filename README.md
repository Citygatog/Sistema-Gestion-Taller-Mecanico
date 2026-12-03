# Sistema de gestión de clientes, vehículos y reparaciones de un taller mecánico

Aplicación compuesta por una API REST desarrollada con **Python, FastAPI y SQLModel**, una base de datos **SQLite** y un cliente de escritorio desarrollado con **Java Swing**.

El sistema permite administrar clientes, vehículos y reparaciones, consultar las reparaciones asociadas a un vehículo y filtrar reparaciones por estado.

## Tabla de contenido

- [Características](#características)
- [Tecnologías](#tecnologías)
- [Estructura](#estructura)
- [Modelos y relaciones](#modelos-y-relaciones)
- [Capturas de pantalla](#capturas-de-pantalla)
- [Requisitos](#requisitos)
- [Instalación y ejecución](#instalación-y-ejecución)
- [Endpoints](#endpoints)
- [Arquitectura Java](#arquitectura-java)

---

## Características

- CRUD completo de clientes, vehículos y reparaciones.
- Asociación de vehículos con clientes.
- Asociación de reparaciones con vehículos.
- Consulta de reparaciones por vehículo.
- Filtro de reparaciones por estado.
- Validación de datos y manejo de respuestas HTTP.
- Interfaz gráfica Java Swing.
- Documentación interactiva mediante Swagger.

## Tecnologías

| Componente | Tecnología |
|---|---|
| Backend | Python 3, FastAPI, SQLModel |
| Base de datos | SQLite |
| Cliente | Java 21, Swing |
| Comunicación HTTP | Java HttpClient |
| JSON | Jackson |
| Gestión de dependencias Java | Maven |
| Documentación API | Swagger UI |

## Estructura

```text
Sistema-Gestion-Taller/
├── api/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── database.py
│   │   ├── models.py
│   │   ├── schemas.py
│   │   └── routers/
│   │       ├── clientes.py
│   │       ├── vehiculos.py
│   │       └── reparaciones.py
│   └── requirements.txt
├── cliente/
│   ├── pom.xml
│   └── src/
├── docs/
│   ├── modelo-datos.png
│   ├── diagrama-clases.png
│   └── capturas/
├── .gitignore
└── README.md
```

## Modelos y relaciones

### Cliente

Almacena nombres, apellidos, documento, teléfono y correo electrónico.

### Vehículo

Almacena placa, marca, modelo, año, color y `cliente_id`, que identifica al cliente relacionado.

### Reparación

Almacena fecha de ingreso, descripción, costo, estado, observaciones y `vehiculo_id`, que identifica al vehículo relacionado.

### Relaciones

- **Cliente 1:N Vehículo:** un cliente puede tener varios vehículos; cada vehículo pertenece a un cliente.
- **Vehículo 1:N Reparación:** un vehículo puede tener varias reparaciones; cada reparación corresponde a un vehículo.

Diagrama: [`docs/modelo-datos.png`](docs/modelo-datos.png).

---

## Capturas de pantalla

Las siguientes imágenes muestran las principales funcionalidades de la aplicación.

### Menú principal

![Menú principal](docs/capturas/menu-principal.png)

### Gestión de clientes

![Gestión de clientes](docs/capturas/gestion-clientes.png)

### Gestión de vehículos

![Gestión de vehículos](docs/capturas/gestion-vehiculos.png)

### Gestión de reparaciones

![Gestión de reparaciones](docs/capturas/gestion-reparaciones.png)

### Consultas adicionales

![Consultas adicionales](docs/capturas/consultas-adicionales.png)

### Documentación Swagger

![Swagger](docs/capturas/swagger.png)

> Guarda las capturas dentro de `docs/capturas/` utilizando los nombres indicados. GitHub mostrará las imágenes cuando existan en las rutas correspondientes.

---

## Requisitos

Antes de ejecutar el proyecto, instala:

- Python 3.
- Java JDK 21.
- Apache NetBeans o un IDE compatible con proyectos Maven.
- Conexión a Internet para descargar las dependencias la primera vez.

No es necesario instalar Git si descargas el repositorio desde GitHub mediante **Code → Download ZIP**.

---

## Instalación y ejecución

Los siguientes pasos están escritos para Windows y PowerShell.

### 1. Descargar el proyecto

1. Abre el repositorio en GitHub.
2. Selecciona **Code → Download ZIP**.
3. Extrae el archivo ZIP.
4. Abre PowerShell en la carpeta principal del proyecto, donde se encuentran `api`, `cliente` y `docs`.

### 2. Crear el entorno virtual e instalar dependencias de Python

Desde la carpeta principal del proyecto, ejecuta:

```powershell
python -m venv .venv
```

Activa el entorno virtual:

```powershell
.venv\Scripts\Activate.ps1
```

Si PowerShell bloquea la activación, ejecuta:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Después, vuelve a activar el entorno virtual.

Instala las dependencias:

```powershell
pip install -r api/requirements.txt
```

### 3. Iniciar la API

Desde la carpeta principal, entra en `api`:

```powershell
cd api
```

Inicia el servidor:

```powershell
uvicorn app.main:app --reload
```

Cuando el servidor esté activo, estará disponible en:

- API: http://127.0.0.1:8000
- Swagger UI: http://127.0.0.1:8000/docs

Mantén esta terminal abierta mientras utilizas el cliente Java.

**Base de datos:** la aplicación crea las tablas al iniciar. El archivo SQLite local no se incluye en el repositorio; por eso, en una instalación nueva la base de datos comienza sin los registros de prueba anteriores. Ejecuta Uvicorn desde la carpeta `api`, ya que la ruta de SQLite está configurada de forma relativa.

### 4. Abrir y ejecutar el cliente Java

1. Abre Apache NetBeans.
2. Selecciona **File → Open Project**.
3. Busca y selecciona la carpeta `cliente`.
4. Espera a que NetBeans reconozca el proyecto Maven y descargue las dependencias declaradas en `pom.xml`.
5. Ubica la clase principal `Main.java`.
6. Ejecuta el proyecto desde NetBeans.

Si NetBeans solicita la clase principal, selecciona:

```text
com.mycompany.clientetallermecanico.Main
```

La API debe estar ejecutándose antes de iniciar el cliente Java. La dirección utilizada por el cliente es:

```text
http://127.0.0.1:8000
```

---

## Endpoints

Los tres recursos principales cuentan con operaciones CRUD:

| Recurso | Operaciones |
|---|---|
| Clientes | `GET`, `GET/{id}`, `POST`, `PUT/{id}`, `DELETE/{id}` |
| Vehículos | `GET`, `GET/{id}`, `POST`, `PUT/{id}`, `DELETE/{id}` |
| Reparaciones | `GET`, `GET/{id}`, `POST`, `PUT/{id}`, `DELETE/{id}` |

### Endpoint adicional de relación

```http
GET /vehiculos/{vehiculo_id}/reparaciones
```

Ejemplo:

```http
GET /vehiculos/1/reparaciones
```

Obtiene las reparaciones asociadas al vehículo indicado.

### Endpoint adicional con filtro

```http
GET /reparaciones?estado=Pendiente
```

Permite filtrar las reparaciones por estado. Los estados contemplados son `Pendiente`, `En proceso`, `Finalizada` y `Cancelada`.

---

## Arquitectura Java

El cliente de escritorio utiliza el patrón Modelo-Vista-Controlador (MVC), junto con una capa de repositorios y un componente central de comunicación HTTP.

- **model:** clases que representan Cliente, Vehiculo y Reparacion.
- **view:** ventanas y componentes gráficos de Swing.
- **controller:** gestiona eventos y coordina las vistas con los repositorios.
- **repository:** implementa las operaciones CRUD y utiliza la interfaz genérica `CrudRepository<T>`.
- **config:** contiene `ApiClient`, encargado de enviar las solicitudes HTTP a FastAPI.

Diagrama: [`docs/diagrama-clases.png`](docs/diagrama-clases.png).

---
