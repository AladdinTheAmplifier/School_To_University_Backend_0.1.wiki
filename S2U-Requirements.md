# Introduction
This document is intended to contain the whole list of requirements for the project. The document will take the modular approach and try to explain each module and its components in as much detail as possible.

## Module 1: Front Office
This module will contain all the features of the **Reception**.

Feature List
1. **Inquiry**: This feature allows the school to track various inquiries. It can be regarding admissions, vacancies, etc.
   * APIs to be created - Add, Update, List, Get by ID, Fetch by various filters.
2. **Inquiry History**: Mainly needed in the case of admission inquiries. This is used to keep track of the inquiry from the time it is made till admission happens. If admission doesn't happen, the school will get an idea as to where the flow broke down.
   * APIs to be created - Add, Update, List, Get by ID, Fetch by various filters.
3. **Call Log**: This feature allows the school to track various calls. It can be regarding admissions, vacancies, etc.
   * APIs to be created - Add, Update, List, Get by ID, Fetch by various filters.
4. **Visitors Log**: This feature allows the school to track visitors who have come to the school. It can be regarding admissions, vacancies, etc.
   * APIs to be created - Add, Update, List, Get by ID, Fetch by various filters.

`(More will be added in the future)`

***

## Module 2: Student
This module will contain all the features of the **Student**.

Feature List
1. **Student Details**: This feature allows the school to track student details. 
**Important:** Student ID will be used to map all other related features like class, academics, fees, etc.
   * APIs to be created - Add, Update, List, Get by ID, Fetch by various filters.

`(More will be added in the future)`

***
## Module 3: HR
This module will contain all the features of the **HR**. 
Need to have a Calendar layout here. Refer to below sample.
![Screenshot (125)](https://github.com/AladdinTheAmplifier/School_To_University_Backend_0.1/assets/128119379/dff10e97-08e1-407f-a4d9-6da1585df3b8)


Feature List
1. **Employee Details**: This feature allows the school to track employee details.
   * APIs to be created - Add, Update, List, Get by ID, Fetch by various filters.
   * Need to have multiple data that will be used for other places like leave, overtime, etc.
2. **Check-in/Check-out**: This feature allows the employees to check in and check out daily. 
   * APIs to be created - Add, Update, List, Get by ID, Fetch by various filters.
   * Monthly report generation to track data.
   * Incorporate geolocation to ensure that they don't punch in from any location other than the school.
3. **Leave Management**: This feature allows the employees to apply for leaves and see how many leaves they have left. 
   * APIs to be created - Add, Update, List, Get by ID, Fetch by various filters.
   * Consider having an approval mechanism with logging to keep track of leave applications and approvals.
   * Have a universal setting for the number of holidays per employee (Could be added to the employee details section).
4. **Payroll Calculation**: This feature allows HR to calculate the pay of a particular employee for the month. 
   * APIs to be created - Add, Update, List, Get by ID, Fetch by various filters.
   * Report generation.

`(More will be added in the future)`

***

## Module 4: Academics
This module will contain all the features of **Academics**. 

Feature List
1. **Student Attendance**: This feature allows the Class teacher to add/monitor student attendance. 
   * APIs to be created - Add, Update, List, Get by ID, Fetch by various filters.
   * Monthly attendance reports.
   * Yearly attendance reports.
2. **Promote Student**: This feature allows the teacher/principal to promote a student from one class to another. 
   * APIs to be created - Add, Update, List, Get by ID, Fetch by various filters.
   * **Auto Promotion criteria:** All subjects cleared, having more than 45% and 75% attendance.
   * **Manual Promotion:** Done by either the class teacher after approval from the principal or directly by the principal.
   * Reports on the number of students that were auto-promoted and manually promoted. 

`(More will be added in the future)`

***

## Module 5: Library
This module will contain all the features of **School Library**. 


`(More will be added in the future)`

***

## Module 6: Certificates
This module will contain all the features of **School Certificates**. 

Feature List
1. **Markscard**: This feature allows the Class teacher to generate student markscard. 
   * APIs to be created - Add, Update, List, Get by ID, Fetch by various filters.
   * Should have the option to add feedback from each teacher for the different examinations.
   * Show the data graphically as well to give an idea of the student's growth during the year.
2. **Transfer Certificate(TC)**: This feature allows the teacher/principal to generate TC for the student. 
   * APIs to be created - Add, Update, List, Get by ID, Fetch by various filters.
   * **TC Template:** Allow the principal to be able to edit the TC Template.
   * Generate TC. For second-time requests(prints), ensure that 'Duplicate Copy' is shown on the top. 
3. **Study Certificate(TC)**: This feature allows the teacher/principal to generate a Study Certificate for the student. 
   * APIs to be created - Add, Update, List, Get by ID, Fetch by various filters.
   * **Study Certificate Template:** Allow the principal to be able to edit the SC Template.
   * Generate SC. For second-time requests(prints), ensure that 'Duplicate Copy' is shown on the top. 

`(More will be added in the future)`

***