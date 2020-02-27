## Task 4.4 - BMI

### Description
This program will ask the user to enter either imperial or metric measurements, and then let the user enter their height and weight to calculate their BMI.

### Use Case Diagram
![image](https://user-images.githubusercontent.com/58303547/75382797-1876bd00-58d3-11ea-8db5-d70bb1c2caea.png)

**Choose Measurement Type**: The method asks the user what measurement type they would like to use to calculate their BMI.

**Convert to Metric**: This will convert the details entered by the user into Metric.

**Convert to Imperial**: This will convert the details entered by the user into Imperial.

**Get Details**: This method asks the user to enter their height and weight.
### Class Diagram
![image](https://user-images.githubusercontent.com/58303547/75379382-304b4280-58cd-11ea-98e1-cef937d748e0.png)

### Screen Shots
![image](https://user-images.githubusercontent.com/58303547/75279077-e007ae00-5802-11ea-8b0b-fa0974185dd6.png)
![image](https://user-images.githubusercontent.com/58303547/75279175-0d545c00-5803-11ea-8d3a-2a394527dc98.png)

### Testing
| Test                    | Data               | Expected                                        | Actual                                                        | Comments                           |
|-------------------------|--------------------|-------------------------------------------------|---------------------------------------------------------------|------------------------------------|
| Choose Measurement Type | Metric             | Calculate BMI using KG/Meters                   | Calculate BMI using KG/Meters                                 | Works Well                         |
| Choose Measurement Type | Imperial           | Calculate BMI using Pounds/Inches               | Calculate BMI using Pounds/Inches                             | Works Well                         |
| Metric                  | 100KG 10Meters     | 25 Bmi 18.5 up to 25. Desirable Weigth for size | 25 Bmi 18.5 up to 25. Desirable Weigth for size               | Works Well                         |
| Imperial                | 170Pounds 72Inches | 23 Bmi 18.5 up to 25. Desirable Weigth for size | 23.0536265432099 Bmi 18.5 up to 25. Desirable Weigth for size | Works Well too many decimal points |
### Success Evaluation
The program can calculate BMI using Imperial or metric, depending on what the user chooses, it can also display decimal places as it is a double, but may display too many as it isn't limited. It will also crash if the user enters anything other than digits.