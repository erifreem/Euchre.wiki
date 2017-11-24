# Second Round Calls: More Options

First round trump calls are rarely a good move because you only have one option. However, in the second round you can pick any suit you want, other than the one that was offered in the first round. Perhaps more importantly, **your opponents also have more options, so passing in the second round gives your opponents the chance to call a suit that is very bad for you**. As such, trump calling should be much more liberal in the second round. The general rule is to call the best possible suit for you if it hits the 22 point benchmark. 

In general, if there is a suit that hits this benchmark, you should call it. There is an exception though, and that is if all three of the suits available work fairly well for you. If there is no "bad suit" for you, than there is no real reason to call, because no matter what happens you have a decent shot to win the round. This can happen if you have a hand with several Aces and Jacks. The algorithm will consider this to be the case if all three available suits score 15 or higher, but none score more than 27 (if one scores greater than 27, it will be called anyways since you are almost guaranteed to win with that suit).


Here is the function:

    /**
     * AI method for CPU to decide whether to call trump on the second round
     * @param suit the suit of the faceUp card
     * @return the suit being called trump, or the null character for a pass
     */
    public char trumpSecondRound(char suit) {
        int options[] = scoreSuits(suit);

       //if all suits work fairly well, pass
        if(allWorkWell(options)){
            return '\0';
        }

        //if the best suit scores 22 or greater, call that suit
        for(int i = 0; i < 4; i++){
            boolean call = true;
            if(options[i] < 20){
                call = false;
            }
            for(int j = i + 1; j < i + 4; j++) {
                if (options[i] < options[j % 4]) {
                    call = false;
                }
            }
            if(options[i] < 22){
                call = false;
            }
            if(call) {
                return call(i);
            }
        }

       //if none do, pass
        return '\0';
    }