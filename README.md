# C++ Workspace

Aquí guardo los ejercicios de C++ que hice en Análisis y Diseño de Algoritmos, en segundo de Ingeniería del Software.

## Contenido

Hay ejercicios de matrices, ordenación y recursividad. También hay un laberinto resuelto con *backtracking*, un ejercicio de cambio de monedas y prácticas de listas, pilas, colas y tablas hash.

Cada ejercicio tiene su propia carpeta. Dentro, `app/` contiene el código y `assets/` contiene el enunciado y el material de apoyo.

## Cómo probar un ejercicio

Para probar el palíndromo, abre una terminal en la carpeta del repositorio y ejecuta estos comandos con `g++` instalado.

```sh
cd 03a_recursividad_palindromo/app
g++ -std=c++17 main.cpp -o main
./main
```

Cuando el programa esté en marcha, escribe `radar` y pulsa Enter. Deberías ver `1` en pantalla.
