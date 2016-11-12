## SU Prefix 

SU_EXAMPLE - used for (global) consts, statics, enums and the like

SuExample - used for classes or structs

suExample - used for static functions that are used outside the library

## Variable Name Prefixes

*Add a prefix for every variable name depending on its scope.

_text - local 

fText - function parameters 

mText - member

sText - static

bText - block

## Function Names

doTheThing(); // member function

DoTheThing(); // static function

## Comment Style

// - Used before variables, or to clarify code statements.

/// - Used when shit's about to go down.

/* */ - Used to create line break/section dividers, or for a long code explanation where // is insufficient.

/** */ - Used before functions, classes.


## Spacing

###Function definitions

int doTheThing(int x, int y, int z)  

###Equations/Other

int x = (a + b) * x;

## Bracket Style

[Allman's Style](https://en.wikipedia.org/wiki/Indent_style#Allman_style)

## Include Order

1. C++ system or std library files
2. Third party library files
3. Our project files

## Class Header and Definition Structure

Access Modifier Order:

1. Public
2. Protected
3. Private

Variables should be declared before functions.

In the .cpp file, functions follow the same order they were defined in the header.