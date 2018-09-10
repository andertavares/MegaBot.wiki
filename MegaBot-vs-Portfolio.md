# Portfolio
MegaBot activates one out of three bots to play a match in its behalf: the 2015 versions of Skynet, Xelnaga, and NUSbot.
MegaBot and all its portfolio members participated in AIIDE 2016 tournament. 

The next section describes their performance, and the following one presents a detailed study addressing an issue identified in that tournament.

# AIIDE 2016

AIIDE StarCraft AI tournament results are in https://www.cs.mun.ca/~dchurchill/starcraftaicomp/2016/. MegaBot placed 9th out of 21 competitors. Xelnaga, Skynet and NUSBot placed 12th, 13th and 15th, respectively. MegaBot thus outperformed each of its portfolio members, regarding the overall win rate.

Let's now analyze the results of direct confrontation among MegaBot and its portfolio members. The win rate of MegaBot against each member was:
- Xelnaga: 32.2% (29 out of 90 matches)
- Skynet: 77.8% (70 out of 90 matches)
- NUSBot: 91.1% (82 out of 90 matches)

MegaBot's win rate versus Xelnaga was surprisingly low. From the tournament results, note that Skynet defeats Xelnaga in 52 out of 90 matches, or 57.8% of them. MegaBot should have learned to select Skynet against Xelnaga, achieving a similar win rate. What happened then?

# Detailed analysis

As the win rate of MegaBot should be higher against Xelnaga, we ran a longer tournament with only MegaBot and its portfolio members (Skynet, Xelnaga, and NUSbot). A possible cause of the low win rate was that the number of matches in AIIDE 2016 tournament was insufficient for MegaBot to learn that Skynet was the best choice against Xelnaga.

Our longer tournament had 540 rounds. The image below shows the overall win rate and the specific win rate of each pairing of bots. 

![mb-vs-port](https://user-images.githubusercontent.com/5452322/45316685-2170a480-b50e-11e8-82d0-11f23df52e8b.png)

Again, MegaBot is unable to defeat Xelnaga directly. We then analyzed MegaBot's logs, to check whether MegaBot was selecting Skynet or something else against Xelnaga in each part of the tournament.

The Table below shows the number of times each choice was selected against Xelnaga, plus the number of wins, losses, disqualifications (due to crash or delays), matches not started (when the bot takes too long to connect to respond to the match beginning) and timeouts (when the match takes too long). The counts of wins and losses are not exact because MegaBot has no way of determining whether it has won or lost on a timeout (the tournament manager handles this). 

```
Opponent:  Xelnaga
Sub-bot		times	wins	loss	disq.	not st.	timeouts
Xelnaga   	258	109	127	22	0	41
Skynet    	222	79	115	28	0	17
NUSBot    	60	1	49	1	9	6
TOTAL		540	189	291	51	9	64
```

Overall, MegaBot selected Xelnaga more than Skynet against Xelnaga. We divided the tournament in three parts of 180 rounds each, to see how the selection policy evolved along the tournament. 



