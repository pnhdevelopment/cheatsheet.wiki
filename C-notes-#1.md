# Table of contents

* [Types of variables in C](#)
* [Strings](#strings)
* [Arrays](#arrays)
* [if statements](#if-statements)
* [Finding the number of elements in an array](#)
* [Pointers](#)

## Types of variables in C
* Integers - whole numbers which can be either positive or negative. Defined using char, int, short, long or long long.
* Unsigned integers - whole numbers which can only be positive. Defined using unsigned char, unsigned int, unsigned short, unsigned long or unsigned long long.
* Floating point numbers - real numbers (numbers with fractions). Defined using float and double.
* Structures - will be explained later, in the Structures section.

The different types of variables define their bounds. A char can range only from -128 to 127, whereas a long can range from -2,147,483,648 to 2,147,483,647 (long and other numeric data types may have another range on different computers, for example - from –9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 on 64-bit computer).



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


This is a char pointer pointing at the character array, starting at h.
```
char *p = "hello"
```

This is an array that stores hello.
```
char p[] = "hello"
```

```
char greeting[6] = {'H', 'e', 'l', 'l', 'o', '\0'};
char greeting[] = "Hello";
```


## Arrays

A string in C is merely an array of characters. The length of a string is determined by a terminating null character: '\0'. So, a string with the contents, say, "abc" has four characters: 'a', 'b', 'c', and the terminating null character.

Though when the array is initialized as in this case, the array dimension may be omitted, and the array will be automatically sized to hold the initial data:
```
int point[]={0,0,1,0,0,0};
```
This is very useful in that the size of the array can be controlled by simply adding or removing initializer elements from the definition without the need to adjust the dimension.

If the dimension is specified, but not all elements in the array are initialized, the remaining elements will contain a value of 0. This is very useful, especially when we have very large arrays.
```
int numbers[2000]={245};
```
The above example sets the first value of the array to 245, and the rest to 0.


Arrays are defined using a very straightforward syntax:
```
/* defines an array of 10 integers */
int numbers[10];
```

* See https://www.tutorialspoint.com/cprogramming/c_arrays.htm


A string in C is merely an array of characters. The length of a string is determined by a terminating null character: '\0'. So, a string with the contents, say, "abc" has four characters: 'a', 'b', 'c', and the terminating null character.

Though when the array is initialized as in this case, the array dimension may be omitted, and the array will be automatically sized to hold the initial data:
```
int point[]={0,0,1,0,0,0};
```
This is very useful in that the size of the array can be controlled by simply adding or removing initializer elements from the definition without the need to adjust the dimension.

If the dimension is specified, but not all elements in the array are initialized, the remaining elements will contain a value of 0. This is very useful, especially when we have very large arrays.



## if statements

```
if (x == 0) {
   printf("zero\n");
   printf("after\n");
}

if (x == 0)
   printf("zero\n");
   printf("after\n");
```



## Finding the number of elements in an array
```
#include <stdio.h>

int main() 
{ 
   int arr[] = {1, 2, 3, 4, 7, 98, 0, 12, 35, 99, 14}; 
   printf("Number of elements :%d", sizeof(arr)/sizeof(arr[0])); 
   return 0; 
}
```

## Pointers

Pointers are also variables

A pointer is essentially a simple integer variable which holds a memory address that points to a value, instead of holding the actual value itself.

The computer's memory is a sequential store of data, and a pointer points to a specific part of the memory. Our program can use pointers in such a way that the pointers point to a large amount of memory - depending on how much we decide to read from that point on.


A pointer is essentially a simple integer variable which holds a memory address that points to a value, instead of holding the actual value itself.


```
/* define a local variable a */
int a = 1;

/* define a pointer variable, and point it to a using the & operator */
int * pointer_to_a = &a;

printf("The value a is %d\n", a);
printf("The value of a is also %d\n", *pointer_to_a)

A pointer is essentially a simple integer variable which holds a memory address that points to a value, instead of holding the actual value itself.


```
/* define a local variable a */
int a = 1;

/* define a pointer variable, and point it to a using the & operator */
int * pointer_to_a = &a;

printf("The value a is %d\n", a);
printf("The value of a is also %d\n", *pointer_to_a)
```