# Table of contents

* [scanf](#scanf)
* [Using boolean values in C](#using-boolean-values-in-c)
* [Static keyword](#static-keyword)
* [Executables](#executables)
* [C libraries](#c-libraries)
* [Structures](#structures)
* [argc and argv](#argc-and-argv)
* [malloc](#malloc)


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


## malloc

To allocate block of memory dynamically. sizeof is greatly used in dynamic memory allocation. For example, if we want to allocate memory for which is sufficient to hold 10 integers and we don’t know the sizeof(int) in that particular machine. We can allocate with the help of sizeof.
```
int *ptr = malloc(10*sizeof(int)); 
```