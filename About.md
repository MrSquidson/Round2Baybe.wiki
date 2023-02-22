Round2Baybe is a simple script adding two numeric values together
The script currently only accepts "Real" numbers... so no dicimal points letters etc.
The script is written in Danish and i most likely wont translate it

# Numbers and how they're added together
While I'm not studying mathematics adding two numbers together using python is rather simple
In this script I'm collecting the numbers in 
int(input:'') 
statements in order to ensure that It's a number... This however isn't really optimal as anything other than a numeric 'Real' Value will return an error this also applies to half numbers such as decimal points etc.

# Checking if a number is odd or even
First off this was just so I did something extra other than just adding numbers together...
Checking if the number is odd or even is done before we return the value of the two numbers together so we can return everything in the same printed string

# Modules
Modules or Frameworks are pieces of code you're able to import externally in order to achieve more functionality (or to be lazy lol)
Below is the list of modules used in the script

## Colorama
In the script i use "colorama" it's a framework / library / modules that allows for colors to be outputted in python console without it being error codes (Which is fancy as hell) 

## textwrap
A default module that's apart of python- Allows for text to be wrapped in console in case it starts hitting the window's borders
It's also what allows me to make prefixes / suffixes etc. for the machine and user in the code 
(also allows for slight indenting in case a line is too long so when it drops onto the next line it has the same indent as the line above)