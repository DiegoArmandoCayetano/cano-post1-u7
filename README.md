# 🛒 Gestión de Productos - Spring Boot

## 📌 Descripción del Proyecto

Este proyecto consiste en una aplicación web desarrollada con **Spring Boot** que implementa un sistema CRUD (Crear, Leer, Actualizar, Eliminar) para la gestión de productos.

Se utiliza el patrón **MVC (Modelo - Vista - Controlador)** junto con **Thymeleaf** como motor de plantillas para la interfaz web. Los datos se almacenan en memoria mediante una estructura `HashMap`, simulando una base de datos.

Además, se implementa el patrón **Post/Redirect/Get (PRG)** para evitar el reenvío de formularios y mejorar la experiencia del usuario.

---

## ⚙️ Tecnologías utilizadas

* Java 17
* Spring Boot 3
* Maven
* Thymeleaf
* HTML

---

## ▶️ Instrucciones de ejecución

1. Clonar el repositorio:

```bash
git clone https://github.com/TuUsuario/cano-post1-u7.git
cd cano-post1-u7
```

2. Ejecutar la aplicación:

```bash
mvn spring-boot:run
```

3. Abrir en el navegador:

```bash
http://localhost:8080/productos
```

---

## 🧩 Funcionalidades

* ✔ Listar productos
* ✔ Crear nuevos productos
* ✔ Editar productos existentes
* ✔ Eliminar productos
* ✔ Persistencia en memoria
* ✔ Implementación del patrón PRG

---

## 📸 Capturas de pantalla

### 📋 Lista de productos inicial

![Lista de productos](docs/Lista_mostrar_3_productos.PNG)

---

### ➕ Crear nuevo producto

![Crear producto](docs/crear_nuevo_producto.PNG)

---

### 🆕 Producto creado

![Producto creado](docs/nuevo_producto_creado.PNG)

---

### ✏️ Editar producto

![Editar producto](docs/editar_producto.PNG)

---

### ✅ Producto editado

![Producto editado](docs/producto_editado.PNG)

---

### 🗑️ Producto eliminado

![Producto eliminado](docs/producto_eliminado.PNG)

---

## 👨‍💻 Autor

Diego Armando Cayetano Bautista Cano

---
