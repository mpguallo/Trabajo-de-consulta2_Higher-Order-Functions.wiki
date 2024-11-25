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

##  3. Implementacion

<details>
  <summary> Haga clic para más información</summary>
  <p>

                 def integracion(funcion: Double => Double, a: Double, b: Double): Double = {

                 val puntoMedio = (a + b) / 2

                 val f1 = funcion(a) // Evaluación en el límite inferior

                 val f2 = funcion(b) // Evaluación en el límite superior

                 val fMedio = funcion(puntoMedio) // Evaluación en el punto medio

                 ((b - a) * (f1 + 4 * fMedio + f2)) / 6

                 }
</p>
</details>

