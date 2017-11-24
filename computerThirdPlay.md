# Third Play: The toughest decision

The third position is the toughest spot on the table to play from. Just like the second player, you're forced to follow the lead suit, and you have to worry about another opponent playing after you. So the strategy for playing third is similar to playing second. But there is one extra issue the third player has to worry about:  What if your partner is winning? From the fourth spot, if your partner is winning it is obvious to simply play your worst card and let them take the trick. But from the third spot, you have another opponent to worry about that could top your partner. This brings about one of the most interesting problems in Euchre: should you top your teammate to increase your chances of winning this trick, or save your valuable cards and hope they hold on?

In general, I believe the better option is to let your partner keep the lead. There are three possible scenarios that could transpire if you top your partner:

1.	The last player has a card that beats both you and your partner
2.	The last player doesn’t have a card to beat you or your partner
3.	The last player has a card that can beat your partner but not you

Situations 1 and 2 are both bad. In situation 1, your team loses two valuable cards and still doesn’t take a trick. In situation 2, your team does take the trick, but you wasted a valuable card you didn’t need to use. Situation 3 is good, because your play won the trick for your team. However, it is impossible to know when you make the play that situation 3 is indeed the situation you are in. So you should only do so if the probability of situation 3 occurring outweighs the risk of situation 2 or 1 occurring. In general, this is not the case, with two notable exceptions:

One situation where topping your teammate is appropriate is to take the lead with an off-suit Ace. Let’s say your teammate leads off with a Queen off-suit, and the second chair plays a Jack of that same suit. Your partner is winning, but the fourth chair can win with if they have the King of the lead suit. If you have the Ace of the lead suit, this is a good play. There is a decent chance this play will win the trick for your team. There is still risk, as scenario 1 will occur if chair four can’t follow suit and has a trump card, but the risk is much less when you are playing an off-suit card, because they are inherently less valuable. Losing an off-suit card to scenario one is much less damaging than losing a trump card.

The other exception is to play a low trump card when your partner is currently leading with a **non-Ace **off-suit card. This prevents the last player from being able to take the trick with the Ace. This is a risky play, because you could lose a trump card if the last player can't follow suit and has a higher trump, but this risk is worth it if you are only playing a nine or ten of trump. An Ace or Left Bauer, however, is simply to risky. These cards should rarely be played when they are not guaranteed to win.

One other scenario in which people might break tendency is to play the best remaining card, the topper. This is a good play from the second or third spot **if your team is currently losing the hand.** But if your partner already has the lead, you are investing too many valuable resources to invest into one trick. The topper is guaranteed to win whenever you do play it, so you should try to wait and play it when it will do a lot of damage like from the lead-off spot, or to top the second-best card. In this case, it is likely to simply win you a trick that your partner was going to take anyways. So this algorithm excludes this play.

***

When your partner is not winning, the decision algorithm becomes very similar to that of the second play. There are three positions in which we want to try to win the hand: If we can break the lead suit and play a trump, if we have an Ace of the lead suit, and if we have the topper. If none of these exist, we will play our worst possible card.

Here is the hub function:

    /**
     * determines what card a CPU will play from the third spot
     * @param lead the lead suit
     * @param trick cards played so far
     * @param trump the trump suit
     * @param played cards played earlier in the round
     * @return the card to be played
     */
    private Card computerThirdPlay(char lead, ArrayList<Card> trick, char trump, ArrayList<Card> played) {
        // if you can't win, play worst card
        if(!canWin(lead, trick, trump)){
            return getWorst(eligible, trump, lead);
        }

        //if your partner is winning, top them only with:
        // 1. an off-suit Ace
        // 2. a 9/10/Q of trump
        if(isWinning(lead, trick, trump)){
            Card leadCard = getLeader(trick, trump, lead);
            if(leadCard.isLead(lead, trump) && !leadCard.isAceOff(trump) && aceLead(lead, trick, lead) != null){
                return aceLead(lead, trick, lead);
            }
            if(leadCard.isLead(lead, trump) && !leadCard.isAceOff(trump) && breakLead(lead, trick, trump) != null){
                char s = breakLead(lead, trick, trump).getRank();
                if(s == 'T' || s == '9' || s == 'Q') {
                    return breakLead(lead, trick, trump);
                }
            }
            return getWorst(eligible, trump, lead);
        }

        Card potential;

        //if partner is losing, there are 3 possible plays:
        // 1. Ace of Lead Suit
        // 2. Break Lead Suit with Trump
        // 3. Play the Toppper
        potential = aceLead(lead, trick, trump);
        if(potential != null){
            return potential;
        }

        potential = breakLead(lead, trick, trump);
        if(potential != null){
            return potential;
        }

        potential = topper(trump, played);
        if(potential!= null){
            return potential;
        }

        //if none of these options exist, play worst card
         return getWorst(eligible, trump, lead);
        }