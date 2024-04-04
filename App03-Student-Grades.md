# App03: Student Marks
# TODO RETAKE SCREENSHOTS WITH UNIQUE STUDENT NAMES
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
## Basic Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
## Advanced Features
4. Calculate and display the mean mark, the minimum mark and the maximum mark
5. Calculate and display a grade profile (the percentage of students obtaining each grade)     
## Outstanding Features
6. A Mobile phone version of the App which can save, open and edit the student and their marks
7. Add code to display the student grades as a pie chart.

[Adding Student Marks in a Web Page](https://www.youtube.com/watch?v=c5IdbdZGIbg&ab_channel=DerekPeacock)     

[Adding a Google Chart to the Web Version](https://github.com/BNU-CO453/ConsoleApps15/wiki/Adding-Google-Charts)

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
*Screen shots to be inserted by the student, should include examples of each of the 3 output methods using a unique list of student names*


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

## Evaluation


all in all I am very happy with how the program turned out, it adheres to all the  criteria that was initially set before development, however there are definitely ways in which it could be improved such as: adding a function to have individual student profiles within the application, allowing tutors to track and manage each student's academic progress, there could also be a grade prediction based on previous results and statistics to give a bit of an insight to the tutor. A parent portal would be good to allow parents to keep track of their students grades. It would also be better if the program allowed the tutor to change and edit the grade boundaries so that it can be used in any exam.
