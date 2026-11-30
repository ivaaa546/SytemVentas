# 🛒 SystemVentas — Sistema de Gestión Comercial e Inventario en Java

**SystemVentas** es una aplicación de escritorio desarrollada en **Java (Swing)** con base de datos **MySQL** y **arquitectura en 4 capas**, diseñada para administrar el ciclo completo de compras, almacén, facturación, clientes, proveedores y usuarios de un negocio.

---

## ✨ Características Principales

- 📦 **Gestión de Almacén:** Control de artículos, categorías, stock e imágenes de productos.
- 🧾 **Módulo de Compras e Ingresos:** Registro de compras a proveedores, comprobantes y actualización automática de existencias mediante triggers en MySQL.
- 💰 **Módulo de Ventas y Facturación:** Emisión de ventas a clientes, cálculo de impuestos/totales y anulación con reversión automática de stock.
- 👥 **Control de Acceso y Roles:** Gestión de usuarios, permisos por rol (Administrador, Almacenero, Vendedor) y autenticación.
- 📄 **Reportes en PDF:** Generación y exportación de reportes de compras y ventas en formato PDF.

---

## 🏗️ Arquitectura del Proyecto (4 Capas)

```text
src/
├── Datos/          # Capa de acceso a datos (DAO) y consultas SQL
├── Entidades/      # Modelos de dominio (Articulo, Categoria, Venta, Ingreso, Usuario, Rol, Persona)
├── Negocio/        # Lógica de negocio, validaciones y controladores
├── Presentacion/   # Interfaces gráficas de usuario (Java Swing Forms)
└── database/       # Configuración y pool de conexión JDBC a MySQL
```

---

## 🛠️ Stack Tecnológico

- **Lenguaje & UI:** Java (JDK 8+), Java Swing, JCalendar
- **Base de Datos:** MySQL (`sistema_ventas.sql` con Triggers para control de inventario)
- **Conectividad & Reportes:** JDBC (`mysql-connector-java`), exportación PDF (`Driver-Pdf`)
- **IDE / Build:** Apache NetBeans (Ant `build.xml`)

---

## 🚀 Instalación y Puesta en Marcha

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/ivaaa546/SytemVentas.git
   ```

2. **Importar la base de datos en MySQL:**
   - Crea una base de datos en tu servidor MySQL (ej. `sistema_ventas`).
   - Importa el archivo `sistema_ventas (1).sql` incluido en la raíz del proyecto.

3. **Configurar la conexión:**
   - Revisa las credenciales de conexión dentro de `src/database/` para que coincidan con tu usuario y contraseña de MySQL local.

4. **Ejecutar el proyecto:**
   - Abre el proyecto en **Apache NetBeans** (o tu IDE Java preferido).
   - Asegúrate de que las librerías `.jar` (`mysql-connector-java-5.1.6-bin.jar`, `jcalendar-1.4.jar` y las de `Driver-Pdf/`) estén agregadas en `Libraries`.
   - Compila y ejecuta la aplicación.
