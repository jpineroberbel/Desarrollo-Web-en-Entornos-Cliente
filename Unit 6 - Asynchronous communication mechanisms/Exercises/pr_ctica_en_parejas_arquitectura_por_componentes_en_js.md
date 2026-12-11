# Práctica en Parejas: Arquitectura por Componentes en JavaScript Puro

## 1. Objetivo
Antes de trabajar con frameworks como Vue, vais a entrenar la mentalidad de **desarrollo basado en componentes** utilizando únicamente **JavaScript moderno (ES Modules)** y manipulación del DOM.

El reto consiste en construir un **Configurador de Pedido de Periféricos** dividiendo la interfaz en piezas independientes, reutilizables y desacopladas que se comunican únicamente mediante **datos de entrada** y **funciones de aviso (*callbacks*)**.

---

## 2. Qué tenéis que construir
Una aplicación web dividida en dos zonas visuales:

1. **Catálogo de productos (mínimo 3 productos en pantalla):**
   * Cada tarjeta muestra: nombre del producto, precio unitario, stock disponible, botones `-` y `+`, y la cantidad seleccionada actualmente.
   * Si un producto tiene cantidad `0`, el botón `-` debe estar deshabilitado (`disabled`).
   * Si la cantidad seleccionada alcanza el `stock` máximo, el botón `+` debe deshabilitarse.
   * Si quedan **2 o menos unidades disponibles** (ej. `stock - cantidad <= 2`), debe aparecer una etiqueta visual de *"¡Últimas unidades!"*.
2. **Resumen del pedido:**
   * Muestra el número total de artículos seleccionados y el importe total en euros.
   * Si el importe total supera los **100 €**, muestra el mensaje *"Envío gratuito aplicado"* (en caso contrario, indica cuánto falta para conseguirlo).
   * Incluye un botón **"Vaciar carrito"** que reinicia a `0` todas las cantidades.

---

## 3. Dinámica de trabajo en parejas (80 minutos)

### Fase 1: El Contrato (15 min — Juntos, sin tocar el editor)
En papel o en una pizarra digital, dibujad las cajas de la interfaz y acordad **qué datos recibe** y **qué eventos avisa** cada componente. No paséis a programar hasta tener claras las firmas de las funciones.

### Fase 2: Desarrollo en paralelo (45 min — Reparto de roles)
* **Integrante A (Componentes UI):** Programa `components/ProductCard.js` y `components/OrderSummary.js`. Trabaja a ciegas respecto al resto de la app: sus funciones solo pueden usar los parámetros que reciben.
* **Integrante B (Estado y Coordinación):** Crea `index.html`, `styles.css`, el array de datos y `main.js`. Se encarga de guardar el estado de la aplicación, calcular totales y conectar los componentes.

### Fase 3: Integración y Prueba de Estrés (20 min — Juntos)
Unís ambos trabajos y verificáis que todo funciona. **Prueba de fuego:** añadid un **4º producto** al array de datos en `main.js`. Si vuestra arquitectura está bien diseñada, la cuarta tarjeta aparecerá y actualizará el resumen **sin tocar ni una sola línea** de HTML ni de los archivos dentro de `components/`.

---

## 4. Estructura obligatoria del proyecto

```text
configurador-pedido/
├── index.html
├── styles.css
├── main.js
└── components/
    ├── ProductCard.js
    └── OrderSummary.js
```

### Ejemplo de `index.html`
El HTML inicial debe ser un cascarón vacío; todo el contenido dinámico lo generan los componentes:
```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Configurador Modular</title>
  <link rel="stylesheet" href="./styles.css">
</head>
<body>
  <main class="layout">
    <section id="catalogo"></section>
    <aside id="resumen"></aside>
  </main>
  <script type="module" src="./main.js"></script>
</body>
</html>
```

### Ejemplo de datos y estado en `main.js`
```javascript
const productos = [
  { id: 1, nombre: "Teclado Mecánico RGB", precio: 65, stock: 4 },
  { id: 2, nombre: "Ratón Inalámbrico Pro", precio: 45, stock: 2 },
  { id: 3, nombre: "Alfombrilla XL", precio: 18, stock: 10 }
];

// Ejemplo de estado de cantidades seleccionadas: { [idProducto]: cantidad }
let seleccion = {
  1: 0,
  2: 0,
  3: 0
};
```

### Contrato de los componentes (Ejemplos de uso)

**1. `components/ProductCard.js`**
Debe exportar una función pura que cree y devuelva un elemento del DOM (`HTMLElement`):
```javascript
// Firma esperada:
export function crearProductCard(producto, cantidadActual, onCambiarCantidad) {
  const card = document.createElement("article");
  card.className = "product-card";

  // ... creación de nodos internos y eventos ...
  // Al pulsar "+" o "-", el componente NO modifica los datos por su cuenta;
  // avisa hacia arriba llamando al callback:
  // onCambiarCantidad(producto.id, cantidadActual + 1);

  return card;
}
```

**2. `components/OrderSummary.js`**
Recibe los datos ya calculados y el *callback* para vaciar:
```javascript
// Ejemplo de objeto que recibe desde main.js:
// resumen = { totalUnidades: 2, importeTotal: 110, envioGratis: true }

export function crearOrderSummary(resumen, onVaciarCarrito) {
  const panel = document.createElement("div");
  panel.className = "order-summary";

  // ... pinta los totales y conecta el botón al callback onVaciarCarrito() ...

  return panel;
}
```

---

## 5. Reglas estrictas (Criterios de evaluación)

El incumplimiento de cualquiera de estas normas invalida la arquitectura de la práctica:

1. **Prohibido usar `id` dentro de los componentes:** Como `crearProductCard` se ejecuta varias veces en la misma página, usar `document.getElementById` dentro de un componente provocará colisiones. Cread los nodos con `document.createElement` y guardad las referencias en variables locales.
2. **Aislamiento total del DOM:** Dentro de la carpeta `components/`, está **prohibido usar `document.querySelector`** para buscar elementos que estén fuera del propio componente.
3. **Cero comunicación directa entre hermanos:** `ProductCard.js` no puede importar a `OrderSummary.js` ni viceversa. Toda comunicación pasa obligatoriamente por `main.js` (datos hacia abajo por parámetros, avisos hacia arriba por *callbacks*).
4. **Prohibido leer el estado desde el HTML:** No está permitido calcular totales leyendo el texto del DOM (nada de `parseInt(elemento.textContent)`). El estado real vive únicamente en las variables de `main.js`.

---

## 6. Entregable
Subid a la plataforma una carpeta comprimida (`.zip`) o enlace al repositorio con:
1. Una imagen o captura del **esquema de contrato (Fase 1)** realizado en pareja antes de programar.
2. El código completo de la aplicación funcionando con **4 productos** y respetando las 4 reglas anteriores.