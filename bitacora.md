# Bitácora · Café Origen

Registro de la Semana 1 de Algoritmia 2: datos, casos borde, planes, trazas, depuración, mediciones y decisiones de cada MiniReto.

---

## Día 1 · v0.1

### MiniReto 1 · Primer tueste: el repositorio y los datos

**Diccionario de datos**

| Campo | Tipo | Qué significa | Ejemplo |
|---|---|---|---|
| `id` | número | Identificador único de la venta | `1` |
| `fecha` | texto (AAAA-MM-DD) | Día de la venta | `"2026-09-01"` |
| `cliente` | texto | Código del cliente | `"C01"` |
| `producto` | texto | Nombre del producto vendido | `"Origen Huila 500 g"` |
| `ciudad` | texto | Ciudad donde se hizo la venta | `"Medellín"` |
| `cantidad` | número | Unidades vendidas | `2` |
| `precio` | número | Precio de una unidad, en pesos | `42000` |

El valor de una venta no viene en los datos: se calcula como `cantidad × precio`.

**Casos borde detectados**

| # | Caso | Dónde | Problema | Decisión |
|---|---|---|---|---|
| 1 | Ciudad escrita distinto | Venta 5: `"medellín"` en minúscula | Al agrupar sale como otra ciudad y Medellín aparece dos veces | Comparar y agrupar con `trim().toLowerCase()` |
| 2 | Venta con cantidad 0 | Venta 8 (C06, Cali) | Vale $0; si cuenta en el promedio, lo baja | No la borro, respeto la muestra. Suma 0 al total, pero `ticketPromedio` solo cuenta ventas con cantidad mayor que 0 |
| 3 | Clientes repetidos | C01 (ventas 1, 4 y 11), C02 (2 y 7), C03 (3 y 9) | Parecen duplicados | No son errores: tienen `id` y fecha distintos, son compras diferentes. Se dejan, y después sirven para los clientes recurrentes |
| 4 | Arreglo vacío o día sin ventas | Por ejemplo, el 2026-09-07 | Dividir entre 0 da `NaN` y `ventas[0]` no existe | `ticketPromedio` devuelve 0 si no hay ventas válidas y `ventaMayor` devuelve `null` |
| 5 | Valores extremos | Venta 10: 4 × $42.000 = $168.000 (la mayor); venta 8 en $0 (la menor) | El máximo tiene que funcionar aunque haya una venta en $0 | `ventaMayor` empieza con `ventas[0]` y compara todas, así que no importa dónde esté el extremo |

---

### MiniReto 2 · Los números del día: recorrer, filtrar y acumular

**Plan en pseudocódigo**

```
valorVenta(venta)
  devolver venta.cantidad × venta.precio

totalVendido(ventas)                      → patrón acumulador
  total ← 0
  para cada venta v en ventas
    total ← total + valorVenta(v)
  devolver total

unidadesVendidas(ventas)                  → patrón acumulador
  unidades ← 0
  para cada venta v en ventas
    unidades ← unidades + v.cantidad
  devolver unidades

ventaMayor(ventas)                        → patrón máximo
  si ventas está vacío, devolver null
  mayor ← ventas[0]
  para cada venta v en ventas
    si valorVenta(v) > valorVenta(mayor), mayor ← v
  devolver mayor (el registro completo)

ticketPromedio(ventas)                    → contador + acumulador
  total ← 0, validas ← 0
  para cada venta v en ventas
    si v.cantidad > 0
      total ← total + valorVenta(v)
      validas ← validas + 1
  si validas = 0, devolver 0
  devolver total / validas

ventasPorCiudad(ventas, ciudad)           → acumulador con condición
  total ← 0
  para cada venta v en ventas
    si normalizar(v.ciudad) = normalizar(ciudad)
      total ← total + valorVenta(v)
  devolver total
```

**Pruebas con tres entradas** (`node src/verificar.js`)

| Función | Muestra completa | Un solo elemento (venta 1) | Arreglo vacío |
|---|---|---|---|
| `totalVendido` | 985000 | 84000 | 0 |
| `unidadesVendidas` | 21 | 2 | 0 |
| `ventaMayor` | registro id 10 | registro id 1 | `null` |
| `ticketPromedio` | 89545,45 | 84000 | 0 |
| `ventasPorCiudad(…, "Medellín")` | 356000 | 84000 | 0 |

**Comportamiento con el arreglo vacío:** ninguna función falla ni devuelve `NaN`. Las sumas devuelven 0 porque el acumulador empieza en 0 y el ciclo no da ninguna vuelta. `ventaMayor` devuelve `null` porque no hay ninguna venta que devolver. `ticketPromedio` devuelve 0 porque revisa si hay ventas válidas antes de dividir.

**Traza 1 · `ventasPorCiudad(ventas, "Medellín")`**

| id | ciudad | ¿Coincide? | Valor | total |
|---|---|---|---|---|
| 1 | Medellín | sí | 84.000 | 84.000 |
| 2 | Bogotá | no | — | 84.000 |
| 3 | Cali | no | — | 84.000 |
| 4 | Medellín | sí | 42.000 | 126.000 |
| 5 | medellín | sí (normalizada) | 135.000 | 261.000 |
| 6 a 10 | Bogotá, Bogotá, Cali, Cali, Pereira | no | — | 261.000 |
| 11 | Medellín | sí | 95.000 | 356.000 |
| 12 | Bogotá | no | — | 356.000 |

A mano da 356.000 y el programa también da 356000 ✔. Sin normalizar daría 221.000, porque se perdería la venta 5.

**Traza 2 · `ticketPromedio(ventas)`**

| id | cantidad | ¿Válida? | Valor | total | validas |
|---|---|---|---|---|---|
| 1 | 2 | sí | 84.000 | 84.000 | 1 |
| 2 | 1 | sí | 26.000 | 110.000 | 2 |
| 3 | 1 | sí | 95.000 | 205.000 | 3 |
| 4 | 1 | sí | 42.000 | 247.000 | 4 |
| 5 | 3 | sí | 135.000 | 382.000 | 5 |
| 6 | 2 | sí | 52.000 | 434.000 | 6 |
| 7 | 1 | sí | 120.000 | 554.000 | 7 |
| 8 | 0 | no | — | 554.000 | 7 |
| 9 | 2 | sí | 90.000 | 644.000 | 8 |
| 10 | 4 | sí | 168.000 | 812.000 | 9 |
| 11 | 1 | sí | 95.000 | 907.000 | 10 |
| 12 | 3 | sí | 78.000 | 985.000 | 11 |

985.000 / 11 = 89.545,45. El programa da 89545.45454545454 ✔. Si se dividiera entre 12, daría 82.083,33, que está mal.

---

### MiniReto 3 · Del ciclo al método: rankings y agrupaciones

**Las preguntas de cada función**

| Función | ¿Qué recorro? | ¿Qué filtro? | ¿Qué transformo? | ¿Qué acumulo? | ¿En qué orden? |
|---|---|---|---|---|---|
| `totalVendidoM` | Todas las ventas | Nada | Cada venta en su valor | La suma de valores (`reduce`) | No aplica |
| `unidadesVendidasM` | Todas las ventas | Nada | Nada | La suma de cantidades (`reduce`) | No aplica |
| `ventasPorCiudadM` | Todas las ventas | Las de la ciudad (`filter` con `normalizar`) | Cada venta en su valor | La suma (`reduce`) | No aplica |
| `totalPorCiudad` | Todas las ventas | Nada | La ciudad a su forma normalizada | Un objeto ciudad → total (`reduce` con valor inicial `{}`) | No aplica |
| `unidadesPorProducto` | Todas las ventas | Nada | Nada | Un objeto producto → unidades (`reduce`) | No aplica |
| `topProductosPorValor` | Todas las ventas y luego las entradas del objeto | Solo los k primeros (`slice`) | El objeto en pares con `Object.entries` y cada par en su nombre (`map`) | Un objeto producto → valor (`reduce`) | De mayor a menor valor, con `sort((a, b) => b[1] - a[1])` sobre una copia `[...pares]` |

**Resultados de `verificar.js`**

- `totalVendido`, `unidadesVendidas` y `ventasPorCiudad`: OK. La versión con ciclo y la versión con métodos dan lo mismo.
- `totalPorCiudad`: 4 ciudades, medellín 356.000, bogotá 276.000, cali 185.000 y pereira 168.000. Medellín sale una sola vez.
- `topProductosPorValor(ventas, 3)`: Origen Huila 500 g ($294.000), Origen Sierra 500 g ($225.000) y Prensa francesa ($190.000).
- Después de llamar las funciones, `ventas` conserva su orden original (ids 1 a 12): el `sort` se hace sobre una copia de las entradas agrupadas, nunca sobre `ventas`.

---

### MiniReto 4 · Analítica v0.1: el primer reporte

`src/reporte.js` muestra el resumen general, las ventas por ciudad, las unidades por producto, el top 3, un día con ventas (2026-09-01) y un día sin ventas (2026-09-07). Los valores en pesos usan `toLocaleString("es-CO")`.

**Error 1 · "Bogotá aparecía dos veces"**

- **Síntoma:** en el total por ciudad salen dos grupos de Bogotá.
- **Hipótesis:** alguna venta tiene la ciudad escrita distinto (mayúsculas o espacios), y como la clave del objeto es el texto tal cual, se crea otra clave.
- **Prueba:** en `verificar.js` armé dos ventas, una con `"Bogotá"` y otra con `"Bogotá "` (espacio al final). Imprimí `[${v.ciudad}]` para ver los espacios y agrupé sin normalizar: salió `{ 'Bogotá': 26000, 'Bogotá ': 52000 }`.
- **Causa:** la clave era `v.ciudad` sin limpiar; `"Bogotá"` y `"Bogotá "` son textos distintos.
- **Corrección:** `totalPorCiudad` usa `normalizar(v.ciudad)` (trim + toLowerCase) como clave. Con la misma prueba sale `{ 'bogotá': 78000 }`, un solo grupo.

**Error 2 · "el ticket promedio daba NaN en un día sin ventas"**

- **Síntoma:** al filtrar un día sin ventas, el ticket promedio sale `NaN`.
- **Hipótesis:** se está dividiendo entre la cantidad de ventas del día, que es 0.
- **Prueba:** `ventasDelDia(ventas, "2026-09-07")` devuelve 0 ventas, y `totalVendido(diaSinVentas) / diaSinVentas.length` da `NaN` (0 / 0).
- **Causa:** se dividía sin revisar antes si había ventas válidas.
- **Corrección:** `ticketPromedio` cuenta las ventas válidas y, si son 0, devuelve 0 antes de dividir. Con el mismo día da 0, y el reporte muestra el 2026-09-07 con todo en $0.

Verificación: `node src/reporte.js` corre sin `NaN`, sin `undefined` y sin grupos duplicados.

---

## Día 2 · v0.2

### MiniReto 5 · ¿Cuánto cuesta cada reporte?

**Predicción (antes de medir)**

- `totalVendido` y `totalPorCiudad` visitan cada venta una vez, así que si n se multiplica por 10, las operaciones también se multiplican por 10.
- `ventaMayor` también recorre una sola vez, pero en cada venta además compara, así que va a contar más operaciones. Aun así debería crecer 10 veces.
- `primeraVenta` no debería cambiar: siempre es 1 operación.

**Resultados** (`node src/medir.js`)

| n | totalVendido | ventaMayor | totalPorCiudad | primeraVenta |
|---|---|---|---|---|
| 100 | 100 | 201 | 100 | 1 |
| 1.000 | 1.000 | 2.001 | 1.000 | 1 |
| 10.000 | 10.000 | 20.001 | 10.000 | 1 |
| 100.000 | 100.000 | 200.001 | 100.000 | 1 |

**Comparación con la predicción:** acerté. Las tres funciones lineales crecen exactamente 10 veces cuando n crece 10 veces. `ventaMayor` cuenta 2 operaciones por venta (la vuelta y la comparación) más 1 al inicio: 2n + 1. Esa constante no cambia la clasificación. `primeraVenta` se queda en 1.

**Clasificación**

- `totalVendido` · O(n): un solo `for...of` que visita cada venta.
- `ventaMayor` · O(n): un solo recorrido; 2n + 1 se simplifica a O(n).
- `totalPorCiudad` · O(n): un solo `reduce`.
- `primeraVenta` · O(1): acceso por índice, no depende de n.

---

### MiniReto 6 · El reporte que se volvió lento

`clientesRecurrentes(ventas)` con los datos del Día 1 devuelve C01, C02 y C03 ✔.

**Traza con 5 ventas** (`ventas.slice(0, 5)`: C01, C02, C03, C01, C04)

| i (cliente) | Compara con j | Comparaciones | ¿Encuentra el mismo cliente? | recurrentes |
|---|---|---|---|---|
| 0 (C01) | 1, 2, 3, 4 | 4 | sí, en j = 3 | [C01] |
| 1 (C02) | 2, 3, 4 | 3 | no | [C01] |
| 2 (C03) | 3, 4 | 2 | no | [C01] |
| 3 (C01) | 4 | 1 | no | [C01] |
| 4 (C04) | — | 0 | — | [C01] |

Total: 4 + 3 + 2 + 1 = 10 comparaciones. En general hace **n × (n − 1) / 2** comparaciones: con 5 ventas, 5 × 4 / 2 = 10 ✔; con 100, 4.950; con 1.000.000, unos 500.000 millones.

**Tiempos** (`console.time` / `console.timeEnd`)

| n | Tiempo | Comparado con el anterior |
|---|---|---|
| 1.000 | 4,738 ms | — |
| 2.000 | 13,424 ms | × 2,8 |
| 4.000 | 46,441 ms | × 3,5 |
| 8.000 | 221,734 ms | × 4,8 |
| 16.000 | 833,504 ms | × 3,8 |

**Análisis:** cada vez que n se duplica, el tiempo se multiplica por cerca de 4. Eso es lo que pasa con O(n²): (2n)² = 4n².

**Estimaciones** (a partir de la medición con 16.000)

- 100.000 ventas: 833,504 ms × (100.000 / 16.000)² = 833,504 × 39,06 ≈ 32.559 ms ≈ **33 segundos**.
- 1.000.000 de ventas: 833,504 ms × (1.000.000 / 16.000)² = 833,504 × 3.906,25 ≈ 3.255.875 ms ≈ **54 minutos**.
- Comprobación: en el MiniReto 12, el análisis v0.1 con 100.000 ventas tardó 40,3 s, y casi todo ese tiempo es esta función. Es del mismo orden que la estimación.

**Costo oculto:** `recurrentes.includes(...)` también recorre un arreglo, el de los recurrentes. Está dentro de los dos ciclos, pero solo se ejecuta cuando las dos ventas son del mismo cliente: si los clientes son distintos, el `&&` ya no evalúa la segunda parte. Por eso la clasificación sigue siendo O(n²), pero es trabajo extra que crece con la cantidad de recurrentes y en el peor caso hace la función todavía más lenta.

**Conclusión para la gerente:** el reporte de clientes recurrentes revisa cada venta contra todas las demás. Es como si, para saber qué clientes volvieron, alguien tomara cada factura y la comparara una por una con todas las otras facturas del archivo. Con pocas facturas es rápido, pero cada vez que las ventas se duplican, el trabajo se multiplica por cuatro. Con 100.000 ventas tarda más de medio minuto y con 1.000.000 tardaría casi una hora. Por eso el reporte "se queda pensando".

---

### MiniReto 7 · Tiempo, memoria y cadenas de métodos

Las dos versiones devuelven el mismo valor con 10.000 ventas generadas, en las 4 ciudades (OK en `verificar.js`).

| Versión | Recorridos completos | Arreglos nuevos | Tiempo | Memoria extra |
|---|---|---|---|---|
| `totalCiudadCadena` | 4 (`map`, `filter`, `map`, `reduce`) | 3 | O(4n) → O(n) | O(n) |
| `totalCiudadUnaPasada` | 1 (`for...of`) | 0 | O(n) | O(1) |

**Por qué las dos son O(n):** Big O mide cómo crece el trabajo, no cuánto es exactamente. Si n se multiplica por 10, 4n también se multiplica por 10, así que las constantes se quitan y O(4n) queda en O(n). La cadena hace más o menos 4 veces más trabajo, y se nota en los tiempos (1,394 ms contra 0,816 ms con 10.000 ventas), pero las dos crecen igual.

**Complejidad espacial del motor**

- **O(1):** `valorVenta`, `normalizar`, `totalVendido`, `unidadesVendidas`, `ventaMayor`, `ticketPromedio`, `ventasPorCiudad`, `totalVendidoM`, `unidadesVendidasM`, `primeraVenta`, `totalCiudadUnaPasada`, las versiones instrumentadas, `comboRegalo`, `mejorSemanaBruta` y `mejorSemana`.
- **Según cuántos valores distintos hay:** `totalPorCiudad` O(c), `unidadesPorProducto` O(p), `topProductosPorValor` O(p), `comprasPorCliente`, `clientesRecurrentesMap` y `primerClienteUnico` O(m), `productoEstrellaPorCiudad` O(c × p) y `clientesRecurrentes` O(r).
- **O(n):** `ventasPorCiudadM`, `ventasDelDia`, `totalCiudadCadena`, `clientesRecurrentesSet`, `comboRegaloMap`, `parMasCercano`, `generarVentas` y `generarDias`.

**Decisión:** para el total de una ciudad dejo `totalCiudadUnaPasada`. Da el mismo resultado con un solo recorrido y sin arreglos extra. La cadena se lee muy bien, pero con 1.000.000 de ventas crearía copias de todas en memoria. `totalCiudadCadena` se queda solo para la comparación en `verificar.js` y `medir.js`.

---

### MiniReto 8 · Analítica v0.2: el informe de rendimiento

Creé `RENDIMIENTO.md` con la tabla de complejidades de todas las funciones, la proyección para 1.000.000 de ventas, los riesgos y el plan de optimización. La función de mayor riesgo es `clientesRecurrentes`.

**Revisión de un compañero**

- **Revisó:** [Deivi Garcia]
- **Observación:** no encontró nada que corregir en el informe, pero preguntó por qué mis tiempos son menores que los suyos.
- **Mi respuesta:** los milisegundos dependen del computador donde se corre: el procesador, la versión de Node.js y los programas que estén abiertos al mismo tiempo. Además, `generarVentas` usa `Math.random`, así que cada ejecución mide datos distintos, y cuando los tiempos son de menos de 1 ms cualquier cosa los mueve. Por eso los tiempos no se comparan entre computadores; lo que se compara es cómo crecen en un mismo computador. En mis mediciones, al duplicar n el tiempo de `clientesRecurrentes` se multiplica por cerca de 4, y eso debería pasar en cualquier PC aunque los milisegundos sean otros. En cambio, el conteo de operaciones del MiniReto 5 no depende del computador: con el mismo código da los mismos números en cualquier PC. Para dejarlo claro, agregué una nota en `RENDIMIENTO.md`.

---

## Día 3 · v1.0

### MiniReto 9 · Clientes recurrentes en tiempo lineal

**Método de resolución**

1. **Entender:** entra el arreglo de ventas; sale un arreglo con los clientes que compraron más de una vez, sin repetir. Restricción: menos de un segundo con 100.000 ventas.
2. **Ejemplos:** con los datos del Día 1 → C01, C02 y C03. Con un arreglo vacío → []. Si todos los clientes son distintos → [].
3. **Fuerza bruta:** `clientesRecurrentes`, que compara cada venta con todas las siguientes. Es O(n²).
4. **Optimizar:** el trabajo repetido es volver a buscar el mismo cliente una y otra vez. Si guardo los clientes que ya vi en un Set, saber si un cliente ya apareció cuesta O(1).
5. **Implementar:** `clientesRecurrentesSet` (un Set de vistos y otro de recurrentes) y `clientesRecurrentesMap` (un Map con las compras de cada cliente, usando `comprasPorCliente`).
6. **Probar:** las tres versiones devuelven los mismos clientes con las 12 ventas y con 5.000 ventas generadas (OK en `verificar.js`).

**Mediciones**

| Versión | 1.000 ventas | 10.000 ventas | 100.000 ventas |
|---|---|---|---|
| Original O(n²) | 3,115 ms | 308,184 ms | No se midió (≈ 31 s estimados) |
| Set O(n) | 0,290 ms | 1,829 ms | 16,283 ms |
| Map O(n) | 0,201 ms | 1,074 ms | 6,881 ms |

Las nuevas versiones crecen más o menos 10 veces cuando n crece 10 veces (lineal). La original crece 100 veces (cuadrática). Con Set y con Map, 100.000 ventas tardan menos de 20 ms, muy por debajo del segundo que exige el marketplace.

**Tiempo contra memoria:** la optimización gana tiempo a cambio de memoria. La versión original solo guardaba los recurrentes; las nuevas guardan todos los clientes vistos, que pueden ser hasta n. Es O(n) de memoria extra, y vale la pena porque pasamos de minutos a milisegundos.

---

### MiniReto 10 · Combos de regalo y frecuencias

El catálogo está en `src/catalogo.js` con los 8 productos y sus precios.

**Combo de regalo**

- `comboRegalo` (fuerza bruta): prueba todos los pares con dos ciclos. O(n²).
- `comboRegaloMap`: recorre el catálogo una sola vez. Para cada producto calcula cuánto falta (`valor - precio`) y revisa en un Map si ese precio ya apareció. O(n).

| Valor | Resultado |
|---|---|
| 87.000 | Origen Huila 500 g + Origen Sierra 500 g |
| 61.000 | Origen Nariño 250 g + Taza de cerámica |
| 84.000 | `null`: sería Huila 500 g + Huila 500 g, pero tienen que ser dos productos distintos |
| Catálogo vacío | `null` |

**Traza de `comboRegaloMap(catalogo, 87000)`**

| Producto | Precio | Falta | ¿Ya está en vistos? | vistos después |
|---|---|---|---|---|
| Origen Nariño 250 g | 26.000 | 61.000 | no | {26.000} |
| Origen Huila 500 g | 42.000 | 45.000 | no | {26.000, 42.000} |
| Origen Sierra 500 g | 45.000 | 42.000 | **sí** → devuelve [Huila 500 g, Sierra 500 g] | — |

**Producto estrella por ciudad** (conteo de frecuencias con un Map por ciudad)

- medellín → Origen Huila 500 g (2 ventas)
- bogotá → Origen Nariño 250 g (3 ventas)
- cali → Prensa francesa (empate 1 a 1 a 1 con Huila 500 g y Sierra 500 g)
- pereira → Origen Huila 500 g

**Regla de desempate:** se cuentan apariciones (número de ventas), no unidades. Si hay empate, gana el producto que apareció primero en las ventas de esa ciudad, porque la estrella solo se reemplaza cuando un conteo es estrictamente mayor (`>`). En Cali, la Prensa francesa (venta 3) aparece antes que Huila (venta 8) y Sierra (venta 9). Con un arreglo vacío devuelve un Map vacío.

**Primer cliente único:** con el Map de `comprasPorCliente` recorro las ventas en orden: C01 (3 compras), C02 (2), C03 (2), C01 otra vez, C04 (1) → **C04** ✔. Con un arreglo vacío devuelve `null`.

**Complejidad:** las tres funciones optimizadas son O(n). `comboRegaloMap` recorre el catálogo una vez; `productoEstrellaPorCiudad` recorre las ventas una vez y luego los conteos, que nunca son más que n; `primerClienteUnico` hace dos recorridos, O(2n) → O(n). `has`, `get` y `set` del Map son O(1).

---

### MiniReto 11 · La mejor racha y el presupuesto exacto

`ventasDiarias` tiene los 30 días de septiembre, con valores en miles de pesos.

**Ventana deslizante (k = 7): las tres primeras posiciones**

| Posición | Días | Cálculo | Total |
|---|---|---|---|
| 1 | 1 a 7 | 320 + 410 + 280 + 390 + 510 + 620 + 700 | 3.230 |
| 2 | 2 a 8 | 3.230 + 300 (entra el día 8) − 320 (sale el día 1) | 3.210 |
| 3 | 3 a 9 | 3.210 + 290 (entra el día 9) − 410 (sale el día 2) | 3.090 |

**Mejor semana de septiembre:** del día 24 al 30, con un total de 3.670 ($3.670.000). `mejorSemanaBruta` y `mejorSemana` dan lo mismo con septiembre y con 100.000 días generados (OK). Con k = 31, mayor que los 30 días, devuelve `null`.

Tiempo con 100.000 días: fuerza bruta 1,44 ms y ventana deslizante 0,595 ms.

**Dos punteros: traza de `parMasCercano(catalogo, 100000)`**

Precios ordenados: 18.000, 26.000, 35.000, 42.000, 45.000, 79.000, 95.000, 120.000.

| izquierda | derecha | Suma | ¿Qué hago? | mejor |
|---|---|---|---|---|
| 18.000 | 120.000 | 138.000 | Se pasa → muevo la derecha para bajar la suma | — |
| 18.000 | 95.000 | 113.000 | Se pasa → muevo la derecha | — |
| 18.000 | 79.000 | 97.000 | Cabe y es la mejor → la guardo y muevo la izquierda para intentar acercarme más | 97.000 |
| 26.000 | 79.000 | 105.000 | Se pasa → muevo la derecha | 97.000 |
| 26.000 | 45.000 | 71.000 | Cabe pero no mejora → muevo la izquierda | 97.000 |
| 35.000 | 45.000 | 80.000 | Cabe pero no mejora → muevo la izquierda | 97.000 |
| 42.000 | 45.000 | 87.000 | Cabe pero no mejora → muevo la izquierda | 97.000 |
| — | — | — | Los punteros se cruzan → termino | 97.000 |

Resultado: Filtros de papel x100 + Origen Huila 1 kg = 97.000 ✔. Con 140.000: Origen Sierra 500 g + Prensa francesa = 140.000 exacto. Con 40.000: `null`, porque el par más barato ya suma 44.000.

**Complejidad:** la ventana deslizante es O(n) porque cada día entra una vez y sale una vez; la fuerza bruta es O(n × k). `parMasCercano` es O(n log n) por el ordenamiento: los dos punteros solo son O(n). El catálogo original no cambia, porque se ordena una copia.

---

### MiniReto 12 · Analítica Café Origen v1.0: lanzamiento

- `src/reporte.js` usa las versiones optimizadas y agrega las secciones nuevas: clientes recurrentes, producto estrella por ciudad, combo de regalo, cliente para el cupón de regreso y mejor semana.
- Se puede ejecutar con los datos reales (`node src/reporte.js`) o con n ventas generadas (`node src/reporte.js 100000`). Con 100.000 ventas muestra todas las secciones en unos 100 ms.
- Ninguna función del reporte final es O(n²).
- Comparación v0.1 vs. v1.0: con 10.000 ventas, 328,176 ms contra 5,805 ms (≈ 57 veces más rápido); con 100.000 ventas, 40,339 s contra 58,619 ms (≈ 688 veces más rápido). El detalle está en `RENDIMIENTO.md`.
- El `README.md` explica qué es el proyecto, cómo ejecutarlo y qué preguntas responde.

**Resumen de la semana**

| MiniReto | Qué construí | Estrategia |
|---|---|---|
| 1 | `datos.js`, `explorar.js`, diccionario de datos y casos borde | Arreglo de objetos y exploración con `console.table` |
| 2 | Indicadores con ciclos | Acumulador, contador y máximo con `for...of`; manejo del arreglo vacío |
| 3 | Versiones con métodos, agrupaciones y top 3 | `map`, `filter`, `reduce`, `Object.entries` y `sort` sobre una copia |
| 4 | Reporte v0.1 y corrección de 2 errores | Integración con `require`; depuración síntoma → hipótesis → prueba → causa → corrección |
| 5 | Generador y contador de operaciones | Medir cómo crece el trabajo; notación Big O |
| 6 | Diagnóstico de `clientesRecurrentes` | Ciclos anidados O(n²) y tiempos con `console.time` |
| 7 | `totalCiudad` en cadena y en una pasada | Complejidad espacial y eliminación de constantes |
| 8 | `RENDIMIENTO.md` | Proyección, riesgos y plan de optimización |
| 9 | Clientes recurrentes con Set y Map | Tabla de vistos: de O(n²) a O(n) |
| 10 | Combos de regalo y frecuencias | Map de complementos y conteo de frecuencias |
| 11 | Mejor semana y par más cercano | Ventana deslizante y dos punteros |
| 12 | Reporte v1.0, README y comparación | Integración y documentación |

**Cierre:** un algoritmo que funciona con 12 datos no necesariamente aguanta 100.000. Medir me mostró que el problema era una sola función cuadrática, y cambiar la estrategia (un Set en vez de comparar todos contra todos) hizo el reporte 688 veces más rápido con 100.000 ventas.