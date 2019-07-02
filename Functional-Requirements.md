# Functional Requirements

|**S. No.**|**Role**|**Section or Requirement ID**|**Requirement Definition**|**Priority**|**Use case mapping**
|:---:|:----:|:-----:|-----|:-----:|:-----:
|1|**Instructor/ Student**|FR1|The system SHALL allow only the Instructors and Students to sign up|  | UC 1
|2|**Instructor/ Student**|FR2|The system SHALL verify the registered email address of the user by sending a link.| | UC 1
|3|**Admin/ Instructor/ Student**|FR3|The system SHALL accept the user login credentials.| | UC 2
|4|**Admin/ Instructor/ Student**|FR5|The system SHALL perform input validations on the user credentials.| | UC 1, 2
|5|**Admin/ Instructor/ Student**|FR6|The system SHALL store the passwords of the users in encrypted format.| |UC 1
|6|**Admin/ Instructor/ Student**|FR21|The system SHALL allow the users to reset the password.| | UC 3
|7|**Admin/ Instructor/ Student**|FR22|The system SHOULD allow the users to logout. | | UC 6
|8|**Student**|FR7|The system SHALL provide the details of the courses the student is registered in, to the student.| |UC 15
|9|**Student**|FR8|The system SHALL display the codeword for the course to the student.| | UC 9
|10|**Instructor**|FR4|The system SHALL allow the Instructors to request Instructor previlleges| | UC 16
|11|**Instructor**|FR9|The system SHALL display the links to the start and end surveys for every course.| |UC 15
|12|**Instructor**|FR12|The system SHOULD allow the instructors to modify a course information including start and end dates, start and end survey links.| |UC 13
|13|**Instructor**|FR13|The system SHALL allow the instructors to add or remove students to a course.| |UC 10
|14|**Instructor**|FR14|The system SHALL allow the instructors to clone and edit a codeword set.| |UC 4
|15|**Instructor**|FR15|The system SHALL allow the instructors to add a codeword set.| |UC 4
|16|**Instructor**|FR16|The system SHOULD allow the instructor to anonymously assign codewords to students in a course.| |UC 5
|17|**Instructor**|FR17|The system SHALL provide Instructor with Student privilege.| | UC 16
|18|**Instructor**|FR18|The system MAY allow the instructor to view all the students in a course.| | UC 10
|19|**Instructor**|FR19|The system MAY allow the instructor to monitor the students receive a codeword.| | UC 5
|20|**Instructor**|FR20|The system MUST NOT allow the instructor to view the codeword associated with a student.| | UC 5
|21|**Instructor**|FR25|The system SHALL allow the instructors to add courses.| | UC 12
|22|**Instructor**|FR26|The system SHALL allow the instructors to remove courses.| | UC 12
|23|**Admin**|FR10|The system SHALL allow the admin to add another admin.| |UC 14
|24|**Admin**|FR11|The system SHALL allow the admin to approve instructor privileges to those requested.| | UC 8
|25|**Admin**|FR23|The system SHALL allow the admins to add, delete the instructors or students| | UC 7
|26|**Admin**|FR24|The system SHALL allow the admins to remove the stale courses.| | UC 11
