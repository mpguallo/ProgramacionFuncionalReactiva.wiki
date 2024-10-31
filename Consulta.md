#   "**Universidad Técnica Particular de Loja**"
## **Programación Funcional y Reactiva**  
🔴 **Nombre**: Maria Paula Guallo Zhapa  
🔴 **Curso**: Tercer Ciclo  
🔴 **Fecha**: 29/10/2024

                                                    Funciones Sin Nombre en Scala
**1. Introducción**

En la programación funcional, un enfoque que busca escribir código sin efectos secundarios y donde las funciones son valores de primera clase, las funciones sin nombre, también conocidas como funciones anónimas o lambdas, juegan un papel fundamental. En Scala, un lenguaje de programación que combina paradigmas funcionales y orientados a objetos, estas funciones permiten escribir código conciso y expresivo. Las funciones sin nombre se utilizan ampliamente en operaciones con colecciones y en escenarios donde las funciones se usan como argumentos, haciendo que el código sea más fácil de leer y mantener.

**2. ¿Qué son las Funciones Sin Nombre?**

Una función sin nombre es una función que se define sin un identificador explícito. A diferencia de una función tradicional que se declara en un método o clase y se le asigna un nombre, una función anónima se define en línea y puede ser pasada como valor a otras funciones. Estas funciones son comunes en lenguajes de programación funcional y en Scala, su implementación sigue un enfoque compacto y expresivo.

**3. Sintaxis de una Función Sin Nombre en Scala**
-La estructura básica de una función anónima en Scala es la siguiente:
 
                                                     |  (valores) => expresión |

• valores: Los parámetros que la función recibe. Estos deben estar tipados explícitamente si no se pueden inferir automáticamente.

• =>: Operador lambda que separa los parámetros de la expresión.

• expresión: La lógica que ejecuta la función, similar a un cuerpo de función tradicional, pero en una sola línea o bloque de código.

**-Ejemplo Básico**

  Definamos una función anónima que multiplica un número entero por 2:

       val multiplicarPorDos = (x: Int) => x * 2

       println(multiplicarPorDos(4)) // Imprime: 8

  En este ejemplo, (x: Int) => x * 2 es una función anónima que recibe un parámetro x y devuelve el resultado de x * 2.

**4. Sintaxis de Funciones Anónimas**

La sintaxis de las funciones anónimas puede variar dependiendo del contexto y de la cantidad de parámetros. Aquí hay algunas variaciones comunes:

-Función Anónima sin Parámetros

    val saludo = () => "Hola, Mundo!"
  
    println(saludo())  // Salida: Hola, Mundo!

-Función Anónima con un Solo Parámetro

    val cuadrado = (x: Int) => x * x

    println(cuadrado(5))  // Salida: 25

-Función Anónima con Múltiples Parámetros

    val multiplicar = (x: Int, y: Int) => x * y
 
    println(multiplicar(3, 4))  // Salida: 12

-Función Anónima con Tipos Inferidos

Scala puede inferir los tipos de los parámetros en muchos casos, lo que permite una sintaxis más concisa:

    val suma = (a: Int, b: Int) => a + b

    val sumaInferida = (a, b) => a + b  // Tipos inferidos

    println(sumaInferida(3, 4))  // Salida: 7

**5. Implementación en Scala**

Las funciones anónimas son especialmente útiles cuando se utilizan con funciones de orden superior, como map, filter y reduce.

* Uso de map

La función map aplica una función a cada elemento de la colección, transformándola en una nueva colección.

    val numeros = List(1, 2, 3, 4, 5)
    val cuadrados = numeros.map(x => x * x)
    println(cuadrados) // Imprime: List(1, 4, 9, 16, 25)

* Uso de filter

La función filter permite seleccionar elementos de una colección que cumplen una condición específica.

    val numeros = List(1, 2, 3, 4, 5)
    val pares = numeros.filter(x => x % 2 == 0)
    println(pares)  // Salida: List(2, 4)

* Uso de reduce

El método reduce es una función poderosa para realizar operaciones de reducción en colecciones. Su propósito es condensar una colección en un solo valor, aplicando una función binaria de manera acumulativa entre los elementos de la colección.

     val numeros = List(1, 2, 3, 4, 5)
     val sumaTotal = numeros.reduce((a, b) => a + b)
     println(sumaTotal)  // Salida: 15

**6. Comparación entre Funciones con Nombre y Funciones Sin Nombre en Scala**

![](https://github.com/mpguallo/ProgramacionFuncionalReactiva/blob/fac93c098762f88a7ac468dccde1903b1de3b07c/Captura%20de%20pantalla%202024-10-30%20134231.png)

**7. Conversión de función con nombre a función sin nombre**

* Función con nombre

      def f(n: Int) = (1 to n).product

* Función sin nombre

      (n: Int) => (1 to n).product

**8. Ejercicios Prácticos**

* Ejercicio 1: Filtrar Números Impares

- Escribe una función anónima que filtre los números impares de una lista.

       val numeros = List(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)

       val impares = numeros.filter(x => x % 2 != 0)

       println(impares)  // Salida: List(1, 3, 5, 7, 9)

**Ejercicio 2: Calcular Factoriales**

- Escribe una función anónima que calcule el factorial de un número dado.

       val factorial = (n: Int) => (1 to n).product

       println(factorial(5))  // Salida: 120

**Ejercicio 3: Convertir a Mayúsculas**

- Escribe una función anónima que convierta una lista de cadenas a mayúsculas.

      val palabras = List("scala", "es", "genial")

      val mayusculas = palabras.map(_.toUpperCase)

      println(mayusculas)  // Salida: List("SCALA", "ES", "GENIAL"

**9. Conclusión**

Las funciones en Scala, ya sean con nombre o sin nombre, son esenciales para la flexibilidad y expresividad del lenguaje. Las Funciones con Nombre son reutilizables y legibles, ideales para operaciones complejas y múltiples contextos, facilitando así el mantenimiento del código. Por otro lado, las Funciones Sin Nombre (lambdas) permiten implementaciones rápidas y concisas, siendo especialmente útiles en operaciones sobre colecciones y funciones de orden superior como map, filter y reduce. Ambas tipos de funciones complementan las necesidades del programador y su elección dependerá del contexto y los requisitos específicos, contribuyendo a un código más eficiente y modular.

**10. Citas Bibliográficas**

* Funciones anónimas. (s. f.). https://campusempresa.com/mod/scala/02-05-anonymous-functions

* Alberca, A. S. (2020, 22 septiembre). Ejercicios de Funciones | Aprende con Alf. Aprende Con Alf. https://aprendeconalf.es/docencia/python/ejercicios/funciones/

* Basics. (s. f.). Scala Documentation. https://docs.scala-lang.org/es/tour/basics.html











   












