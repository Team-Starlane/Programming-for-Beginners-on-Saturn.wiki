## New draw code.

This time we replace the jo_printf function with a new one, aptly named jo_sprite_draw3D.
It draws an image on screen at specified coordinates. The image can be moved around like
a billboard in virtual 3D space. This sort of image is called a sprite.

It is called with the following syntax:

```c
function_name(parameter1, parameter2, parameter3);
```

Just like we decided how to call our integers and functions some arbitrary name in the previous tutorial, this one has also been given a name and predefined behavior (function) by the author of the SDK. And also like the jo_printf function - we already encountered - there can be text inside the functions (parentheses). The text inside inside the (parentheses) is divided by commata. The units separated by the commata are parameters, data passed to the function, you want the function to operate with.

In this case there are the following:

- sprite id: the number of the sprite inside memory, you want to use. You have to load sprites, before you can use them.
- x coordinates from the center of the screen: How far in pixels you want the sprite to appear from the center of the screen on the horizontal axis. Negative values make the sprite appear to the left of the screen center, positive values make it appear to the right of the screen center.
- y coordinates from the center of the screen: How far in pixels you want the sprite to appear from the center of the screen on the vertical axis. Negative values make the sprite appear towards the top of the screen, positive values make it appear towards the lower end of the screen.

Remember: the standard screen resolution, when you start up jo, is 320 x 240 pixels. So using values of x significantly larger or lower than +/-160 and values of y larger or lower than +/-120 will draw the sprite outside of the viewable area. So avoid that for now.

- z value aka the depth value: this value defines how far from the virtual camera your object appears. 0 would mean the position of the camera itself. If you choose that value, nothing will be shown on screen. Positive values put the object in front of the camera, negative values will put them behind it. Just stick with the standard distance of +500. That will do fine in the most cases.

```c
void			my_draw(void)
{
	jo_sprite_draw3D(0, 0, 0, 500);
}
```

Here we see another new function, aptly named jo_sprite_add_tga. .tga is a file extension used for targa files, a long running image format. You might be more familiar with other image formats like png or jpeg, but this format is still commonly used in game design today, because of its simple structure. You will have to convert the majority of your images to the targa format, when developing for Saturn (and other video game consoles).

This is yet another of example of, when code that is executed first, is written last. Of course the image is first loaded into memory with jo_core_add_tga and then actually displayed (drawn) on screen with jo_sprite_draw3d. But the behavior of my_draw is defined first, before jo_core_add_callback(mydraw) calls on it. We are writing the instructions on what our main function is supposed to do and then we let the main function actually execute them.

Just think of it like writing a shopping list for someone and then actually sending him to the store with it.

Like the previous functions we encountered, this function also expects parameters:

- The first parameter is the directory or subdirectory used. When jo compiles your game it creates an image of a cd-rom, the contents, you burn to your cd-rom. You will see a folder called cd in your project directory. This is the folder where visual assets like images go. Use the shortcut JO_ROOT_DIR, if you want this function to look inside the root of this cd folder for your image. You can also have it look for subdirectories inside your cd folder, but this is unstable, and it recommended to just fill in JO_CORE_ROOT in here instead.
- Next up is the file name, you want the function to find. As you can see the name is in "quotes", just like the "Hello world!" text jo_printf drew on screen in the first tutorial. This is called a string, as in a string of characters. So basically plain text, not a name for something specific like a function, a variable or a memory address (like JO_CORE_ROOT for the root level of the cd folder). We type in the name of the image here in ALLCAPS. Remember that you type the actual filename inside the cd folder in allcaps too! You might be working with Linux users and Linux will accept, if these are inconsistent.
- The last value is the transparency color. Set this to 0 for now, as in no transparency.

```c
void			jo_main(void)
{
	jo_core_init(JO_COLOR_DarkRed);
	jo_sprite_add_tga(JO_ROOT_DIR, "SONIC.TGA", 0);
	jo_core_add_callback(my_draw);
	jo_core_run();
}
```

Things to try for yourself:

- Make the background black with jo_core_init, so the image borders of SONIC.TGA are not so apparent.

- Add another Sonic sprite at a different position on screen. Keep the x and y values lower than the distance to the screen borders or the sprite will go off screen. New sprite IDs are set automatically by jo_sprite_add_tga and tick up by 1 every time the function is called.