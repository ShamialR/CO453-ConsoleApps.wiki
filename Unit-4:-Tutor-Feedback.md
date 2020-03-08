# Task 4.1 Distance Converter (4.5)
| Reason| Deductions| Comment |
|---|:-:|---
| Documentation  |  0 | Good 
| Block Comments  |  0 | Good commenting 
| Poor Names  | 0  |   Good Naming 
| Poor Layout  | 0.5  | No separation between methods  
| Poor Structure  | 0  | No separation of UI  
| Code Not Working  | 0  | Code works fully  
## Comments
Almost perfect, but there is no separation between methods.

# Task 4.2 Book (4.5)
| Reason| Deductions| Comment |
|---|:-:|---
| Documentation  |  0 | Good 
| Block Comments  |  0 | Good commenting 
| Poor Names  | 0  |   Good Naming 
| Poor Layout  | 0.5  | No separation between methods  
| Poor Structure  | 0  | Good  
| Code Not Working  | 0  | Code works fully  

## Comments
Almost perfect, but there is no separation between methods.

# Task 4.3 Book (4.0)
| Reason| Deductions| Comment |
|---|:-:|---
| Documentation  |  0 | Poor use case diagram 
| Block Comments  |  0 | Good commenting 
| Poor Names  | 0  |   Good Naming 
| Poor Layout  | 0.5  | No separation between methods  
| Poor Structure  | 0  | Good  
| Code Not Working  | 0  | Code works fully 

## Comments
Your use case diagram does not match your code.  Use case names should usually be two words, the first word is a verb.  They should match your method names

# Task 4.4 BMI Calculator (4.5)
| Reason| Deductions| Comment |
|---|:-:|:-:
| Documentation  |  -0.5 |  Missing use case and Testing incomplete|
| Block Comments  |  0 | Good commenting |
| Poor Names  | 0  |  Good Naming |
| Poor Layout  | 0  |  Excellent Layout  |
| Poor Structure  | 0  | No separation of UI  |
| Code Not Working  | 0  |  Code works fully  |

# General Comments

Your code on the whole is very readable with good layout, but you must be careful over following the Microsoft Naming convention.  You could try for a better separation between the test code, the user interface and the class with the main functionality.  You should also make more use of general purpose input/output methods and avoid repeated code.

I am giving you full marks for the structure of this program (Task 4.1) even though there are a number of ways that this program should be improved. I am impressed that you understand coding sufficiently to re-structure it, but you have not structured it in the best way.  What is in the handout is not a good guide to best practice.
<br/>

You have not followed the principle of **separation of concerns** and your code is not re-usable because of it.
For example if I ask you to refactor this program so that it has a web page interface or as a windows form you will have to delete half the code in the DistanceConverter class as it is the user interface and is firmly tied to a console interface. Please look at the link from my website
[Architectural Principles](https://docs.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)
<br/>

Another key job skill is **test driven development** or unit testing.  In this a test class is written first, then the actual class that is being tested.  The test class would be in another project (which can be in the same solution) so that there is a clean separation of code that is there solely for testing purposes, and code that is there for the user to use.

This example was simple enough so that only the two methods that do the conversion should be in the Converter class, and the rest should be in the test method in the main program.  If you want to have an interface class that puts up a menu, asks the user to choose and then does a conversion that would be even better.

However I am aware that you have not been taught test driven development or architectural principles, but please in future try to split user interface from the simple operations of the target class otherwise I will reduce your marks.

