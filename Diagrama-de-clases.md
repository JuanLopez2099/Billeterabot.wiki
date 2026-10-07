## Diagrama de clases
```mermaid
classDiagram
direction TB
    class Usuario {
        -id: String
        -nombre: String
        -email: String
        -categoriasSembradas: boolean
        -telegramChatId: String
        -creadoEn: Date
    }

    class CodigoVinculacion {
        -codigo: String
        -usuarioId: String
        -expiraEn: Date
        -usado: boolean
        -creadoEn: Date
    }

    class TelegramService {
        +generarCodigo(usuarioId: String) Object
        +vincularChat(codigo: String, chatId: String) Object
        +usuarioPorChat(chatId: String) Usuario
        +estadoVinculacion(usuarioId: String) Object
        +desvincular(usuarioId: String) void
    }

    class Categoria {
        -id: String
        -usuarioId: String
        -nombre: String
        -esPredefinida: boolean
        -color: String
        -icono: String
    }

    class CategoriaService {
        +sembrarPredefinidasUnaVez(usuarioId: String) boolean
        +listarCategorias(usuarioId: String) Categoria[]
        +crearCategoria(usuarioId: String, nombre: String, color: String, icono: String) Categoria
        +editarCategoria(usuarioId: String, categoriaId: String, nombre: String, color: String, icono: String) Categoria
        +eliminarCategoria(usuarioId: String, categoriaId: String) void
    }

    class Cuenta {
        -id: String
        -nombre: String
    }

    class CuentaService {
        +listarCuentas() Cuenta[]
    }

    class Movimiento {
        -id: String
        -usuarioId: String
        -monto: Number
        -fecha: Date
        -creadoEn: Date
    }

    class Gasto {
        -categoriaId: String
        -cuentaId: String
        -descripcion: String
    }

    class GastoService {
        +crearGasto(usuarioId: String, datos: Object) Gasto
        +listarGastos(usuarioId: String, orden: String) Gasto[]
        +editarGasto(usuarioId: String, gastoId: String, datos: Object) Gasto
        +eliminarGasto(usuarioId: String, gastoId: String) void
    }

    class Ingreso {
        -cuentaId: String
        -descripcion: String
    }

    class IngresoService {
        +crearIngreso(usuarioId: String, datos: Object) Ingreso
        +listarIngresos(usuarioId: String, orden: String) Ingreso[]
        +editarIngreso(usuarioId: String, ingresoId: String, datos: Object) Ingreso
        +eliminarIngreso(usuarioId: String, ingresoId: String) void
    }

    class Transferencia {
        -cuentaOrigenId: String
        -cuentaDestinoId: String
    }

    class TransferenciaService {
        +crearTransferencia(usuarioId: String, datos: Object) Transferencia
        +listarTransferencias(usuarioId: String, orden: String) Transferencia[]
        +editarTransferencia(usuarioId: String, transferenciaId: String, datos: Object) Transferencia
        +eliminarTransferencia(usuarioId: String, transferenciaId: String) void
    }

    class RespuestaGroq {
        -tipo: String
        -monto: Integer
        -cuenta: String
        -cuentaDestino: String
        -categoria: String
        -descripcion: String
    }

    class GroqService {
        +interpretarMensaje(texto: String, contexto: Object) RespuestaGroq
    }

    class MovimientoInterpretado {
        -reconocido: boolean
        -tipo: String
        -monto: Integer
        -descripcion: String
        -fecha: Date
        -cuenta: Cuenta
        -cuentaDestino: Cuenta
        -categoria: Categoria
        -cuentasDisponibles: Cuenta[]
        -categoriasDisponibles: Categoria[]
    }

    class InterpretacionService {
        +interpretar(usuarioId: String, texto: String) MovimientoInterpretado
        -buscarCuenta(nombre: String, cuentas: Cuenta[]) Cuenta
        -buscarCategoria(nombre: String, categorias: Categoria[]) Categoria
    }

    class TelegramBotSistema {
        +recibirMensaje(chatId: String, mensaje: String) void
    }

    <<abstract>> Movimiento

    CodigoVinculacion --> Usuario : pertenece a
    TelegramService ..> CodigoVinculacion : gestiona
    TelegramService ..> Usuario : consulta y actualiza
    Categoria --> Usuario : pertenece a
    CategoriaService ..> Categoria : gestiona
    CuentaService ..> Cuenta : consulta
    Usuario "1" --> "0..*" Movimiento : registra
    Usuario "0..*" --> "0..*" Cuenta : utiliza en sus movimientos
    Gasto --|> Movimiento
    Gasto "0..*" --> "0..1" Categoria : clasificado en
    Gasto --> Cuenta : usa
    GastoService ..> Gasto : gestiona
    Ingreso --|> Movimiento
    Ingreso --> Cuenta : usa
    IngresoService ..> Ingreso : gestiona
    Transferencia --|> Movimiento
    Transferencia --> Cuenta : cuenta de origen
    Transferencia --> Cuenta : cuenta de destino
    TransferenciaService ..> Transferencia : gestiona
    GroqService ..> RespuestaGroq : devuelve JSON
    InterpretacionService ..> GroqService : solicita interpretación
    InterpretacionService ..> CuentaService : obtiene cuentas
    InterpretacionService ..> CategoriaService : obtiene categorías
    InterpretacionService ..> MovimientoInterpretado : resuelve datos y asigna fecha de hoy
    TelegramBotSistema --> TelegramService : usa
    TelegramBotSistema --> InterpretacionService : usa
    TelegramBotSistema --> GastoService : usa
    TelegramBotSistema --> IngresoService : usa
    TelegramBotSistema --> TransferenciaService : usa
```
## Diagrama de conceptual
<img width="1472" height="600" alt="Diagrama de clases conceptual drawio (1)" src="https://github.com/user-attachments/assets/8d789804-3f17-46a9-a31b-854ebc549e71" />

