## Iteration-1

### Summary of data need to be stored

We are going to store the data as follows

- **User Information:** Email, Password, Last Name, First Name, Role (Users include Students, Instructors and Admins)
- **Course Information:** Course Name, Start Date, End Date, Pre Survey Link, Post Survey Link, Codeword Set
- **Codewords Information:** Codeword Set ID, Type, Creator
- **User Course Information:** Course ID, User ID, Codeword Set ID
- **Role:** Role ID, Role Name

### Data Security (Initial Plan)
 
- Users and Admin passwords are stored in a database securely using encryption.
- Instructors are restricted to view student codeword but can see whether a student received codeword.
- Codeword Set access is restricted to Student.

### Data Storage

Based on the usage of data in the application, we prefer to use a non-relational database - MongoDB.

### ER Diagram

![ERD](https://github.com/tejavictory/GDP-Team-2/raw/master/GDPERD.jpeg)

### Specific roles cannot see

**Instructor restrictions**

- The instructor cannot see the codeword for the student.
- The instructor cannot see other instructors assigned codeword sets for their courses.  

**Student restrictions**

- Students cannot see other students code words.
- Students cannot see the code word set assigned to the course.

### Example Document

```
**User info document**
[
  { 
   email: 'S533713@nwmissouri.edu',   
   password: [encrypted, hidden],  
   first_name: 'Preetham',   
   last_name: 'Potu',   
   role: 'student' 
  }
]

**Course info document**
[
  { 
   course_name: 'GDP-1',   
   pre_survey_link: http://surveyMONKEY.com/12  
   post_survey_link: http://surveyMONKEY.com/13      
   start_date: '2019-06-21T00:00:00',   
   end_date: '2019-10-21T00:00:00',
   codewordset_name: 'Set L1' 
  }
]

**Codeword info document**
[
  {   
   codewordset_name: 'Large Set',
   createdBy: 'instructorabc@gmail.com' 
  }
]

**CourseStudent info document**
[
  {   
   email: S533713@nwmissouri.edu,
   course_name: 'GDP-1',
   codeword: null (optional)
  }
]
```
