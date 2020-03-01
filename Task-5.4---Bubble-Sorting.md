## Task 5.4 - Bubble Sorting

### Description
This program will sort numbers or words entered by the user, it will sort numbers from lowest to highest and sort words alphabetically.

### Use Case Diagram
![image](https://user-images.githubusercontent.com/58303547/75382954-61c70c80-58d3-11ea-8ea7-85b6b17638b1.png)

**Choose Sort Type**: This method lets the user choose if they want to sort numbers in order or sort words/names alphabetically.

**Sort Numbers**: This will sort numbers in order of lowest to highest.

**Sort Names**: This method will sort word/names alphabetically.

**Get Details**: This will ask the user to enter the numbers or words they want to be sorted.
### Class Diagram
![image](https://user-images.githubusercontent.com/58303547/75381396-94bbd100-58d0-11ea-930f-6ab9da5aca43.png)

### Screen Shots
![image](https://user-images.githubusercontent.com/58303547/75470837-356dc780-5989-11ea-8987-42ed4bef8f57.png)
![image](https://user-images.githubusercontent.com/58303547/75280267-0a5a6b00-5805-11ea-8320-39dca5daed75.png)
![image](https://user-images.githubusercontent.com/58303547/75280320-1d6d3b00-5805-11ea-8cc4-4b7a3cd99463.png)
![image](https://user-images.githubusercontent.com/58303547/75470421-8e892b80-5988-11ea-91cc-7147f4a5d255.png)
![image](https://user-images.githubusercontent.com/58303547/75470689-f475b300-5988-11ea-9fa6-891f7d75491a.png)

### Testing
| Test         | Data | Expected                                                                 | Actual           | Comments   |
|--------------|------|--------------------------------------------------------------------------|------------------|------------|
| Sort Numbers | 1    | This will be displayed at the top As it's the smallest number            | Displayed First  | Works Well |
| Sort Numbers | 2    | This will be displayed second As it is larger than 1                     | Displayed Second | Works Well |
| Sort Names   | Alan | Will be at the top of the list as it is the only name that starts with A | Displayed First  | Works Well |
| Sort Names   | Ben  | Will be second on the list as it  follows a name beginning with A        | Displayed Second | Works Well |

### Success Evaluation
This program can allow the user to manually enter an assortment of numbers, these numbers can't be decimal places, and if a word is entered it will crash. Currently, there is no method to sort names alphabetically.