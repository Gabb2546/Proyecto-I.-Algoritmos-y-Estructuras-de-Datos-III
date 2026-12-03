# Proyecto-I.-Algoritmos-y-Estructuras-de-Datos-III
Repo para el proyecto 1 

Tareas:
*Convertir Expresion Infija a PostFija
*Validar si esta bien escrita
*Almacenar dicha/s expresion/es ya convertida/s para su posterior resolucion
*Crear una interfaz gráfica para el usuario
Nota: Distribuir en clases, objetos, funciones y procedimientos(públicos o privados), para la mejor
organización del código(por ejemplo, las funciones y metodos dados en clase iran todos en una clase hija
de la clase principal)

Puntos a realizar.
1.Las expresiones infijas serán introducidas junto a una prioridad.
2.Al ser añadidas a la cola de prioridad, tambien se debe añadir una variable que indique su estado
(transformada, resuelta o esta en espera).
3.El usuario debe tener la posibilidad de procesar "x" cantidad de expresiones o todas las que esten
almacenadas(siempre y cuando sean validas)
4.Debe existir un apartado de historial donde se visualicen los siguientes datos de todas las operaciones
almacenadas: Identificador. Manera infija. Nivel de prioridad. Forma postfija. Resultado(en caso de tenerlo).
Estado.
5.Este también debe disponer de unas opciones que muestren solamente las expresiones de una prioridad determinada, 
aquellas que se han resuelto, y las que esperan a ser procesadas.
6.A cada Expresion se le debe asignar un codigo propio y mostrarlo en pantalla para que el usuario pueda realizar 
una busqueda especifica

Consideraciones:
1- Para este proyecto, las expresiones estarán compuestas de operandos enteros de uno o más dígitos, y los siguientes operadores: suma (+), resta (-), multiplicación (*) y división (/), además de los paréntesis. El resultado de las operaciones debe ser real.
2- Se programará en Java, utilizando para ello el IDE de Netbeans.
3- Debe ser una aplicación con interfaz gráfica.
4- No se pueden utilizar las librerías:
java.util.ArrayDeque;
java.util.Deque;
java.util.Stack;
java.util.LinkedList;
java.util.Queue;
java.util.PriorityQueue;
Ni ninguna otra librería que permita usar pilas, colas (ya sea lineal, circular o de prioridad) y bicolas. Es decir, todas las implementaciones deben ser creadas por su equipo.
5- El resultado de una operación debe salir de su forma postfija, o sea, las expresiones infijas no se resuelven, sirven únicamente para transformarse.
