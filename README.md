# VentasFix

**Sistema web de administración empresarial**

VentasFix es una aplicación web diseñada para centralizar y facilitar la administración de usuarios, productos y clientes empresa mediante una interfaz intuitiva y una API REST segura.

El sistema permite gestionar información comercial desde un panel administrativo, incorporando autenticación, validación de datos y operaciones CRUD para mantener la información organizada.

## Características principales

- **Autenticación segura:** inicio de sesión mediante JSON Web Token (JWT).
- **Gestión de usuarios:** creación, consulta, edición y eliminación de usuarios.
- **Gestión de productos:** administración de productos, precios y niveles de stock.
- **Gestión de clientes:** registro y administración de clientes empresa.
- **Dashboard administrativo:** visualización general de la información del sistema.
- **Validación de datos:** control de campos obligatorios y restricciones de información.
- **Protección de contraseñas:** almacenamiento mediante hash con bcryptjs.
- **API REST:** servicios para administrar la información mediante solicitudes HTTP.
- **Control de acceso:** protección de endpoints mediante middleware JWT.

## Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| React | Desarrollo de la interfaz de usuario |
| Node.js | Entorno de ejecución del backend |
| Express | Construcción de la API REST |
| MySQL | Gestión de la base de datos |
| Sequelize | Mapeo objeto-relacional (ORM) |
| JWT | Autenticación y autorización |
| bcryptjs | Hash de contraseñas |
| Axios | Comunicación entre frontend y backend |
| Bootstrap | Diseño de la interfaz |
| Postman | Pruebas de servicios API |
| Git / GitHub | Control de versiones |

## Arquitectura

VentasFix utiliza una arquitectura cliente-servidor que separa el frontend del backend.

**Frontend**
- Interfaz desarrollada con React.
- Componentes reutilizables.
- Páginas y mantenedores administrativos.
- Consumo de servicios mediante Axios.
- Protección de rutas privadas.

**Backend**
- Servidor desarrollado con Node.js y Express.
- Rutas para usuarios, productos, clientes y autenticación.
- Controladores para gestionar solicitudes HTTP.
- Servicios con lógica de negocio.
- Modelos Sequelize para interactuar con MySQL.
- Middleware para verificar tokens JWT.

## Módulos del sistema

### Dashboard
Panel principal que presenta información general sobre usuarios, productos y clientes registrados.

### Usuarios
Permite crear, consultar, modificar y eliminar usuarios. Incorpora validación del correo institucional `@ventasfix.cl`.

### Productos
Permite administrar productos, incluyendo SKU, descripción, imagen, precios y stock. El precio de venta considera el 19 % de IVA sobre el precio neto.

### Clientes empresa
Permite gestionar información de empresas clientes, incluyendo RUT, razón social, rubro, dirección y datos de contacto.

## Seguridad

La aplicación incorpora mecanismos de seguridad para proteger el acceso a la información:

- Autenticación mediante JWT.
- Protección de endpoints mediante middleware.
- Contraseñas almacenadas mediante hash con bcryptjs.
- Validación de credenciales.
- Uso de variables de entorno para la configuración sensible.
- Interceptor de Axios para incorporar el token en las solicitudes autenticadas.

## Instalación y ejecución

Para ejecutar el proyecto localmente, es necesario contar con Node.js y MySQL instalados.

Clonar el repositorio:

```bash
git clone https://github.com/bsbraniff/VentasFix.git
```

Ingresar al directorio:

```bash
cd VentasFix
```

Instalar las dependencias del frontend y backend desde sus respectivos directorios:

```bash
npm install
```

Configurar las variables de entorno necesarias para la conexión a MySQL y la autenticación.

Iniciar los servicios utilizando los scripts definidos en cada `package.json`.

> La configuración exacta de ejecución depende de los scripts y la estructura del proyecto.

## Pruebas

Se utilizó Postman para verificar los endpoints de la API REST, incluyendo:

- Inicio de sesión.
- Consultas de registros.
- Creación de registros.
- Actualización de información.
- Eliminación de registros.
- Validaciones de datos.
- Acceso a rutas protegidas.
- Respuestas ante solicitudes no autorizadas.

## Control de versiones

El código fuente se encuentra alojado en GitHub, utilizando Git para mantener el historial de cambios y facilitar el seguimiento del desarrollo.

## Repositorio

[https://github.com/bsbraniff/VentasFix](https://github.com/bsbraniff/VentasFix)

---

**VentasFix — Administración empresarial en un solo lugar.**
