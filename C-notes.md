C has several types of variables, but there are a few basic types:

Integers - whole numbers which can be either positive or negative. Defined using char, int, short, long or long long.
Unsigned integers - whole numbers which can only be positive. Defined using unsigned char, unsigned int, unsigned short, unsigned long or unsigned long long.
Floating point numbers - real numbers (numbers with fractions). Defined using float and double.
Structures - will be explained later, in the Structures section.


The different types of variables define their bounds. A char can range only from -128 to 127, whereas a long can range from -2,147,483,648 to 2,147,483,647 (long and other numeric data types may have another range on different computers, for example - from –9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 on 64-bit computer).


Note that C does not have a boolean type. Usually, it is defined using the following notation:

#define BOOL char
#define FALSE 0
#define TRUE 1



```
#include <stdio.h>	

int main()                            /* Most important part of the program!  */
{
    int age;                          /* Need a variable... */
  
    printf( "Please enter your age" );  /* Asks for age */
    scanf( "%d", &age );                 /* The input is put in age */
    if ( age < 100 ) {                  /* If the age is less than 100 */
        printf ("You are pretty young!\n" ); /* Just to show you it works... */
    }
    else if ( age == 100 ) {            /* I use else just to show an example */ 
        printf( "You are old\n" );       
    }
    else {
        printf( "You are really old\n" );     /* Executed if no other statement is */
    }
  return 0;
}


-----------------

A compiler turns the program that you write into an executable that your computer can actually understand and run. 


-----------------

Every full C program begins inside a function called "main". A function is simply a collection of commands that do "something". The main function is always called when the program first executes. From main, we can call other functions, whether they be written by us or by others or use built-in language features. To access the standard functions that comes with your compiler, you need to include a header with the #include directive. What this does is effectively take everything in the header and paste it into your program.


----------------

int a = rand(); /* rand is a standard function that all compilers have */



Functions that a programmer writes will generally require a prototype. Just like a blueprint, the prototype gives basic structural information: it tells the compiler what the function will return, what the function will be called, as well as what arguments the function can be passed. When I say that the function returns a value, I mean that the function can be used in the same manner as a variable would be. For example, a variable can be set equal to a function that returns a value between zero and four.


---------------

C is a compiled language - which means that in order to run it, the compiler (for example, GCC or Visual Studio) must take the code that we wrote, process it, and then create an executable file. 

Every C program uses libraries, which give the ability to execute necessary functions. For example, the most basic function called printf, which prints to the screen, is defined in the stdio.h header file.

--------------

The int keyword indicates that the function main will return an integer - a simple number. The number which will be returned by the function indicates whether the program that we wrote worked correctly. If we want to say that our code was run successfully, we will return the number 0. A number greater than 0 will mean that the program that we wrote failed.




-------------------

C has several types of variables, but there are a few basic types:

Integers - whole numbers which can be either positive or negative. Defined using char, int, short, long or long long.
Unsigned integers - whole numbers which can only be positive. Defined using unsigned char, unsigned int, unsigned short, unsigned long or unsigned long long.
Floating point numbers - real numbers (numbers with fractions). Defined using float and double.
Structures - will be explained later, in the Structures section.


A char can range only from -128 to 127, whereas a long can range from -2,147,483,648 to 2,147,483,647 (long and other numeric data types may have another range on different computers, for example - from –9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 on 64-bit computer).




----------------------


https://stackoverflow.com/questions/1921539/using-boolean-values-in-c


---------------------


#include <stdio.h>

int main(void){
    printf("Hello world! \n");
    return 0;
}



(void), indicating no arguments for main 
● printf(...), the usual C output function, in stdio.h 



-----------------

linux commands

ls -l
ls -a
ls -t

----------------

Strings in C are actually arrays of characters. Although using pointers in C is an advanced subject, fully explained later on, we will use pointers to a character array to define simple strings, in the following manner:

char * name = "John Smith";


char name[] = "John Smith";
/* is the same as */
char name[11] = "John Smith";

----------------

Note that C does not have a boolean type. Usually, it is defined using the following notation:

#define BOOL char
#define FALSE 0
#define TRUE 1


C uses arrays of characters to define strings, and will be explained in the Strings section.

----------------

Arrays are defined using a very straightforward syntax:

/* defines an array of 10 integers */
int numbers[10];

---------------

Strings in C are actually arrays of characters. Although using pointers in C is an advanced subject, fully explained later on, we will use pointers to a character array to define simple strings

char * name = "John Smith";


---------------

This method creates a string which we can only use for reading. If we wish to define a string which can be manipulated, we will need to define it as a local character array:

char name[] = "John Smith";


The empty brackets notation [] tells the compiler to calculate the size of the array automatically. This is in fact the same as allocating it explicitly, adding one to the length of the string:

char name[] = "John Smith";
/* is the same as */
char name[11] = "John Smith";

---------------

```






















