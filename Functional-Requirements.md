# Functional Requirements

**Section or Requirement ID**|**Requirement Definition**|**Priority**|**Use case mapping**
:-----:|-----|:-----:|:-----:
FR1|The system SHALL allow only the Instructors and Students to sign up|  | UC 1
FR2|The system SHALL verify the registered email address of the user by sending a link.| | UC 1
FR3|The system SHALL accept the user login credentials.| | UC 2
FR4|The system SHALL allow the users (Instructors) to request Instructor previlleges| | UC 16
FR5|The system SHALL perform input validations on the user credentials.| | UC 1, 2
FR6|The system SHALL store the passwords of the users in encrypted format.| |UC 1
FR7|The system SHALL provide the details of the courses the student is registered in, to the student.| |UC 15
FR8|The system SHALL display the codeword for the course to the student.| | UC 9
FR9|The system SHALL display the links to the start and end surveys for every course.| |UC 15
FR10|The system SHALL allow the admin to add another admin.| |UC 14
FR11|The system SHALL allow the admin to approve instructor privileges to those requested.| | UC 8
FR12|The system SHOULD allow the instructors to modify a course information including start and end dates, start and end survey links.| |UC 13
FR13|The system SHALL allow the instructors to add or remove students to a course.| |UC 10
FR14|The system SHALL allow the instructors to clone and edit a codeword set.| |UC 4
FR15|The system SHALL allow the instructors to add a codeword set.| |UC 4
FR16|The system SHOULD allow the instructor to anonymously assign codewords to students in a course.| |UC 5
FR17|The system SHALL provide Instructor with Student privilege.| | UC 16
FR18|The system MAY allow the instructor to view all the students in a course.| | UC 10
FR19|The system MAY allow the instructor to monitor the students receive a codeword.| | UC 5
FR20|The system MUST NOT allow the instructor to view the codeword associated with a student.| | UC 5
FR21|The system SHALL allow the users to reset the password.| | UC 3
FR22|The system SHOULD allow the users to logout. | | UC 6
FR23|The system SHALL allow the admins to add, update, delete the instructors or students| | UC 7
FR24|The system SHALL allow the admins to remove the stale courses.| | UC 11
FR25|The system SHALL allow the instructors to add courses.| | UC 12