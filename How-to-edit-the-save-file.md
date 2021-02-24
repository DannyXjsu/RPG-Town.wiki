# Explaining the save file
The save file is nothing but a text file with a ".save" extension.
In a normal, unmodified, save file, you'd see something like this:
0
0
0
0
0
0
0
0
0
0
0
0
0
0
0
0
0
280
280
700
700
1120
1120
280
560
1400
420
420
1960
1400
1
0
0
1
0
0
0
0
0
Now it might look really confusing but it isn't, once you know how the save game works you'll realize it's fairly simple and a bit organized.
The lines between 1 and 17 are "resources", it's the houses you have, the population, amount of food, wood, stones, etc... I'll get into details later.
Lines between 18 and 30 are the amount of resources you need for building a certain thing
Lines between 31 and 38 are boolean that locks/unlocks the buildings from the town tab, unlocking the 38th will unlock the barracks and it will show up in the town tab building list

## How to change what I need?
First of all, locate yourself, what do you wanna change? Do you wanna unlock something? Change the requirements for a certain building? Change your resources?

If you wanna change your resources, here's a guide:
`0
0
0
0
0
0
0
0
0
0
0
0
0
0
0
0
0`