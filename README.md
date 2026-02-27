# DFS (Depth-First-Search)
Proyecto de estructura de datos

En este proyecto elaboramos un código en **Python** donde implementamos el método de **DFS (Depth-First-Search)** de manera **iterativa**, sin usar recursión.  
La idea principal fue observar cómo funciona este algoritmo y realizar las pruebas necesarias para comprobar su correcto funcionamiento.

Para lograrlo, se creó una clase llamada **Stack**, en la cual se implementaron las operaciones básicas:
- `push(x)`
- `pop()`
- `top()` o `peek()`
- `is_empty()`
- `size()`

Además, se diseñó una estructura de datos **Graph** que nos permitió representar grafos y aplicar sobre ellos las siguientes funciones:

- `dfs_iterative(start)` → Regresa el orden de visita de los nodos.  
- `connected_components()` → Encuentra las componentes conexas en un grafo no dirigido.  
- `has_cycle_undirected()` → Detecta si existe un ciclo en un grafo no dirigido.

---

## Pruebas realizadas
1. **DFS iterativo en un grafo sin ciclo**  
   Se ejecutó `dfs_iterative(start)` y se imprimió el orden de visita.

2. **Detección de ciclo**  
   Se probó `has_cycle_undirected()` en un grafo con ciclo y se mostró el resultado.

3. **Componentes conexas**  
   Se ejecutó `connected_components()` en un grafo con dos o más componentes y se imprimió la lista de componentes.

---

## Ejemplo de uso
```python
from graph import Graph
from dfs import dfs_iterative, connected_components, has_cycle_undirected

# Crear grafo
g = Graph()
g.add_edge(1, 2)
g.add_edge(2, 3)

# DFS iterativo
print(dfs_iterative(1))  
# Salida esperada: [1, 2, 3]

# Componentes conexas
print(connected_components(g))  
# Salida esperada: [[1, 2, 3]]

# Detección de ciclo
print(has_cycle_undirected(g))  
# Salida esperada: False
