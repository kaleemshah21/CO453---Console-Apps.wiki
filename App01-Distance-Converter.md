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

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| "Invalid Entry" & repeat | ok |
| 02 | Invalid distance | miles = -50 | Error Message & repeat | "Invalid Entry" & repeat | ok |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | "Invalid Entry, Please Re-Enter" & repeat |ok  |

![Unit Testing](https://github.com/kaleemshah21/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-Test-Screenshot-InvalidEntry.jpg)

## Evaluation
In conclusion, all the required criteria have been met including the web version, however if I was given more time, a few improvement that I would have made would be: adding more available units to be converted such as inches, kilometers, yards, in order to give the user a wider choice of conversions, I would also have liked to provide the user with roundng options to give the user a more customisable experience. In addition, I think a conversion history would be great so that the user can refer to previous conversions without having to redo the conversion, Custom conversion units would also be a nice feature to add to allow the user to define a custom unit for conversion. I would finally also like to add a way to go back in the console app program if the user chose the wrong unit instead of having to start the conversion from scratch again.
