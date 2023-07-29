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

## Draw function / Displaying something on screen.

Secondly we define the drawing code aka the code that displays images / text etc. pp. on screen (draws them).

There is no actual game logic as of yet, so this is all that will be called from the main function / program entry point.

The game logic being e.g the mathematical calculations that makes your game character move on screen, when you input button commands or the physics inside the game world like gravity projectiles etc. pp.

All it does for now is print the string "Hello world!" on screen.

Print meaning displaying it on screen.

Print is a legacy term from a time, when there were few actual computer displays and your printer would physically print out, what you wrote on your keyboard, so you could see, what the computer was doing (no, I am not kidding).

```c
void	my_draw(void)
{
	jo_printf(0, 0, "Hello world!");
}
```

## Main loop / Program entry point.

In this last function, the main function aka the program entry point, the actual execution of the program is organized.

This is done, by either calling on predefined functions inside the library (or later on libraries, plural), we are using or by calling on functions, we defined above. In this case there is only one function we wrote ourselves, the mydraw function, which displays Hello World! on screen. The two other functions, encasing mydraw, are jo_core_init and jo_core_run.

I do not know, what the jo_core_run function sets up in detail. But it is needed at the start of every main loop inside the Jo Engine SDK. The parameter it takes is a color value, in this case predefined by a #define statement inside the jo library. There is a list of predefined colors, inside jo, that you can use. In this case Black. It sets the background layer to that color.

```c
void	jo_main(void)
{
	jo_core_init(JO_COLOR_Black);
	jo_core_add_callback(my_draw);
	jo_core_run();
}
```

## Things to try for yourself.
 
Here's a long list of colors you can replace JO_COLOR_Black with. Have fun:

https://jo-engine.org/doxygen/colors_8h.html

See what happens, if you compile with JO_COLOR_White. Remember to type the color exactly, how it is written and stay inside the brackets. C is case sensitive. Also don't add any spaces or any other nonsense.