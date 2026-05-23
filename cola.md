arreglo_cola = []  // El arreglo donde se guardan los datos
limite = 5         // El tamaño máximo del arreglo
frente = 0         // Índice que apunta a la posición de memoria del dato a extraer
final = 0          // Índice que apunta a la posición de memoria para el nuevo dato
cantidad = 0       // Contador absoluto de elementos activos en el arreglo

Funcion enqueue(nuevo_dato):
    Si cantidad == limite Entonces:
        Imprimir "Error: El arreglo ya está lleno (Overflow)"
    Sino:
        arreglo_cola[final] = nuevo_dato
        final = final + 1
        cantidad = cantidad + 1
FinFuncion

Funcion dequeue():
    Si cantidad == 0 Entonces:
        Imprimir "Error: No hay datos para sacar (Underflow)"
        Retornar Nulo
    Sino:
        dato_a_sacar = arreglo_cola[frente]
        frente = frente + 1
        cantidad = cantidad - 1
        Retornar dato_a_sacar
FinFuncion

Funcion peek():
    Si cantidad == 0 Entonces:
        Imprimir "Error: No hay datos para ver"
        Retornar Nulo
    Sino:
        Retornar arreglo_cola[frente]
FinFuncion

Funcion estaVacia():
    Si cantidad == 0 Entonces:
        Retornar Verdadero
    Sino:
        Retornar Falso
FinFuncion