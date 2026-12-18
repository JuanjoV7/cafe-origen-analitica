# Café Origen · Motor de analítica

Motor de analítica de ventas para Café Origen, una tostadora de café de especialidad de Medellín. Lee el historial de ventas y genera un reporte por consola con los indicadores del negocio. Está hecho en JavaScript con Node.js.

## Cómo ejecutarlo

Necesitas tener instalado Node.js (versión LTS). No hay que instalar dependencias.

```bash
git clone https://github.com/JuanjoV7/cafe-origen-analitica.git
cd cafe-origen-analitica
```

| Comando | Qué hace |
|---|---|
| `node src/reporte.js` | Reporte completo con las 12 ventas reales |
| `node src/reporte.js 100000` | El mismo reporte con 100.000 ventas generadas (puedes cambiar el número) |
| `node src/explorar.js` | Muestra la cantidad de registros, el primero, el último y la tabla completa |
| `node src/verificar.js` | Prueba todas las funciones del motor |
| `node src/medir.js` | Mide operaciones y tiempos de las funciones (tarda alrededor de un minuto) |

## Preguntas que responde

- ¿Cuánto se vendió en total y cuántas unidades?
- ¿Cuál fue la venta más grande y cuál es el ticket promedio?
- ¿Cuánto se vendió en cada ciudad?
- ¿Cuántas unidades se vendieron de cada producto y cuáles son los 3 que más dinero generaron?
- ¿Qué clientes compraron más de una vez?
- ¿Cuál es el producto estrella de cada ciudad?
- ¿Qué dos productos suman exactamente una tarjeta regalo de $87.000?
- ¿Cuál es el primer cliente que compró una sola vez (para el cupón de regreso)?
- ¿Cuál fue la mejor semana de ventas de septiembre?
- ¿Cómo fue un día con ventas y un día sin ventas?