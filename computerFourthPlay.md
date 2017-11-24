# Playing last
Playing the last card of a trick is actually the best position to be in, since you get to see what everyone else plays first. As such, deciding which card to play from the four-spot is simple: if your opponent is winning the trick but you can top them, do so at the lowest possible cost. Otherwise, throw out your worst card. Here is the function:

    /**
     * method for CPU to decided which card to play as the last card of the trick
     * @param lead the lead suit
     * @param trick the cards that have been played so far
     * @param trump the trump suit
     * @return the card to be played
     */
    private Card computerFourthPlay(char lead, ArrayList<Card> trick, char trump) {
        if (!isWinning(lead, trick, trump) && canWin(lead, trick, trump)){
            return worstWinner(lead, trick, trump);
        }
        return getWorst(eligible, trump, lead);
    }

## But what if...
I have seen some people argue that there are many situations where, even if you could win a trick for your team on the last play, you should give it up and save your best for later tricks. I believe that this strategy is flawed 99.9% of the time and is simply an example of overthinking a simple situation. Euchre is a game of conservative play and waiting for the right time to strike, **when you are playing from the first three seats**, but everything changes for the simpler when you are the fourth play. Leading off with a trump queen is a bad move because 90% of the time it will get topped. But taking a trick with a trump queen on the last play works 100% of the time. Though it may feel inefficient to use a trump ace or left bauer to top 3 off-suit cards, you are still winning a trick that your team would have otherwise lost. There is no way you can win two tricks with one card, so that has to be viewed as a win. The only situation in which I would consider passing up a chance to take a trick on the last play would be if:
1. my only option would be to play the right bauer
2. it was the first trick of the round
3. I would potentially be able to use that card later on to draw trump and open up another card in my hand (likely an Ace-off) to win another trick.

