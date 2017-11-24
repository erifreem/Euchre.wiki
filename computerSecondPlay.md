# Playing Second

The second player has the least control of the outcome of a trick because they don't get to determine lead suit, and they still have two people to play after them. As such, a conservative approach is usually the best from this spot. The algorithm for the second play choice lines out three specific situations in which to go for the win from the 2 spot. In any other situation, the default move is to throw away your worst card:

1: Play an Ace off-suit. If the first player leads off with an off-suit card, and you have the Ace of that suit, play it. If your other opponent has a card of that suit, you win the trick.

2: Break the lead-suit with a low trump card. If the first player leads off with an off-suit card, and you don't have a car of that suit, you can play whatever card you want. A nine, ten, or queen trump card would be a good play here. Again, you win if your remaining opponent has to follow suit. 

3: Play the best card available, win the trick for sure.

Notice that playing a middle-tier trump card (King, Ace, or Left-Bauer) that is not guaranteed to win the trick is generally a bad idea as a second play. These cards are too valuable to risk playing when there is a decent chance your opponent can top it. These cards should preferably be played either from the fourth spot, or after the cards above them have already been played, to guarantee they win.

Here is the function:

     /**
     * determines what card the CPU will play from the second spot
     * @param lead the lead suit
     * @param trick cards played so far
     * @param trump the trump suit
     * @param played cards played earlier in the round
     * @return the card to be played
     */
    private Card computerSecondPlay(char lead, ArrayList<Card> trick, char trump, ArrayList<Card> played) {
        //if you can't win, play worst card
        if(!canWin(lead, trick, trump)){
            return getWorst(eligible, trump, lead);
        }
        Card potential;

        //if you can win, 3 option to consider:
        // 1. play ace of lead suit
        // 2. play low trump to break lead
        // 3. play topper
        potential = aceLead(lead, trick, trump);
        if(potential != null){
            return potential;
        }
        potential = breakLead(lead, trick, trump);
        if(potential != null){
            if(potential.getSuit() == 'T' || potential.getSuit() == '9' || potential.getSuit() == 'Q') {
                return potential;
            }
        }
        potential = topper(trump, played);
        if(potential!= null){
            return potential;
        }
        
        //if these options don't exist, play worst
        return getWorst(eligible, trump, lead);
    }