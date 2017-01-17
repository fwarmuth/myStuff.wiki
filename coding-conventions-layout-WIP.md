This pages introduces the HCC (HULKs conding convention). Getting the code base more consitent and to create a unitited coding style. New developers should be able to read and understand the code easily.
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

Overall rules are:
+ **Camel case**, exp. tcpConnection
+ Variable names - starting with lower case letter, privates member variables get an underscore in front 

### Folder and File naming
All folders, is this case modules, inside the source segments need to be capatilized. The segments: brain, motion, tuhhsdk and vision are the only uncapitalized folders.


