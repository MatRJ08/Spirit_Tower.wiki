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

En el servidor se usan listas enlazadas para almacenar las instancias de los objetos del juego y en los algoritmos de pathfinding y backtracking.

### Estructura 
**Atributos:** 

**Métodos:** 

