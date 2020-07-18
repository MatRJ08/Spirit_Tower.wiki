# Listas Enlazadas

## Cliente (C#) 

En el cliente se utilizan listas enlazadas como una cola; en esta se almacenan en un nodo las instrucciones recibidas por el cliente desde el servidor, posteriormente se retiran los datos en cada frame del juego, donde son enviados a una función para procesarlos

### Estructura 

**Atributos:**  
1. `head`: Nodo de tipo T, en donde se almacenan los datos 

**Métodos:**  
1. `Queue(T data)`: Agrega un nodo al final de la cola que contienen datos de tipo T
2. `Pop()`: Obtiene el dato del nodo al inicio de la cola y lo remueve de la misma
3. `Peek()`: Retorna el nodo al inicio de la cola si este existe, de lo contrario retorna nulo


## Servidor (C++) 

En el servidor se usan listas enlazadas para almacenar las rutas encontradas en los algoritmos de pathfinding y backtracking.

### Estructura 
**Atributos:** 
1. `*front`: Primer nodo de la lista
2. `_size`: Tamaño de la lista

**Métodos:** 
1. `push_back(string dato)`: Agrega un nodo con el dato ingresado al final de la lista
2. `push_front(string dato)`: Agrega un nodo con el dato ingresado al frente de la lista
3. `pop_back()`: Elimina un nodo al final de la lista
4. `pop_front()`: Elimina un nodo al inicio de la lista
5. `get(string dato)`: Retorna el nodo con el dato ingresado
6. `get_index(int index)`: Retorna el dato del nodo en el índice indicado
7. `insert(int index, string dato)`: Inserta un nodo en el índice indicado
8. `remove(string dato)`: Remueve un nodo que contenga el dato indicado
9. `remove_at(int index)`: Remueve un nodo en el índice indicado
9. `size()`: Retorna el tamaño de la lista
9. `print_lista()`: Imprime cada dato de la lista
9. `empty()`: Verifica si la lista esta vacía
9. `contains(string elem)`: Verifica si la lista contiene un nodo con el dato indicado
