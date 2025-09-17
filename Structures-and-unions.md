## Structures 

En C una estructura se define de la siguiente forma: 
```c
#include <stdio.h>
struct test_suite{
		
};

int main(){
	#Init suite where suite is a structure like test_suite
	struct test_suite suite;
	return 0;
}
```

• Vamos cambiar nuestra estructura por la siguiente forma.
```c
#include <stdio.h>
typedef struct test_suite{

}TestSuite;

int main(){

	TestSuite suite
	return 0;
}
```
• Since we are not using the `test_suite` we can change the value  as: 
```c
#include <stdio.h>
typedef struct{

}TestSuite;

int main(){

	TestSuite suite
	return 0;
}
```