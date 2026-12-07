# David-Andres-Rojas-Ardila
sustentacion final-fase 5 programacion 

# Matriz de inventario: [Código, Nombre del artículo, Stock actual, Stock mínimo requerido]
inventario = [
    ["A01", "Teclado mecánico", 4, 10],
    ["A02", "Mouse inalámbrico", 15, 10],
    ["A03", "Cable HDMI", 2, 8],
    ["A04", "Monitor 24 pulgadas", 6, 6],
    ["A05", "Memoria USB 64GB", 3, 12],
]


def calcular_cantidad_a_pedir(stock_actual: int, stock_minimo: int) -> int:
    """Calcula cuántas unidades hay que pedir según el stock actual y el mínimo."""
    if stock_actual < stock_minimo:
        return stock_minimo - stock_actual
    return 0


def mostrar_reporte_reabastecimiento(matriz_inventario: list) -> None:
    """Recorre el inventario y muestra cuánto pedir por cada artículo."""
    print("=== REPORTE DE REABASTECIMIENTO ===")
    for item in matriz_inventario:
        nombre = item[1]
        stock_actual = item[2]
        stock_minimo = item[3]

        cantidad_pedir = calcular_cantidad_a_pedir(stock_actual, stock_minimo)
        print(f"Artículo: {nombre} | Cantidad a pedir: {cantidad_pedir}")


if __name__ == "__main__":
    mostrar_reporte_reabastecimiento(inventario)
    
