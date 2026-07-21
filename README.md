<div align="center">

<img src="https://github.com/user-attachments/assets/0249b6fe-8642-4ea1-ba56-dd3e713088fc" width="180"/>

# UNIVERSIDAD NACIONAL DE LOJA

### Facultad de la Energía, las Industrias y los Recursos Naturales No Renovables

## Carrera de Computación

# Portafolio Académico

## Asignatura: Teoría de Programación

---

</div>

## Información General

| Campo | Información |
|:------|:------------|
| **Asignatura** | Teoría de Programación |
| **Carrera** | Computación |
| **Ciclo** | Primer Ciclo |
| **Período Académico** | Abril – Agosto 2026 |
| **Docente** | Ing. Lissette Geoconda López Faicán |
| **Estudiante** | Sdier Emanuel Roblez Roblez |

---

## Presentación

El presente portafolio académico reúne las actividades desarrolladas durante la Unidad 3 de la asignatura **Teoría de Programación**. En él se presentan los principales conceptos relacionados con la programación modular y las estructuras de datos estáticas, complementados con ejemplos prácticos, evidencias de ejecución, reflexiones personales y conclusiones obtenidas durante el proceso de aprendizaje.

El objetivo de este documento es evidenciar el desarrollo de las competencias adquiridas mediante la resolución de ejercicios prácticos y el análisis de los contenidos abordados en clase.

---

# Índice

1. [Unidad 3](#unidad-3)
   - [1. Modularidad](#1-modularidad)
   - [2. Arreglos y Estructuras de Datos Estáticas](#2-arreglos-y-estructuras-de-datos-estáticas)
   - [3. Dificultades y Reflexión Crítica](#3-dificultades-y-reflexión-crítica)

2. [Conclusiones Generales](#conclusiones-generales)

3. [Bibliografía](#bibliografía)

4. [Declaración de uso de la IA Generativa](#declaración-de-uso-de-la-ia-generativa)

---

# Unidad 3
# 1. Modularidad

## Teoría

La **programación modular** es un paradigma de diseño que consiste en dividir un programa complejo en subprogramas más pequeños, independientes y reutilizables, denominados **módulos** (funciones, procedimientos o métodos).

Este enfoque permite:

- Organizar mejor el código.
- Facilitar el mantenimiento del software.
- Reutilizar funciones en diferentes programas.
- Simplificar las pruebas y la depuración.
- Favorecer el trabajo colaborativo entre desarrolladores.

---

## Comparación entre el paso por valor y el paso por referencia

| Paso por Valor | Paso por Referencia |
|:--------------|:--------------------|
| Se envía una copia de la variable. | Se envía la dirección de memoria de la variable. |
| No modifica la variable original. | Modifica directamente la variable original. |
| Es más seguro porque protege los datos originales. | Es más eficiente cuando se trabajan datos grandes. |
| No requiere punteros. | Utiliza punteros o referencias. |

---

## Ejemplo 1. Paso de parámetros por Valor

En el paso por valor, la función recibe una **copia** del dato original. Cualquier modificación realizada dentro de la función únicamente afecta a dicha copia, manteniéndose intacta la variable original.

```c
#include <stdio.h>

void modificarValor(int x) {

    x = 100;

    printf("Dentro de la función (por valor): %d\n", x);

}

int main() {

    int numero = 10;

    printf("Antes de la función: %d\n", numero);

    modificarValor(numero);

    printf("Después de la función: %d\n", numero);

    return 0;

}
```

### Evidencia práctica

<p align="center">
<img src="https://github.com/user-attachments/assets/cc05e8b7-38d4-4fac-8a89-8b59eb8ae5ee" width="650">
</p>

<p align="center">
<em>Figura 1. Ejecución del programa utilizando paso de parámetros por valor.</em>
</p>

---

## Ejemplo 2. Paso de parámetros por Referencia

En el paso por referencia, la función recibe la **dirección de memoria** de la variable. Por ello, cualquier modificación realizada dentro de la función afecta directamente al dato original almacenado en memoria.

```c
#include <stdio.h>

void modificarReferencia(int *x) {

    *x = 100;

    printf("Dentro de la función (por referencia): %d\n", *x);

}

int main() {

    int numero = 10;

    printf("Antes de la función: %d\n", numero);

    modificarReferencia(&numero);

    printf("Después de la función: %d\n", numero);

    return 0;

}
```

### Evidencia práctica

<p align="center">
<img src="https://github.com/user-attachments/assets/24086650-26b1-4b4c-adde-d4a70afc8427" width="650">
</p>

<p align="center">
<em>Figura 2. Ejecución del programa utilizando paso de parámetros por referencia.</em>
</p>

---

## Conclusión

La programación modular constituye una de las bases del desarrollo de software moderno, ya que permite dividir problemas complejos en módulos independientes, facilitando la reutilización, el mantenimiento y la comprensión del código. Asimismo, comprender la diferencia entre el paso por valor y el paso por referencia resulta fundamental para manipular correctamente la información y optimizar el uso de la memoria en un programa.

---
# 2. Arreglos y Estructuras de Datos Estáticas

## Teoría

Los **arreglos (arrays)** son estructuras de datos estáticas que permiten almacenar una colección de elementos del mismo tipo en posiciones de memoria contiguas. Su principal ventaja es que permiten acceder rápidamente a cualquier elemento mediante uno o más índices.

Dependiendo de la cantidad de dimensiones que poseen, los arreglos pueden clasificarse en unidimensionales, bidimensionales y multidimensionales.

---

## Clasificación de los arreglos

| Tipo de arreglo | Número de índices | Ejemplo de acceso | Aplicación |
|:---------------|:-----------------:|:-----------------:|:-----------|
| Unidimensional (Vector) | 1 | `vector[3]` | Listas, calificaciones, edades |
| Bidimensional (Matriz) | 2 | `matriz[2][1]` | Tablas, imágenes, hojas de cálculo |
| Multidimensional | 3 o más | `datos[1][2][3]` | Cubos de datos, videojuegos, simulaciones |

---

## Ilustración

<p align="center">
<img src="AQUI_COLOCA_LA_IMAGEN_DE_TUS_ARREGLOS.png" width="900">
</p>

<p align="center">
<em>Figura 3. Clasificación de los arreglos según su número de dimensiones.</em>
</p>

---

# 2.1 Arreglo Unidimensional (Vector)

## Definición

Un arreglo unidimensional organiza los elementos de manera lineal. Cada dato se identifica mediante un único índice, permitiendo acceder rápidamente a cualquier posición.

### Ejemplo en Java

```java
public class VectorEjemplo {

    public static void main(String[] args) {

        int[] calificaciones = {85, 90, 78, 92, 88};

        int suma = 0;

        for (int i = 0; i < calificaciones.length; i++) {

            suma += calificaciones[i];

        }

        System.out.println("El promedio es: " + (suma / calificaciones.length));

    }

}
```

---

# 2.2 Arreglo Bidimensional (Matriz)

## Definición

Los arreglos bidimensionales organizan la información en filas y columnas. Para acceder a un elemento es necesario indicar dos índices: fila y columna.

### Ejemplo en Python

```python
matriz = [

    [1,2,3],

    [4,5,6],

    [7,8,9]

]

print("Elementos de la diagonal principal:")

for i in range(len(matriz)):

    print(matriz[i][i])
```

---

# 2.3 Arreglo Multidimensional

## Definición

Los arreglos multidimensionales representan estructuras de tres o más dimensiones. Son utilizados cuando se requiere almacenar información organizada en varios niveles.

### Ejemplo en Java

```java
public class CuboDatos {

    public static void main(String[] args) {

        int[][][] cubo = new int[2][3][4];

        cubo[0][1][2] = 50;

        System.out.println("Valor en la posición [0][1][2]: " + cubo[0][1][2]);

    }

}
```

---

## Evidencia práctica

<p align="center">

<img src="https://github.com/user-attachments/assets/93dfe495-63f6-4f9d-947d-e42e38953709" width="900">

</p>

<p align="center">

<em>Figura 4. Ejecución de ejercicios relacionados con arreglos y estructuras de datos estáticas.</em>

</p>

---

## Comparación entre los tipos de arreglos

| Característica | Vector | Matriz | Multidimensional |
|:---------------|:------:|:------:|:----------------:|
| Dimensiones | 1 | 2 | 3 o más |
| Índices | 1 | 2 | 3 o más |
| Organización | Lineal | Filas y columnas | Varias dimensiones |
| Acceso | Rápido | Rápido | Rápido |
| Aplicaciones | Listas | Tablas | Modelos 3D, IA, simulaciones |

---

## Conclusión

Los arreglos constituyen una de las estructuras de datos más importantes dentro de la programación, ya que permiten almacenar y organizar información de forma eficiente. La elección entre un arreglo unidimensional, bidimensional o multidimensional depende de la naturaleza del problema y de la forma en que se requiere representar los datos. Comprender estas estructuras proporciona una base sólida para el estudio de estructuras de datos más avanzadas.

---
