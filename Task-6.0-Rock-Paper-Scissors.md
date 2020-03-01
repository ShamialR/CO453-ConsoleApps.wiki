## Project - Rock Paper Scissors

### Description
This program allows the user to play a rock paper scissors game against the computer, the computer will randomly pick between rock paper and scissors and the first to reach 20 points wins. Each win gets the user 2 points, draws get both the player and computer 1 point and a loss against the computer gives the computer 2 points.

### Use Case Diagram
![image](https://user-images.githubusercontent.com/58303547/75632757-5b989f00-5bf7-11ea-8792-3db05086a245.png)

**Get Player Name**: This will ask the user to enter their name.

**Get Rock, Paper or Scissors Choice**: This will allow the user to choose Rock, Paper or Scissors against the Computer

### Class Diagram
![image](https://user-images.githubusercontent.com/58303547/75381950-8f12bb00-58d1-11ea-9e33-ec59a8ef07f1.png)

### Screen Shots
![image](https://user-images.githubusercontent.com/58303547/75281267-e009ad00-5806-11ea-9d43-772b36ae52f2.png)
![image](https://user-images.githubusercontent.com/58303547/75281304-eef05f80-5806-11ea-8f11-0554f47594ee.png)
![image](https://user-images.githubusercontent.com/58303547/75281352-0c252e00-5807-11ea-989f-795caa189ead.png)
![image](https://user-images.githubusercontent.com/58303547/75281391-2232ee80-5807-11ea-9944-9e16cb3fab9a.png)
![image](https://user-images.githubusercontent.com/58303547/75281438-3545be80-5807-11ea-88f5-ab729c1fca41.png)

### Testing
| Test | Data                            | Expected                                           | Actual                                             | Comments   |
|------|---------------------------------|----------------------------------------------------|----------------------------------------------------|------------|
| Win  | Player = Rock, Comp = Scissors  | Player Picks Rock Comp picks Scissors Player Wins  | Player Picks Rock Comp picks Scissors Player Wins  | Works Well |
| Win  | Player = Paper, Comp = Rock     | Player Picks Paper Comp picks Rock Player Wins     | Player Picks Paper Comp picks Rock Player Wins     | Works Well |
| Win  | Player = Scissors, Comp = Paper | Player Picks Scissors Comp picks Paper Player Wins | Player Picks Scissors Comp picks Paper Player Wins | Works Well |
| Lose | Comp = Rock, Player = Scissors  | Comp Picks Rock Player picks Scissors Comp Wins    | Comp Picks Rock Player picks Scissors Comp Wins    | Works Well |
| Lose | Comp = Paper, Player= Rock      | Comp Picks Paper Player picks Rock Comp Wins       | Comp Picks Paper Player picks Rock Comp Wins       | Works Well |
| Lose | Comp = Scissors, Player= Paper  | Comp Picks Scissors Player picks Paper Comp Wins   | Comp Picks Scissors Player picks Paper Comp Wins   | Works Well |
| Draw | Player = Rock, Comp = Scissors  | Player Picks Rock Comp picks Rock DRAW             | Player Picks Rock Comp picks Rock DRAW             | Works Well |

### Success Evaluation
This program can run a Rock Paper Scissors game which the user can play against the computer. The user will first enter their names, then choose rock paper or scissors, depending on what the user chooses you can win or lose against the computer, you get 1 point for a draw and 2 for a win, the same is for the computer and the first to 20 points wins. However currently you can only enter rock, paper or scissors, if you enter anything else the program will crash, uppercase or lowercase doesn't matter though.