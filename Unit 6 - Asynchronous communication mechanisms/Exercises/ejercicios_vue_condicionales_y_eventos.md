# Ejercicios de Vue: `v-if`, `v-else`, `v-model` y Eventos

## 1. `v-if` y `v-else` con eventos básicos (`@click`)

1. **Interruptor de luz:** Crea una variable booleana `encendida = false` y un botón `"Encender / Apagar"` que invierta su valor al hacer clic (`@click="encendida = !encendida"`). Usa `v-if` y `v-else` para mostrar `"La luz está encendida"` o `"La luz está apagada"`.

2. **Mostrar u ocultar secreto:** Crea un botón que alterne el valor de `mostrar = false`. Si `mostrar` es verdadero (`v-if`), enseña un párrafo con una contraseña o mensaje oculto; si no (`v-else`), muestra `"Contenido oculto"`.

3. **Contador con límite visual:** Crea un contador empezando en `0` con botones `+1` y `-1`. Si el contador es `0`, muestra un aviso con `v-if`: `"El contador está a cero"`. Si es mayor que `0`, muestra `"Valor positivo"` con `v-else`.

## 2. `v-if` / `v-else` + `v-model`

4. **Verificador de mayoría de edad:** Crea un `<input type="number" v-model="edad">`. Usa `v-if="edad >= 18"` para mostrar `"Acceso permitido"` y `v-else` para mostrar `"Acceso denegado (menor de edad)"`.

5. **Comprobador de aprobado:** Vincula un `<input type="number" v-model="nota">`. Si la nota es mayor o igual a `5` (`v-if`), muestra `"Aprobado"`; en caso contrario (`v-else`), muestra `"Suspenso"`.

6. **Validación de contraseña corta:** Crea un `<input type="password" v-model="clave">`. Si `clave.length < 6` (`v-if`), muestra `"Contraseña demasiado corta"`; si no (`v-else`), muestra `"Longitud correcta"`.

7. **Aviso de campo vacío:** Crea un `<input type="text" v-model="nombre">`. Usa `v-if="nombre === ''"` (o `!nombre`) para mostrar `"Por favor, escribe tu nombre"`, y `v-else` para mostrar `"Hola, {{ nombre }}"`.

## 3. Integración: `v-model` + Eventos + `v-for` + `v-if` / `v-else`

 8. **Botón de limpieza de formulario:** Crea un `<input v-model="texto">` y un botón `"Limpiar"` (`@click="texto = ''"`). Muestra el botón con `v-if="texto.length > 0"` para que solo aparezca cuando haya algo escrito.

 9. **Lista de tareas con añadir y mensaje de lista vacía:**
    * Crea un array vacío `tareas = []` y un input con `v-model="nuevaTarea"`.
    * Al pulsar el botón `"Añadir"` (o enviar un formulario con `@submit.prevent`), añade la tarea al array y limpia el input.
    * Usa `v-if="tareas.length === 0"` para mostrar `"No hay tareas pendientes"`, y `v-else` para pintar la lista `<ul>` con `v-for`.

10. **Eliminar elementos de una lista:** Sobre la lista de tareas anterior, añade un botón `"X"` dentro de cada `<li>` que elimine esa tarea concreta al hacer clic (`@click="tareas.splice(index, 1)"`).

11. **Selector de método de pago con campos condicionales:** Crea un `<select v-model="metodoPago">` con las opciones `"tarjeta"` y `"efectivo"`. Si elige `"tarjeta"` (`v-if`), muestra un `<input>` para pedir el número de tarjeta; si elige `"efectivo"` (`v-else`), muestra el mensaje `"Pagarás al recibir el pedido"`.

12. **Carrito simple con control de stock:** Crea una variable `stock = 5` y un botón `"Comprar unidad"` (`@click="stock--"`). Si `stock > 0` (`v-if`), muestra el botón y las unidades disponibles; cuando llegue a `0` (`v-else`), oculta el botón y muestra `"Agotado"`.