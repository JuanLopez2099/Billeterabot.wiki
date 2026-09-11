```mermaid
flowchart TD
    Dashboard([Dashboard]) --> Categorias{"¿Qué quieres hacer con tus categorías?"}

    Categorias -- Crear --> IngresarNombre[Ingresar nombre de categoría]
    IngresarNombre --> GuardarCategoria(["Guardar categoría"])

    Categorias -- Editar --> SeleccionarEditar[Seleccionar categoría]
    SeleccionarEditar --> ModificarNombre[Modificar nombre]
    ModificarNombre --> GuardarCambiosCategoria(["Guardar cambios"])

    Categorias -- Eliminar --> SeleccionarEliminar[Seleccionar categoría]
    SeleccionarEliminar --> ConfirmarEliminarCategoria{"¿Confirmar eliminación?"}
    ConfirmarEliminarCategoria -- No --> CancelarCategoria(["Cancelar"])
    ConfirmarEliminarCategoria -- Sí --> EliminarCategoria[Eliminar categoría]
    EliminarCategoria --> ReasignarGastos(["Gastos asociados pasan a #quot;Sin categoría#quot;"])
```