## Introduction
To confirm that C# setup is working properly we cant write in the command line the following instruction: 
```bash
dotnet --version
```
If the command return an version number the setup is ok. To run some examples in C# we need write the following command prompt, ensure to be in the root file : 
```bash
 dotnet run
```
## Overview of C#
1. To create a new project in C# we can write the command 
```bash
dotnet new console
```
Then open the file `Program.cs` and here we will that some line of code are auto-regenerated. 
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
An the top we see that file is using `System` which indicates that program will be using code that is in .NET system namespace. Namespaces help us to organize programs and prevent that names that are in other third library code are call. Then we have the class program definition. Because C# is an object oriented language all the code is organized into classes  

## C# Program Flow

## C# Strings

## C# Functions

## Object Oriented C#
