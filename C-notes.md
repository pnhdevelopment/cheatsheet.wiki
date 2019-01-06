# Table of contents

* [Strings](#strings)
* [scanf](#scanf)
* [Static keyword](#static-keyword)
* [Executables](#executables)
* [C libraries](#c-libraries)
* [Arrays](#arrays)
* [Pointers](#pointers)
* [Structures](#structures)
* [argc and argv](#argc-and-argv)
* [Types of variables in C](#types-of-variables-in-c)
* [Using boolean values in C](#using-boolean-values-in-c)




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



## scanf

```
#include <stdio.h>

int main () {
   char str1[20], str2[30];

   printf("Enter name: ");
   scanf("%s", str1);

   printf("Enter your website name: ");
   scanf("%s", str2);

   printf("Entered Name: %s\n", str1);
   printf("Entered Website:%s", str2);
   
   return(0);
}
```


## Static keyword

Static is a keyword in the C programming language.

By default, variables are local to the scope in which they are defined. Variables can be declared as static to increase their scope up to file containing them. As a result, these variables can be accessed anywhere inside a file.

Compare the following:
```
#include<stdio.h>
int runner() {
    int count = 0;
    count++;
    return count;
}

int main()
{
    printf("%d ", runner());
    printf("%d ", runner());
    return 0;
}
```

```
#include<stdio.h>
int runner()
{
    static int count = 0;
    count++;
    return count;
}

int main()
{
    printf("%d ", runner());
    printf("%d ", runner());
    return 0;
}
```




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

* See https://www.tutorialspoint.com/cprogramming/c_arrays.htm



## Pointers

Pointers are also variables

A pointer is essentially a simple integer variable which holds a memory address that points to a value, instead of holding the actual value itself.

A pointer is essentially a simple integer variable which holds a memory address that points to a value, instead of holding the actual value itself.

The computer's memory is a sequential store of data, and a pointer points to a specific part of the memory. Our program can use pointers in such a way that the pointers point to a large amount of memory - depending on how much we decide to read from that point on.



## Structures

C structures are special, large variables which contain several named variables inside. Structures are the basic foundation for objects and classes in C.

The most basic example of structures are points, which are a single entity that contains two variables - x and y.



## argc and argv

```
int main(int argc, char *argv[])
```

argv and argc are how command line arguments are passed to main() in C and C++.

argc will be the number of strings pointed to by argv. This will (in practice) be 1 plus the number of arguments, as virtually all implementations will prepend the name of the program to the array.

The variables are named argc (argument count) and argv (argument vector) by convention, but they can be given any valid identifier: int main(int num_args, char** arg_strings) is equally valid.

They can also be omitted entirely, yielding int main(), if you do not intend to process command line arguments.




## Types of variables in C
* Integers - whole numbers which can be either positive or negative. Defined using char, int, short, long or long long.
* Unsigned integers - whole numbers which can only be positive. Defined using unsigned char, unsigned int, unsigned short, unsigned long or unsigned long long.
* Floating point numbers - real numbers (numbers with fractions). Defined using float and double.
* Structures - will be explained later, in the Structures section.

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