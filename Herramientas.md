# Herramientas y Tecnologías

## Lenguajes de Programación

**HTML5**
- Descripción: Lenguaje de marcado para estructurar el contenido de la página.
- Justificación: Es el estándar en desarrollo web y permite crear la base de todas las pantallas (dashboard, login, gestión de categorías).

**CSS3**
- Descripción: Lenguaje de estilos para dar diseño y adaptabilidad.
- Justificación: Permite personalizar la apariencia de la plataforma (paleta verde definida en los mockups) y cumplir el requerimiento de interfaz responsive.

**JavaScript (ES6+)**
- Descripción: Lenguaje de programación para añadir interactividad.
- Justificación: Necesario tanto en el frontend (actualizar el dashboard sin recargar la página) como en el backend, ya que todo el stack (Node.js) corre sobre JavaScript.

## Frameworks y Librerías

**React.js**
- Descripción: Librería de JavaScript para construir interfaces de usuario dinámicas.
- Justificación: Permite construir el dashboard con componentes reutilizables (tarjetas de categoría, filas de movimientos), y ya se tiene experiencia previa con esta tecnología.

**Recharts** *(sugerencia mía, aún sin confirmar contigo)*
- Descripción: Librería de gráficos para React.
- Justificación: Se necesita para implementar la HU "Ver gráfico por categoría" (el gráfico de dona que ya se diseñó en el mockup), en vez de construir un gráfico desde cero con SVG puro.

## Plataforma y Backend

**Node.js + Express**
- Descripción: Entorno de ejecución y framework para crear aplicaciones del lado del servidor.
- Justificación: Permite manejar la lógica de negocio (registrar gastos, ingresos, transferencias) en JavaScript, con buen rendimiento y sin costos de licencias.

**PostgreSQL (vía Supabase)**
- Descripción: Sistema de base de datos relacional, alojado en la nube mediante Supabase.
- Justificación: Además de la base de datos, Supabase incluye autenticación integrada (Google y correo/contraseña) ya lista para usar, evitando construir ese sistema desde cero.

**Telegram Bot API**
- Descripción: API oficial de Telegram para crear y operar bots.
- Justificación: Es el canal principal de registro de movimientos, elegido por ser gratuito y no requerir aprobación de cuenta de negocio (a diferencia de WhatsApp).

**Groq API**
- Descripción: Servicio en la nube que ejecuta modelos de IA de código abierto a alta velocidad.
- Justificación: Permite que el bot interprete mensajes en lenguaje natural (monto, categoría, tipo de movimiento) sin necesidad de administrar un servidor propio para correr la IA.

## Despliegue

**Vercel** *(sugerencia mía, aún sin confirmar contigo)*
- Descripción: Plataforma de hosting para aplicaciones frontend.
- Justificación: Se conecta directo con GitHub y despliega automáticamente en cada cambio, cumpliendo el requisito de tener la aplicación accesible públicamente.

**Railway** *(mencionado en la pizarra de tu profesor)*
- Descripción: Plataforma de hosting para aplicaciones backend con servidor persistente.
- Justificación: A diferencia de un hosting serverless, mantiene el servidor Express corriendo de forma continua, necesario para procesar los mensajes del bot en cualquier momento.

## Herramientas de Desarrollo

**Git + GitHub (plan gratuito)**
- Descripción: Sistema de control de versiones y repositorio en la nube.
- Justificación: Ya en uso desde el inicio del proyecto para mantener el historial de cambios y el tablero de HU.

**Visual Studio Code**
- Descripción: Editor de código gratuito con extensiones útiles para desarrollo web.
- Justificación: No requiere licencia y facilita la escritura, depuración y mantenimiento del código.

**Postman**
- Descripción: Herramienta para probar APIs y endpoints del backend.
- Justificación: Permite verificar que las funciones de registrar gastos, ingresos y transferencias funcionen correctamente antes de integrarlas con el bot y el frontend.