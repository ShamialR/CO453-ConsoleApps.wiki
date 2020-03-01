## Task 5.5 - Traffic Sorting

### Description
This program shows a list of the hour of the day, how many cars passed in that hour, what percentage of the total day's cars that hour equals to, the total amount of traffic and the hour that has the most traffic using data entered by the user

### Use Case Diagram
![image](https://user-images.githubusercontent.com/58303547/75626232-c6c57f80-5bbd-11ea-9e27-a25ae3382eec.png)

**Get Traffic Count**: This will ask the user for the traffic count within the hour that is displayed.

**Calculate Percentage**: This will work out the percentage using the data entered by the user.

### Class Diagram
![image](https://user-images.githubusercontent.com/58303547/75381565-dba9c680-58d0-11ea-95c9-ef1594051f74.png)

### Screen Shots
![image](https://user-images.githubusercontent.com/58303547/75280639-b8feab80-5805-11ea-805b-2e1a01c87099.png)
![image](https://user-images.githubusercontent.com/58303547/75280709-e0ee0f00-5805-11ea-8521-7b928cec39c5.png)

### Testing
| Test           | Data | Expected            | Actual              | Comments   |
|----------------|------|---------------------|---------------------|------------|
| Traffic Hour 1 | 100  | Hour 1 100 Cars 20% | Hour 1 100 Cars 20% | Works Well |
| Traffic Hour 2 | 200  | Hour 2 200 Cars 40% | Hour 2 200 Cars 40% | Works Well |
| Traffic Hour 3 | 50   | Hour 3 50 Cars 10%  | Hour 3 50 Cars 10%  | Works Well |
| Traffic Hour 4 | 10   | Hour 4 10 Cars 2%   | Hour 4 10 Cars 2%   | Works Well |

### Success Evaluation
This program can, using the number of traffic within that hour, calculate the percentage of traffic that passed through in that hour, showing the user which hour had the most traffic after a day of entering traffic count per hour. If you don't enter a number at the moment the program will crash, and the program currently shows percentages to around 14 decimal places, which is way too much and should be capped.