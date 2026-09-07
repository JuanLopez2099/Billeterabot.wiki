```mermaid
classDiagram
    class TelegramBotSistema {
        +recibirMensaje(chatId: String, mensaje: String) void
    }
    class GastoService {
        +crearGasto(usuarioId: String, categoriaId: String, monto: Double, cuenta: String, descripcion: String, fecha: Date) Gasto
        +listarGastos(usuarioId: String, orden: String) Gasto[]
        +editarGasto(gastoId: String, monto: Double, categoriaId: String, cuenta: String, descripcion: String, fecha: Date) Gasto
        +eliminarGasto(gastoId: String) void
    }
    class IngresoService {
        +crearIngreso(usuarioId: String, monto: Double, cuenta: String, descripcion: String, fecha: Date) Ingreso
        +listarIngresos(usuarioId: String, orden: String) Ingreso[]
        +editarIngreso(ingresoId: String, monto: Double, cuenta: String, descripcion: String, fecha: Date) Ingreso
        +eliminarIngreso(ingresoId: String) void
    }
    class TransferenciaService {
        +crearTransferencia(usuarioId: String, monto: Double, cuentaOrigen: String, cuentaDestino: String, fecha: Date) Transferencia
        +listarTransferencias(usuarioId: String, orden: String) Transferencia[]
    }
    class VinculacionService {
        +generarCodigo(usuarioId: String) CodigoVinculacion
        +validarCodigo(codigo: String) Usuario
    }
    class GroqInterpreterService {
        +interpretarMensaje(texto: String) MovimientoInterpretado
    }
    class Movimiento {
        <<abstract>>
        -id: String
        -usuarioId: String
        -monto: Double
        -fecha: Date
        +darId() String
        +darUsuarioId() String
        +darMonto() Double
        +darFecha() Date
    }
    class Gasto {
        -categoriaId: String
        -cuenta: String
        -descripcion: String
        +darCategoriaId() String
        +darCuenta() String
        +darDescripcion() String
    }
    class Ingreso {
        -cuenta: String
        -descripcion: String
        +darCuenta() String
        +darDescripcion() String
    }
    class Transferencia {
        -cuentaOrigen: String
        -cuentaDestino: String
        +darCuentaOrigen() String
        +darCuentaDestino() String
    }
    class CodigoVinculacion {
        -id: String
        -usuarioId: String
        -codigo: String
        -expiraEn: Date
        -usado: boolean
        +darCodigo() String
        +darExpiraEn() Date
        +estaExpirado() boolean
        +marcarComoUsado() void
    }
    class MovimientoInterpretado {
        -tipo: String
        -monto: Double
        -categoria: String
        -cuenta: String
        -cuentaDestino: String
        -descripcion: String
        +darTipo() String
        +darMonto() Double
        +darCategoria() String
        +darCuenta() String
        +darCuentaDestino() String
        +darDescripcion() String
    }

    TelegramBotSistema --> GastoService : usa
    TelegramBotSistema --> IngresoService : usa
    TelegramBotSistema --> TransferenciaService : usa
    TelegramBotSistema --> VinculacionService : usa
    TelegramBotSistema --> GroqInterpreterService : usa

    GastoService ..> Gasto : crea/retorna
    IngresoService ..> Ingreso : crea/retorna
    TransferenciaService ..> Transferencia : crea/retorna
    VinculacionService ..> CodigoVinculacion : crea/retorna
    GroqInterpreterService ..> MovimientoInterpretado : retorna

    Gasto ..|> Movimiento
    Ingreso ..|> Movimiento
    Transferencia ..|> Movimiento
```

```mermaid
classDiagram
    class UsuarioService {
        +registrarConCorreo(nombre: String, email: String, passwordHash: String) Usuario
        +iniciarSesionConCorreo(email: String, passwordHash: String) Usuario
        +iniciarSesionConGoogle(googleId: String, email: String, nombre: String) Usuario
    }
    class CategoriaService {
        +crearCategoria(usuarioId: String, nombre: String) Categoria
        +editarCategoria(categoriaId: String, nombre: String) Categoria
        +eliminarCategoria(categoriaId: String) void
        +listarCategorias(usuarioId: String) Categoria[]
    }
    class Usuario {
        -id: String
        -nombre: String
        -email: String
        -passwordHash: String
        -googleId: String
        -telegramChatId: String
        -creadoEn: Date
        +darId() String
        +darNombre() String
        +darEmail() String
        +tieneGoogle() boolean
        +tieneTelegramVinculado() boolean
        +darCreadoEn() Date
    }
    class Categoria {
        -id: String
        -usuarioId: String
        -nombre: String
        -esPredefinida: boolean
        +darId() String
        +darUsuarioId() String
        +darNombre() String
        +esPredefinida() boolean
    }

    UsuarioService ..> Usuario : crea/retorna
    CategoriaService ..> Categoria : crea/retorna
```