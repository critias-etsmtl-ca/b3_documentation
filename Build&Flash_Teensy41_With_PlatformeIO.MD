
This documentation shows a way to transfert an Arduino Project with its libraries and configurations from Arduino IDE environnement into platformIO envirennement that provides a more flexible way to navigate between files and functions.
In this case, the project B3_Teensy was to object of our work

**How to make an arduino project a platformIO Project**

*** First, Create a PlatformIO project related to your Board: ***

Install the extension PlatformIO, Open it, Click On New Project, write the name, Select the board Teensy 4.1, choose the Framework Arduino and click Finish.

Note: The project will generally be create by default in Documents\PlatformIO\Projects.

*** Second, Import your files: ***

In the Folder src of your project at platformIO, delete all files (Mostlly there is only the main file), an paste all your files that contains your code (.h, .cpp)

Note: if you want to have a more sofesticated organisation of your folders and files, you can put your .h files in a sub folder in src folder called 