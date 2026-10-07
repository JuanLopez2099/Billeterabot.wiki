## Diagrama de clases
```mermaid
classDiagram
    direction TB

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

    class UsuarioService {
        +registrarConCorreo(nombre: String, email: String, passwordHash: String) Usuario
        +iniciarSesionConCorreo(email: String, passwordHash: String) Usuario
        +iniciarSesionConGoogle(googleId: String, email: String, nombre: String) Usuario
    }

    class CodigoVinculacion {
        -id: String
        -usuario: Usuario
        -codigo: String
        -expiraEn: Date
        -usado: boolean
        +darCodigo() String
        +darExpiraEn() Date
        +estaExpirado() boolean
        +marcarComoUsado() void
    }

    class VinculacionService {
        +generarCodigo(usuarioId: String) CodigoVinculacion
        +validarCodigo(codigo: String) Usuario
    }

    class Categoria {
        -id: String
        -usuario: Usuario
        -nombre: String
        -esPredefinida: boolean
        +darId() String
        +darUsuario() Usuario
        +darNombre() String
        +esPredefinida() boolean
    }

    class CategoriaService {
        +crearCategoria(usuarioId: String, nombre: String) Categoria
        +editarCategoria(categoriaId: String, nombre: String) Categoria
        +eliminarCategoria(categoriaId: String) void
        +listarCategorias(usuarioId: String) List~Categoria~
        +buscarPorNombre(usuarioId: String, nombre: String) Categoria
    }

    class Cuenta {
        -id: String
        -nombre: String
        +darId() String
        +darNombre() String
    }

    class CuentaService {
        +listarCuentas() List~Cuenta~
        +buscarPorNombre(nombre: String) Cuenta
    }

    class Movimiento {
        <<abstract>>
        -id: String
        -usuario: Usuario
        -monto: Double
        -fecha: Date
        +darId() String
        +darUsuario() Usuario
        +darMonto() Double
        +darFecha() Date
    }

    class Gasto {
        -categoria: Categoria
        -cuenta: Cuenta
        -descripcion: String
        +darCategoria() Categoria
        +darCuenta() Cuenta
        +darDescripcion() String
    }

    class GastoService {
        +crearGasto(usuarioId: String, categoriaId: String, monto: Double, cuentaId: String, descripcion: String, fecha: Date) Gasto
        +listarGastos(usuarioId: String, orden: String) List~Gasto~
        +editarGasto(gastoId: String, monto: Double, categoriaId: String, cuentaId: String, descripcion: String, fecha: Date) Gasto
        +eliminarGasto(gastoId: String) void
    }

    class Ingreso {
        -cuenta: Cuenta
        -descripcion: String
        +darCuenta() Cuenta
        +darDescripcion() String
    }

    class IngresoService {
        +crearIngreso(usuarioId: String, monto: Double, cuentaId: String, descripcion: String, fecha: Date) Ingreso
        +listarIngresos(usuarioId: String, orden: String) List~Ingreso~
        +editarIngreso(ingresoId: String, monto: Double, cuentaId: String, descripcion: String, fecha: Date) Ingreso
        +eliminarIngreso(ingresoId: String) void
    }

    class Transferencia {
        -cuentaOrigen: Cuenta
        -cuentaDestino: Cuenta
        +darCuentaOrigen() Cuenta
        +darCuentaDestino() Cuenta
    }

    class TransferenciaService {
        +crearTransferencia(usuarioId: String, monto: Double, cuentaOrigenId: String, cuentaDestinoId: String, fecha: Date) Transferencia
        +listarTransferencias(usuarioId: String, orden: String) List~Transferencia~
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

    class GroqInterpreterService {
        +interpretarMensaje(texto: String) MovimientoInterpretado
    }

    class TelegramBotSistema {
        +recibirMensaje(chatId: String, mensaje: String) void
    }

    UsuarioService ..> Usuario : crea/retorna
    CodigoVinculacion --> Usuario : pertenece a
    VinculacionService ..> CodigoVinculacion : crea/retorna
    Categoria --> Usuario : pertenece a
    CategoriaService ..> Categoria : crea/retorna
    CuentaService ..> Cuenta : crea/retorna
    Movimiento --> Usuario : pertenece a
    Gasto --|> Movimiento
    Gasto --> Categoria : clasificado en
    Gasto --> Cuenta : origen
    GastoService ..> Gasto : crea/retorna
    Ingreso --|> Movimiento
    Ingreso --> Cuenta : destino
    IngresoService ..> Ingreso : crea/retorna
    Transferencia --|> Movimiento
    Transferencia --> Cuenta : origen/destino
    TransferenciaService ..> Transferencia : crea/retorna
    GroqInterpreterService ..> MovimientoInterpretado : retorna
    TelegramBotSistema --> GastoService : usa
    TelegramBotSistema --> IngresoService : usa
    TelegramBotSistema --> TransferenciaService : usa
    TelegramBotSistema --> VinculacionService : usa
    TelegramBotSistema --> CuentaService : usa
    TelegramBotSistema --> CategoriaService : usa
    TelegramBotSistema --> GroqInterpreterService : usa
```