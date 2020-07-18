# Backtracking

Este algoritmo se utiliza para encontrar el camino de vuelta a la ruta de los enemigos, mediante el método `Backtracking_Search` en donde se pasa como parámetro una matriz que corresponde al mapa del juego, las coordenadas actuales, utilizando el método `Backtracking_solver` al cual se le pasa como parámetros el mapa del juego, las coordenadas actuales y una lista vacía que corresponde a la solución.

En `Backtracking_Solver`, primero se verifica si las coordenadas actuales son el objetivo, de ser así, se agregan las coordenadas a la lista que contiene la solución y se retorna true; de lo contrario, se verifica si las coordenadas actuales son validas mediante el método `is_safe_Bt`, si estas no son validas se retorna false, si son validas, se agregan las coordenadas actuales como parte de la solución, y a continuación se verifica mediante el mismo método `Backtracking_Solver` si las posiciones adyacentes son válidas. 

En el método `is_safe_Bt`, pasando el mapa como una matriz y las coordenadas actuales en los parámetros, se verifica si las coordenadas actuales corresponden a una celda válida para movimiento en el mapa, si es válido se retorna true, de lo contrario se retorna false.  

# A*
A este algoritmo se le ingresa el punto inicial y el punto de destino, lo primero que hace es validar que estos puntos se encuentren dentro de la matriz con el método `isValid`, el método `calculateHValue` se encarga de calcular la distancia heurística,el método `isUnBlocked` es el que se encarga de verificar si una celda tiene un obstáculo o está libre para el paso, el método `isDestination` es el encargado de verificar si se ha llegado al destino, el método `tracePath` se encarga de ir guardando la ruta, por último se encuentra el método `aStarSearch` que utiliza todos os mencionados anteriormente para encontrar la ruta más corta del punto inicial al punto de destino.

# Evolucionador

Este algoritmo se utiliza para obtener crear enemigos con diferentes estadisticas a partir de los enemigos actuales. Luego de crear la población inicial se utiliza el método `Obtener_Resistencia`, pasando a estos como parámetro, a continuación se crea un arreglo conteniendo el "fitness" de cada enemigo, el cual se pasa como parámetro junto con la población inicial a `Seleccion`. 

En `Seleccion` se obtienen los dos mejores individuos de la población, comparando el "fitness" de cada uno, posteriormente se llama a la función `Cruce`, pasando como parámetros a los mejores individuos de la población. 

En el método `Cruce`, se determina al hijo que va a presentar una mutación, a continuación se determinan las estadísticas de cada hijo a partir de los individuos que actúan como padres, mientras que al individuo que presenta una mutación se le asignan valores predeterminados.