## Task 4.2 + 4.3 - Horror Story

### Description
This class will, using preset details or details entered manually by the user, write a short horror story.

### Use Case Diagram
![image](https://user-images.githubusercontent.com/58303547/75382673-d5b4e500-58d2-11ea-871d-edb7dcac7f5e.png)

**Choose Story Type**: This method allows the user to choose between the default story or manual story.

**Default**: This is the default option which can be chosen in Choose Story Type, it will enter default data into the story.

**Manual**: This option allows the user to manually enter data that will be a part of the story.

**Get Details**: This is where the user enters the data if they choose to manually write the story by adding their own parts.

**Check Gender**: Depending on the gender they enter in Get Details it will change he/she's.
### Class Diagram
![image](https://user-images.githubusercontent.com/58303547/75379230-f5490f00-58cc-11ea-9707-5f661b62f496.png)

### Screen Shots
![image](https://user-images.githubusercontent.com/58303547/75278820-7b4c5380-5802-11ea-8d00-39639df97efe.png)
![image](https://user-images.githubusercontent.com/58303547/75559301-1e87ad80-5a3b-11ea-9550-5f9a45f03231.png)
![image](https://user-images.githubusercontent.com/58303547/75558769-39a5ed80-5a3a-11ea-9479-606fa49fe82d.png)

### Testing
| Test            | Data          | Expected                                          | Actual                                            | Comments   |
|-----------------|---------------|---------------------------------------------------|---------------------------------------------------|------------|
| Get Details     | Name, Age     | Data Added to Story                               | Data Added to Story                               | Works Well |
| Get Details 2   | Weapon: Sword | Sword added to story                              | Sword added to story                              | Works well |
| Set Gender      | Male/Female   | He/She pronoun in story                           | He/She pronoun in story                           | Works Well |
| Write Chapter 1 | None          | Writes story based on data entered in Get Details | Writes story based on data entered in Get Details | Works Well |
| Write Chapter 1 | None          | Writes story based on data entered in Get Details | Writes story based on data entered in Get Details | Works Well |

### Success Evaluation
The program can write a story based on whatever is selected, be it default or manual, you can enter either letters or numbers