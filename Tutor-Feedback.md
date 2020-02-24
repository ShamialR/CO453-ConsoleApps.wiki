# Task 4.1 Distance Converter
| Reason| Deductions| Mark| Comment |
|---|:-:|:-:|:-:
| Documentation  |  0 |  5.0 | Not Needed |
| Block Comments  |  0 |  5.0 | Good commenting |
| Poor Names  | -2.5  | 2.5   | MTF, FTM, Num, private attributes and parameters start with small letter  |
| Poor Layout  | 0  | 2.5  | Excellent Layout  |
| Poor Structure  | 0  | 2.5  | See comments below  |
| Code Not Working  | 0  | 2.5  | Code works fully  |

You need to change some names to get full marks.  Please select a name, right click and use the rename menu option as that refactors the name wherever it occurs.  No abbreviations please, unless very commonly accepted.  Private attributes and parameters should use camel case (start with small letter.  You have till the deadline to change this.  ** DistanceConverterBoth ** is too long, as when referenced it will be DistanceConverter.DistanceConverterBoth(), also it does not start with a verb.  All methods should start with a verb.

I am giving you full marks for the structure of this program even though there are a number of ways that this program should be improved. I am impressed that you understand coding sufficiently to re-structure it, but you have not structured it in the best way.  What is in the handout is not a good guide to best practice.
<br/>

You have not followed the principle of **separation of concerns** and your code is not re-usable because of it.
For example if I ask you to refactor this program so that it has a web page interface or as a windows form you will have to delete half the code in the DistanceConverter class as it is the user interface and is firmly tied to a console interface. Please look at the link from my website
[Architectural Principles](https://docs.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)
<br/>

Another key job skill is **test driven development** or unit testing.  In this a test class is written first, then the actual class that is being tested.  The test class would be in another project (which can be in the same solution) so that there is a clean separation of code that is there solely for testing purposes, and code that is there for the user to use.

This example was simple enough so that only the two methods that do the conversion should be in the Converter class, and the rest should be in the test method in the main program.  If you want to have an interface class that puts up a menu, asks the user to choose and then does a conversion that would be even better.

However I am aware that you have not been taught test driven development or architectural principles, but please in future try to split user interface from the simple operations of the target class otherwise I will reduce your marks.

