# ACTIVIDAD 6: Taller Práctico de Repaso y Consolidación en C++

- **Materia:** Laboratorio de Programación (LPR)
- **Institución:** E.E.S.T. N.º 1 "Eduardo Ader" — Vicente López
- **Curso:** 5° año 3° — Grupos A-B
- **Ciclo lectivo:** 2026 — 1° Cuatrimestre
- **Docente:** Mansilla Muñoz York Elías

## Integrantes
- Osma Santiago — [Tarea realizada]

> Si el trabajo es grupal, detallar aquí cada integrante y la tarea exacta que realizó.

## Objetivo
Consolidar los pilares de bajo nivel trabajados en la primera mitad del ciclo lectivo: recursividad, búsqueda secuencial en arreglos contiguos y manipulación de memoria con punteros.

## Menú de retos (suite en `src/main.cpp`)
| Reto | Tema | Descripción |
|---|---|---|
| 1 | Recursividad | Calcula la suma acumulada de 1 hasta `n` mediante una función recursiva con caso base. |
| 2 | Búsqueda secuencial | Recorre un arreglo contiguo de enteros, busca un valor y muestra su índice y dirección de memoria (hexadecimal). |
| 3 | Punteros | Intercambia dos valores enteros en memoria mediante pasaje por dirección y desreferenciación. |

## Compilación y ejecución (PowerShell en VS Code)
```powershell
# 1. Compilar
g++ src/main.cpp -o src/repasogeneral.exe

# 2. Ejecutar
.\src\repasogeneral.exe
```

## Estructura del repositorio
```text
repasogeneral/
├── .gitignore
├── LICENSE
├── README.md
├── CHANGELOG.md
├── docs/
│   ├── InformeEEST1_LPR2026_ACT06_GXX_Informe_v1.0.0.pdf
│   └── manuales/
│       ├── manual_programador_v1.0.0.pdf
│       └── manual_usuario_v1.0.0.pdf
├── src/
│   └── main.cpp
└── capturas/
    ├── ejecucion_repasogeneral.png
    ├── traza_memoria.png
    └── traza_memoria_2.png
```

