# Variable types on Saturn.

Recommended usage of variable types on the Sega Saturn is as follows:

## Integers.

Inside embedded system, system with a specific chip set and a specific purpose like a game console,
it is considered best practice to define what length your variables are exactly.

So using types like "short", "long", or "long long" is not recommended, since different compilers
define the width of these variables differently. Even if jo comes with gcc natively and the com-
piler and the length of the types don't change, it might cause problems: 

- It makes your code less readable, cause nobody can see quickly, what size your variables are.
- Using variables larger than 32 bit, can make your code slower, because the largest variable
in a single register on the Saturn is 32 bit.
- It might make it hard to port to other systems environments, with different compilers.

Overall it is just too ambiguous. So I recommend using integers instead. Suffix them with
8, 16 or 32 to specify their exact length. Prefix them with "u", to make them unsigned.
Unsigned means there are only positive numbers, so no numbers "signed" with a minus like -1, -3 etc.

Hence:

- uint8 covers 0 to 255, int8 -127 to +128.

## Floating point.

Also there are no floating point numbers on the Saturn. So do not use the types "float" and "double".
Instead use FIXED numbers. These are made up of two integers slapped together, one integer for the
whole numbers one for the fractional part. This is a bit of coding voodoo, we'll get into later.
Not using floats makes the Saturn faster, hence the decision by Sega to omit them.

## Booleans.

Booleans are natively supported by jo. Just use the bool type as you please and set it to TRUE or FALSE.

## Chars.

Chars are 8bit ints, usually used to store a single character, hence the name. You should be able to use
them without any problems. I think chars are defined as 8 bit ints by most compilers and everyone knows
what a char is.

## Summary:

Used:

- int
- bool
- char
- FIXED as replacement for float

Unused / Not Recommended:

short, long, long long, float, double.

