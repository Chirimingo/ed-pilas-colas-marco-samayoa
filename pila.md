
arreglo_pila = []  // El arreglo donde se guardan los datos
limite = 5         // El tamaño máximo del arreglo
tope = 0           // Indica cuántos datos hay y la próxima posición libre

Funcion push(nuevo_dato):
    Si tope == limite Entonces:
        Imprimir "Error: El arreglo ya está lleno (Overflow)"
    Sino:
        arreglo_pila[tope] = nuevo_dato
        tope = tope + 1
FinFuncion

Funcion pop():
    Si tope == 0 Entonces:
        Imprimir "Error: No hay datos para sacar"
    Sino:
        tope = tope - 1
        dato_a_sacar = arreglo_pila[tope]
        Retornar dato_a_sacar
FinFuncion

Funcion peek():
    Si tope == 0 Entonces:
        Imprimir "Error: No hay datos para ver"
    Sino:
        indice_ultimo = tope - 1
        Retornar arreglo_pila[indice_ultimo]
FinFuncion

Funcion estaVacia():
    Si tope == 0 Entonces:
        Retornar Verdadero
    Sino:
        Retornar Falso
FinFuncion