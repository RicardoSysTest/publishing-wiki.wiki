

## Nesting Loops

### For
```c
	int main(){

		int row;
		char column;

		for(row=1; row<=10; row++)
		{
			for(column ='A'; column<='J'; column++)
			{
				prinft("%2d%c",row,column);
			}
			putchar('\n');
		}

		return 0; 
	}
```

### While

```c
	#include <stdio.h>

	int main(){

		int row;
		char column;

		row = 1; 
		while(row <=10)
		{
			column = 'A';
			while(column <= 'J')
			{
				printf("%2d%c    ",row,column);
			}
			putchar('\n');
			row++;
		}

		return 0;
	}
```