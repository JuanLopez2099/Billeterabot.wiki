# Gestión de Riesgos

| Riesgo | Categoría | Probabilidad | Impacto | Nivel (PXI) | Estrategia y Acciones |
|---|---|---|---|---|---|
| Se acaba el crédito de Railway | Externo | Posible | Catastrófico | Alto | **Evitar el riesgo:** utilizar otra cuenta para alojar el backend o pagar la mensualidad de Railway. |
| Se llega al límite de solicitudes diarias de Groq | Externo | Raro | Moderado | Medio | **Aceptar el riesgo:** Groq tiene límites de solicitudes tanto en su plan gratuito como en su plan con suscripción, y la app no cuenta con la cantidad de usuarios necesaria para llegar al límite. |
| Se llega al límite de 500 MB de Supabase | Externo | Poco probable | Mayor | Medio | **Aceptar el riesgo:** es muy difícil que la web alcance la cantidad de usuarios necesaria para llegar al límite. |
| El dashboard se vuelve lento con muchos movimientos | Escalabilidad | Posible | Moderado | Medio | **Reducir el riesgo:** paginar las listas de movimientos en vez de traerlos todos. |
| Añadir la creación de cuentas rompe la lista de cuentas que usa el bot | Requisitos | Posible | Moderado | Medio | **Reducir el riesgo:** que el backend consulte en la base de datos las cuentas de cada usuario antes de llamar a Groq y las incluya en las opciones. |
| Las keys (token del bot, llave de Groq, llave de Supabase) se suben por error a GitHub | Seguridad | Raro | Catastrófico | Medio | **Evitar el riesgo:** incluir el `.env` en el `.gitignore` y, si alguna de las llaves se sube por error, regenerarla inmediatamente. |
| Alguien adivina la contraseña de un usuario registrado con email | Seguridad | Raro | Mayor | Medio | **Evitar el riesgo:** se pide confirmación por email en cada inicio de sesión. |
| Groq entiende mal un movimiento escrito de forma inusual | Tecnológico | Posible | Menor | Medio | **Aceptar el riesgo:** el bot da la opción de deshacer un movimiento registrado si el usuario lo desea. |