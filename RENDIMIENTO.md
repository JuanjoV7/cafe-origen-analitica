# Informe de rendimiento · Café Origen

Este informe clasifica cada función del motor de analítica según su complejidad en tiempo y en memoria. Las mediciones salen de `node src/medir.js`.

**Notación:** n = número de ventas (o de productos del catálogo, o de días, según la función); c = ciudades distintas; p = productos distintos; m = clientes distintos; r = clientes recurrentes; k = tamaño de la ventana o del top.

## 1. Tabla de complejidades

### Día 1 · v0.1: indicadores, agrupaciones y reporte

| Función | Qué hace | Tiempo | Memoria | Justificación |
|---|---|---|---|---|
| `valorVenta` | Calcula cantidad × precio de una venta | O(1) | O(1) | Es una sola multiplicación, no recorre nada |
| `normalizar` | Quita espacios y pasa a minúsculas | O(1) | O(1) | Trabaja sobre un nombre de ciudad, no depende de n |
| `totalVendido` | Suma el valor de todas las ventas | O(n) | O(1) | Un `for...of` visita cada venta una vez; solo guarda `total` |
| `unidadesVendidas` | Suma las cantidades | O(n) | O(1) | Un recorrido con acumulador |
| `ventaMayor` | Devuelve la venta de mayor valor | O(n) | O(1) | Un recorrido con el patrón máximo; solo guarda la referencia `mayor` |
| `ticketPromedio` | Total de las ventas válidas ÷ número de ventas válidas | O(n) | O(1) | Un recorrido con dos acumuladores |
| `ventasPorCiudad` | Total vendido en una ciudad | O(n) | O(1) | Un recorrido con condicional y acumulador |
| `totalVendidoM` | `totalVendido` con `reduce` | O(n) | O(1) | `reduce` visita cada venta una vez y no crea arreglos |
| `unidadesVendidasM` | `unidadesVendidas` con `reduce` | O(n) | O(1) | Igual que la anterior |
| `ventasPorCiudadM` | `ventasPorCiudad` con `filter` y `reduce` | O(n) | O(n) | Dos recorridos: O(2n) → O(n). `filter` crea un arreglo nuevo que puede llegar a n ventas |
| `totalPorCiudad` | Objeto con el total de cada ciudad | O(n) | O(c) | Un `reduce`; el objeto guarda una clave por ciudad distinta |
| `unidadesPorProducto` | Objeto con las unidades de cada producto | O(n) | O(p) | Un `reduce`; una clave por producto |
| `topProductosPorValor` | Los k productos que más dinero generaron | O(n + p log p) | O(p) | Agrupa con `reduce` (O(n)), ordena las p entradas con `sort` (O(p log p)) y toma k con `slice`. Como hay pocos productos, en la práctica se comporta como O(n) |
| `ventasDelDia` | Ventas de una fecha | O(n) | O(n) | `filter` recorre todo y crea un arreglo nuevo |

### Día 2 · v0.2: medición y diagnóstico

| Función | Qué hace | Tiempo | Memoria | Justificación |
|---|---|---|---|---|
| `generarVentas` | Crea n ventas al azar | O(n) | O(n) | Un ciclo de n vueltas que llena un arreglo de n ventas |
| `totalVendidoI`, `ventaMayorI`, `totalPorCiudadI` | Versiones que cuentan operaciones | O(n) | Igual que la original | Hacen el mismo recorrido y además suman 1 al contador |
| `primeraVenta` | Devuelve la venta en la posición 0 | O(1) | O(1) | Acceso por índice: siempre 1 operación, sin importar n |
| `clientesRecurrentes` | Clientes que compraron más de una vez | O(n²) | O(r) | Dos ciclos anidados comparan cada venta con todas las siguientes: n × (n − 1) / 2 comparaciones. `includes` también recorre `recurrentes` (costo oculto), pero solo se ejecuta cuando las dos ventas son del mismo cliente (por el `&&`), así que el término que manda sigue siendo n² |
| `totalCiudadCadena` | Total de una ciudad con `map`, `filter`, `map` y `reduce` | O(n) | O(n) | 4 recorridos: O(4n) → O(n). Crea 3 arreglos intermedios |
| `totalCiudadUnaPasada` | Total de una ciudad con un solo ciclo | O(n) | O(1) | 1 recorrido y ningún arreglo nuevo |

### Día 3 · v1.0: optimización

| Función | Qué hace | Tiempo | Memoria | Justificación |
|---|---|---|---|---|
| `clientesRecurrentesSet` | Clientes recurrentes con dos Set | O(n) | O(n) | Un solo recorrido; `has` y `add` del Set son O(1). El Set `vistos` puede llegar a guardar n clientes |
| `comprasPorCliente` | Map cliente → número de compras | O(n) | O(m) | Un recorrido; `has`, `get` y `set` son O(1) |
| `clientesRecurrentesMap` | Clientes recurrentes a partir del Map | O(n) | O(m) | O(n) para armar el Map + O(m) para recorrerlo |
| `comboRegalo` | Dos productos que suman el valor (fuerza bruta) | O(n²) | O(1) | Prueba todos los pares del catálogo con dos ciclos anidados |
| `comboRegaloMap` | El mismo combo con un Map de complementos | O(n) | O(n) | Recorre el catálogo una vez; para cada producto busca `valor - precio` en el Map con `has`, que es O(1) |
| `productoEstrellaPorCiudad` | Producto más vendido en cada ciudad | O(n) | O(c × p) | Un recorrido para contar en un Map por ciudad; después recorre los conteos, que nunca son más que n |
| `primerClienteUnico` | Primer cliente que compró una sola vez | O(n) | O(m) | Arma el Map de compras (O(n)) y recorre las ventas otra vez (O(2n) → O(n)) |
| `generarDias` | Crea n totales diarios al azar | O(n) | O(n) | Un ciclo de n vueltas que llena un arreglo |
| `mejorSemanaBruta` | Mejor bloque de k días, sumando cada bloque desde cero | O(n × k) | O(1) | Para cada día de inicio vuelve a sumar k días |
| `mejorSemana` | Mejor bloque de k días con ventana deslizante | O(n) | O(1) | Suma la primera ventana y luego, por cada día, suma el que entra y resta el que sale |
| `parMasCercano` | Par de productos más cercano al presupuesto sin pasarse | O(n log n) | O(n) | Copia y ordena los precios (O(n log n)); los dos punteros recorren el arreglo una sola vez (O(n)). Manda el ordenamiento. La copia `[...precios]` ocupa O(n) |

## 2. Operaciones contadas (MiniReto 5)

| n | totalVendido | ventaMayor | totalPorCiudad | primeraVenta |
|---|---|---|---|---|
| 100 | 100 | 201 | 100 | 1 |
| 1.000 | 1.000 | 2.001 | 1.000 | 1 |
| 10.000 | 10.000 | 20.001 | 10.000 | 1 |
| 100.000 | 100.000 | 200.001 | 100.000 | 1 |

Cuando n se multiplica por 10, las operaciones de las funciones lineales también se multiplican por 10. `ventaMayor` cuenta 2 operaciones por venta más 1 (2n + 1), y sigue siendo O(n). `primeraVenta` se queda en 1 siempre: es O(1).

## 3. Tiempos de clientesRecurrentes (MiniReto 6)

| n | Tiempo | Comparado con el anterior |
|---|---|---|
| 1.000 | 4,738 ms | — |
| 2.000 | 13,424 ms | × 2,8 |
| 4.000 | 46,441 ms | × 3,5 |
| 8.000 | 221,734 ms | × 4,8 |
| 16.000 | 833,504 ms | × 3,8 |

Cada vez que n se duplica, el tiempo se multiplica por cerca de 4 (2² = 4). Eso confirma que la función es cuadrática.

## 4. Proyección para 1.000.000 de ventas

Se calcula con los tiempos medidos con 10.000 ventas. Pasar de 10.000 a 1.000.000 es multiplicar n por 100. En una función O(n) el tiempo se multiplica por 100; en una O(n²), por 100² = 10.000.

| Función | Medido con 10.000 | Complejidad | Cálculo | Estimado con 1.000.000 |
|---|---|---|---|---|
| `totalVendido` | 0,379 ms | O(n) | × 100 | ≈ 38 ms |
| `unidadesVendidas` | 0,330 ms | O(n) | × 100 | ≈ 33 ms |
| `ventaMayor` | 0,516 ms | O(n) | × 100 | ≈ 52 ms |
| `ticketPromedio` | 0,464 ms | O(n) | × 100 | ≈ 46 ms |
| `ventasPorCiudad` | 0,908 ms | O(n) | × 100 | ≈ 91 ms |
| `totalVendidoM` | 0,222 ms | O(n) | × 100 | ≈ 22 ms |
| `unidadesVendidasM` | 0,154 ms | O(n) | × 100 | ≈ 15 ms |
| `ventasPorCiudadM` | 0,771 ms | O(n) | × 100 | ≈ 77 ms |
| `totalPorCiudad` | 0,912 ms | O(n) | × 100 | ≈ 91 ms |
| `unidadesPorProducto` | 0,365 ms | O(n) | × 100 | ≈ 37 ms |
| `topProductosPorValor` | 0,460 ms | O(n) | × 100 | ≈ 46 ms |
| `ventasDelDia` | 0,233 ms | O(n) | × 100 | ≈ 23 ms |
| `totalCiudadCadena` | 1,394 ms | O(n) | × 100 | ≈ 139 ms |
| `totalCiudadUnaPasada` | 0,816 ms | O(n) | × 100 | ≈ 82 ms |
| `clientesRecurrentes` | 317,869 ms | O(n²) | × 10.000 | ≈ 3.178.690 ms ≈ **53 minutos** |

Comprobación con la tabla de tiempos: 833,504 ms × (1.000.000 / 16.000)² = 833,504 × 3.906,25 ≈ 3.255.875 ms ≈ 54 minutos. Da casi lo mismo.

Con 1.000.000 de ventas, el reporte v0.1 tardaría casi una hora, y casi todo ese tiempo se lo lleva `clientesRecurrentes`. Las demás funciones juntas no pasan de un segundo.

*Nota: estas mediciones se hicieron en mi computador. Los milisegundos dependen del procesador, de la versión de Node.js y de los programas abiertos, y los tiempos de menos de 1 ms cambian un poco en cada ejecución. Por eso las estimaciones son aproximadas: lo que se compara es cómo crece el tiempo, no el valor exacto.*

## 5. Riesgos (de mayor a menor)

1. **`clientesRecurrentes`** · O(n²). Es la única función cuadrática: con 1.000.000 de ventas tardaría unos 53 minutos.
2. **`topProductosPorValor`** · O(n + p log p). Usa `sort`. Hoy hay 5 productos, pero si el catálogo crece mucho, ordenar empieza a pesar.
3. **`totalCiudadCadena`** · O(n) en tiempo, pero crea 3 arreglos intermedios. Con 1.000.000 de ventas copia hasta 1.000.000 de objetos en memoria.
4. **`ventasPorCiudadM` y `ventasDelDia`** · O(n) en tiempo y O(n) en memoria por el `filter`.
5. **`totalPorCiudad` y `unidadesPorProducto`** · O(n) en tiempo. Su memoria depende de cuántas ciudades y productos distintos hay, que son pocos.
6. **`totalVendido`, `unidadesVendidas`, `ventaMayor`, `ticketPromedio`, `ventasPorCiudad`, `totalCiudadUnaPasada`** · O(n) en tiempo y O(1) en memoria.
7. **`valorVenta` y `primeraVenta`** · O(1). Sin riesgo.

## 6. Plan de optimización: clientesRecurrentes

- **Trabajo repetido:** por cada venta, la función vuelve a recorrer todas las ventas siguientes buscando el mismo cliente, así que el mismo cliente se compara muchas veces. Además, `includes` recorre la lista de recurrentes.
- **Idea:** recorrer las ventas una sola vez y guardar en un Set los clientes que ya aparecieron. Si un cliente ya está en el Set, es recurrente, y se guarda en otro Set para no repetirlo. `has` y `add` son O(1).
- **Lo que se gana:** pasa de O(n²) a O(n) en tiempo, a cambio de O(n) de memoria para el Set.
- **Resultado real (v1.0, MiniReto 9):**

| Versión | 1.000 ventas | 10.000 ventas | 100.000 ventas |
|---|---|---|---|
| Original O(n²) | 3,115 ms | 308,184 ms | No se midió (≈ 31 s estimados: 308,184 × 100) |
| Con Set O(n) | 0,290 ms | 1,829 ms | 16,283 ms |
| Con Map O(n) | 0,201 ms | 1,074 ms | 6,881 ms |

Con Set y con Map, 100.000 ventas se procesan en mucho menos de un segundo, que es lo que exige el marketplace.

## 7. Comparación v0.1 vs. v1.0

- **v0.1:** `totalVendido`, `unidadesVendidas`, `ventaMayor`, `ticketPromedio`, `totalPorCiudad`, `unidadesPorProducto`, `topProductosPorValor` y `clientesRecurrentes` (original).
- **v1.0:** las mismas funciones, pero con `clientesRecurrentesSet`, y además `productoEstrellaPorCiudad`, `comboRegaloMap`, `primerClienteUnico` y `mejorSemana`.

| Ventas | v0.1 | v1.0 | Mejora |
|---|---|---|---|
| 10.000 | 328,176 ms | 5,805 ms | ≈ 57 veces más rápido |
| 100.000 | 40,339 s (40.339 ms) | 58,619 ms | ≈ 688 veces más rápido |

Otras optimizaciones medidas:

| Comparación | Fuerza bruta / cadena | Optimizada |
|---|---|---|
| Mejor semana con 100.000 días | `mejorSemanaBruta`: 1,440 ms | `mejorSemana`: 0,595 ms |
| Total de una ciudad con 10.000 ventas | `totalCiudadCadena`: 1,394 ms | `totalCiudadUnaPasada`: 0,816 ms |

La v1.0 hace más cosas que la v0.1 y aun así es mucho más rápida, porque ya no usa ninguna función O(n²). Ninguna de las funciones que usa el reporte final es cuadrática: `node src/reporte.js 100000` muestra todas las secciones en unos 100 ms (100,487 ms medidos), muy por debajo de los 5 segundos que exige el reto.