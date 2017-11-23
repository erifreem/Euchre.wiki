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
* Left Bauer: 9
* Trump Ace: 7
* Ace-off : 6
* Trump King: 5
* Trump Queen: 4
* Other trump card: 3
* King-off: 2
* Other card: 0

The point values correspond to the expected number of tricks won by a certain card, multiplied by 10. So a right bauer expects to, on average, boost the number of tricks you win by 1.2, while a trump king expects to boost your total by 0.5. (the reason the right bauer has a value greater than 1 is because, in addition to being guaranteed to win a trick, it can also increase your chances of winning other tricks by drawing out opponents' trump cards).
 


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
            return 9;
        }
        if(c.getSuit() == trump){
            return c.trumpRank();
        }
        if(c.isAceOff(trump)){
            return 6;
        }
        if(c.isKingOff(trump)){
            return 2;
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
            return 7;
        }
        if (rank == 'K'){
            return 5;
        }
        if (rank == '4'){
            return 6;
        }
        return 3;
    }


This gives us a general framework for judging our chances of winning a round with a given suit as trump. Deciding what value makes it worth pulling the trigger on a trump call is a tricky question.