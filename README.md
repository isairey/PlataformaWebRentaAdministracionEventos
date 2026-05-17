<div align="center">

<img width="220" src="https://cdn-icons-png.flaticon.com/512/3003/3003984.png" />

# 🎭 Tamasha Event Rental System

### Plataforma web de renta y administración de eventos 🚀

<p align="center">
  <b>Tamasha Event Rental System</b> es una plataforma desarrollada para gestionar eventos, reservaciones y renta de mobiliario mediante un sistema moderno, dinámico y centralizado.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/EventRental-WebPlatform-E91E63?style=for-the-badge">
  <img src="https://img.shields.io/badge/EventManagement-System-9C27B0?style=for-the-badge">
  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
  <img src="https://img.shields.io/badge/OpenSource-Academic-success?style=for-the-badge">
</p>

<p align="center">
  <a href="#-acerca-del-proyecto">Acerca</a> •
  <a href="#-módulos-del-sistema">Módulos</a> •
  <a href="#-características">Características</a> •
  <a href="#-tecnologías-utilizadas">Tecnologías</a> •
  <a href="#-vista-previa">Vista previa</a>
</p>

</div>

---

# 🌌 Acerca del proyecto

**Tamasha Event Rental System** es un sistema web orientado a la administración y renta de servicios para eventos, permitiendo gestionar reservaciones, clientes, mobiliario y espacios mediante una plataforma moderna y eficiente.

El sistema fue diseñado para:

- 🎉 Gestionar eventos
- 🪑 Administrar mobiliario
- 📅 Controlar reservaciones
- 👥 Gestionar usuarios
- 🔍 Consultar disponibilidad
- 📊 Supervisar operaciones
- 🔐 Administrar accesos
- 🌐 Automatizar procesos de renta

---

# ✨ Características

## 🎪 Gestión de eventos

- 📅 Organización de eventos
- 🏢 Gestión de espacios
- 🎉 Administración de celebraciones
- 📋 Información detallada
- ⚡ Control dinámico

---

## 🪑 Gestión de mobiliario

- 🏷️ Registro de productos
- 📦 Gestión de inventario
- 💰 Administración de precios
- 📊 Control de disponibilidad
- 🔄 Actualización dinámica

---

## 👥 Gestión de usuarios

- 👤 Registro de clientes
- 🔐 Inicio de sesión
- 📄 Gestión de perfiles
- ⚡ Administración centralizada
- 📊 Control de accesos

---

## 📊 Panel administrativo

- 📈 Dashboard administrativo
- 👥 Gestión de clientes
- 🪑 Administración de productos
- 📅 Supervisión de reservaciones
- 🔐 Gestión de permisos

---

# 👨‍💼 Módulos del sistema

## 🛠️ Admin Module

Este módulo funciona como administrador principal del sistema.

### Funcionalidades:

- 👥 Gestión de usuarios
- 🪑 Administración de inventario
- 📅 Gestión de reservaciones
- 📊 Control administrativo
- ⚡ Moderación del sistema
- 🔐 Gestión de permisos

---

## 👤 Customer Module

Este módulo es utilizado por clientes que desean rentar productos y servicios para eventos.

### Funcionalidades:

- 🔍 Buscar productos y servicios
- 📋 Consultar detalles
- 📅 Reservar eventos
- 📞 Contactar administradores
- 🎉 Gestionar solicitudes

---

## 🏢 Inventory Module

Este módulo administra todos los productos y recursos disponibles para renta.

### Funcionalidades:

- 📦 Gestión de inventario
- 🪑 Registro de mobiliario
- 💰 Configuración de precios
- 📊 Control de stock
- ⚡ Actualización dinámica

---

# 🛠️ Tecnologías utilizadas

## 🎨 Frontend

<p>
  <img src="https://skillicons.dev/icons?i=html,css,bootstrap,js" />
</p>

- HTML5
- CSS3
- Bootstrap
- JavaScript

---

## ⚙️ Backend

<p>
  <img src="https://skillicons.dev/icons?i=php,nodejs" />
</p>

- PHP / Node.js
- CRUD System
- Gestión de sesiones
- Arquitectura web

---

## 🗄️ Base de datos

<p>
  <img src="https://skillicons.dev/icons?i=mysql" />
</p>

- MySQL
- Relaciones SQL
- Persistencia de datos
- Gestión de reservaciones

---

## 🧰 Herramientas

<p>
  <img src="https://skillicons.dev/icons?i=git,github,vscode" />
</p>

- Git
- GitHub
- Visual Studio Code
- XAMPP / WAMP

---

# 📂 Estructura del proyecto

```bash
tamasha-event-rental-system/
│
├── admin/                    # Panel administrativo
├── customer/                 # Módulo cliente
├── inventory/                # Gestión de inventario
├── reservations/             # Sistema de reservaciones
├── assets/                   # Recursos frontend
├── database/                 # Scripts SQL
├── uploads/                  # Imágenes y recursos
├── includes/                 # Configuración del sistema
├── index.php                 # Página principal
├── README.md
└── LICENSE
```

---

# ⚡ Instalación

## 📋 Requisitos

- PHP 7+
- MySQL
- Apache
- XAMPP / WAMP
- Navegador moderno

---

# 🚀 Configuración del proyecto

## 1️⃣ Clonar repositorio

```bash
git clone https://github.com/isairey/tamasha-event-rental-system.git
```

---

## 2️⃣ Mover archivos

Copiar proyecto hacia:

```bash
xampp/htdocs/tamasha-event-rental-system/
```

---

## 3️⃣ Crear base de datos

Crear base:

```bash
tamasha_event_rental
```

---

## 4️⃣ Importar SQL

Importar:

```bash
database/tamasha_event_rental.sql
```

---

## 5️⃣ Configurar conexión

Editar:

```bash
includes/config.php
```

Agregar:

```php
define('DB_HOST','localhost');
define('DB_USER','root');
define('DB_PASS','');
define('DB_NAME','tamasha_event_rental');
```

---

## 6️⃣ Ejecutar proyecto

Abrir:

```bash
http://localhost/tamasha-event-rental-system/
```

---

# 📊 Funcionalidades principales

## 🎉 Gestión de eventos

- Organización de eventos
- Gestión de reservaciones
- Administración de espacios
- Control de disponibilidad

---

## 👥 Administración de usuarios

- Registro y autenticación
- Gestión de perfiles
- Administración de clientes
- Roles administrativos

---

## 📦 Gestión de inventario

- Registro de productos
- Administración de stock
- Actualización dinámica
- Control de mobiliario

---

# 📸 Vista previa

## 🖥️ Interfaces del sistema

<div align="center">

### 🎭 Página principal
![Home](https://dummyimage.com/1200x600/880E4F/ffffff&text=Tamasha+Event+Rental)

### 📅 Sistema de reservaciones
![Reservations](https://dummyimage.com/1200x600/AD1457/ffffff&text=Reservations+System)

### 🪑 Gestión de inventario
![Inventory](https://dummyimage.com/1200x600/C2185B/ffffff&text=Inventory+Management)

### 👥 Gestión de clientes
![Customers](https://dummyimage.com/1200x600/D81B60/ffffff&text=Customer+Management)

### 📊 Dashboard administrativo
![Dashboard](https://dummyimage.com/1200x600/880E4F/ffffff&text=Admin+Dashboard)

### 🎉 Gestión de eventos
![Events](https://dummyimage.com/1200x600/AD1457/ffffff&text=Event+Management)

</div>

---

# 🧠 Objetivos del proyecto

## 🎯 Aprendizaje y administración

- Desarrollo web full stack
- Gestión de eventos
- Bases de datos relacionales
- CRUD administrativos
- Sistemas de autenticación
- Arquitectura web
- Automatización de reservaciones

---

# 🚧 Roadmap

## 🔮 Próximas mejoras

- 📱 Aplicación móvil
- ☁️ Infraestructura cloud
- 💳 Pagos electrónicos
- 📊 Dashboard avanzado
- 🤖 Recomendaciones inteligentes
- 🌐 API REST moderna
- 🔔 Notificaciones en tiempo real

---

# 🤝 Contribuciones

Las contribuciones son bienvenidas ❤️

## Cómo contribuir

1. Fork del proyecto

```bash
git checkout -b feature/nueva-funcionalidad
```

2. Commit

```bash
git commit -m "✨ Nueva funcionalidad"
```

3. Push

```bash
git push origin feature/nueva-funcionalidad
```

4. Pull Request 🚀

---

# 👨‍💻 Desarrollador

<div align="center">

## Isai Reyes — Full Stack Developer

Desarrollador apasionado por plataformas de eventos, sistemas administrativos y arquitectura web moderna 🚀

</div>

---

# 🌟 Apoya el proyecto

⭐ Dale una estrella  
🍴 Haz fork  
📢 Comparte el proyecto

---

# 📜 Licencia

Proyecto open source orientado al aprendizaje y administración de sistemas de eventos y renta.

---

<div align="center">

### 🎭 Tamasha Event Rental System — administración inteligente de eventos y reservaciones 🚀

</div>
