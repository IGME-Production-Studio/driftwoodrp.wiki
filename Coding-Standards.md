##JavaScript

####Spacing:

Instead of tabs, use two spaces! 

####Braces:

Functions should have the braces on two separate lines to easily see where things are
```
function foobar() 
{
	// Code
}
```

A simple return function can have the braces on the same line
```
function getElement { return element; }
```

####If Statements:

Follow proper braces format
A space between the opening and closing parenthesis 
```
if( statement ) 
{
} 
else if( statement 2 ) 
{
} 
else 
{
}
```

####Variables:

Local variables (inside function) should be camelCase
```
var localVar;
```

Global (outside function) variables should be UpperCase
```
var GlobalVar;
```

Constants should be CAPLOCKED
```
var CONSTANT;
```

Parameters should be camelCase
```
function foobar( oldPosition, newPosition )
```

####Switch Statements:

Switch statements should follow proper bracing
```
switch( variable)
{
	case 1: 
		logic;
		break;
	case 2:
		logic;
		break;
	default:
		logic;
		break;
}
```

####String Handling:

String constants should be handled with quotes (“) rather than apostrophes (‘)
```
console.log( “String” );
```

Dynamic strings (listeners, queries, etc) should be in single quotes
```
$(‘#element’)
document.getElementById(‘element’)
window.addEventListener( ‘eventtype’, function );

```

####Comments:

Each file should be commented as you go!

#####File Header:
```
//*************************************************************
//	Filename: filename.js
//
//	Authors: 
//		Author 1 <email>
//		Author 2 <email>
//		Author 3 <email>
//
//	License snipit 
//*************************************************************
```

#####Function Header:
```
//*************************************************************
//	Function:
//		functionName
//
//	Parameters:
//		param1 - description
//		param2 - description
//
//	Return:
//		return description
//
//	Description:
//		A description of the function 
//*************************************************************
```
#####Prototype Objects:

Prototype objects need a “constructor” following this format
```
function prototypeName() 
{
}
```

Each function of the prototype needs to be defined as follows
```
prototypeName.prototype.functionName = function( params )
{
}
```

Keep internal variables accessible with the keyword this
```
prototypeName.prototype.functionName = function( param )
{
	this.variable = param;
}
```

When adding listeners within the prototype functions, keep this by adding listeners as follows
```
prototypeName.prototype.functionName = function( param )
{
	this.variable = param;
    window.addEventListener( ‘eventtype’, this.otherFunction.bind(this), false );
}
```
This will keep the keyword this from reverting to window as it’s context
