# Euchre

This is the driver class for the program. It is the smallest source file, containing only a constructor, one function, and the main function that runs the program.

## Constructor
The constructor initializes the four players, giving each a name, team, and type. By default, the first player is human and the other 3 are AI, but this can easily be changed by changing the first argument of the player constructor calls.

## play() function
The play function is the hub function for the entire game. It runs a while loop that plays a round and updates the score over and over until one team reaches 10 points. At this time, the winner is declared and the program ends. The one bit of logic that is performed in this function is keeping track of who the dealer is, which changes each round and affects the order of play.

## main method
All the main method does is create a Euchre object and call the play function on this object. The play function does the rest.