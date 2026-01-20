## Introduction
To confirm that C# setup is working properly we cant write in the command line the following instruction: 
```bash
dotnet --version
```
If the command return an version number the setup is ok. To run some examples in C# we need write the following command prompt, ensure to be in the root file : 
```bash
 dotnet run
```
## 1.Hello World
To create a new project in C# we can write the command 
```bash
dotnet new console -o app
```
This will create folder call `app` and inside we will have a object folder and a file cofiguration `app.csproj` and finally a file call `Program.cs` To print the first line of code open the file `Program.cs` and here we need to write:
```C#
Console.WriteLine("Hello World")
``` 
Execute the code writing in the console `cd app` to be inside the app folder and then execute the program with the command `dotnet run`. This will generate a new folder call `bin` were the executable file will be generated

## 2. Variables
C# is a strong type languages that means that we need to define the type of each variable during the compilation. 
---

```C#
using System;

namespace HelloWorld
{
  class Program
  {
    static void Main(string[] args)
    {
      Console.WriteLine("Hello World!");
    }
  }
}
```
An the top we see that file is using `System` which indicates that program will be using code that is in .NET system namespace. Namespaces help us to organize programs and prevent that names that are in other third library code are call. Then we have the class program definition. Because C# is an object oriented language all the code is organized into classes. Each console program has an entry point and that entry point is name `Main`. So when we start the program the first that we do is go and look for the main entry point. So because this function does not have a return value we declare the function as `void` and the parameters describe for this function is an string arrays call args (arguments). Finally we get the first line of code that is `Console.WriteLine` the Console name space represents the terminal that call the function or method `WriteLine` for the console object that prints the string `Hello World` in to the console.

Now let go now to update our code, add new console write line code `Console.WriteLine("What is your name?");` and create a string variable to read the line `string str = Console.Readline();` and now print a new line with the string variable value:
```Csharp
using System;

namespace HelloWorld
{
  class Program
  {
   static void Main(string[] args)
   {
    Console.WriteLine("Hello World!");
    Console.WriteLine("Whats your name?");
    string str = Console.Readline();
    Console.WriteLine("Why, hello there" + str);
   }
 }
}
```
Now only remove all the code and keep the only the name space and the line code and exute the result lines to see what happen:
```Csharp
using System;
Console.WriteLine("Hello World");
Console.WriteLine("Whats your name?");
string str = Console.ReadLine();
Console.WriteLine("Why, hello there " + str);
```
   
## Variables and Data Types

## Program Flow

## Strings

## Functions

## Object Oriented

## Fuente de informacion
* [Aprende C#](https://www.youtube.com/watch?v=axHut2e84fc)
