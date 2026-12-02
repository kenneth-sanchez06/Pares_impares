# Separación de Números Pares e Impares en Python

Cuaderno de Jupyter (`Python 3`) que genera una secuencia de `10,000` números enteros aleatorios entre `1` y `10`, los clasifica según su paridad mediante el operador módulo (`% 2`) y muestra por consola las listas resultantes de números pares e impares.

## Tecnologías
- Python 3 (Jupyter Notebook)
- Librería estándar de Python (`random`)

## Estructura del proyecto
```text
├── pares_impares.ipynb
└── README.md
```
## Funcionamiento
- Generación y clasificación:Crea dos listas vacías (lista_pares y lista_impares), itera 10,000 veces generando enteros con random.randint(1, 10) y agrega cada número a lista_pares si c % 2 == 0 o a lista_impares en caso contrario.
- Salida: Imprime ambas listas completas precedidas por los encabezados "ESTA ES LA LISTA DE PARES" y "ESTA ES LA LISTA DE IMPARES".

## Ejecución
- Clona o descarga Porcentaje de repeticion.ipynb en un directorio.
- Abre el cuaderno en Jupyter Notebook, JupyterLab o Visual Studio Code con un kernel de Python 3.
- Ejecuta las celdas de código en orden para generar una secuencia y ver ambas listas.

## Autor
Angel Kenneth Sánchez Sandoval
