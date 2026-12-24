# C++ Workspace

Ejercicios en C++ de **Análisis y Diseño de Algoritmos**, asignatura de segundo curso del grado en Ingeniería del Software.

## Contenido

- **01–02 · Matrices y ordenación.** Clase matriz y algoritmos de burbuja, inserción y selección.
- **03–05 · Diseño de algoritmos.** Recursividad, *merge sort*, resolución de laberintos con *backtracking* y cambio de monedas con un algoritmo voraz.
- **06–08 · Estructuras de datos.** Listas contiguas y enlazadas, pilas y colas, y tablas hash aplicadas a una agenda.

Cada ejercicio ocupa una carpeta numerada. El código está en `app/` y los enunciados y materiales de apoyo están en `assets/`.

## Compilación y ejecución

Con un compilador compatible con C++17 y `make`, puedes probar el ejercicio del palíndromo desde la raíz del repositorio.

```sh
printf 'radar\n' | make -C 03a_recursividad_palindromo/app -f ../Makefile run
```

Para un ejercicio de un solo archivo sin `Makefile`, como burbuja, usa `c++ -std=c++17 02a_algo_orden_burbuja/app/burbuja.cpp -o burbuja` y ejecuta `./burbuja`.
