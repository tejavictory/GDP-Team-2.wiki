## Iteration-1

### Summary of data need to be stored

We are going to store the data as follows:

**User Information:** Email, Password, Last Name, First Name, Role (Users include Students, Instructors and Admins)

**Course Information:** Course Name, Start Date, End Date, Pre Survey Link, Post Survey Link, Codeword Set

**Codewords Information:** Codeword Set ID, Type, Creator

**CourseStudent Information:** Course ID, User ID, Codeword Set ID

**Role:** Role ID, Role Name

## Data Security (Initial Plan):
 
1. Users and Admin passwords are stored in database securely using encryption.
1. Instructors are restricted to view student codeword but can see whether a student received codeword.
1. Codeword Set access is restricted to Student.

## Data storage: 

Based on the usage of data in the application, we prefer to use a non-relational database - MongoDB.

## Example Document

**User info document**

```

[

  {
 
   stu_email_address: 'S533713@nwmissouri.edu',
   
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
   
   stu_email_address: S533713@nwmissouri.edu
   
   start_date: '2019-06-21T00:00:00',
   
   end_date: '2019-10-21T00:00:00',

   codewordset_name: 'Large Set'
 
  }

]

**Codeword info document**

[

  {
   
   codewordset_name: 'Large Set',

   Ins_email_address: 'nathane@nwmissouri.edu'
 
  }

]

**CourseStudent info document**

[

  {
   
   Ins_email_address: 'nathane@nwmissouri.edu',

   stu_email_address: S533713@nwmissouri.edu,

   course_name: 'GDP-1',

   codeword_hidden: true

  }

]

**admin info document:**

[
 {
   admin_id: '1',

   admin_email_address: 'admin@gmail.com',

   admin_password: '*********'

  }

]
```

## Specific roles cannot see:

**Instructor restrictions:**

* The instructor cannot see the students assigned code word and also not allowed to see the students whether they taken code word or not.
* The instructor cannot see other instructors activities like their code word set, students enrolled for their corse.  

**Student restrictions:**

* Student cannot see other students code words.
* Students cannot see the code word set assigned to the course.
* Student cannot see the instructor activities until they get access.

## ER Diagram:

![ERD](https://github.com/tejavictory/GDP-Team-2/raw/master/GDPERD.jpeg)