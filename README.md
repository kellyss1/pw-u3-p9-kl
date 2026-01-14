# Vue 3 + Vite

Este proyecto fue desarrollado como parte del taller de Programación Web. A continuación, se describen algunos conceptos clave enseñados durante el taller:

## Vue Router

### Navegación y Configuración
- **Path Variables**: Permiten capturar valores dinámicos en las rutas. Por ejemplo, `/user/:id` captura el valor de `id`.
- **Query Params**: Se utilizan para pasar parámetros adicionales en la URL, como `/search?query=vue`.

### Modos de Carga
- **Eager Loading**: Los componentes se cargan inmediatamente al iniciar la aplicación.
- **Lazy Loading**: Los componentes se cargan bajo demanda, mejorando el rendimiento inicial de la aplicación. Esto se logra utilizando la función `defineAsyncComponent` o la sintaxis de importación dinámica.

### Métodos de Navegación
- **`router.push`**: Para navegar a una nueva ruta programáticamente.
- **`router.replace`**: Similar a `push`, pero reemplaza la entrada actual en el historial del navegador.

### Destrucción de Componentes
- **`beforeDestroy` y `destroyed`**: Métodos del ciclo de vida que se utilizan para limpiar recursos antes de que un componente sea eliminado.

### Ciclo de Vida de Componentes
- **`beforeCreate`**: Se ejecuta antes de inicializar el componente.
- **`created`**: Se ejecuta después de inicializar el componente, pero antes de montarlo en el DOM.
- **`beforeMount`**: Se ejecuta justo antes de montar el componente en el DOM.
- **`mounted`**: Se ejecuta después de montar el componente en el DOM.
- **`beforeUpdate`**: Se ejecuta antes de actualizar el DOM.
- **`updated`**: Se ejecuta después de actualizar el DOM.

Consulta la [documentación oficial de Vue Router](https://router.vuejs.org/) para más detalles.

Learn more about IDE Support for Vue in the [Vue Docs Scaling up Guide](https://vuejs.org/guide/scaling-up/tooling.html#ide-support).
