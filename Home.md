## Video Link
https://youtu.be/K9SuvLSPzFo

## Team Members
*  Huiyuan Zhu - huiyuanz@student.unimelb.edu.au - 814303
*  Kaven Peng - kavenp@student.unimelb.edu.au - 696573
*  Yuan Gao - yuang5@student.unimelb.edu.au - 805741

## Pacman Agent System Analysis

### Techniques Introduction
During the development of the Pacman Agent System, we have tried two different methods: Monte-Carlo Tree Search(MCTS) and Expectimax. MCTS is an online analysis algorithm. It can help Pacman to make better decisions based on heuristic search results. Expectimax search would choose actions that can maximize the average score of the game. Since the uncertainty of opponents' movement and the changeable layout of the game map, these two algorithms were chosen. Because they can dynamically learn after each step of Pacman agents. However, we finally decided to adopt MCTS in the final contest because of the stable performance of MCTS. **The tag of the Expectimax is "[second-technique-expectimax](https://gitlab.eng.unimelb.edu.au/huiyuanz/comp90054-pacman/tags/second-technique-expectimax)". It is in myTeam.py**

#### MCTS
##### Design Decision
###### Predefined Tree Depth
Due to the resource restriction, we need to compute the Monte-Carlo tree in 1 second so that the algorithm can determine the next action of Pacman agents. After several experiments, we found that the performance of the agents would be the best when the depth of the tree is 6. If the calculation of this 6-layer tree would run over 1 second, the depth would shrink to 5 or less.

###### Agents Roles
One agent is offensive and another one is defensive. 

###### Random Simulation 
To improve the efficiency of tree generation, legal actions would be randomly chosen when generating the simulation.

##### Challenges
###### Bunch of Features
Pacman agents should perform differently in different situation. According to experiments results, we finally listed nine features. They identify different circumstances for the pacman. However, They also improve the complexity of the reward calculation, especially increase the difficulty of debugging.  

###### Weights Adjustment 
For each feature, there are several weights for it based on various conditions. These weights would be added up when calculating reward. Sometimes, the adjustment of weights could not change the behavior of pacman agents, which is hard for the developer to obtain the optimal weights. 

##### Strengths
* The calculation of the Monte-Carlo tree is fast when the depth of the tree is restricted in our method. * Monte Carlo tree search can be interrupted at any time yielding the most promising move already found. 
* Detect and avoid corner when there are ghosts around.

##### Weaknesses
The agent may lose because of the random choice of action in the simulation.

##### Possible Improvements
If we have more time, we would reduce the number of features but with more optimized weights. Besides, some specific conditions. For example, the offensive agent acts too brave or greedy sometimes.

#### Expectimax (tried but not used) [second-technique-expectimax] tag on commit and in myTeam.py  
Using Expectimax algorithm to calculate each agent's expected utilities and run to depth 2 because of time constraints. Also used Hidden Markov Model to guess the most probable location of enemy agents. Use a high-level strategy evaluation function to determine what our agent's strategy is i.e. Attack, Defense, Run.

##### Assumptions  
Full knowledge of the map layout, but incomplete information on the enemy's position.

##### Strengths  
Allows dynamic switching of agent strategy according to overall game state. The main focus of the strategy switching here is based upon agent/attacker numbers advantage. So that when there is one attacker from the enemy team we switch to a 1 attack/1 defense strategy and the best part is that the closest agent to the attacker becomes the defender. Otherwise, if there are no attackers all our agents go on the attack and so on.

Another interesting strategy is to go on attack while being scared, since we are scared there is no point staying on our side where all we can do is run away our agent focuses on escaping to the enemies side so there is a possibility of recouping some points while scared.

##### Weaknesses  
Depth 2 search sometimes gets stuck in dead ends that are more than 2 steps in the future.
Against more defensive strategies, agents cannot break through and die more often so it opens up more opportunities for enemies.
Since this playstyle is more aggressive sometimes agents may be too greedy and lose points that could have been redeemed.

##### Possible Improvements  
Possibly create a more efficient evaluation function so that we can run a deeper search in the time constraints.
Create a more detailed strategy evaluation that includes features such as game time left, game score as well. (Current implementation only focuses on the number of enemy attackers and whether or not we are scared)

### Experiment Result Analysis  
|            | Competition between Methods |   Competition with the same enemy  |
|:----------:|-----------------------------|------------------------------------|
| MCTS       | win 6/10 total score: 90    | win 1/10 tie 4/10 total score: 11  |
| Expectimax | win 4/10 total score: 26    | win 3/10 tie 3/10 total score: 35  |

We tested two different methods fight against each other in random maps. Another competition for our two algorithms is to fight the same enemy which has good performance. The results of the two competitions are shown in the table above.  

From this table, we found that the win rate of MCTS is higher than Expectimax. Moreover, the total score of MCTS is three times higher than Expectimax. Another reason we gave up the Expectimax and chosen MCTS is that the performance of MCTS is more stable and we are more confident about it since it has a higher win rate and faster calculation speed. The calculation speed of Expectimax could be too slow to win. It may spend 6 to 7 minutes to play one game while MCTS only spend 2 to 3 minutes. It seems unreasonable if we pick Expectimax rather than MCTS.

The failure reason of MCTS mainly because the offensive agent was blocked by the enemy ghost because the agent wants to run away when it detects the ghost around it. Under this circumstance, the offensive agent cannot get any food. Whereas Expertimax would not only be blocked by the ghost but also occasionally be blocked by themselves, which sounds weird but an existing problem. That is why we thought MCTS is more stable.

When they compete with the same enemy, MCTS rarely won but the times of tie game is around half of the number of contests. The results for Expectimax is different. We noticed that Expectimax can win some points at the beginning but always lose at the end, which is interesting but frustrating. If we have more time, the offensive behavior of Expectimax can be improved. Then the win rate would be improved, too.

Thus, we finally choose MCTS to participate in the competition because of its fast calculation speed and stable performance.