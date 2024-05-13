# App02: Body Mass Index Calculator
## Description

todo: replace Web screenshots


Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

**Features Included:**

-output a heading and intro explaining the app

-prompt the user to enter their weight and height

-allows users a choice of imperial and metric units

-weight in stones and pounds, height in feet and inches 

-weight in Kilograms, height in metres

-calculates and displays the users BMI Value

-Outputs the WHO (World Health Organisation) weight status

-code added to choose between different apps

-displays the BAME message to explain extra risks

-error checking/messages for invalid entries

-a mobile phone / web version of the application


| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |


![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Design
### UML Activity Diagram


![image](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/0e15bf53-fb20-45a8-981d-6a2c660067cd)


### UML Class Diagram
version 1:
![devenv_Kp4ZnlU4WV](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/f5664a82-a7d3-4e91-ba68-dbb282fa6a4c)

version 2:
![devenv_ANibJ8WZv9](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/f3ccd396-025b-4025-9c26-b2a9704cd3c0)
## Testing
###
 Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    


![BMI Calculator](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Console-BMI.jpg)    

### Web Screen Shots     

![chrome_Gsr9sOQjy6](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/0efeccb7-fe47-40ab-b55b-f84170d044e1)


![chrome_Y8SjsFZSpl](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/8abf99b5-bbd7-43ff-89a5-7a71c7dd4ba7)

![chrome_EcYqIJAsYJ](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/155b6c22-f66b-4fdd-b3f7-27093b5527f4)
 
    
![chrome_SnUf7j7dbv](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/c773d984-7113-40e5-a8c4-72d69561290f)

### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

![Visual Studio Tests](https://github.com/kaleemshah21/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02-Test-SS-VSTEST.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test        | Data Entered                        | Expected Result | Actual Result | Comments |
|:-------:|----------------------|------------------------------------|------------------|---------------|----------|
| 01      | Underweight min      | height = 1.625, weight = 45.5       | BMI = 17.23      | 17.23         | OK       |
| 02      | Underweight max      | height = 1.625, weight = 47.1       | BMI = 17.84      | 17.84         | OK       |
| 03      | Normal weight        | height = 1.75, weight = 60.0        | BMI = 19.59      | 19.59         | OK       |
| 04      | Overweight           | height = 1.80, weight = 70.0        | BMI = 21.60      | 21.60         | OK       |
| 05      | Normal weight        | height = 1.65, weight = 55.0        | BMI = 20.20      | 20.20         | OK       |
| 06      | Obese                 | height = 1.70, weight = 80.0        | BMI = 27.68      | 27.68         | OK       |
| 07      | Underweight          | height = 1.55, weight = 50.0        | BMI = 20.81      | 20.81         | OK       |
| 08      | Overweight           | height = 1.90, weight = 85.0        | BMI = 23.55      | 23.55         | OK       |
| 09      | Overweight           | height = 1.60, weight = 65.0        | BMI = 25.39      | 25.39         | OK       |
| 10      | Overweight           | height = 1.85, weight = 75.0        | BMI = 21.91      | 21.91         | OK       |
| 11      | Normal weight        | height = 1.68, weight = 58.0        | BMI = 20.55      | 20.55         | OK       |
| 12      | Obese                 | height = 1.95, weight = 90.0        | BMI = 23.67      | 23.67         | OK       |
| 13      | Underweight min      | stones = 7, pounds = 10, feet = 5, inches = 8 | BMI = 16.42  | 16.42         | OK       |
| 14      | Underweight max      | stones = 8, pounds = 0, feet = 6, inches = 0 | BMI = 15.19  | 15.19         | OK       |
| 15      | Normal weight        | stones = 10, pounds = 5, feet = 5, inches = 10 | BMI = 20.80 | 20.80         | OK       |
| 16      | Overweight           | stones = 12, pounds = 8, feet = 6, inches = 2 | BMI = 22.59 | 22.59         | OK       |
| 17      | Obese                 | stones = 14, pounds = 0, feet = 5, inches = 5 | BMI = 32.61 | 32.61         | OK       |
| 18      | Underweight          | stones = 9, pounds = 12, feet = 5, inches = 11 | BMI = 19.24 | 19.24         | OK       |
| 19      | Overweight           | stones = 11, pounds = 5, feet = 6, inches = 3 | BMI = 19.87 | 19.87         | OK       |
| 20      | Obese                 | stones = 13, pounds = 9, feet = 5, inches = 9 | BMI = 28.20 | 28.20         | OK       |
| 21      | Underweight          | stones = 8, pounds = 14, feet = 5, inches = 6 | BMI = 20.33 | 20.33         | OK       |
| 22      | Obese                 | stones = 15, pounds = 3, feet = 6, inches = 0 | BMI = 28.88 | 28.88         | OK       |
| 23      | Normal weight        | stones = 10, pounds = 0, feet = 5, inches = 3 | BMI = 24.80 | 24.80         | OK       |
| 24      | Obese                 | stones = 16, pounds = 6, feet = 6, inches = 6 | BMI = 26.58 | 26.58         | OK       |

next 24 tests, these test the bounds of all classes
the tests below are to 2dp because my calculator calculates more accurately, e.g. if bmi is 17 then my calculator might give 17.23

| Test Number | Proposed Test | Data Entered             | Expected Result | Actual Result | Comments  |
|-------------|---------------|--------------------------|-----------------|---------------|-----------|
| 1           | Underweight   | Metres: 1.625, Kilos: 45.5 | 17.23           | 17.23         | OK        |
| 2           | Underweight   | Metres: 1.625, Kilos: 47.1 | 17.84           | 17.84         | OK        |
| 3           | Normal   | Metres: 1.625, Kilos: 50.0 | 18.93           | 18.93         | OK        |
| 4           | Normal        | Metres: 1.625, Kilos: 65.9 | 24.96           | 24.96         | OK        |
| 5           | Overweight    | Metres: 1.625, Kilos: 68.2 | 25.83           | 25.83         | OK        |
| 6           | overweight | Metres: 1.625, Kilos: 77.3 | 29.27           | 29.27         | OK        |
| 7           | Obese Class I | Metres: 1.625, Kilos: 79.5 | 30.11           | 30.11         | OK        |
| 8           | Obese Class I| Metres: 1.625, Kilos: 90.9 | 34.42           | 34.42         | OK        |
| 9           | Obese Class II| Metres: 1.625, Kilos: 93.2 | 35.29           | 35.29         | OK        |
| 10          | Obese Class II| Metres: 1.625, Kilos: 104.3| 39.50           | 39.50         | OK        |
| 11          | Obese Class III| Metres: 1.625, Kilos: 108.9| 41.24           | 41.24         | OK        |
| 12          | Obese Class III| Metres: 1.625, Kilos: 200| 75.74          | 75.74         | OK        |
| 13          | Underweight   | Stones: 7, Pounds: 2, Feet: 5, Inches: 3 | 17.23 | 17.23         | OK        |
| 14          | Underweight   | Stones: 7, Pounds: 5, Feet: 5, Inches: 3 | 18.03 | 18.03         | OK        |
| 15          | Normal   | Stones: 7, Pounds: 10, Feet: 5, Inches: 3 | 18.73 | 18.73         | OK        |
| 16          | overweight        | Stones: 10, Pounds: 6, Feet: 5, Inches: 3 | 25.86 | 25.86         | OK        |
| 17          | Overweight    | Stones: 11, Pounds: 2, Feet: 5, Inches: 3 | 27.63 | 27.63         | OK        |
| 18          | Obese Class I | Stones: 12, Pounds: 3, Feet: 5, Inches: 3 | 30.29 | 30.29         | OK        |
| 19          | Obese Class I | Stones: 12, Pounds: 7, Feet: 5, Inches: 3 | 31.00 | 31.00         | OK        |
| 20          | Obese Class I| Stones: 12, Pounds: 13, Feet: 5, Inches: 3| 32.06 | 32.06         | OK        |
| 21          | Obese Class I| Stones: 13, Pounds: 1, Feet: 5, Inches: 3 | 32.42 | 32.42         | OK        |
| 22          | Obese Class II| Stones: 14, Pounds: 11, Feet: 5, Inches: 3| 36.67 | 36.67         | OK        |
| 23          | Obese Class II| Stones: 15, Pounds: 6, Feet: 5, Inches: 3 | 38.26 | 38.26         | OK        |
| 24          | Underweight   | Stones: 6, Pounds: 6, Feet: 5, Inches: 3 | 15.94 | 15.94         | OK        |


the unit tests below are the same tests as the above 24 blackbox tests which can be seen in the code, under testprojects1 folder

![Screenshot 2024-02-13 141903](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/75f5e6a3-a8b7-4583-abbc-41c4757c4357)


### Black Box for Invalid Entries
| Test No | Proposed Test        | Data Entered                        | Expected Result | Actual Result | Comments |
|:-------:|----------------------|------------------------------------|------------------|---------------|----------|
| 01      | Weight too low     | weight = 9kg      | Error message and retry      | Error message and retry         | OK       |
| 02      | Weight too High       |weight = 101 stone      | Error message and retry     | Error message and retry         | OK       |
| 03      | Height too low       | height = 0.4m        | Error message and retry     | Error message and retry       | OK       |
| 04      | Height too high          | height = 100ft       | Error message and retry     | Error message and retry       | OK       |
| 05     | invaid unit choice entered          | input = 4       | Error message and retry     | Error message and retry       | OK       |

![VsDebugConsole_hYTmUTmn4a](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/9fddeea9-0eca-4ed5-a742-b867752f8b08)

![VsDebugConsole_aEhr421fwp](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/a13bbba5-925c-4e4d-b3b4-43fc206cbf66)

![VsDebugConsole_AXRbEYhtQs](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/01a4c974-4ca2-4bc7-a771-c8f39803ea00)

![VsDebugConsole_bjTcnvEtY7](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/96d5c254-5425-46e3-84c8-f2af70bba2ea)

![VsDebugConsole_Hvm6IZRyRK](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/76ef9e86-c03c-4269-916e-e51ae9142b27)


## Evaluation
To conclude, the criteria that were initially set were met to a good standard, if I was given more time I would add the following features to improve upon the application: I would like to add graphical visualisation to help the users track their progress, I would also like to allow the users to define custom BMI categories to help meet their specific health guidelines and make the application more personalised. Goal setting would also be a great feature to allow users to enter their goals and keep track, I would also like to add profiles for different users and a saving feature to save their measurements over time to again track their performance. The final feature I would add is real time calculation on the web app so that if the user types part of a number it calculates as they type.