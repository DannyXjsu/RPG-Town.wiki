### Keep in mind that this game was not made for Linux, major issues can happen
## Requirements 
You'll need:
* g++
* ncurses

To install g++ in a Debian-based OS do:

`$ sudo apt install g++`

Arch Linux:

`$ sudo pacman -S g++`

If you use a different package manager, use that one instead of apt or pacman.

To install ncurses in a Debian-based OS:

`$ sudo apt install libncurses5-dev libncursesw5-dev`

Arch Linux:

`$ sudo pacman -S ncurses`

For other OSes try installing `ncurses-devel` with the default package manager.
## Building
To build you enter the folder with the main.cpp file and type

`$ g++ main.cpp -lncurses`

or

`$ g++ -o [FILE-NAME] main.cpp -lncurses`

After compiling run:

`$ ./[FILE-NAME]`

If you didn't use `-o` after `g++` the file name will default to "a.out"