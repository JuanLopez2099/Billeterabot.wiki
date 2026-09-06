```mermaid
---
config:
  layout: fixed
---
flowchart TB
    Dashboard(["Dashboard"]) --> Transferencias{"¿Qué quieres hacer con tus transferencias?"}
    Transferencias -- Registrar --> EscribirMensajeTransfer["Escribir mensaje al bot"]
    Transferencias -- Ver lista --> ListaTransferencias["Ver lista de transferencias"]
    BotEntiendeTransfer{"¿Bot entiende el mensaje?"} -- Sí --> ValidarCuentas{"¿Cuentas de origen y destino distintas?"}
    ValidarCuentas -- Sí --> CrearTransferencia["Crear transferencia"]
    CrearTransferencia --> ConfirmarRegistroTransfer["Confirmar registro"]
    EscribirMensajeTransfer --> BotEntiendeTransfer
    ValidarCuentas -- No --> n1["Mostrar mensaje de error"]
    n1 --> EscribirMensajeTransfer
    BotEntiendeTransfer -- No --> n2["Mostrar mensaje de error"]
    n2 --> EscribirMensajeTransfer

    n1@{ shape: proc}
    n2@{ shape: proc}
```