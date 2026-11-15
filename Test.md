# Pruebas del software

## Pruebas automáticas

### Bot

- **Herramienta:** ejecutor de pruebas nativo de Node.js (`node --test`), sin dependencias adicionales.
- **Ubicación:** `server/test/`
- **Cómo ejecutarlas:** `cd server && npm test`
- **Fecha de ejecución:** 14/11/2026
- **Resultado:** 50 de 52 aprobadas. Fallaron AUT-10 y AUT-21.

| ID | HU / RNF | Caso de prueba | Resultado esperado | Estado | Conclusión |
|---|---|---|---|---|---|
| AUT-01 | Sin HU asociada | Limpiar texto: tildes, signos y espacios | "¡La de  Nequi, porfa!" → "la de nequi porfa" | Pasó | Base de las comparaciones de texto del bot. |
| AUT-02 | HU005, HU013 · RNF-08 | Montos con cifras: 20000, 20.000, $20.000, 20 mil, 20k, 15000 pesos, 1.500.000 | Todos se leen como el entero correcto | Pasó | Tolera puntos, signo $ y la palabra "pesos". |
| AUT-03 | RNF-07, RNF-08 | Decimales y millones: 1,5 millones, 0,1 mil | Entero exacto, sin errores de redondeo | Pasó | Se obtienen pesos enteros. |
| AUT-04 | RNF-08 | Montos con palabras: veinte mil, ciento veinte mil, dos millones quinientos mil | Entero correcto | Pasó | Soporta cantidades escritas hasta millones. |
| AUT-05 | HU007 | Textos que no son un monto: hola, gasté 5000, 0, cero | Se rechazan; el bot pregunta el monto | Pasó | Evita registrar montos no identificados correctamente. |
| AUT-06 | Sin HU asociada | Detectar si un mensaje trae un monto | "nequi" no; "gasté 5000 con nequi" sí | Pasó | Distingue una respuesta corta de un movimiento nuevo. |
| AUT-07 | HU005, HU021 | Elegir cuenta con relleno: "la de nequi", "con bancolombia porfa" | Se elige la cuenta correcta | Pasó | Permite responder de forma natural. |
| AUT-08 | HU005, HU021 | Elegir cuenta por inicio o palabra única: "bancol", "efec", "bogota" | Se elige la única cuenta que encaja | Pasó | Tolera nombres abreviados. |
| AUT-09 | HU005, HU021 | No adivinar: "nequi y bancolombia", cuenta inexistente, texto vacío | Sin resultado | Pasó | Ante la duda, el bot pregunta en vez de adivinar. |
| AUT-10 | HU005, HU021 | La palabra "banco" con las cuentas Bancolombia y Banco de Bogotá | Sin resultado porque es ambiguo | Falló | Devolvió Banco de Bogotá aunque la coincidencia era ambigua. |
| AUT-11 | HU005, HU021 | Nombres anidados: "el banco de bogota" con las cuentas "Banco" y "Banco de Bogotá" | Gana la opción más específica | Pasó | Elige el nombre más específico. |
| AUT-12 | Sin HU asociada | Cuentas con números en el nombre ("Ahorros 2026") | Se reconoce el nombre exacto | Pasó | Evita confundir un nombre con un monto. |
| AUT-13 | Sin HU asociada | Reconocer "sin categoría" y las frases para cancelar | Se reconocen; "nequi" no | Pasó | Permite cancelar en lenguaje natural. |
| AUT-14 | Sin HU asociada | Reconocer sí y no: "sí", "dale", "no", "mejor no" | Se reconocen; "sin", "nota" y "simon" no | Pasó | Evita falsos positivos por prefijos parecidos. |
| AUT-15 | Sin HU asociada | Capitalizar nombres de cuentas y categorías | "alcancía" → "Alcancía" | Pasó | Los nombres se guardan limpios. |
| AUT-16 | Sin HU asociada | Color automático de cuentas y categorías nuevas | No repite colores en uso | Pasó | Cada elemento nuevo se distingue. |
| AUT-17 | Sin HU asociada | Validar fechas AAAA-MM-DD: 31 de febrero, 29 de febrero, mes 13 | Solo las fechas reales son válidas | Pasó | Considera años bisiestos. |
| AUT-18 | Sin HU asociada | Sumar días y calcular diferencias entre meses, años y bisiestos | Resultados correctos | Pasó | Los cálculos de calendario son correctos. |
| AUT-19 | Sin HU asociada | Sin fecha mencionada y fecha ISO | Vacío sin error; la fecha ISO se conserva | Pasó | Sin fecha mencionada se usa la fecha actual. |
| AUT-20 | Sin HU asociada | "hoy", "ayer", "anteayer", "anoche" | Fechas correctas | Pasó | Interpreta fechas naturales. |
| AUT-21 | Sin HU asociada | Fechas futuras: mañana, próxima semana, "el lunes que viene", "la semana que viene" | Error "futura" | Falló | Aceptó la fecha futura 2026-11-16 sin devolver error. |
| AUT-22 | Sin HU asociada | "hace 3 días", "hace una semana", "hace dos semanas" | Fechas correctas | Pasó | Acepta números y palabras. |
| AUT-23 | Sin HU asociada | Días de la semana: "el lunes", "el viernes", "el miércoles" | El día más reciente que ya pasó | Pasó | Si hoy es miércoles, "el miércoles" corresponde al de hace 7 días. |
| AUT-24 | Sin HU asociada | "el lunes de la semana pasada" | Fecha correcta | Pasó | Calcula correctamente semanas de lunes a domingo. |
| AUT-25 | Sin HU asociada | Día y mes: "3 de noviembre", "3 nov", "15/11", "15-11-26", "25 de diciembre" | Fecha correcta; si aún no llega este año, toma el anterior | Pasó | Acepta varios formatos. |
| AUT-26 | Sin HU asociada | Solo el día: "el 15", "el 25", "el 31" | Retrocede al mes anterior si el día aún no llega | Pasó | Maneja meses que no tienen ese día, como el 31. |
| AUT-27 | Sin HU asociada | Fechas inexistentes: "31 de febrero", texto sin sentido | Error "inválida" | Pasó | El bot pide otra forma de indicar la fecha. |
| AUT-28 | Sin HU asociada | Límite de antigüedad: 365 días sí, 366 no | 365 se acepta; más antiguo, error "antigua" | Pasó | Verifica el límite de antigüedad. |
| AUT-29 | Sin HU asociada | Mostrar fechas: "hoy", "ayer", "10 nov", "24 dic 2025" | Texto correcto | Pasó | Presenta fechas en un formato legible. |
| AUT-30 | Sin HU asociada | Periodo sin especificar | Este mes | Pasó | Usa el mes actual como valor predeterminado. |
| AUT-31 | Sin HU asociada | Periodos "hoy", "ayer", "anteayer" | Un solo día | Pasó | Permite consultas por día. |
| AUT-32 | Sin HU asociada | "esta semana" y "la semana pasada" | De lunes a domingo | Pasó | La semana empieza el lunes. |
| AUT-33 | Sin HU asociada | "el mes pasado", también desde enero | Mes anterior completo; enero → diciembre del año anterior | Pasó | Cruza de año correctamente. |
| AUT-34 | Sin HU asociada | "este año" y "el año pasado" | Rangos correctos | Pasó | Calcula consultas anuales. |
| AUT-35 | Sin HU asociada | "últimos 7 días", "la última semana", "últimos tres meses", "últimos 400 días" | Rango correcto; más de 365 días es inválido | Pasó | Los meses cuentan como 30 días y la respuesta lo indica. |
| AUT-36 | Sin HU asociada | Meses por nombre: octubre, diciembre, noviembre, "enero 2025" | Mes completo; el mes en curso se recorta a hoy | Pasó | Si el mes aún no llega, se asume el año anterior. |
| AUT-37 | Sin HU asociada | Periodo ininteligible ("la quincena rara") | Error "inválido" | Pasó | El bot sugiere periodos válidos. |
| AUT-38 | RNF-09 | Formato de pesos: 15000, 1500000, 0, -500 | "$ 15.000", "$ 1.500.000", "$ 0", "-$ 500" | Pasó | Muestra separador de miles y no muestra decimales. |
| AUT-39 | RNF-09, RNF-07 | Redondeo: 1234.56 → "$ 1.235" | Sin decimales | Pasó | Nunca muestra centavos. |
| AUT-40 | Sin HU asociada | Escapar caracteres HTML (<, >, &) | Se convierten en entidades | Pasó | Evita que el texto del usuario rompa el mensaje de Telegram. |
| AUT-41 | HU005 | Mensaje de gasto registrado | "Gasto registrado: -$ 15.000 en Alimentación desde Nequi (cena)." | Pasó | El mensaje incluye monto, categoría, cuenta y descripción. |
| AUT-42 | HU013, HU021 | Mensajes de ingreso y transferencia registrados | Textos correctos con signo y cuentas de origen y destino | Pasó | Usa el tipo de movimiento y las cuentas correspondientes. |
| AUT-43 | Sin HU asociada | Mensaje tras corregir un movimiento | "Gasto actualizado…" | Pasó | Distingue una actualización de un registro nuevo. |
| AUT-44 | Sin HU asociada | La fecha aparece solo si no es de hoy | No muestra fecha para hoy; muestra una fecha corta para otro día | Pasó | Evita información adicional cuando no hace falta. |
| AUT-45 | Sin HU asociada | Descripción con HTML malicioso (`<script>`) | Se escapa | Pasó | Protege los mensajes contra contenido HTML del usuario. |
| AUT-46 | Sin HU asociada | Mensajes de movimiento deshecho | Texto según tipo | Pasó | Confirma qué movimiento se deshizo. |
| AUT-47 | Sin HU asociada | Saludo con el nombre del usuario | Solo el primer nombre y HTML escapado | Pasó | Personaliza el saludo y escapa el nombre. |
| AUT-48 | HU007 | Mensajes de fecha no válida | Distingue fecha futura, antigua e ininteligible | Pasó | El bot explica el motivo del rechazo. |
| AUT-49 | Sin HU asociada | Mensajes de creación de cuentas y categorías | "una cuenta" / "una categoría", "Cuenta" / "Categoría" | Pasó | Mantiene concordancia de género. |
| AUT-50 | Sin HU asociada | Error de validación de la API | Estado 400 con el mensaje | Pasó | Permite identificar errores de entrada. |
| AUT-51 | Sin HU asociada | Respuesta de la API ante un error de validación | 400 y `{ error: mensaje }` | Pasó | La interfaz puede mostrar el mensaje al usuario. |
| AUT-52 | Sin HU asociada | Respuesta de la API ante un error interno | 500 genérico sin detalles internos | Pasó | No expone información interna al cliente. |

### Aplicación web

- **Herramienta:** Vitest, jsdom y React Testing Library.
- **Ubicación:** `client/src/test/`
- **Cómo ejecutarlas:** `cd client && npm test`
- **Fecha de ejecución:** 14/11/2026
- **Resultado:** 41 de 42 aprobadas. Falló WEB-36.

| ID | HU / RNF | Caso de prueba | Resultado esperado | Estado | Conclusión |
|---|---|---|---|---|---|
| WEB-01 | HU002 | Inicia sesión con correo y contraseña | Supabase recibe el correo y la contraseña ingresados | Pasó | El formulario envía las credenciales al servicio de autenticación. |
| WEB-02 | HU002 | Muestra el error devuelto al iniciar sesión | El mensaje de error se muestra en la interfaz | Pasó | Informa cuando el inicio de sesión falla. |
| WEB-03 | HU001 | Solicita autenticación de Google desde Login | Se inicia OAuth con el proveedor Google | Pasó | Permite iniciar el flujo de autenticación con Google. |
| WEB-04 | HU020 | Registra un usuario y muestra confirmación por correo | Se envían nombre, correo y contraseña; se informa que revise el correo | Pasó | Completa el flujo de registro por correo. |
| WEB-05 | HU020 | Muestra el error devuelto al registrar la cuenta | El mensaje de error se muestra en la interfaz | Pasó | Informa cuando el registro falla. |
| WEB-06 | CR-002 | Muestra las cuentas propias y predefinidas por separado | Cada tipo aparece en su sección y solo las propias tienen acción para eliminar | Pasó | Distingue cuentas creadas por el usuario del catálogo predefinido. |
| WEB-07 | CR-002 | Crea una cuenta propia con el nombre ingresado | El servicio recibe el nombre de la cuenta | Pasó | Envía los datos del formulario de cuenta propia. |
| WEB-08 | CR-002 | Cancela la eliminación sin llamar al servicio | Al cancelar, la cuenta no se elimina | Pasó | La confirmación evita eliminaciones accidentales. |
| WEB-09 | CR-002 | Elimina una cuenta propia al confirmar | El servicio recibe el identificador de la cuenta | Pasó | Elimina la cuenta propia después de confirmar. |
| WEB-10 | CR-002 | Muestra el error si falla la creación de la cuenta | Se muestra el mensaje devuelto por el servicio | Pasó | Informa fallos al crear una cuenta. |
| WEB-11 | HU008 | Muestra únicamente los gastos de la categoría abierta | Solo aparecen gastos de la categoría seleccionada | Pasó | Filtra la lista de gastos por categoría. |
| WEB-12 | HU009 | Carga los datos del gasto al iniciar la edición y guarda los cambios | El servicio recibe el identificador y los datos modificados | Pasó | Permite editar un gasto existente. |
| WEB-13 | HU010 | Cancela la eliminación sin llamar al servicio | El gasto permanece si se cancela | Pasó | La confirmación evita eliminaciones accidentales. |
| WEB-14 | HU010 | Elimina el gasto después de confirmar | El servicio recibe el identificador del gasto | Pasó | Elimina un gasto tras la confirmación. |
| WEB-15 | HU006, HU023 | Crea una categoría nueva y lleva a esa categoría tras guardar el gasto | Crea la categoría, registra el gasto y navega a ella | Pasó | Continúa el flujo en la categoría recién creada. |
| WEB-16 | HU009 | Muestra el error cuando falla el guardado | El mensaje de error se muestra en la interfaz | Pasó | Informa cuando no se puede actualizar el gasto. |
| WEB-17 | HU011, HU017 | Muestra el resumen y la opción de nuevo movimiento | Se ve el resumen, las secciones de cuentas y gastos, y el botón | Pasó | Presenta el contenido principal del dashboard. |
| WEB-18 | HU023, HU024, HU025 | Abre el formulario de movimientos desde el dashboard | Se abre el formulario de nuevo movimiento | Pasó | Permite comenzar un registro desde el dashboard. |
| WEB-19 | Sin HU asociada | Vuelve a consultar resumen e historial cuando la ventana recupera el foco | Se solicitan de nuevo el resumen y el historial | Pasó | Actualiza datos al volver a la pestaña. |
| WEB-20 | HU014 | Muestra los ingresos y su cuenta | Se muestra el ingreso junto con la cuenta asociada | Pasó | Presenta los ingresos registrados. |
| WEB-21 | HU024 | Crea un ingreso con los campos del formulario | El servicio recibe monto, cuenta y descripción | Pasó | Registra ingresos desde la interfaz. |
| WEB-22 | HU015 | Edita un ingreso existente | El servicio recibe el identificador y los datos actualizados | Pasó | Permite modificar ingresos registrados. |
| WEB-23 | HU016 | Permite cancelar la eliminación y luego eliminar al confirmar | Cancelar no elimina; confirmar llama al servicio | Pasó | Protege y ejecuta la eliminación de ingresos. |
| WEB-24 | HU024 | Muestra un mensaje si falla la creación | El error devuelto se muestra en la interfaz | Pasó | Informa si no se pudo registrar el ingreso. |
| WEB-25 | HU023 | Registra un gasto sin categoría y comunica que se guardó | El gasto se envía con categoría nula y se notifica el guardado | Pasó | Permite registrar gastos sin categoría desde el modal. |
| WEB-26 | HU024 | Registra un ingreso usando la cuenta seleccionada | Se envían monto, cuenta y descripción al servicio de ingresos | Pasó | El modal usa la cuenta seleccionada. |
| WEB-27 | HU025 | Registra una transferencia entre las cuentas elegidas | Se envían monto, cuenta de origen y cuenta de destino | Pasó | El modal registra transferencias entre cuentas. |
| WEB-28 | HU023, HU024, HU025 | Muestra el error si el servicio no puede guardar el movimiento | El mensaje de error aparece y el modal permanece abierto | Pasó | Informa fallos sin cerrar el formulario. |
| WEB-29 | HU006 | Navega a una categoría al seleccionar su elemento | Se solicita abrir la categoría elegida | Pasó | Permite navegar desde el sidebar. |
| WEB-30 | HU006 | Crea una categoría desde la opción del menú | El servicio recibe los datos de la categoría | Pasó | Permite crear categorías desde el sidebar. |
| WEB-31 | HU006 | Carga los datos actuales al editar una categoría | El formulario muestra los datos existentes | Pasó | Conserva los valores actuales al editar. |
| WEB-32 | HU006 | Guarda los cambios de una categoría | El servicio recibe identificador y datos modificados | Pasó | Permite editar categorías. |
| WEB-33 | HU006 | Al eliminar la categoría activa, regresa a General | Se elimina la categoría y se navega a General | Pasó | Evita quedarse en una categoría que ya no existe. |
| WEB-34 | HU008 | Muestra gastos sin categoría | Aparecen los gastos sin categoría asignada | Pasó | Filtra los gastos no categorizados. |
| WEB-35 | HU006, HU009 | Asigna una categoría existente y navega a ella | El gasto se actualiza y se abre la categoría asignada | Pasó | Permite categorizar un gasto existente. |
| WEB-36 | HU009 | Permite guardar el gasto sin asignarle categoría | El gasto se actualiza con categoría nula | Falló | El campo obligatorio "Nombre" de la categoría nueva bloquea el envío del formulario. |
| WEB-37 | HU010 | Solo elimina el gasto después de confirmar | Cancelar no elimina; confirmar llama al servicio | Pasó | La eliminación requiere confirmación. |
| WEB-38 | HU022 | Muestra la transferencia y las cuentas de origen y destino | Se ven ambas cuentas y el monto de la transferencia | Pasó | Presenta el movimiento y sus cuentas relacionadas. |
| WEB-39 | HU025 | Crea una transferencia con las cuentas seleccionadas | El servicio recibe monto, origen y destino | Pasó | Registra una transferencia desde la web. |
| WEB-40 | HU022 | Edita una transferencia existente | El servicio recibe el identificador y el monto actualizado | Pasó | Permite modificar una transferencia. |
| WEB-41 | HU022 | Permite cancelar la eliminación y luego confirmarla | Cancelar no elimina; confirmar llama al servicio | Pasó | Protege y ejecuta la eliminación de transferencias. |
| WEB-42 | HU025 | Muestra el error si falla el registro | El mensaje de error se muestra en la interfaz | Pasó | Informa cuando no se pudo registrar la transferencia. |
