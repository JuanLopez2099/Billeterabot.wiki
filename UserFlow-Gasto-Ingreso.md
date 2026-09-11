```mermaid
flowchart TB
    Inicio(["Inicio"]) --> Gastos{"¿Qué quieres hacer con tus gastos / ingresos?"}
    Gastos -- Registrar --> MetodoRegistro{"¿Cómo quieres registrarlo?"}
    Gastos -- Ver lista --> ListaGastos["Ver lista de gastos / ingresos"]

    MetodoRegistro -- Bot --> EscribirMensaje["Escribir mensaje al bot"]
    MetodoRegistro -- Web --> LlenarFormulario["Llenar formulario"]

    EscribirMensaje --> BotEntiende{"¿Bot entiende el mensaje?"}
    BotEntiende -- No --> MostrarError["Mostrar mensaje de error"]
    MostrarError --> EscribirMensaje
    BotEntiende -- Sí --> CrearGastoBot["Crear gasto / ingreso"]
    CrearGastoBot --> ConfirmarRegistroBot(["Confirmar registro"])

    LlenarFormulario --> CrearGastoWeb["Crear gasto / ingreso"]
    CrearGastoWeb --> ConfirmarRegistroWeb(["Gasto / ingreso guardado"])

    ListaGastos --> AccionGasto{"¿Qué hacer con los gastos / ingresos?"}
    AccionGasto -- Editar --> ModificarDatos["Modificar datos"]
    ModificarDatos --> GuardarCambios(["Guardar cambios"])
    AccionGasto -- Eliminar --> ConfirmarEliminar{"¿Confirmar eliminación?"}
    ConfirmarEliminar -- No --> Cancelar(["Cancelar"])
    ConfirmarEliminar -- Sí --> EliminarGasto(["Eliminar gasto / ingreso"])
```