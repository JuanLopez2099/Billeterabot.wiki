```mermaid
flowchart TD
    Start([Inicio]) --> HasAccount{¿Tienes cuenta creada?}
    HasAccount -->|No| ChooseSignup{¿Registro con Google o correo?}
    ChooseSignup -->|Correo| SignupForm[Llenar formulario de registro]
    SignupForm --> CreateAccount[Crear cuenta]
    CreateAccount --> Dashboard([Dashboard])
    ChooseSignup -->|Google| GoogleAuthNew[Autenticar con Google]
    GoogleAuthNew --> Dashboard
    HasAccount -->|Sí| LoginChoice{¿Cómo inicias sesión?}
    LoginChoice -->|Correo y contraseña| LoginForm[Ingresar correo y contraseña]
    LoginForm --> Dashboard
    LoginChoice -->|Google| GoogleAuthLogin[Autenticar con Google]
    GoogleAuthLogin --> Dashboard
```