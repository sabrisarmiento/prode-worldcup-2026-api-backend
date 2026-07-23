# API Backend de ProDe - Mundial 2026

![Python](https://img.shields.io/badge/python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/flask-2.x-black?style=for-the-badge&logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/mysql-8.x-00758F?style=for-the-badge&logo=mysql&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-HATEOAS-orange?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-yellow?style=for-the-badge)

Este proyecto consiste en el desarrollo de una API utilizando Python y Flask para gestionar el fixture y un ProDe para el Mundial de 2026. La API permite administrar partidos, registrar resultados, gestionar usuarios y calcular un ranking de puntos basado en las predicciones

---

## Índice

- [Tech Stack & Arquitectura](#-tech-stack--arquitectura)
- [Mi rol en el proyecto](#-mi-rol-en-el-proyecto)
- [Instrucciones de ejecución](#-instrucciones-de-ejecución)
- [Ejecución de la base de datos](#-ejecución-de-la-base-de-datos)
- [Funcionamiento del código](#️-funcionamiento-del-código)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Pruebas e integración con Postman](#-pruebas-e-integración-con-postman)
- [Ejemplos de uso](#-ejemplos-de-uso)
  - [Validaciones generales](#️-validaciones-generales)
  - [Gestión de usuarios](#-gestión-de-usuarios)
  - [Gestión de partidos](#-gestión-de-partidos)
  - [Gestión de ranking](#-gestión-de-ranking)
  - [Manejo de errores](#-manejo-de-errores)

---

## Tech Stack & Arquitectura

| Área | Detalle |
|---|---|
| **Backend & API** | Python 3.10+, Flask, arquitectura RESTful, Blueprints modularizados, paginación dinámicamente enlazada |
| **Base de datos** | MySQL, `mysql-connector-python`, DataGrip (diseño, modelado y ejecución DDL/DML) |
| **Testing & herramientas** | Postman (testing y validación de endpoints HTTP), `python-dotenv` (manejo seguro de variables de entorno) |

---

## Mi rol en el proyecto

Proyecto desarrollado de forma colaborativa en la materia **Introducción al Desarrollo de Software** de la Facultad de Ingeniería de Buenos Aires. Dentro del desarrollo, me enfoqué en:

- **Backend Development:** diseño e implementación central de los endpoints de la API REST utilizando Flask y controladores modularizados
- **Database Architecture:** modelado e implementación completa del schema relacional en MySQL, optimización de consultas y creación de los scripts de migración y seeder de datos iniciales
- **Lógica de negocio & algoritmos:** desarrollo integral del motor de scoring para el ProDe (cálculo de puntos por acertar ganador vs. resultado exacto), control del estado temporal de los partidos y validaciones avanzadas de entrada
- **Estándares REST & HATEOAS:** formateo de respuestas JSON estandarizadas e implementación de navegación por hipermedios (`_links`) en colecciones paginadas

---

## Instrucciones de ejecución

Seguí estos pasos para levantar el proyecto

### 1. Requisitos previos
- Python 3.10 o superior
- MySQL Server
- Postman (o similar) para probar los endpoints

### 2. Creación y activación del entorno virtual

Desde la terminal, parado en la carpeta raíz del proyecto (`TP2-MUNDIAL`), ejecutá:

**Crear entorno** (si no está creado)
```bash
python -m venv .venv
```

**Activar entorno**

| Sistema | Comando |
|---|---|
| Windows (PowerShell) | `.\.venv\Scripts\Activate.ps1` |
| Windows (CMD) | `.\.venv\Scripts\Activate` |
| macOS / Linux | `source .venv/bin/activate` |

### 3. Instalación de dependencias

Con el entorno virtual activo, ejecutá:

```bash
pip install -r requirements.txt
```

---

## Ejecución de la base de datos

Seguí estos pasos en orden para la configuración de la base de datos

### 1. Configurar la base de datos en DataGrip
1. En DataGrip, andá a **Database Explorer → Data Source → MySQL**
2. En la configuración, ingresá tu usuario (`root`) y contraseña
3. Una vez conectado, hacé clic derecho sobre `localhost` y seleccioná **New → Query Console**
4. Copiá todo el código SQL que se encuentra dentro del archivo de la carpeta `/scripts`
5. Pegalo en la consola que abriste en DataGrip

### 2. Configurar el archivo `.env`

Creá un archivo llamado exactamente `.env` en la raíz del proyecto con el siguiente contenido, ajustando tu usuario y contraseña:

```env
DB_USER=root
DB_PASSWORD=1234
```

> **Nota:** prestá atención a que no haya espacios al momento de poner el usuario y la contraseña

### 3. Iniciar el servidor

Con el entorno virtual activo y las librerías instaladas, ejecutá:

```bash
python backend/app.py
```

La API estará disponible en: **`http://localhost:8000`**

En DataGrip, seleccioná todo el bloque de código **hasta la línea 42** y ejecutalo con el botón verde Esto creará automáticamente la base de datos y todas sus tablas

---

## Funcionamiento del código

La estructura del proyecto sigue una separación de capas para facilitar el mantenimiento y la escalabilidad:

| Capa | Descripción |
|---|---|
| `app.py` | Punto de entrada de la aplicación, configura Flask y registra los blueprints de cada módulo |
| **Rutas** (`rutas/`) | Define los endpoints de la API, recibe las peticiones, valida parámetros como `limit` y `offset` de paginación, y devuelve las respuestas JSON con los códigos de estado correspondientes |
| **Controladores** (`controladores/`) | Procesa los datos, interactúa con la base de datos y realiza validaciones complejas, como verificar que un partido no se haya jugado antes de permitir una predicción |
| **Base de datos** (`database/`) | Centraliza la conexión y ejecución de queries mediante `mysql-connector` |
| **HATEOAS** | Las respuestas de los listados incluyen enlaces de navegación (`_first`, `_next`, `_prev`, `_last`) |

---

## Estructura del proyecto

```
├── backend/
│   ├── controladores/       # Lógica de negocio y reglas del ProDe
│   │   ├── controlador_partido.py
│   │   ├── controlador_ranking.py
│   │   ├── controlador_resultado.py
│   │   └── controlador_usuario.py
│   ├── database/            # Conexión a MySQL y scripts DDL/DML
│   │   ├── scripts/
│   │   │   └── database_tpbackend.sql
│   │   └── database.py
│   ├── docs/                # Documentación e integración
│   │   └── prode_worldcup_2026.postman_collection.json
│   ├── rutas/               # Blueprints y definición de endpoints de la API
│   │   ├── ruta_partido.py
│   │   ├── ruta_predicciones.py
│   │   ├── ruta_ranking.py
│   │   └── ruta_usuario.py
│   └── app.py               # Punto de entrada de la aplicación Flask
├── .gitignore
├── LICENSE
└── requirements.txt
```

---

## Pruebas e integración con Postman

El repositorio incluye una colección completa de Postman preparada para importar y probar de forma inmediata todos los endpoints de la API (con ejemplos de request body, parámetros de paginación y respuestas de error)

Podés encontrar el archivo en: [`/docs/prode_worldcup_2026.postman_collection.json`](./docs/prode_worldcup_2026.postman_collection.json)

**Cómo probarlo:**
1. Abrí Postman
2. Hacé clic en **Import** (arriba a la izquierda)
3. Arrastrá o seleccioná el archivo `prode_world_2026.postman_collection.json`
4. Ya podés ejecutar las peticiones enviando datos directamente a `http://localhost:8000`

---

## Ejemplos de uso

A continuación se muestran ejemplos básicos de lo que se espera como resultado de algunos de los endpoints

### Validaciones generales

| Regla | Detalle |
|---|---|
| Equipos | El equipo local y visitante no pueden ser iguales |
| Partidos duplicados | No se permiten |
| Fases válidas | `grupos`, `dieciseisavos`, `octavos`, `cuartos`, `semis`, `final` |
| Formato de fecha | `YYYY-MM-DD` |
| Goles | Deben ser enteros ≥ 0 |
| Predicciones | Solo se puede predecir un partido que **no haya comenzado**, y **una sola vez por usuario** |

**Puntaje ProDe**

| Acierto | Puntos |
|---|---|
| Resultado exacto | **3 pts** |
| Ganador / empate | **1 pt** |

---

### Gestión de usuarios

#### Crear usuario
`POST /usuarios`

**Body**
```json
{
  "nombre": "Sabrina Araceli Sarmiento",
  "email": "sabrisarmientodev@gmail.com"
}
```

**Response `201 Created`**
```json
{
  "id": 1
}
```

#### Consultar usuarios
`GET /usuarios`

**Response `200 OK`**
```json
{
  "total": 1,
  "usuarios": [
    {
      "id": 1,
      "nombre": "Sabrina Araceli Sarmiento",
      "email": "sabrisarmientodev@gmail.com"
    }
  ],
  "_links": {
    "_first": { "href": "/usuarios?_limit=10&_offset=0" },
    "_last": { "href": "/usuarios?_limit=10&_offset=0" }
  }
}
```

#### Obtener usuario por ID
`GET /usuarios/{id}`

**Ejemplo:** `GET /usuarios/1`

**Response `200 OK`**
```json
{
  "id": 1,
  "nombre": "Sabrina Araceli Sarmiento",
  "email": "sabrisarmientodev@gmail.com"
}
```

#### Actualizar usuario
`PUT /usuarios/{id}`

**Ejemplo:** `PUT /usuarios/1`

**Body**
```json
{
  "nombre": "Sabrina Araceli Sarmiento Modificado",
  "email": "sabrisarmientodev.modificado@gmail.com"
}
```

**Response:** `204 No Content`

#### Eliminar usuario
`DELETE /usuarios/{id}`

**Ejemplo:** `DELETE /usuarios/1`

**Response:** `204 No Content`

---

### Gestión de partidos

#### Crear partido
`POST /partidos`

**Body**
```json
{
  "equipo_local": "Argentina",
  "equipo_visitante": "Brasil",
  "fecha": "2026-06-10",
  "fase": "GRUPOS"
}
```

**Response `201 Created`**
```json
{
  "mensaje": "Partido creado exitosamente",
  "id": 1
}
```

#### Consultar partidos
`GET /partidos`

**Response `200 OK`**
```json
{
  "partidos": [
    {
      "equipo_local": "Argentina",
      "equipo_visitante": "Brasil",
      "fase": "grupos",
      "fecha": "Wed, 10 Jun 2026 00:00:00 GMT",
      "id": 1
    }
  ],
  "_links": {
    "_first": { "href": "..." },
    "_last": { "href": "..." }
  }
}
```

#### Actualizar un partido
`PUT /partidos/{id}`

**Ejemplo:** `PUT /partidos/1`

**Body**
```json
{
  "equipo_local": "Argentina",
  "equipo_visitante": "Uruguay",
  "fecha": "2026-06-12",
  "fase": "grupos"
}
```

**Response:** `204 No Content`

#### Cargar resultado del partido
`PUT /partidos/{id}/resultados`

**Ejemplo:** `PUT /partidos/1/resultados`

**Body**
```json
{
  "local": 2,
  "visitante": 1
}
```

**Response:** `204 No Content`

#### Crear una predicción
`POST /partidos/{id}/prediccion`

**Ejemplo:** `POST /partidos/1/prediccion`

**Body**
```json
{
  "id_usuario": 1,
  "goles_local": 2,
  "goles_visitante": 1
}
```

**Response `201 Created`**
```json
{
  "message": "Predicción registrada correctamente."
}
```

---

### Gestión de ranking

#### Consultar ranking
`GET /ranking`

**Response `200 OK`**
```json
{
  "total": 2,
  "ranking": [
    {
      "id_usuario": 1,
      "puntos": 3
    },
    {
      "id_usuario": 2,
      "puntos": 1
    }
  ],
  "_links": {
    "_first": { "href": "/ranking?_limit=10&_offset=0" },
    "_next": { "href": "/ranking?_limit=10&_offset=10" },
    "_prev": { "href": null },
    "_last": { "href": "/ranking?_limit=10&_offset=20" }
  }
}
```

---

### Manejo de errores

Los errores siguen el siguiente formato estándar:

```json
{
  "errors": [
    {
      "code": "400",
      "message": "Bad Request",
      "level": "error",
      "description": "Descripción específica del error"
    }
  ]
}
```

#### Ejemplo

`POST /partidos`

**Body**
```json
{
  "equipo_local": "Argentina",
  "equipo_visitante": "Argentina",
  "fecha": "2026-06-10",
  "fase": "GRUPOS"
}
```

**Response `400 Bad Request`**
```json
{
  "errors": [
    {
      "code": "400",
      "message": "Bad Request",
      "level": "error",
      "description": "El equipo local y visitante no pueden ser el mismo"
    }
  ]
}
```