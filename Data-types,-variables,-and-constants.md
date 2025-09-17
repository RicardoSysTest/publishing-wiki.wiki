## Data types in C
Data types specify the type if data variable can hold. C has several buitl-in data types: 

### 1. Basic Data Types

|Type|Description|Example Values|
|----|-----------|--------------|
|int |integer numbers|-10,0,25|
|float |floating-point numbers|3.1416, -0.001|
|double |double-precision floating pointer|3.1415|
|char |single character|'a', 'Z', '9'|

### 1. Declaration Syntax
```c
int age;
float temperature;
char grade;
```

### 2. Initialization
```c
int age =38;
float temperature = 36.5;
char grade = 'A';
```

### 2. Derived Data Types

* Array: Collection of elements of the same type
* Pointer: Stores memory address of another variable
* Structure (struct): Groups of different types together

### 3. Enumeration(enum)
Used to define a set named integer constants

Enum are integer constanstans and we can use this strucures as remplace of the pre-processor directives:
```c
#define SUNDAY 0;
#define MONDAY 1;

enum Day_of_week{
  SUNDAY=30,
  MONDAY,
  TUESDAY
};
```
 Because I init SUNDAY with 30, the the following elements will have the previous values +1 `MONDAY = 31` & `TUESDAY = 32`, the other way to declare a list is 
```c
typedef enum{/*No tag*/
  MEETING,
  CODING,
  TRAVELING,
  READING,
  EATING
} activity_t /*tydef alias name*/
```
To avoid warning in the prepocesor:
```c++
void setup() {
 int climate = TUESDAY;

  // En C Programming that how we create a enum

  //enum Day_of_week today = MONDAY;

  // For c++

  Day_of_week today = MONDAY;
```
  /*

  We declare a varialbe activity with name activity initalize with the value of meeting where meeting is an integer equal to 0. If I chance the init

    value activity_t activity = 55

  the the compiler return an error related waring for invalid convertion. This because 55 is not value declare in the enum in this case the initialization value go from 0 to 3 Finally if we print this enum the result will be {0,1,20,21,22}:
```c
    typdef enum{
     MEETING,
     CODING,
     TRAVELING = 20,
     READING,
     EATING
    }activity_t;
```

### 4. Void
Represents "no type" often used for functions that don't return value

### 4. Void