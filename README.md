<a id="es"></a>
**ES** | [EN](#en)

# ft_printf

Una versión propia de `printf`, la función de C que escribe texto con valores dentro. Se compila como biblioteca para usarla en otros programas. Es un proyecto de 42.

Nota: 100/100

## Tecnologías

- C, compilado con GCC y `-Wall -Wextra -Werror`
- Solo usa `write` para escribir
- Make

[Ejemplo](#es-example) · [Inicio rápido](#es-start) · [Cómo funciona](#es-how) · [Conceptos nuevos](#es-concepts) · [Estructura](#es-structure)

<a id="es-example"></a>
## Ejemplo

```c
#include "ft_printf.h"

int main(void)
{
    int total;

    total = ft_printf("%s tiene %d, en hexadecimal %x\n", "La clave", 42, 42);
    ft_printf("%d caracteres\n", total);
    return (0);
}
```

```console
La clave tiene 42, en hexadecimal 2a
37 caracteres
```

Igual que la original, devuelve el número de caracteres que ha escrito.

### Formatos

| Formato | Qué escribe |
| --- | --- |
| `%c` | Un carácter |
| `%s` | Un texto |
| `%d` `%i` | Un número entero |
| `%u` | Un número entero sin signo |
| `%x` `%X` | Un número en hexadecimal, en minúsculas o mayúsculas |
| `%p` | Una dirección de memoria |
| `%%` | El signo `%` |

No admite decimales (`%f`) ni opciones de ancho o precisión, como `%5d`.

<a id="es-start"></a>
## Inicio rápido

Hacen falta GCC y `make`.

```bash
git clone https://github.com/Kenobiiii/printf.git && cd printf
```

Compilar la biblioteca `libftprintf.a`:

```bash
make
```

Para probarla, guarda el ejemplo anterior como `main.c` y compílalo con ella:

```bash
gcc main.c -L. -lftprintf -o prueba
```

```bash
./prueba
```

Borrar la biblioteca y los archivos compilados:

```bash
make fclean
```

<a id="es-how"></a>
## Cómo funciona

```mermaid
flowchart LR
    A[Leer un carácter] --> B{¿Es un %?}
    B -- no --> C[Escribirlo]
    B -- sí --> D[Mirar la letra siguiente]
    D --> E[Coger el argumento]
    E --> F[Escribirlo en ese formato]
```

La función recorre el texto carácter a carácter. Los normales los escribe tal cual. Cuando encuentra un `%`, la letra siguiente indica de qué tipo es el próximo argumento y cómo escribirlo.

Cada función que escribe algo devuelve cuántos caracteres ha escrito, y la suma de todos es el resultado final.

<a id="es-concepts"></a>
### Conceptos nuevos

**Funciones con argumentos variables.** `printf` puede recibir cualquier número de argumentos. En C se declara con `...`, y los argumentos se leen uno a uno con `va_arg`:

```c
va_start(arg, format);
ft_putstr(va_arg(arg, char *));
va_end(arg);
```

La función no sabe cuántos argumentos hay ni de qué tipo son. Solo puede fiarse del texto con los formatos, por eso un `%s` con un número puede cerrar el programa.

**Recursividad.** Es una función que se llama a sí misma. Para escribir 123 hay que empezar por el 1, pero al dividir entre 10 el primer dígito que sale es el 3. La función se llama primero con el resto del número y escribe su dígito después:

```c
if (n > 9)
    i += ft_putnbr(n / 10);
i += ft_putchar((n % 10) + '0');
```

**Cambio de base.** El hexadecimal usa 16 símbolos: del 0 al 9 y de la `a` a la `f`. Se escribe con el mismo método, dividiendo entre 16 en lugar de entre 10.

**El menor número entero.** Un `int` llega hasta 2147483647, pero por debajo baja hasta -2147483648. Al quitarle el signo a ese último no cabe en un `int`, así que la función trabaja con `long long`, que admite números mayores.

**Biblioteca estática.** Un archivo `.a` reúne funciones ya compiladas. Otros programas las usan sin tener el código ni volver a compilarlo.

<a id="es-structure"></a>
## Estructura

```
Makefile
ft_printf.c     recorre el texto y elige el formato
ft_format.c     escribe caracteres, textos y números
ft_printf.h
```

<a id="en"></a>
[ES](#es) | **EN**

# ft_printf

My own version of `printf`, the C function that writes text with values inside. It is built as a library to be used in other programs. It is a 42 project.

Grade: 100/100

## Technologies

- C, built with GCC and `-Wall -Wextra -Werror`
- It only uses `write` for output
- Make

[Example](#en-example) · [Quick start](#en-start) · [How it works](#en-how) · [New concepts](#en-concepts) · [Structure](#en-structure)

<a id="en-example"></a>
## Example

```c
#include "ft_printf.h"

int main(void)
{
    int total;

    total = ft_printf("%s tiene %d, en hexadecimal %x\n", "La clave", 42, 42);
    ft_printf("%d caracteres\n", total);
    return (0);
}
```

```console
La clave tiene 42, en hexadecimal 2a
37 caracteres
```

Like the original, it returns the number of characters written.

### Formats

| Format | What it writes |
| --- | --- |
| `%c` | A character |
| `%s` | A text |
| `%d` `%i` | An integer |
| `%u` | An unsigned integer |
| `%x` `%X` | A number in hexadecimal, in lowercase or uppercase |
| `%p` | A memory address |
| `%%` | The `%` sign |

It does not support decimals (`%f`) or width and precision options such as `%5d`.

<a id="en-start"></a>
## Quick start

You need GCC and `make`.

```bash
git clone https://github.com/Kenobiiii/printf.git && cd printf
```

Build the `libftprintf.a` library:

```bash
make
```

To try it, save the example above as `main.c` and compile it with the library:

```bash
gcc main.c -L. -lftprintf -o test
```

```bash
./test
```

Delete the library and the compiled files:

```bash
make fclean
```

<a id="en-how"></a>
## How it works

```mermaid
flowchart LR
    A[Read a character] --> B{Is it a %?}
    B -- no --> C[Write it]
    B -- yes --> D[Look at the next letter]
    D --> E[Take the argument]
    E --> F[Write it in that format]
```

The function goes through the text character by character. Normal ones are written as they are. When it finds a `%`, the next letter says what type the next argument is and how to write it.

Every function that writes something returns how many characters it wrote, and the sum of them all is the final result.

<a id="en-concepts"></a>
### New concepts

**Functions with variable arguments.** `printf` can take any number of arguments. In C this is declared with `...`, and the arguments are read one by one with `va_arg`:

```c
va_start(arg, format);
ft_putstr(va_arg(arg, char *));
va_end(arg);
```

The function does not know how many arguments there are or their types. It can only trust the text with the formats, which is why a `%s` with a number can crash the program.

**Recursion.** A function that calls itself. To write 123 you have to start with the 1, but when dividing by 10 the first digit that comes out is the 3. The function first calls itself with the rest of the number and writes its digit afterwards:

```c
if (n > 9)
    i += ft_putnbr(n / 10);
i += ft_putchar((n % 10) + '0');
```

**Changing base.** Hexadecimal uses 16 symbols: 0 to 9 and `a` to `f`. It is written with the same method, dividing by 16 instead of 10.

**The smallest integer.** An `int` goes up to 2147483647, but down to -2147483648. Without its sign, that last one does not fit in an `int`, so the function works with `long long`, which can hold larger numbers.

**Static library.** A `.a` file gathers functions that are already compiled. Other programs use them without having the code or compiling it again.

<a id="en-structure"></a>
## Structure

```
Makefile
ft_printf.c     goes through the text and picks the format
ft_format.c     writes characters, texts and numbers
ft_printf.h
```
