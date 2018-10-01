# Lista enlazada genérica
Una lista simplemente enlazada consiste en un conjunto de objetos nodo genérico tipo T, con inicio y final, tal que cada nodo tiene una referencia entre sus atributos del nodo que le sigue. El inicio de la lista no tiene ningún nodo apuntando hacia él y el final de la lista apunta a null. Su calidad de genérica le permite crear listas enlazadas de cualquier tipo T de objetos, sin tener que crear una lista enlazada propia para ellos; el tipo se especifica en cada constructor; así como para los nodos.

# Matriz de puntos
Consiste en una lista enlazada genérica de tipo lista enlazada, la cual corresponde a las columnas, en cada uno de sus nodos contiene otra lista enlazada genérica de tipo punto que contiene los puntos (filas).

# Cola
Es una modificación de la lista simplemente enlazada en la cual se van agrupando elementos de manera tal que solo se puedan retirar de uno a uno, empezando por el primer elemento que entró. Esta estructura tiene tres métodos característicos:
* Enqueue: Añade un elemento al final de la lista.
* Dequeue: Quita el primer elemento de la lista
* Peek: Retorna el primer elemento sin quitarlo.