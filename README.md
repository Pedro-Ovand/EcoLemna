# EcoLemna

Plataforma web integral de comercio electrónico, difusión científica y capacitación técnica enfocada en la nutrición acuícola sostenible mediante el aprovechamiento de *Lemna minor* (lenteja de agua).

## Descripción General

EcoLemna conecta la biotecnología acuícola con el comercio digital y el impacto social. La aplicación permite a productores y usuarios adquirir harina proteica de *Lemna minor* y acceder de manera gratuita a programas de transferencia tecnológica que incluyen manuales técnicos traducidos a lenguas indígenas (zapoteco y náhuatl) y sesiones de capacitación mensual.

## Características Principales

* **Catálogo y Oferta Comercial:** Presentación de producto único optimizada (**Harina de Lemna**, presentación de 50g a $51.63 MXN) y módulo de **Capacitación Técnica** sin costo ($0.00 MXN).
* **Carrito de Compras y Reglas de Negocio:** Cálculo dinámico de totales, validación obligatoria de inicio de sesión antes del checkout y bloqueo de adquisición única tanto en cliente como en servidor para evitar registros duplicados del servicio gratuito.
* **Gestión de Usuarios y Perfil:** Registro, autenticación y actualización de datos personales, dirección de envío y contraseña mediante modales interactivos conectados a API REST.
* **Asistente Virtual (EcoBot):** Chatbot integrado con procesamiento de intenciones por palabras clave que responde consultas sobre precios, tiempos de envío, propiedades nutricionales de la *Lemna minor* y detalles de capacitación.
* **Diseño Responsivo y Accesible:** Interfaz construida con componentes modulares, iconografía vectorial SVG y cumplimiento de estándares de accesibilidad web (ARIA).

## Stack Tecnológico

* **Frontend:** Next.js (App Router), React, TypeScript, Tailwind CSS
* **Componentes UI e Iconografía:** shadcn/ui (Radix UI), Lucide React (SVG)
* **Backend:** Next.js Route Handlers (API REST)
* **Base de Datos:** MySQL (`ecolemna_db`)

## Estructura del Proyecto

```text
EcoLemna/
├── app/
│   ├── api/
│   │   ├── auth/          # Endpoints de autenticación y actualización de perfil
│   │   ├── chat/          # Lógica del asistente virtual EcoBot
│   │   ├── orders/        # Registro de pedidos y validación de servicio único
│   │   └── products/      # Consulta del catálogo desde MySQL
│   ├── login/             # Vista de inicio de sesión y registro
│   ├── globals.css        # Estilos globales y variables de tema
│   ├── layout.tsx         # Estructura principal de la aplicación
│   └── page.tsx           # Página de inicio
├── components/
│   ├── ui/                # Componentes base de shadcn/ui (Dialog, Button, Input, etc.)
│   ├── formats-section.tsx # Catálogo, tarjeta de capacitación y modal de carrito
│   └── header.tsx         # Barra de navegación y modal de edición de perfil
├── lib/
│   └── db.ts              # Configuración del pool de conexiones a MySQL
└── public/                # Recursos estáticos e imágenes de producto
```

## Requisitos Previos

* Node.js v18 o superior
* Servidor MySQL (XAMPP, WAMP, MariaDB o instancia dedicada)
* npm o pnpm

## Instalación y Configuración Local

1. **Clonar el repositorio:**
   ```bash
   git clone [https://github.com/Pedro-Ovand/EcoLemna.git](https://github.com/Pedro-Ovand/EcoLemna.git)
   cd EcoLemna
   ```

2. **Instalar dependencias:**
   ```bash
   npm install
   ```

3. **Configurar la base de datos:**
   * Crea una base de datos llamada `ecolemna_db` en tu gestor de MySQL.
   * Importa el archivo `.sql` correspondiente con la estructura de las tablas `productos`, `usuarios` y `pedidos`.

4. **Configurar variables de entorno:**
   Crea un archivo `.env.local` en la raíz del proyecto con las credenciales de tu entorno local:
   ```env
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=
   DB_NAME=ecolemna_db
   ```

5. **Ejecutar el servidor de desarrollo:**
   ```bash
   npm run dev
   ```
   La aplicación estará disponible en `http://localhost:3000`.

## Endpoints Principales de la API

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/products` | Obtiene el listado de productos y servicios disponibles desde la tabla `productos`. |
| `POST` | `/api/orders` | Registra una nueva orden en `pedidos` y valida que no exista adquisición previa de capacitación. |
| `PUT` | `/api/auth/profile` | Actualiza nombre, correo, dirección de envío y contraseña del usuario. |
| `POST` | `/api/chat` | Procesa los mensajes del usuario y devuelve respuestas automatizadas de EcoBot. |

## Autor

**Pedro Emmanuel Ovando González**  
Ingeniería en Sistemas Computacionales  
GitHub: [@Pedro-Ovand](https://github.com/Pedro-Ovand)
