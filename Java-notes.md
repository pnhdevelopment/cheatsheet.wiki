in java everything is a class or object

---------

the selection cannot be launched and there are no recent lanuches

try adding a main class

---------

public class Animal{
	
	public static void main(String[] args) {
		System.out.println("Hello youtube");
	}
	
	
}

---------

Getting input from a user

import java.util.Scanner;

public class Animal{
	
	public static void main(String[] args) {
		Scanner bucky = new Scanner(System.in)
	}
	
}

---------

The static keyword in Java means that the variable or function is shared between all instances of that class as it belongs to the type, not the actual objects themselves. So if you have a variable: private static int i = 0; and you increment it ( i++ ) in one instance, the change will be reflected in all instances.



--------


In Java, every line of code that can actually run needs to be inside a class. This line declares a class named Main, which is public, that means that any other class can access it.

--------

This is the entry point of our Java program. the main method has to have this exact signature in order to be able to run our program.

public again means that anyone can access it.
static means that you can run this method without creating an instance of Main.
void means that this method doesn't return any value.
main is the name of the method.


-------

Although Java is object oriented, not all types are objects. It is built on top of basic variable types called primitives.

Here is a list of all primitives in Java:

byte (number, 1 byte)
short (number, 2 bytes)
int (number, 4 bytes)
long (number, 8 bytes)
float (float number, 4 bytes)
double (float number, 8 bytes)
char (a character, 2 bytes)
boolean (true or false, 1 byte)



























