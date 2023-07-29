# Hello world!

Let's start with the most basic tutorial, printing Hello world!

The code is stored inside the main.c file:<br>
[main.c](https://github.com/Team-Starlane/Programming-for-Beginners-on-Saturn/blob/main/00%20-%20hello%20world!/main.c)

## Reviewing the code.

Let's review the code. This is a standard setup for a game loop i.e. programs in general.

## Including libraries / Jo-Engine.

The contents of a standard library are included at the point of the include directive (you might know stdio.h, standard input output, from other C tutorials). This means, we can use all functions predefined in that library.

Since we are using Jo-Engine, this is what we include via the specified header file (a filetype used to link up to a bunch of other files). Later there will be also the option, to include entire libraries or just files with c code (like the main.c file, you are reading right now) to make the entire coding process more maneagable and not have all your code in one single file.

```c
#include <jo/jo.h>
```