# First Round: is this my best shot?

Each round starts with a card being turned face-up in front of the dealer. Then each player, starting with the player to the left of the dealer, gets a chance to either declare the suit of this face-up card to be trump, or pass. You cannot call any other suit trump during this first-round, only the suit of the face-up card is allowed. So how do you decide whether it is worth making the call?

During the first round, the right move is usually to pass. Remember, **calling is, by default.** You only want to do it when it's hands-down the best suit for you. During the first round, calling is doubly bad because your opponents can only call one suit. So, unlike in the second round, you don't have to worry about passing on a suit that would have been mediocre for you and watching your opponent call as suit that is terrible for you. **Having your opponent make a first-round call is _always_ better than making one yourself.** So you should only make a call in the first round if it is without a doubt the best possible suit and gives you a great chance to win.

But where exactly do you draw the line? I draw the line at 22. That is, a suit must score 22 points on the scoring scale discussed [here](https://github.com/erifreem/Euchre/wiki/Scoring-a-Hand). What does a score of 22 mean? 22 points is equivalent to an expected win total of 2.2 tricks. Simply put, this means that if a hand scores 22 with a given suit, you would expect to win at least 2 out of five tricks by yourself if that suit is trump, maybe even 3. That means you typically will just need your partner to scrape out 1 of the other 3 to win the round. If you assume that the odds of each of the other 3 players winning a given trick is split evenly, the odds of you winning the round is about 70%. This is an important benchmark, because you need to win at least 67% of the rounds in which you call trump to make a positive profit off these hands. 

So 22 is the baseline to call trump in the first round. However, what if there are two suits that would server you well? In this case, it is probably smart not to call, because while the face-up suit may be good, it is not hands-down the best suit available. As such, the algorithm will only call trump in the first round if it scores at least 6 points better than any other suit. 

Thus, the function for deciding a first round call boils down to two things: if the face-up suit scores at least 22, and scores 6 points better than any other suit, we call.

     /**
     * AI function for CPU player to decide whether to call trump on the first round
     * @param suit the facUp card's suit
     * @return true if CPU decides to call trump
     */
    public boolean trumpFirstRound(char suit) {
        if(scoreHand(suit) > 21 && handsDownTheBest('\0') == suit){
            return true;
        }
        return false;
    }