#Tl;Dr:
+ ### Camel case
    everything is camel case!

    `thisIsACameCaseStyleName`

+ **Variable names** - starting with lower case letter, privates member variables get an underscore attached. After a number in names a lower case letter is used again.

    `bodyPose_`

+ **Method names** - starting with lower case letters. Behavior functions are an exception and are written  with upper case letters.

    `getHeadPitch()`

+ **Class names** - starting with upper case letters.

    `class GlobalState`

+ **Namespace names** - starting with upper case letters.


***
***

# HULKs conding convention 
This pages introduces the HCC (HULKs conding convention). Getting the code base more consitent and to create a unitited coding style amoung the engineer . New developers should be able to read and understand the code easily.
Following aspacts are covered:
+ Naming in general
+ Functions
+ Classes
+ Comments

## Naming
All Names need to be describing the usage. Give reasonable descriptive names. Good code is not short, good code should be immediatly understandable by a new reader. Do not hesitate to write long names! Avoid untypical abbreviations, as well as self made abbreviations.
**Example:**

`unsigned short goalCounter=0;`

and not like this

`unsigned short goCntr=0;`



### Folder and File naming
All folders, is this case modules, inside the source segments need to be capatilized. The segments: brain, motion, tuhhsdk and vision are the only uncapitalized folders.

### Type Names
ToDo
### Variable Names
ToDo
***
## Functions
Short functions

Avoid function overloading.

All parameters passed by reference must be labeled `const`.
### Parameter Ordering
ToDo
***
##Classes
all classes need a coresponding header files (.hpp)
###Declaration Order
Start with pubilc section, proteted before private.
Do not mix private, protected and public declarations
###Struct vs Class
Struct = passive object, only carries data
Rest -> Class
***
##Comments
use `//` for inline comments

and `/* bla bla bla */` for block or longer comments

