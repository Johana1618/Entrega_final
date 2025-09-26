# DigitalCore Solutions - Panel de Administración

## 📋 Descripción del Proyecto
Este proyecto es un sistema de administración web para DigitalCore Solutions que permite gestionar servicios tecnológicos. Incluye funcionalidades de autenticación, gestión de servicios y un sistema de promociones.

## 🛠️ Características Principales

### Autenticación
- Sistema de login seguro
- Recuperación de contraseña
- Gestión de sesiones
- Protección de rutas mediante autenticación

### Panel de Administración
- CRUD completo de servicios
- Gestión de promociones
- Buscador de servicios en tiempo real
- Visualización de servicios en formato tabla

### Gestión de Servicios
- Crear nuevos servicios
- Editar servicios existentes
- Eliminar servicios
- Activar/desactivar promociones
- Aplicación automática de descuentos

## 🚀 Funcionalidades Detalladas

### Servicios
- ID único para cada servicio
- Título del servicio
- Descripción
- Cantidad disponible
- Precio
- Imagen (emoji)
- Sistema de promociones (5% de descuento)

### Sistema de Alertas
- Alertas de éxito para creación y actualización
- Confirmaciones para eliminación
- Notificaciones de error
- Mensajes informativos para el usuario

## 💻 Tecnologías Utilizadas
- HTML5
- CSS3
- JavaScript (Vanilla)
- LocalStorage para persistencia de datos
- SweetAlert2 para notificaciones
- Diseño Responsive

## 📁 Estructura del Proyecto
```
Frontend/
│
├── data/
│   ├── servicios.json
│   └── usuario.json
│
├── images/
│   ├── ImagenHome.png
│   └── logo.png
│
├── js/
│   ├── crud.js
│   ├── detalle-servicio.js
│   ├── login.js
│   ├── panelAdmin.js
│   ├── recuperarPass.js
│   └── servicios.js
│
├── styles/
│   ├── alert.css
│   ├── detalleServicio.css
│   ├── index.css
│   ├── login.css
│   ├── panelAdmin.css
│   └── servicio.css
│
├── detalle-servicio.html
├── index.html
├── login.html
├── PanelAdmin.html
├── recuperarpass.html
└── servicio.html
```

## 🔧 Instalación y Uso

1. Clonar el repositorio:
\```bash
git clone https://github.com/Johana1618/Entrega_final
\```

2. Abrir el proyecto en un servidor local o directamente el archivo index.html

3. Credenciales de prueba:
- Usuario: admin
- Contraseña: 1234

## 📱 Características Responsive
- Diseño adaptable a diferentes dispositivos
- Menú responsive
- Tablas con scroll horizontal en móviles
- Modales adaptables

## 🔐 Seguridad
- Autenticación requerida para acceder al panel
- Validación de formularios
- Protección contra accesos no autorizados
- Manejo seguro de sesiones

## 💡 Características Adicionales
- Interfaz intuitiva y fácil de usar
- Sistema de búsqueda en tiempo real
- Gestión eficiente de datos locales
- Confirmaciones para acciones importantes
- Feedback visual para todas las acciones

## ⚙️ Configuración del Proyecto

### Requisitos Previos
- Navegador web moderno
- Servidor local (opcional)
- Git (para clonar el repositorio)

### Personalizacion
El proyecto permite personalizar:
- Estilos (mediante archivos CSS)
- Mensajes de alerta
- Porcentajes de descuento
- Iconos y logotipos

## 🤝 Contribución
Si deseas contribuir al proyecto:
1. Hacer fork del repositorio
2. Crear una nueva rama
3. Realizar los cambios
4. Enviar un pull request

## 📫 Contacto
Para preguntas o sugerencias, puedes:
- Crear un issue en el repositorio
- Contactar al equipo de desarrollo

## 📄 Licencia
Este proyecto está bajo la Licencia MIT - ver el archivo LICENSE.md para más detalles.

---
Desarrollado por Johana1618 © 2025