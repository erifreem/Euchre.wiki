# Leading off
The player who leads off a trick has the most power over what happens during that trick. This is because they get to determine the lead suit: the other three players have to play the same suit if able. However, playing first is also a dangerous spot because you have no idea what your opponents have up their sleeves. Thus, the lead off spot is typically a spot to either go all-in with a surefire play like the Right Bauer or an Ace, or play conservative and basically concede the trick to save your valuable cards for later tricks. Here is the hub function that the CPU uses to decide what card to play in a lead-off situation: 

     /**
     * determines what card the CPU will play from the lead off spot
     * @param lead the lead suit
     * @param trump the trump suit
     * @param played cards played earlier in the round
     * @return the card to be played
     */
      private Card computerLeadOff(char lead, char trump, ArrayList<Card> played) {
          Card potential = topper(trump, played);
          if(potential != null){
              return potential;
          }
          potential = aceOff(trump);
          if(potential != null){
             return potential;
          }
          return getWorst(hand, trump, lead);
       } 

## Have the best card? Play it.
The first thing the function does is call the method topper, which will check if the player currently holds the most powerful card that has yet to be played. (At the beginning of the round, this would be the right bauer; after that is played, it becomes the left bauer, and then the Ace of trump suit) If the player does indeed possess the best card (the "topper"), the function will return this card and it will be played. The reasoning behind this is that:

A. You are guaranteed the win the trick.

B. You will force your opponents to throw away a trump card if they have one, since they most follow suit.

This strategy is called "drawing trump", because you are drawing out your opponent's trump cards, and it is among the most effective of traditional Euchre heuristics.

## Ace-off is a good second option
If the player does not have the topper, the function will continue and check if the player has an off-suit Ace. If so, this will be played. The reason this is a good strategy is the same reason that playing the topper is a good strategy: the other players have to follow suit. If your two opponents both have a card of that same suit, they will have to play it, and your team will be guaranteed to win the trick since your Ace will outrank their card. This move is especially effective to lead off a round. The odds that both of your opponents will have to follow suit is about 47%, which is very good victory odds for an off-suit card. Winning a trick without playing a trump card in any other situation is much lower. 

## Otherwise, cut your losses and move on
If the player has neither the topper nor an off-suit Ace, the best move from the lead-off spot is typically just to throw the hand and play the worst card you have. This is because a non-topper trump card is very likely to get topped by another trump card later in the trick. You are much better off saving these cards for a later trick, and hoping your partner can steal this one for you.
