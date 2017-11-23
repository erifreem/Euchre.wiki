The first step to judging whether it's worth it to declare a suit as trump is to judge how strong your hand would be with that suit as trump. My Euchre program implements a series of functions to make this judgement:

# scoreHand
The value of a hand is, the sum of the value of it's individual cards. This function tallies this score

    /**
     * determines the overall value of a player's hand given a certain trump suit/
     * @param trump a given trump suit
     * @return numeric value of the hand given that trump suit
     */
    private int scoreHand(char trump) {
        int score = 0;
        for(Card c: hand){
            score += scoreCard(c, trump);
        }
        return score;
    }

# scoreCard
This function assigns to each a card a score based on how valuable it would be with this given suit as trump. The point break down is as follows:

* Right Bauer: 12
* Left Bauer: 10
* Trump Ace: 8
* Ace-off : 7
* Trump King: 6
* Trump Queen: 5
* King-off: 4
* Other trump card: 4
* Other card: 0
 

#
     /**
     * scores the value of a card given a certain trump suit
     * @param c a card
     * @param trump a given trump suit
     * @return numeric value of the card
     */
    private int scoreCard(Card c, char trump) {
        if(c.isRight(trump)){
            return 12;
        }
        if(c.isLeft(trump)){
            return 10;
        }
        if(c.getSuit() == trump){
            return c.trumpRank();
        }
        if(c.isAceOff(trump)){
            return 7;
        }
        if(c.isKingOff(trump)){
            return 4;
        }
        return 0;
    }


    /**
     * returns the relative value of card if it is the trump suit, used solely by
     * CPU in deciding whether to call trump
     * @return numeric value
     */
     public int trumpRank() {
        if (rank == 'A'){
            return 9;
        }
        if (rank == 'K'){
            return 7;
        }
        if (rank == 'Q'){
            return 6;
        }
        return 4;
    }


This gives us a general framework for judging our chances of winning a round with a given suit as trump. Deciding what value makes it worth pulling the trigger on a trump call is a tricky question.