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

As the win rate of MegaBot should be higher against Xelnaga, we ran a longer tournament with only MegaBot and its portfolio members (Skynet, Xelnaga, and NUSbot).




