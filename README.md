# programa-python
Este ejercicio corresponde a la fase 5-Problema 2

#Nombre del estudiante: Angie Viviana Mendoza Alarcón
#Grupo: 213022_420
#Programa: Ingeniería en Inteligencia Artificial y Ciencia de Datos

# Función para calcular el precio final
def calcular_precio_final(categoria, precio_base, categoria_objetivo, umbral):
    if categoria == categoria_objetivo and precio_base > umbral:
        return precio_base * 0.85  # Aplica 15% de descuento
    else:
        return precio_base

# Matriz de productos [Nombre, Categoría, Precio base]
menu = [
    ["Hamburguesa Clásica", "Comida Rápida", 18000],
    ["Pizza Personal", "Comida Rápida", 22000],
    ["Ensalada César", "Saludable", 15000],
    ["Jugo Natural", "Bebidas", 8000],
    ["Lasaña", "Comida Italiana", 28000],
    ["Gaseosa", "Bebidas", 5000]
]

# Parámetros de la promoción
categoria_objetivo = "Comida Rápida"
umbral = 20000

# Mostrar resultados
print("PROMOCIÓN DEL MENÚ")
print("-" * 50)

for producto in menu:
    nombre = producto[0]
    categoria = producto[1]
    precio_base = producto[2]

    precio_final = calcular_precio_final(
        categoria,
        precio_base,
        categoria_objetivo,
        umbral
    )

    print(f"Producto: {nombre}")
    print(f"Precio base: ${precio_base:,.0f}")
    print(f"Precio final: ${precio_final:,.0f}")
    print("-" * 50)
