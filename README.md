# Segundo de Ingeniería Informática

**Álvaro Pérez Ramos** · Grado en Ingeniería Informática · Universidad de La Laguna

Prácticas de las asignaturas de 2.º curso: estructuras de datos avanzadas, teoría de autómatas y lenguajes formales, diseño hardware en Verilog y programación de sistemas (Bash, procesos y *sockets*). Cada asignatura está en su propia carpeta.

> [!IMPORTANT]
> Estas prácticas son trabajo original de Álvaro Pérez Ramos, entregado y evaluado en su momento: las fechas constan en el historial de commits. Se publican como portfolio. Puedes consultarlas para aprender, pero **entregarlas, total o parcialmente, como trabajo propio en una asignatura es plagio**.

## Asignaturas

| Asignatura | Carpeta | Contenido | Tecnologías |
|---|---|---|---|
| Algoritmos y Estructuras de Datos Avanzadas | [AyEDA](AyEDA/) | Autómatas celulares (elemental, Juego de la Vida y general), tablas hash, algoritmos de ordenación, árboles binarios (equilibrados y de búsqueda) y árboles AVL | C++, CMake |
| Computabilidad y Algoritmia | [CyA](CyA/) | Cadenas y lenguajes, expresiones regulares en C++, simulador de autómatas finitos (AFD y AFN), gramáticas en Forma Normal de Chomsky, algoritmos voraces (árbol generador mínimo euclídeo) y Divide y Vencerás (Quickhull) | C++, CMake, Graphviz |
| Estructura de Computadores | [EC](EC/Verilog/) | Diseño y simulación de una ALU: sumadores, multiplexores, complemento a 1 y unidad lógica, con *testbenches* | Verilog, Icarus Verilog, GTKWave |
| Sistemas Operativos | [SSOO](SSOO/) | `scdebug`, un script de Bash para depurar procesos con `strace`, y `netcp`, una herramienta de copia de ficheros por red con *sockets* UDP | Bash, C++, POSIX |

En AyEDA y SSOO cada práctica guarda sus versiones intermedias (`Versiones/`). En CyA se distingue la versión entregada (`original/`) de la modificación hecha en la sesión de evaluación (`modi/`).

## Estructura

```
AyEDA/   Algoritmos y Estructuras de Datos Avanzadas (prácticas 1–7)
CyA/     Computabilidad y Algoritmia (prct02–prct12)
EC/      Estructura de Computadores (Verilog)
SSOO/    Sistemas Operativos (Bash y C++)
```

---

Otros cursos: [Primero](https://github.com/SrUnicornio/Primero-Ingenieria-Informatica) · [Tercero](https://github.com/SrUnicornio/Tercero-Ingenieria-Informatica) · [Cuarto](https://github.com/SrUnicornio/Cuarto-Ingenieria-Informatica)
