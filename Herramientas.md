# Herramientas y Tecnologías

## Lenguajes de Programación

**HTML5**
- Descripción: Lenguaje de marcado para organizar el contenido de la pagina.
- Justificación: Estandar para el desarrollo web y se complementa bien con CSS y JS.

**CSS3**
- Descripción: Lenguaje de estilos para dar diseño a la pagina.
- Justificación: Facil de vincular con HTML y facilita dar apariencia a la pagina, ademas del diseño responsive.

**JavaScript**
- Descripción: Lenguaje de programación para añadir interactividad.
- Justificación: Se complementa bien con HTML y CSS, se puede usar tanto para front como backend y su despliegue es sencillo.

## Frameworks y Librerías

**React.js**
- Descripción: Librería de JavaScript para construir interfaces de usuario dinámicas.
- Justificación: Permite construir el dashboard con una interfaz dinamica, y ya se tiene experiencia previa con esta tecnología.

**Recharts**
- Descripción: Librería de gráficos para React.
- Justificación: Se necesita para implementar graficos.

**grammY**
- Descripción: Framework de JavaScript para crear bots de Telegram.
- Justificación: Se utiliza para recibir y procesar mensajes del bot, tanto mediante polling en desarrollo como mediante webhook en producción.

## Plataforma y Backend

**Node.js 22 o superior + Express**
- Descripción: Entorno de ejecución y framework para crear aplicaciones del lado del servidor.
- Justificación: Permite manejar la lógica de negocio (registrar gastos, ingresos, transferencias) en JavaScript.

**PostgreSQL (Supabase)**
- Descripción: Sistema de base de datos relacional, alojado en la nube mediante Supabase.
- Justificación: Además de la base de datos, Supabase incluye autenticación integrada (Google y correo/contraseña) ya lista para usar, evitando construir este sistema desde cero, ademas ya se tiene experiencia con postgress.

**Telegram Bot API**
- Descripción: API oficial de Telegram para crear y operar bots.
- Justificación: Es gratuito y no requiere la aprobacion de una cuenta de negocio.

**Groq API**
- Descripción: Servicio en la nube que ejecuta modelos de IA de código abierto a alta velocidad.
- Justificación: Permite que el bot interprete mensajes en lenguaje natural (monto, categoría, tipo de movimiento) sin necesidad de administrar un servidor propio para correr la IA.

**Modelo de IA**
- Descripción: Se utiliza `openai/gpt-oss-20b` a través de Groq para interpretar mensajes en lenguaje natural y devolver sus datos en formato estructurado.
- Justificación: Permite utilizar el modo estricto que obliga al modelo a responder siempre con una salida estructurada, en formato JSON.

## Despliegue

**Vercel** 
- Descripción: Plataforma de hosting para aplicaciones frontend.
- Justificación: Se conecta directo con GitHub y despliega automáticamente en cada cambio, su plan gratuito ofrece hasta 100 gb de transferencias.

**Railway**
- Descripción: Plataforma de hosting para aplicaciones backend con servidor persistente.
- Justificación: Mantiene el servidor Express corriendo de forma continua, necesario para procesar los mensajes del bot en cualquier momento y ofrece 5 USD de credito de prueba.

## Herramientas de Desarrollo

**Git + GitHub (plan gratuito)**
- Descripción: Sistema de control de versiones y repositorio en la nube.
- Justificación: Ya en uso desde el inicio del proyecto para mantener el historial de cambios y el tablero de HU.

**Visual Studio Code**
- Descripción: Editor de código gratuito con extensiones útiles para desarrollo web.
- Justificación: Facilita la escritura y mantenimiento del codigo, ya se tiene experiencia con esta herramienta.

**Postman**
- Descripción: Herramienta para probar APIs y endpoints del backend.
- Justificación: Permite verificar que las funciones de registrar gastos, ingresos y transferencias funcionen correctamente antes de integrarlas con el bot y el frontend.