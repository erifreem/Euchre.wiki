# Player.java

An object of the Player class represents each of the games four players. These objects remain constant throughout the game. A player object stores permanent information about a player, such as team, type and name, as well as variable information like the player's hand. Most of the functions in the Player class deal with AI decision making. You can read about those [here](https://github.com/erifreem/Euchre/wiki/AI-function-explanations)

## Constructor
The Player constructor is used by the Euchre constructor to create the game's four players at the very start of the game. The constructor assigns the player name, team, and type.

    public class Player {

       private char type;
       private char team;
       private String name;

       private ArrayList<Card> hand = new ArrayList<>();
       private ArrayList<Card> eligible = new ArrayList<>();

       /**
       * initializes player at start of game
       * @param t type of player (human or computer)
       * @param te team player is on (orange of blue)
       * @param n name of player
       */
       Player(char t, char te, String n){
           type = t;
           team = te;
           name = n;
       }