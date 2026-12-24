# Ruta de aprendizaje de Rust con Jupyter

Esta ruta ordena las notebooks existentes de menor a mayor dificultad y usa
como apoyo los ejemplos locales del curso en [`Ejemplos_curso_duke`](../Ejemplos_curso_duke/).
El orden se indica aquí; no es necesario renombrar ni mover los archivos.

## Antes de empezar

Empieza por [00_Introduccion_a_Rust.ipynb](./00_Introduccion_a_Rust.ipynb).
Comprueba que el kernel funciona ejecutando la celda con:

```rust
println!("Hola, Rust!");
```

Si funciona, el kernel está listo. Las notebooks deben trabajarse en orden,
leyendo las explicaciones y ejecutando también los ejemplos.

## Orden recomendado

### 0. Introducción

- [00_Introduccion_a_Rust.ipynb](./00_Introduccion_a_Rust.ipynb) — qué distingue a Rust, cómo usar el kernel y una vista previa de Cargo, ownership y manejo explícito de errores.

### 1. Primeros pasos

1. [Variables_Rust.ipynb](./Variables_Rust.ipynb) — variables, mutabilidad y tipos básicos.
   Apoyo: [`Modulo_2/2-variables`](../Ejemplos_curso_duke/Modulo_2/2-variables/).
2. [Operadores Aritmeticos Rust.ipynb](./Operadores%20Aritmeticos%20Rust.ipynb) — operaciones y expresiones aritméticas.
3. [Flujos if else y shadown.ipynb](./Flujos%20if%20else%20y%20shadown.ipynb) — condiciones, `if` y shadowing.
   Apoyo: [`Modulo_2/3-control-flow`](../Ejemplos_curso_duke/Modulo_2/3-control-flow/) y [`Modulo_2/4-shadowing`](../Ejemplos_curso_duke/Modulo_2/4-shadowing/).
4. [Flujos_operadores_y_bucles.ipynb](./Flujos_operadores_y_bucles.ipynb) — operadores lógicos y bucles `loop`, `while` y `for`.
   Apoyo: ejemplos en [`Modulo_2`](../Ejemplos_curso_duke/Modulo_2/), desde `5-loops` hasta `10-match-control-flow`.

### 2. Funciones y propiedad de datos

5. [Funciones a Fondo.ipynb](./Funciones%20a%20Fondo.ipynb) — argumentos, retorno de valores y expresiones.
   Apoyo: [`Modulo_2/11-unit-functions`](../Ejemplos_curso_duke/Modulo_2/11-unit-functions/) y ejemplos siguientes de retorno y argumentos.
6. [Ciclo de vida de Referencias.ipynb](./Ciclo%20de%20vida%20de%20Referencias.ipynb) — ownership, referencias y borrowing.
   Apoyo: [`Modulo_2/14-borrowing`](../Ejemplos_curso_duke/Modulo_2/14-borrowing/).
   **Nota:** concéntrate primero en ownership y borrowing; deja la notación explícita de lifetimes para una revisión posterior.

### 3. Errores

7. [Manejos de Errores.ipynb](./Manejos%20de%20Errores.ipynb) — `panic!`, `match`, `Option` y `Result`.
   Apoyo: [`Modulo_2/15-panic`](../Ejemplos_curso_duke/Modulo_2/15-panic/) y [`Modulo_2/16-error-handling`](../Ejemplos_curso_duke/Modulo_2/16-error-handling/).

### 4. Tipos y colecciones

8. [Structs.ipynb](./Structs.ipynb) — structs, campos, métodos y funciones asociadas.
   Apoyo: ejemplos desde [`Modulo_3/1-defining-structs`](../Ejemplos_curso_duke/Modulo_3/1-defining-structs/) hasta `5-more-structs`.
9. [Vectores.ipynb](./Vectores.ipynb) — creación y modificación de `Vec<T>`.
    Apoyo: [`Modulo_3/8-vectors`](../Ejemplos_curso_duke/Modulo_3/8-vectors/).
10. [Vectore_acceder_elementos.ipynb](./Vectore_acceder_elementos.ipynb) — acceso por índice y con `get`.
    Apoyo: [`Modulo_3/9-vector-values`](../Ejemplos_curso_duke/Modulo_3/9-vector-values/) y `10-vector-elements`.
11. [Vectores_itereciones_for.ipynb](./Vectores_itereciones_for.ipynb) — recorrer y modificar elementos.
12. [Slices_rust.ipynb](./Slices_rust.ipynb) — slices como vistas prestadas de datos; practica con vectores y cadenas.
13. [Enums_y_pattern_matching.ipynb](./Enums_y_pattern_matching.ipynb) — enums, variantes con datos, `Option`, `match` e `if let`.
    Apoyo: ejemplos desde [`Modulo_3/11-enums`](../Ejemplos_curso_duke/Modulo_3/11-enums/) hasta [`Modulo_3/16-exhaustive`](../Ejemplos_curso_duke/Modulo_3/16-exhaustive/).

### 5. Texto y organización de programas

14. [Strings_y_texto.ipynb](./Strings_y_texto.ipynb) — ownership de `String`, vistas `&str`, modificación y UTF-8.
    Apoyo: [`Modulo_3/6-strings`](../Ejemplos_curso_duke/Modulo_3/6-strings/) y [`Modulo_3/7-mut-string`](../Ejemplos_curso_duke/Modulo_3/7-mut-string/).
15. [Hash_maps.ipynb](./Hash_maps.ipynb) — mapas clave-valor con `HashMap<K, V>`.
16. [Modulos_y_proyectos.ipynb](./Modulos_y_proyectos.ipynb) — módulos, visibilidad y organización de archivos.
    Apoyo: [`Modulo_2/17-data-structures`](../Ejemplos_curso_duke/Modulo_2/17-data-structures/).

### 6. Abstracciones y conceptos avanzados

17. [Genericos_y_traits.ipynb](./Genericos_y_traits.ipynb) — tipos genéricos, traits y límites de traits.
18. [Lifetimes_explicitos.ipynb](./Lifetimes_explicitos.ipynb) — anotaciones explícitas de lifetimes después de ownership y borrowing.
    Repaso: [Ciclo de vida de Referencias.ipynb](./Ciclo%20de%20vida%20de%20Referencias.ipynb).
19. [Closures_iteradores_y_tests.ipynb](./Closures_iteradores_y_tests.ipynb) — closures, adaptadores de iteradores y pruebas con `cargo test`.
20. [Smart_pointers_y_concurrencia.ipynb](./Smart_pointers_y_concurrencia.ipynb) — `Box`, `Rc`, `Arc`, `Mutex` y threads.

## Comparación de POO: Python y Rust

Como material complementario, estas guías muestran soluciones paralelas a
problemas de clases, composición, polimorfismo, factorías y estado compartido:

- [Guía comparativa](./POO_Python_y_Rust.md).
- [Notebook de Python](./POO_Python.ipynb) — selecciona el kernel **Python 3**.
- [Notebook de Rust](./POO_Rust.ipynb) — selecciona el kernel **Rust**.

## Plan de ampliación: de intermedio a avanzado

Estos temas amplían la ruta actual. El orden avanza desde conceptos relacionados
con smart pointers y tests hasta concurrencia asíncrona, integración y temas de
seguridad de bajo nivel.

1. **Mutabilidad interior**: `Cell`, `RefCell` y `Rc<RefCell<T>>`; cuándo permiten mutar a través de referencias y qué comprobaciones ocurren en runtime.
2. **Más tipos de tests**: pruebas de integración y pruebas de documentación, además de los tests unitarios vistos en la ruta.
3. **Macros**: macros declarativas con `macro_rules!`; macros procedurales como tema avanzado separado.
4. **Async Rust**: `Future`, `async`/`await`, tareas y el uso de un runtime para ejecutar operaciones asíncronas.
5. **Integración Python–Rust**: exponer funciones con PyO3 y construir paquetes con maturin. Como apoyo inicial, consulta [python-rust.md](../python-rust.md) y [maturin.md](../docs_maturin/maturin.md).
6. **Rust inseguro**: bloques `unsafe`, punteros crudos e invariantes de seguridad; tema avanzado para estudiar después de ownership, borrowing y smart pointers.
