
## SMK Rule r2.19 Recommended

Any control statement (if, else, for, do, while) must be followed by "{}" construct even when
only one statement (null() or otherwise). is usde.
```c
	if()
	{
	
	}
	else
	{
		/*
		 * Brakets "{}" are requirete after else 
		 */
	}
```
Only when the else statement is immediately followed by an if statement the standard shall be relaxed
```c
if(pData != NULL)
{
	/*Start of: if(pDATA!= NULL)*/
	a=1; 
	/*end of: if(pDATA!= NULL)*/
}
else
{

}
```

## SMK Rule g2.05 Boolean
```c
	#define TRUE 1
	#define FALSE 0

	#define Powerfail

	/* Never to this beacuse bacause result could be false*/
	if(Powerfail == TRUE){
		
	}

	/*Is a better soluction do*/
	if(Powerfail =! FALSE){
		
	}
	
```

## Switch Statement (SMK r2.21 Recommend)
```c
swith(expresion)
{
	case constant-expression01:
		statement01; 
		break;
	case constant-expression02:
		statement02; 
		break;
	case constant-expression03:
		statement03; 
		break;
	case constant-expression04:
		statement04; 
		break;
	default: assert(0); 
		break;
}
```

