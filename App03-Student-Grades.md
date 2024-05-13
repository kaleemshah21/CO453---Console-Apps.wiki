# App03: Student Marks
## Description

This application will allow a tutor to enter a mark for each of a list of students, it will convert that mark into a grade, calculate statistics, grade profiles and display these statistics.

**The features included:**

-output and display an application heading

-input a single mark for each of at least 10 students

-display a list of students together with their mark and grade

-calculate statistics like mean mark, min mark

-calculate and display a grade profile



| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram
![brave_hVlDxno4Ym](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/2759262c-5103-4089-ad65-7269fa2575cf)

### UML: Class Diagram 
![devenv_YpoLsocGUp](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/deabe96f-e7ad-4b35-a1a6-3ac501f6b57a)

## Testing

### Console Screen Shot


![App03](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/05c782b1-de4d-4dd6-aebb-d6021ba44ff5)

![App03](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/3fd641fd-cd2c-4d96-ba51-f435d135bbf4)

![App03](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/657f5eb4-dea5-4f6d-8e1e-1f5c42e3e65a)

### Blackbox Testing

| Test NO | Proposed Test | Data Entered | Expected Result | Actual Result | COMMENTS |
|---------|---------------|--------------|------------------|---------------|----------|
|    1     |Entering a Mark for a student| 0 |program should accept the value | program accepts the value|  Ok        |
|    2     |Entering a Mark for a student| 50 |program should accept the value | program accepts the value|  Ok        |
|    3     |Entering a Mark for a student| 100 |program should accept the value | program accepts the value|  Ok        |
|    4     |Entering a Mark for a student| -20 |program should not accept the value | program does not accept value and asks for re entry|  Ok        |
|    5     |Entering a Mark for a student| 120 |program should not accept the value | program does not accept value and asks for re entry|  Ok        |
|    6     |Entering a Mark for a student| 66% |program should not accept the value | program does not accept value and asks for re entry|  Ok        |

![Screenshot 2024-03-01 100619](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/77a4eb1e-ce79-4fa1-bcd1-76f0e92b38e2)



### Results of Unit Testing

![devenv_5HonXWt713](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/081306c8-e484-4e26-a55c-04d3b1513640)

below are the results of unit testing including lower and upper bounds for each grade boundary

![devenv_KQzPk2fx8c](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/e44d75f5-9751-47a2-9772-b8f6a27e58dc)

## Evaluation


all in all I am very happy with how the program turned out, it adheres to all the  criteria that was initially set before development, however there are definitely ways in which it could be improved such as: adding a function to have individual student profiles within the application, allowing tutors to track and manage each student's academic progress, there could also be a grade prediction based on previous results and statistics to give a bit of an insight to the tutor. A parent portal would be good to allow parents to keep track of their students grades. It would also be better if the program allowed the tutor to change and edit the grade boundaries so that it can be used in any exam. Finally, a great feature would be to allow the tutor to leave feedback or notes on each students grade to easily give students feedback.
