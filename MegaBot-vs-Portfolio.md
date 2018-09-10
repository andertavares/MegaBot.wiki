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

Overall, MegaBot selected Xelnaga more than Skynet against Xelnaga. We divided the tournament in three parts of 180 rounds each, to see how the selection policy evolved along the tournament, as shown below:

```
--- Round: 1 to 180 ---
Opponent:  Xelnaga
Sub-bot		times	wins	loss	disq.	not st.	timeouts
Xelnaga   	133	61	64	8	0	20
Skynet    	30	8	20	2	0	3
NUSBot    	17	0	14	0	3	2
TOTAL		180	69	98	10	3	25

--- Round: 181 to 360 ---
Opponent:  Xelnaga
Sub-bot		times	wins	loss	disq.	not st.	timeouts
Xelnaga   	125	48	63	14	0	21
Skynet    	34	9	23	2	0	2
NUSBot    	21	0	17	1	3	3
TOTAL		180	57	103	17	3	26

--- Round: 361 to 540 ---
Opponent:  Xelnaga
Sub-bot		times	wins	loss	disq.	not st.	timeouts
Skynet    	158	62	72	24	0	12
NUSBot    	22	1	18	0	3	1
TOTAL		180	63	90	24	3	13
```

Now, we can see that in the final part of the tournament, MegaBot selects Skynet more than anything else against Xelnaga. What is happening then, as Skynet consistently wins against Xelnaga when it is a standalone bot outside MegaBot?

# Root cause and solution

On the previous sections, we saw that MegaBot was not defeating Xelnaga, even though it was selecting Skynet and Skynet as a standalone bot outside MegaBot consistently defeats Xelnaga.

To find the root cause, let's take a look at Table 1 of the paper "[Rock, Paper, StarCraft: Strategy Selection in Real-Time Strategy Games](http://aaai.org/ocs/index.php/AIIDE/AIIDE16/paper/view/13998)". The Table shows the results of a StarCraft tournament among bots **with learning disabled**:

![Table 1 of Rock, Paper, StarCraft](https://user-images.githubusercontent.com/5452322/45317643-f9367500-b510-11e8-9cd3-e591699840d3.png)

Xelnaga defeats Skynet with learning disabled. In StarCraft AI tournaments, such as AIIDE 2016, however, **learning is enabled**.
By checking MegaBot's output folder, we verified that Skynet was not generating its output files and therefore was not learning when MegaBot selected it. 

MegaBot is a monolithic project that integrates its meta-reasoning module and the three sub-bots code in a single project. Skynet has an additional 'Competition' compile mode, which was probably not activated when we ported its code into MegaBot. Probably, it generates the output files respecting the tournament rules in this mode. Other possible causes might be errors we introduced when resolving naming conflicts among the different bots that are part of MegaBot's portfolio.

Our new project, [MetaBot](https://github.com/andertavares/MegaBot), uses the sub-bots' DLLs instead of integrating their code and compiling a monolithic bot. Under MetaBot, Skynet's learning capabilities work well. We then ran a new tournament between MetaBot and its portfolio members (which are the same as MegaBot: Skynet, Xelnaga, and NUSBot), with the following results:

![meta](https://user-images.githubusercontent.com/5452322/45318192-8a5a1b80-b512-11e8-8f72-2d1d2b9781af.png)

Now MetaBot (whose meta-reasoning is exactly the same as MegaBot) defeats Xelnaga, as expected. It wins fewer matches against Xelnaga than Skynet-standalone. This is understandable because MetaBot also selects its other bots and it takes some time to figure out that Skynet becomes a good choice against Xelnaga.

From now on, we'll be using MetaBot in StarCraft AI tournaments. Its meta-reasoning is exactly the same as MegaBot, with the advantage of using the sub-bots DLL rather than integrating everything into a monolithic project.
