***

# "Universidad Técnica Particular de Loja"
## Programación Funcional y Reactiva
## Trabajo de consulta-Higher Order Functions

***
🔴 Nombre: Maria Paula Guallo Zhapa

🔴 Curso: Tercer Ciclo

🔴 Fecha: 24/11/2024

##  1. Introducción

<details>
  <summary> Haga clic para más información</summary>
  <p>
La integración numérica es una herramienta fundamental para aproximar el valor de integrales definidas cuando no es posible calcularlas analíticamente. En este trabajo, se implementa el método de Simpson 1/3, un enfoque eficiente y preciso basado en interpolación cuadrática, utilizando conceptos de programación funcional y reactiva.

El propósito de esta consulta es explorar cómo las funciones de orden superior pueden facilitar la implementación de algoritmos matemáticos, permitiendo reutilizar código y abstraer detalles técnicos. El método se implementará en una función llamada `integración`, que recibirá una función matemática y calculará su integral en un intervalo definido.

En esta wiki se presenta una explicación detallada del método, la implementación en código, los resultados obtenidos y el análisis de errores. </p>
</details>

##  2. Objetivos

<details>
  <summary> Haga clic para más información</summary>
  <p>
-Aplicar los conocimientos sobre funciones de orden superior.

-Enviar una función como parámetro..</p>
</details>

## 3. Descripción

![image](https://github.com/user-attachments/assets/b03c220d-a516-4838-98ec-a9961fb78938)

##  3. Implementación

<details>
  <summary> Haga clic para más información</summary>
  <p>

def integracion(funcion: Double => Double, a: Double, b: Double): Double = {

  val puntoMedio: Double = (a + b) / 2

  val f1: Double = funcion(a) // Evaluación en el límite inferior

  val f2: Double = funcion(b) // Evaluación en el límite superior

  val fMedio: Double = funcion(puntoMedio) // Evaluación en el punto medio

  ((b - a) * (f1 + 4 * fMedio + f2)) / 6
}

### 3.1 El tipo de dato que devolverá la función integración

La función integracion devuelve un número de tipo Double, que es el resultado de la integral aproximada utilizando el método de Simpson 1/3.

Descripción del resultado: El valor devuelto es una aproximación del área bajo la curva de la función en el intervalo [a,b], calculado utilizando la fórmula de Simpson 1/3.

                             def integracion(funcion: Double => Double, a: Double, b: Double): Double = {

### 3.2 ¿Cuáles son los parámetros que recibe la función? 

La función integracion recibe  parámetros:


* a: Double

Descripción: Este es un número de tipo Double que representa el límite inferior del intervalo de integracion.

* b: Double

Descripción: Este es un número de tipo Double que representa el límite superior del intervalo de integracion.

</p>
</details>

##  4. Aproximación de valores en integrales

<details>
  <summary> Haga clic para más información</summary>
  <p>
             // Caso 1: Integral de -x^2 + 8x - 12 en el intervalo [3, 5]
             val resultado1: Double = integracion(x => -Math.pow(x, 2) + 8 * x - 12, 3, 5)
             val error1: Double = calcularError(7.33, resultado1)
             println(s"Resultado 1: $resultado1, Error 1: $error1")

             // Caso 2: Integral de 3x^2 en el intervalo [0, 2]
             val resultado2: Double = integracion(x => 3 * Math.pow(x, 2), 0, 2)
             val error2: Double = calcularError(8.0, resultado2)
             println(s"Resultado 2: $resultado2, Error 2: $error2")

             // Caso 3: Integral de x + 2x^2 - x^3 + 5x^4 en el intervalo [-1, 1]
             val resultado3: Double = integracion(x => x + 2 * Math.pow(x, 2) - Math.pow(x, 3) + 5 * Math.pow(x, 4), -1, 1)
             val error3: Double = calcularError(3.333, resultado3)
             println(s"Resultado 3: $resultado3, Error 3: $error3")

             // Caso 4: Integral de (2x+1)/(x^2+x) en el intervalo [1, 2]
             val resultado4: Double = integracion(x => (2 * x + 1) / (Math.pow(x, 2) + x), 1, 2)
             val error4: Double = calcularError(1.09861, resultado4)
             println(s"Resultado 4: $resultado4, Error 4: $error4")

             // Caso 5: Integral de e^x en el intervalo [0, 1]
             val resultado5: Double = integracion(x => Math.exp(x), 0, 1)
             val error5: Double = calcularError(1.71828, resultado5)
             println(s"Resultado 5: $resultado5, Error 5: $error5")

             // Caso 6: Integral de 1/sqrt(x-1) en el intervalo [2, 3]
             val resultado6: Double = integracion(x => 1 / Math.sqrt(x - 1), 2, 3)
             val error6: Double = calcularError(0.828427, resultado6)
             println(s"Resultado 6: $resultado6, Error 6: $error6")

             // Caso 7: Integral de 1/(1+x^2) en el intervalo [0, 1]
             val resultado7: Double = integracion(x => 1 / (1 + Math.pow(x, 2)), 0, 1)
             val error7: Double = calcularError(0.785398, resultado7)
             println(s"Resultado 7: $resultado7, Error 7: $error7")

</p>
</details>


##  5. Calcula el error que se presenta en cada aproximación

<details>
  <summary> Haga clic para más información</summary>
  <p>
El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido.

              // Cálculo del error absoluto
              def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
                (valorEsperado - valorObtenido).abs
              }

* Parámetros de la Función:

-valorEsperado: Double: Este es el valor que consideramos como "correcto" o "preciso". Por ejemplo, en un cálculo de integral, este podría ser el valor de la integral calculado de manera analítica o el valor que tenemos como referencia.

-valorObtenido: Double: Este es el valor calculado por tu método, en este caso, el resultado obtenido por la función de integración o cualquier otro proceso que estés evaluando.

* Cálculo del Error Absoluto:

-La diferencia entre el valor esperado y el valor obtenido se calcula con la expresión (valorEsperado - valorObtenido). Esta diferencia puede ser positiva o negativa, dependiendo de cuál de los dos valores es mayor.

-Para obtener el valor absoluto de la diferencia, se usa el método .abs. Esto garantiza que el resultado siempre sea un número positivo o cero, independientemente de cuál de los dos valores sea mayor.

* Retorno de la Función:

-La función retorna el valor absoluto de la diferencia, que es el error absoluto entre los dos valores. Este es un número positivo o cero que nos indica la magnitud de la diferencia entre el valor esperado y el valor obtenido.

Resultados:

            Resultado 1: 7.333333333333333, Error 1: 0.0033333333333329662

            Resultado 2: 8.0, Error 2: 0.0

            Resultado 3: 4.666666666666667, Error 3: 1.3336666666666668

            Resultado 4: 1.0999999999999999, Error 4: 0.0013899999999997803

            Resultado 5: 1.7188611518765928, Error 5: 5.811518765928003E-4

            Resultado 6: 0.8288488508162422, Error 6: 4.2185081624213083E-4

            Resultado 7: 0.7833333333333333, Error 7: 0.0020646666666667146

</p>
</details>

##  5. Programa
<details>
  <summary> Haga clic para más información</summary>
  <p>
          // Implementación del método de Simpson 1/3
          def integracion(funcion: Double => Double, a: Double, b: Double): Double = {
            val puntoMedio: Double = (a + b) / 2
            val f1: Double = funcion(a) // Evaluación en el límite inferior
            val f2: Double = funcion(b) // Evaluación en el límite superior
            val fMedio: Double = funcion(puntoMedio) // Evaluación en el punto medio
            ((b - a) * (f1 + 4 * fMedio + f2)) / 6
          }

          // Cálculo del error absoluto
          def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
            (valorEsperado - valorObtenido).abs
          }

          // Caso 1: Integral de -x^2 + 8x - 12 en el intervalo [3, 5]
          val resultado1: Double = integracion(x => -Math.pow(x, 2) + 8 * x - 12, 3, 5)
          val error1: Double = calcularError(7.33, resultado1)
          println(s"Resultado 1: $resultado1, Error 1: $error1")

          // Caso 2: Integral de 3x^2 en el intervalo [0, 2]
          val resultado2: Double = integracion(x => 3 * Math.pow(x, 2), 0, 2)
          val error2: Double = calcularError(8.0, resultado2)
          println(s"Resultado 2: $resultado2, Error 2: $error2")

          // Caso 3: Integral de x + 2x^2 - x^3 + 5x^4 en el intervalo [-1, 1]
          val resultado3: Double = integracion(x => x + 2 * Math.pow(x, 2) - Math.pow(x, 3) + 5 * Math.pow(x, 4), -1, 1)
          val error3: Double = calcularError(3.333, resultado3)
          println(s"Resultado 3: $resultado3, Error 3: $error3")

          // Caso 4: Integral de (2x+1)/(x^2+x) en el intervalo [1, 2]
          val resultado4: Double = integracion(x => (2 * x + 1) / (Math.pow(x, 2) + x), 1, 2)
          val error4: Double = calcularError(1.09861, resultado4)
          println(s"Resultado 4: $resultado4, Error 4: $error4")

          // Caso 5: Integral de e^x en el intervalo [0, 1]
          val resultado5: Double = integracion(x => Math.exp(x), 0, 1)
          val error5: Double = calcularError(1.71828, resultado5)
          println(s"Resultado 5: $resultado5, Error 5: $error5")

          // Caso 6: Integral de 1/sqrt(x-1) en el intervalo [2, 3]
          val resultado6: Double = integracion(x => 1 / Math.sqrt(x - 1), 2, 3)
          val error6: Double = calcularError(0.828427, resultado6)
          println(s"Resultado 6: $resultado6, Error 6: $error6")

          // Caso 7: Integral de 1/(1+x^2) en el intervalo [0, 1]
          val resultado7: Double = integracion(x => 1 / (1 + Math.pow(x, 2)), 0, 1)
          val error7: Double = calcularError(0.785398, resultado7)
          println(s"Resultado 7: $resultado7, Error 7: $error7")
</p>

</details>

              
##  6. Conclusion

<details>
  <summary> Haga clic para más información</summary>
  <p>
El método de Simpson 1/3 es una herramienta eficaz para aproximar integrales definidas. Los resultados obtenidos en los ejemplos fueron bastante precisos, con errores pequeños en la mayoría de los casos. Sin embargo, para funciones con variaciones rápidas o comportamientos irregulares, como en el Caso 3 y el Caso 7, el error fue mayor. Esto resalta la limitación del método cuando se aplica a funciones complejas.

Para mejorar la precisión en estos casos, el uso del método de Simpson compuesto es recomendable, ya que divide el intervalo en subintervalos más pequeños y mejora la aproximación. En resumen, el método de Simpson 1/3 sigue siendo útil para una amplia gama de funciones, pero para funciones más complejas, se puede considerar la adaptación del método para obtener mejores resultados.
</p>
</details>
