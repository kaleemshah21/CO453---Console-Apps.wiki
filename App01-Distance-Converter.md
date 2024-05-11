# App01: Distance Converter
## Description
TODO: 4 MORE SCREENSHOTS OF DISTANCE CONVERTER CONSOLE AND WEB APP VERSION AND VALID BLACKBOX TEST SCREENSHOTS

This App allows the user to convert distances measured in one unit to distance in another unit, for example it will convert the distance measured in miles to the same distance in meters

**Features Include:**

Output a heading with the name of the application and programmers

The input and output should accept numbers that include the decimal point.     

Prompt the user to select which unit to convert from (Miles, Feet or Metres)

Prompt the user to select which unit to convert to (Miles, feet or Metres)

Convert the from distance entered into the to distance using the selected units.

Output the distance in the to distance units.     

Output an error message when an invalid distance is entered

Output an error message when an invalid unit choice is entered

A Mobile Phone App version of the distance converter


## UML Design
### Activity Diagram
![brave_txSdZo0Tv5](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/be4ead69-0745-4baf-a9aa-ea77e7dfc70d)

![brave_Us2jneHf0w](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/6e3792f8-23b6-4ddf-a4d5-29ec5e54e217)


### Class Diagram
![devenv_4irmqOBuFG](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/aecb1508-1b1c-476d-86d2-e2d36458c05d)



## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data

![Screen Shot](https://github.com/kaleemshah21/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-Test.jpg)
### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
![Screen Shot](https://github.com/kaleemshah21/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-Test-Screenshot02.jpg)

### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.

![Screen Shot](https://github.com/kaleemshah21/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-Test-Screenshot03.jpg)
### Screen Shot 4
Screen shots showing that the outstanding features are working

![Screen Shot](https://github.com/kaleemshah21/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-Test-Screenshot04.jpg)



## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](https://github.com/kaleemshah21/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-Test-Screenshot-VSTest.jpg)

![chrome_I56VVoAmtS](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/5072e3df-cf5f-4d4b-9016-a9ba9d031a37)

![chrome_Gsr9sOQjy6](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/0a72b0bf-66d7-4d19-ac04-1fbe87d9ab4f)

![chrome_p0FqFy24Qv](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/4858b256-0e2c-4128-8a1c-88639117ab00)

![chrome_XplfwpCsOa](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/75161f10-18cc-42db-bdf5-253e22c40c25)

![chrome_93VfhyJNKG](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/5b51bc08-5f86-465e-ba64-c51e3bcfbaf3)

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 | ok|
| 02 | Miles to Feet | miles = 2.0 | 10560 | 10560 |ok |
| 03 | Feet to Miles | feet = 5280 | 1.0 | 1.0 | ok|
| 04 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | ok|
| 05 | Miles to Metres | miles = 1.0 | 1609.34 | 1609.34 | ok|
| 06 | Miles to Metres | miles = 2.0 | 3218.68 | 3218.68 | ok|
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1.0 |ok |
| 08 | Metres to Miles| metres = 3218.69 | 2.0 | 2.0 |ok |
| 09 | Metres to Feet | metres = 1.0 | 3.28084 | 3.28084 | ok|
| 10 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 |ok |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 | 1.0 | ok|
| 12 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0 |ok |


![test1](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/6ba2ed26-7dbb-491a-af06-cf76c6f51753)

![Screenshot 2024-05-10 105207](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/4aab03a8-c355-40d7-80cf-42b75ca2444a)

![Screenshot 2024-05-10 105250](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/153a5d38-ca1d-4a37-b6c5-dd6d587c4c6b)

![Screenshot 2024-05-10 105405](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/49260d13-ccad-4708-b469-fd9ebd7b8de6)

![Screenshot 2024-05-10 105452](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/7087879c-9552-471e-8769-35114625200f)

![Screenshot 2024-05-10 105546](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/e58641a8-7288-4ad4-b727-148d909e3a66)

![Screenshot 2024-05-10 104507](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/83638b62-53e5-4377-931c-c3e457beacc6)

![Screenshot 2024-05-10 104644](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/c2a4569f-0c4f-403d-a538-f0a730adba21)

![Screenshot 2024-05-10 104724](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/df54c280-b981-4b71-b32e-eb1f27e7c899)

![Screenshot 2024-05-10 104807](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/48fc0d70-50b6-4ac5-9775-ab7f1d2ca15f)

![Screenshot 2024-05-10 104847](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/a6ebe4f2-9677-430f-a169-26d091b784c6)

![Screenshot 2024-05-10 104939](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/cd4c9ddc-4b08-4761-bbc1-2f4044ebe3f1)







### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| "Invalid Entry" & repeat | ok |
| 02 | Invalid distance | miles = -50 | Error Message & repeat | "Invalid Entry" & repeat | ok |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | "Invalid Entry, Please Re-Enter" & repeat |ok  |

![Unit Testing](https://github.com/kaleemshah21/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-Test-Screenshot-InvalidEntry.jpg)

## Evaluation
In conclusion, all the required criteria have been met including the web version, however if I was given more time, a few improvement that I would have made would be: adding more available units to be converted such as inches, kilometers, yards, in order to give the user a wider choice of conversions, I would also have liked to provide the user with roundng options to give the user a more customisable experience. In addition, I think a conversion history would be great so that the user can refer to previous conversions without having to redo the conversion, Custom conversion units would also be a nice feature to add to allow the user to define a custom unit for conversion. I would finally also like to add a way to go back in the console app program if the user chose the wrong unit instead of having to start the conversion from scratch again.
