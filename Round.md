# Round.java

The Round class contains almost all of the game flow logic not pertaining to Card comparison. Each round is represented as a Round object, which stores important information about the round as it progresses, such as the trump suit, which team called trump, and the number of tricks won by each team. It also keeps track of variables that vary by trick, such as the lead suit. The function playRound() acts as the hub function for a round of gameplay and is called by the Euchre class to initiate each round.

## Constructor
The Round constructor takes in the list of players, in order, starting with the player to the left of the dealer.

## playRound()
The play function starts out by shuffling the deck and dealing five cards to each player. Then, the first round of trump calling is initiated. If necessary, a second round takes place. After trump is called, the playTrick() function is run five times. After all five tricks are over, determineTrickWinner() determines the winner and how many points they get. This value is returned to the Euchre class, which updates the score and starts a new round if necessary.

    /**
     * hub function that is called by the Euchre class to play a round
     * @return the number of points that were scored this round (number will be negative if blue wins)
     * @throws InterruptedException
     */
    public int playRound() throws InterruptedException {
        shuffleAndDeal();
        if(!firstRoundTrump()){
            System.out.println();
            Thread.sleep(1000);
            secondRoundTrump();
        }
        Thread.sleep(1000);
        System.out.println();
        int starter = 0;
        for(int i = 0; i < 5; i++) {
            System.out.println("Trick " + (i+1) + ": \n");
            Thread.sleep(1000);
           starter = playTrick(starter);
           trick.clear();
        }
        return determineRoundWinner();
    }
