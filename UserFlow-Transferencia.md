```mermaid
---
config:
  layout: dagre
---
flowchart TB
    Dashboard(["Dashboard"]) --> Transferencias{"¿Qué quieres hacer con tus transferencias?"}
    Transferencias -- Registrar --> MetodoRegistro{"¿Cómo quieres registrarla?"}
    Transferencias -- Ver lista --> ListaTransferencias(["Ver lista de transferencias"])
    MetodoRegistro -- Bot --> EscribirMensajeTransfer["Escribir mensaje al bot"]
    EscribirMensajeTransfer --> BotEntiendeTransfer{"¿Bot entiende el mensaje?"}
    BotEntiendeTransfer -- Sí --> ValidarCuentasBot{"¿Cuentas de origen y destino distintas?"}
    ValidarCuentasBot -- Sí --> CrearTransferenciaBot["Crear transferencia"]
    CrearTransferenciaBot --> ConfirmarRegistroBot(["Confirmar registro"])
    MetodoRegistro -- Web --> LlenarFormulario["Llenar formulario"]
    LlenarFormulario --> ValidarCuentasWeb{"¿Cuentas de origen y destino distintas?"}
    ValidarCuentasWeb -- Sí --> CrearTransferenciaWeb["Crear transferencia"]
    CrearTransferenciaWeb --> ConfirmarRegistroWeb(["Transferencia guardada"])
    BotEntiendeTransfer -- No --> n1["Mostrar mensaje de error"]
    n1 --> EscribirMensajeTransfer
    ValidarCuentasWeb -- No --> n3["Mostrar error: cuentas iguales"]
    n3 --> LlenarFormulario
```