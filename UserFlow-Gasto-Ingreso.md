```mermaid
flowchart TB
    Dashboard(["Dashboard"]) --> Gastos{"¿Qué quieres hacer con tus gastos / Ingresos?"}
    Gastos -- Registrar --> EscribirMensaje["Escribir mensaje al bot"]
    Gastos -- Ver lista --> ListaGastos["Ver lista de gastos / Ingresos"]
    EscribirMensaje --> BotEntiende{"¿Bot entiende el mensaje?"}
    BotEntiende -- No --> MostrarError["Mostrar mensaje de error"]
    MostrarError --> EscribirMensaje
    BotEntiende -- Sí --> CrearGasto["Crear gasto / ingreso"]
    CrearGasto --> ConfirmarRegistro["Confirmar registro"]
    ListaGastos --> AccionGasto{"¿Qué hacer con los gastos / ingresos?"}
    AccionGasto -- Editar --> ModificarDatos["Modificar datos"]
    ModificarDatos --> GuardarCambios["Guardar cambios"]
    AccionGasto -- Eliminar --> ConfirmarEliminar{"¿Confirmar eliminación?"}
    ConfirmarEliminar -- No --> Cancelar["Cancelar"]
    ConfirmarEliminar -- Sí --> EliminarGasto["Eliminar gasto / ingreso"]
```