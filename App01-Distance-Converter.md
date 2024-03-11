# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
5. Input a distance in feet and convert it to miles     
6. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres)
 9. Convert the from distance entered into the to distance using the selected units.
10. Output the distance in the to distance units.     
11. Output an error message when an invalid distance is entered
12. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter or
14. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
![brave_txSdZo0Tv5](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/be4ead69-0745-4baf-a9aa-ea77e7dfc70d)

### Class Diagram
![devenv_4irmqOBuFG](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/aecb1508-1b1c-476d-86d2-e2d36458c05d)



## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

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

*This screen shot needs replacing by the students own unit testing*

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
