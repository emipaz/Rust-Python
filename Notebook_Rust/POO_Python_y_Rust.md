# POO en Python y Rust: mismos problemas, distintos modelos

Estas guías muestran cómo resolver problemas comunes de programación orientada
a objetos en ambos lenguajes. Python usa clases y permite herencia; Rust no tiene
clases ni herencia tradicional, pero ofrece structs, métodos, composición y
traits.

## Material paralelo

- [Notebook de Python](./POO_Python.ipynb)
- [Notebook de Rust](./POO_Rust.ipynb)

Cada notebook tiene los mismos ejemplos en el mismo orden. Usa el kernel
**Python 3** para Python y **Rust** para Rust.

## Mapa de conceptos

| Necesidad | Python | Rust |
|---|---|---|
| Agrupar estado y comportamiento | `class` con atributos y métodos | `struct` para datos y `impl` para métodos |
| Inicializar una instancia | `__init__` | función asociada, normalmente `new`, dentro de `impl` |
| Reutilizar estado y comportamiento | Herencia o composición | Composición de structs y delegación |
| Definir comportamiento común | ABC o `Protocol` | `trait` |
| Polimorfismo dinámico | Subclases o duck typing | `dyn Trait` |
| Crear uno de varios tipos | función o clase factoría | función que devuelve `enum` o `Box<dyn Trait>` |
| Inicializar un valor global una vez | instancia a nivel de módulo | `static` con `OnceLock` |

## Diferencias que conviene recordar

- En Python, los objetos pueden recibir atributos dinámicamente; en Rust los
  campos de un `struct` se declaran en su definición y tienen tipos fijos.
- Los traits de Rust son nominales: un tipo los implementa explícitamente. Un
  `Protocol` de Python es estructural: basta con ofrecer los métodos requeridos.
- La composición de Rust no expone automáticamente los métodos del campo
  contenido. Se delegan explícitamente o se ofrece un trait común.
- Un `Box<dyn Trait>` permite elegir el tipo concreto en tiempo de ejecución.
  Cuando el conjunto de variantes es cerrado y conocido, un `enum` puede ser
  más sencillo.
- Un singleton global puede acoplar el programa y complicar las pruebas. Úsalo
  solo cuando realmente haga falta compartir una instancia global.

## Recorrido de las notebooks

1. `Persona` y `Alumno`: inicialización y reutilización.
2. `Animal`: comportamiento específico y polimorfismo.
3. Factoría: creación según una opción.
4. Configuración compartida: singleton o inicialización global única.

Los ejemplos son didácticos: el objetivo es comparar el modelo de cada lenguaje,
no afirmar que todos los programas necesiten POO o esos patrones.
