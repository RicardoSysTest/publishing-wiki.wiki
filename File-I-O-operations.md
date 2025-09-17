### Open File in C
```c
#include <stdio.h>

int main(){
	//Creamos un apuntador de ti FILE que llama a la funcion open
	FILE *pf = fopen("C:\\Users\\uif52594\\Dekstop\\43_C_code\\archive\\Configuration_files.pal", "r");

	//Create a Buffer the read one line at the time
	char buffer[255];

	//Check if this file exist?
	if(pF== NULL){
		printf("Unable top Open File\n");
	}
	else{
		//Because we need to read all the we use a while loop to (recoger) the file
		// We Read one single line wirh fgets funcion and if the function returns NUL
		// we stop he while loop
		while(fgets(buffer, 255, pF) != NULL){
				//Read Single line for the file
				//fgets(buffer, 255, pF);
				printf("%s",buffer);
		}
	}



	//Recomendation when we work on file is close file
	flclose(pf);
	
	return 0;
}
```