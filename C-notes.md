## Types of variables in C
Integers - whole numbers which can be either positive or negative. Defined using char, int, short, long or long long.
Unsigned integers - whole numbers which can only be positive. Defined using unsigned char, unsigned int, unsigned short, unsigned long or unsigned long long.
Floating point numbers - real numbers (numbers with fractions). Defined using float and double.
Structures - will be explained later, in the Structures section.

The different types of variables define their bounds. A char can range only from -128 to 127, whereas a long can range from -2,147,483,648 to 2,147,483,647 (long and other numeric data types may have another range on different computers, for example - from –9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 on 64-bit computer).



## Using boolean values in C
Note that C does not have a boolean type. Usually, it is defined using the following notation:


### Option 1
```
typedef int bool;
#define true 1
#define false 0
```

### Option 2
```
typedef int bool;
enum { false, true };
```

### Option 3
```
typedef enum { false, true } bool;
```

### Option 4
```
#include <stdbool.h>
```

Option 4 will work only if you use C99 and it's the "standard way" to do it. Choose this if possible.




## Executables

A compiler turns the program that you write into an executable that your computer can actually understand and run. 

C is a compiled language - which means that in order to run it, the compiler (for example, GCC or Visual Studio) must take the code that we wrote, process it, and then create an executable file. 


## C libraries

Every C program uses libraries, which give the ability to execute necessary functions. For example, the most basic function called printf, which prints to the screen, is defined in the stdio.h header file.

See https://en.wikipedia.org/wiki/C_standard_library


## Arrays

Arrays are defined using a very straightforward syntax:
```
/* defines an array of 10 integers */
int numbers[10];
```


## Strings

Strings in C are actually arrays of characters.
```
char * name = "John Smith";
```

The above method creates a string which we can only use for reading. If we wish to define a string which can be manipulated, we will need to define it as a local character array:
```
char name[] = "John Smith";
```

The empty brackets notation [] tells the compiler to calculate the size of the array automatically. This is in fact the same as allocating it explicitly, adding one to the length of the string:
```
char name[] = "John Smith";
/* is the same as */
char name[11] = "John Smith";
```

