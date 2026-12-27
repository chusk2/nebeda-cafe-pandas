# Nébeda Café: 20 encargos de pandas

Ejercicios de pandas, de nivel intermedio a avanzado, planteados como los encargos reales de una empresa. No se trata solo de escribir código que funcione: cada resultado tiene que servir para tomar una decisión.

## La historia

**Nébeda Café** es una cadena ficticia con doce cafeterías en Andalucía. Factura más que nunca, pero la dirección tiene la sensación de que cada vez gana menos por euro vendido. El 15 de julio de 2026, el consejo decide si cierra alguna tienda.

Tú eres su analista. Estas son las personas que te escriben:

| Quién | Cargo | Qué le preocupa |
|---|---|---|
| Carmen Vidal | Dirección general | Qué decirle al consejo |
| Andrés Molina | Finanzas | El margen y que los números cuadren |
| Lola Benítez | Operaciones | Turnos, objetivos y tiendas |
| Iker Sanz | Marketing | Fidelización, combos y campañas |

## Contenido

```text
.
├── nebeda_ejercicios.ipynb    # Enunciados y autocomprobaciones: empieza aquí
├── nebeda_soluciones.ipynb    # Soluciones comentadas (¡contiene spoilers!)
└── datos/
    ├── *.csv                  # Las siete tablas originales
    └── checkpoint/            # Datos ya limpios, para empezar en el ejercicio 7
```

## Los ejercicios

| Bloque | Ejercicios | Qué se practica |
|---|---|---|
| 1. Poner orden en los datos | 1-6 | Auditoría, fechas y textos mezclados, imputación por grupos, duplicados, `str.extract`, `merge` con `validate`, `merge_asof` |
| 2. ¿Qué está pasando? | 7-11 | Agregación con nombre, `melt`, `pivot_table`, `cut`, rankings, análisis ABC, crecimiento comparable |
| 3. Investigación | 12-16 | Detección de atípicos con MAD, efecto mix y tasa, diferencias en diferencias, *gaps and islands*, cesta de la compra |
| 4. Clientes, rendimiento y decisión | 17-20 | RFM, cohortes, vectorización y memoria, función de informe reutilizable |

Cada ejercicio incluye:

- El encargo del stakeholder y los requisitos concretos.
- Una celda de autocomprobación con `assert`.
- Una pregunta de interpretación para responder con tus palabras.

## Puesta en marcha

Requisitos: Python 3.9 o posterior, pandas 2.0 o posterior, NumPy, Matplotlib y Jupyter.

```bash
git clone https://github.com/chusk2/nebeda-cafe-pandas.git
cd nebeda-cafe-pandas

python -m venv .venv
source .venv/bin/activate      # En Windows: .venv\Scripts\activate

pip install "pandas>=2.0" numpy matplotlib jupyterlab
jupyter lab nebeda_ejercicios.ipynb
```

Haz los ejercicios en orden, porque cada uno usa los resultados de los anteriores. Si te atascas en la limpieza, después del ejercicio 6 hay una celda para cargar los datos ya limpios: cambia `USAR_CHECKPOINT` a `True`.

## Los datos

Ventas del 1 de enero de 2025 al 30 de junio de 2026. Representan una muestra de uno de cada quince clientes, con todas sus compras. Los importes no incluyen IVA.

| Archivo | Filas | Contenido |
|---|---:|---|
| `tickets.csv` | 62.005 | Fecha, tienda, empleado, cliente, canal y método de pago |
| `lineas.csv` | 124.004 | Productos de cada ticket: cantidad, precio y descuento |
| `clientes.csv` | 4.190 | Clientes registrados |
| `costes.csv` | 66 | Coste unitario de cada producto y fecha desde la que se aplica |
| `productos.csv` | 32 | Carta |
| `tiendas.csv` | 12 | Ciudad, formato, superficie, alquiler y apertura |
| `objetivos.csv` | 12 | Objetivo mensual de ingresos, con un mes por columna |

Las tablas contienen errores a propósito: encontrarlos y corregirlos es parte del trabajo.

> Los datos son sintéticos. La empresa, las personas y los correos electrónicos son inventados.
