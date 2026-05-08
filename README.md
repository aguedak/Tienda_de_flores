# 🌸 API Tienda de Flores - Flask + Swagger

API REST desarrollada con Flask para gestionar un catálogo de flores y un carrito de compras. Incluye documentación interactiva con Swagger (Flasgger).

---

## 🚀 Características

* 📦 Catálogo de flores
* 🛒 Carrito de compras (agregar, restar, ver, vaciar)
* 📄 Documentación interactiva con Swagger
* ⚡ Backend simple y fácil de probar

---

## 🛠️ Tecnologías utilizadas

* Python 3
* Flask
* Flasgger (Swagger UI)

---

## 📥 Instalación

1. Clonar el repositorio:

```bash
git clone https://github.com/tu-usuario/tu-repo.git
cd tu-repo
```

2. Crear entorno virtual:

```bash
python -m venv venv
```

3. Activar entorno virtual:

* Windows:

```bash
venv\Scripts\activate
```

* Linux / Mac:

```bash
source venv/bin/activate
```

4. Instalar dependencias:

```bash
pip install flask flasgger
```

---

## ▶️ Ejecución

Ejecutar el servidor:

```bash
python app.py
```

Servidor disponible en:

👉 http://127.0.0.1:5000

---

## 📄 Swagger (Documentación interactiva)

Accedé a la documentación desde:

👉 http://127.0.0.1:5000/apidocs

Desde ahí podés probar todos los endpoints directamente.

---

## 📌 Endpoints principales

### 🌼 Obtener flores

```
GET /flores
```

---

### ➕ Agregar al carrito

```
POST /carrito/agregar
```

Body:

```json
{
  "id": 1
}
```

---

### ➖ Restar producto

```
POST /carrito/restar
```

Body:

```json
{
  "id": 1
}
```

---

### 🛒 Ver carrito

```
GET /carrito
```

---

### 🧹 Vaciar carrito

```
DELETE /carrito/vaciar
```

---

## 🧪 Ejemplo de uso

1. Ir a Swagger 👉 `/apidocs`
2. Seleccionar endpoint (ej: `/carrito/agregar`)
3. Click en **Try it out**
4. Enviar JSON:

```json
{
  "id": 1
}
```

5. Ejecutar ▶️

---

## 📂 Estructura del proyecto

```
📁 proyecto
 ├── app.py
 ├── README.md
 └── venv/
```

---

## 💡 Mejoras futuras

* 🔐 Sistema de usuarios
* 💾 Base de datos (SQLite / MySQL)
* 🎨 Frontend con HTML, CSS y JS
* 📦 Persistencia del carrito

---

## 👩‍💻 Autor

Desarrollado como proyecto educativo con Flask 🚀
