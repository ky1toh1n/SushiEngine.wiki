## SU Prefix 

SU_EXAMPLE - used for (global) consts, statics, enums and the like

SuExample - used for classes or structs

## Variable Name Prefixes

*Add a prefix for every variable name depending on its scope.

text - local

pText - function parameters 

mText - member

sText - static

bText - block

## Function Names

doTheThing(); // member function

DoTheThing(); // static function

## Comment Style

// - Used to describe variables or code statements.

/// - Used to describe something extremely important.

/* */ - Used to create section dividers, or to describe a complicated code statement/block.

/** */ - Used to describe functions or classes.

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

Variables/Function/Constructor Order:

1. Instance variables
2. Constructor/Destructor
3. Instance functions
4. Static variables
5. Static functions