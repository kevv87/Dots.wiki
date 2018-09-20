# Lista simplemente enlazada
Una lista simplemente enlazada consiste en un conjunto de objetos nodo, con inicio y final, tal que cada nodo tiene una referencia entre sus atributos del nodo que le sigue. El inicio de la lista no tiene ningún nodo apuntando hacia él y el final de la lista apunta a null.

# Lista doblemente enlazada
Consiste en un conjunto de objetos nodo tal que cada nodo tiene una referencia al nodo anterior y posterior. Como la lista simplemente enlazada, el inicio no tiene ningún nodo apuntando a él y el final apunta a null.

# Cola
Es una modificación de la lista simplemente enlazada en la cual se van agrupando elementos de manera tal que solo se puedan retirar de uno a uno, empezando por el primer elemento que entró. Esta estructura tiene tres métodos característicos:
* Enqueue: Añade un elemento al final de la lista.
* Dequeue: Quita el primer elemento de la lista
* Peek: Retorna el primer elemento sin quitarlo.