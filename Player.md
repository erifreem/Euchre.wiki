# Player.java

An object of the Player class represents each of the games four players. These objects remain constant throughout the game. A player object stores permanent information about a player, such as team, type and name, as well as variable information like the player's hand. Most of the functions in the Player class deal with AI decision making. You can read about those [here](https://github.com/erifreem/Euchre/wiki/AI-function-explanations)

## Constructor
The Player constructor is used by the Euchre constructor to create the game's four players at the very start of the game. The constructor assigns the player name, team, and type.

    public class Player {

       private final char type;
       private final char team;
       private final String name;

       private ArrayList<Card> hand = new ArrayList<>();
       private ArrayList<Card> eligible = new ArrayList<>();

       /**
       * initializes player at start of game
       * @param type type of player (human or computer)
       * @param team team player is on (orange of blue)
       * @param name name of player
       */
      Player(char type, char team, String name){
          this.type = type;
          this.team = team;
          this.name = name;
      }