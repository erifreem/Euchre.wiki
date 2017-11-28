# Card.java

Objects of the Card class are created to represent the 24 cards of the Euchre deck at the start of each round. A Card object scores two variables, suit and rank. The class functions allow for reasoning and comparison about Euchre cards.  Most of the methods in Card are merely used to control game flow logic, like determining which card wins a trick. A few functions, however, assist in computer AI decisions.

# Card Comparison
The most important function in the card class is compareCards(), which compares two cards and determines which one wins, given a trump suit and lead suit. It uses a helper function called getPower(), which ranks the value of a card given a trump and lead suit.


    /**
     * determines which of two cards wins, given a trump suit and lead suit
     * @param other the card to compare to
     * @param trump trump suit
     * @param lead lead suit
     * @return true if this card beats other
     */
     public boolean compareCards(Card other, char trump, char lead){
           boolean b = this.getPower(trump, lead) > other.getPower(trump, lead);
           return b;
     }

    /**
     * determines the value of a card, given a trump suit and lead suit
     * @param trump the trump suit
     * @param lead the lead suit
     * @return numeric value of the card
     */
    public int getPower(char trump, char lead) {
        if(this.isTrump(trump)){
            return this.trumpRank(trump);
        }
        if(this.suit == lead){
            return this.leadRank();
        }
        return 0;
    }

    /**
     * determines the value of a card, given that it is of the lead suit
     * @return numeric score for the card
     */
    private int leadRank() {
        if(this.rank == 'A'){
            return 6;
        }
        if(this.rank == 'K'){
            return 5;
        }
        if(this.rank == 'Q'){
            return 4;
        }
        if(this.rank == 'J'){
            return 3;
        }
        if(this.rank == 'T'){
            return 2;
        }
        return 1;
    }

    /**
     * determines the value of card, given that it is of the trump suit
     * @param trump the trump suit
     * @return numeric score for the card
     */
    private int trumpRank(char trump) {
        if(this.isRight(trump)){
            return 13;
        }
        if(this.isLeft(trump)){
            return 12;
        }
        if(this.rank == 'A'){
            return 11;
        }
        if(this.rank == 'K'){
            return 10;
        }
        if(this.rank == 'Q'){
            return 9;
        }
        if(this.rank == 'T'){
            return 8;
        }
        return 7;
    }