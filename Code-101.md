# Code 101
This document will guide you though an Arduino sketch that is written in the language `C/C++`

> **Note** this page is only a short basic introduction to the syntax, the [workshop](https://github.com/CompEng0001/IoT-and-Our-Schools-Environments-for-Education/raw/master/Lessons/Basic_Coding_for_Arduino.pptx) provides a more detailed explanation with further exercises. 

## Contents

- [Sketch](#sketch)
- [Function()](#function)
- [Examples](#examples)
  - [No External Inputs](#no-external-inputs)
  - [External Inputs](#external-inputs)


## Sketch 
A sketch is the name that Arduino uses for a program. It's the unit of code that is uploaded to and run on an Arduino board.
The programming language C++ is divided into main parts: functions, values(variables and constants) and structure. 

A simple sketch may look something like this. 

```C++
/**
 * These are 
 * Multiline comments
 */

// These are single line comments
int a = 0; // intialise an integer (int) a with 0
int b = 0, c = 0; // intialise two integers b and c with 0

// this function runs once when the Ardunio is powered up
void setup()
{
  // Put some code here  
}

// this runs forever, or until the Arduino is turned off
void loop()
{
    somefunction(); // note that you call a function you created like this 
}

// this is a custom function
void somefunction()
{

}
```


## Function()
A function is a group of statements that together perform a task. Every Arduino Board requries a `void setup()` and a `void loop()`. You can define additional functions which makes for better reading.

### No return and no parameter 

Normally a function with no return and/or no parameters looks like `void somefunction()` this is *implicit* but it can look like `void somefunction(void)` this is *explicit* you can see some the examples below that we will be implementing through the project. 

```C++
void somefunction()
{
    int a = 5, b = 4, c = 0;
    
    c = a + b; // add a to b and make it too  

    Serial.print(a + b = );
    Serial.println(c);
}
```

So the `void` means no return, therefore the  variables `a,b,c` in the function only exist when the function is called. 

### Return and parameter

```C++
int somefunction(int l_a, int l_a)
{
int c = 0;
    
    c = l_a + l_b; 

    Serial.print(a + b = );
    Serial.println(c);
    return c;
}
```
So what is different here, `int somefunction(int l_a, int l_b)`?  Well first of all the function is expecting two paraments both of which are integers and are assigned as l_a and l_b (this is local a and local b).
Secondly there is a expected return for the function which is also an integer. Within the function before the final brace `}` there is a `return c` this returns the integer c. 

> **Note** 
> Functions can be mixture of the two examples above, here are two more... 
> `void somefunction(int a)`
> `int somefunction()`


## Examples

### No External Inputs
 
Here is an example of adding to integers together by using a function and displaying the sum in the serial monitor.

```C++

int a = 5, b = 4, additionResult = 0;

void setup()
{
    Serial.begin(9600); //  here beginning the serial line for transmission , inbound and outbound at a baud rate of 9600 bits per second.  
}

void loop()
{
    additionResult = addTwoInts(a, b);

    Serial.print( a + b = );
    Serial.println(additionResults);
}

int addTwoInts(int l_a, int l_b)
{
    int c = 0;
    
    c = l_a + l_b; 

    Serial.print(a + b = );
    Serial.println(c);
    return c;
}

```

### External Inputs 

Here we can see the assignment of the General Purpose Input Ouput (GPIOs) pins 

```C++
// the setup routine runs once when you press reset:
void setup() 
{
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() 
{
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  
  // Convert the analog reading (which goes from 0 - 1023) to a voltage (0 - 5V):
  float voltage = sensorValue * (5.0 / 1023.0);
  

  if (voltage > 4.00)
  {
    digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on 
  }
  else
  {
    digitalWrite(LED_BUILTIN, LOW);    // turn the LED off 
  }
  // print out the value you read:
  Serial.println(voltage);
}
```