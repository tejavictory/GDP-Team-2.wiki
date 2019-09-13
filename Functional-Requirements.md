|**S.No**|**Requirements**|**Priority**|**Use case mapping**|
|:---:|:----:|:-----:|-----:|
|**1**|**Functional requirements for the User Management**| | |
|1.1|The system SHALL allow the user to Register||UC1|
|1.2|The system SHALL verify the registered email address of the user by sending a link||UC1|
|1.3|The system SHALL accept the user login credentials||UC2|
|1.4|The system SHALL perform input validations on the user credentials||UC2|
|1.5|The system SHALL store the passwords of the users in an encrypted format||UC3|
|1.6|The system SHALL allow the users to reset the password||UC3|
|1.7|The system SHALL NOT allow the user to register with the already existing email Id||UC1|
|1.8|The system MAY indicate password strength||UC1|
|1.9|The system SHALL allow the user to request for instructor access||UC16|
|1.10|The system SHALL allow the user to logout||UC6|
|1.11|The system SHALL allow the user to view their dashboard on mobile which looks good on iPhone 6s|||
|**2**|**Functional requirements for a Student Dashboard**|||
|2.1|The system SHALL display of the courses the student is registered in||UC15|
|2.2|The system SHALL display the start and end survey links once the instructor publishes them||UC15|
|2.3|The system SHALL allow the student to access survey links once they are published||UC15|
|2.4|The system SHALL display the codeword by clicking reveal button and this button replaces with codeword||UC9|
|2.5|The system SHALL allow the students to copy the codeword by clicking on the codeword which was revealed||UC9|
|2.6|The system SHALL assign the students codewords uniquely, anonymously and randomly from the codeword set||UC5|
|**3**|**Functional requirements for an Instructor Dashboard**| | |
|*3.1*|*The system SHALL allow the instructor to view all the courses which are created by them*||UC15|
|3.1.1|The system SHALL display the name of the course||UC15|
|3.1.2|The system SHALL display start and end survey links once they are published||UC15|
|3.1.3|The system SHALL display as “No Links” when start and end survey links are not published||UC15|
|3.1.4|The system SHALL display the number of students who acknowledged the codeword assigned in this format XX (Codewords Acknowledged)/XX (Total codewords in the set)||UC9|
|3.1.5|The system SHALL display edit and delete button for the courses created|||
|*3.2*|*The system SHALL allow the instructor to create a course*|||
|3.2.1|The system SHALL allow the instructor to enter the course name|||
|3.2.2|The system SHALL allow the instructor to provide a start and end dates of the course which is optional and the default date should be the current date and the end date should be 4 months from the start date|||
|3.2.3|The system SHALL allow the instructor to add the start and end survey links which are optional|||
|3.2.4|The system SHALL allow the instructor to upload student list through a CSV file (which contains student emails separated by comma)|||
|3.2.5|The system SHALL display a button for assigning a codeword set to a particular course when codewords are not yet distributed|||
|*3.3*|*The system SHALL allow Instructor to edit a course.*|||
|3.3.1|The system SHALL allow the instructor to edit the course name|||
|3.3.2|The system SHALL provide an error if the course name already exists|||
|3.3.3|The system SHALL allow the user to edit the start and end dates of the course|||
|3.3.4|The system SHALL NOT allow the instructor to pick end date before start date|||
|3.3.5|The system SHALL require codeword set having count more than 20 percent of the student list|||
|3.3.6|The system SHALL display a button for assigning a codeword set to a particular course when codewords are not yet distributed|||
|3.4|The system SHALL allow the instructor to delete a course|||
|**4**|**Instructor and Admin managing a codeword set**| | |
|4.1|The system SHALL allow the user to create a codeword set|||
|4.2|The system SHALL allow the user to update a codeword set|||
|4.3|The system SHALL allow the user to delete a codeword set|||
|4.4|The system SHALL allow the user to provide a unique codeword set name|||
|4.5|The system SHALL allow the user to add a codeword one per line in a text file|||
|4.6|The system SHOULD allow the user to clone an existing codeword set|||
|4.7|The system SHALL allow the user to download and share codeword set via email|||
|4.8|The system SHALL allow the user to choose an option among keep/discard codewords that are violating the soft rules|||
|4.9|The system will not add codeword that violates the hard rules and informs the user|||
|**5**|**Functional Requirements for codewords in a codeword set - Soft Rules**|||
|5.1| The system SHALL notify the user if the length of the codeword is too small or too big.|||
|5.2| The system SHALL notify the user if the codeword is not a dictionary word |||
|5.3| The system SHALL allow the user to see all the anagrams from the codeword set |||
|5.4| The system SHALL notify the user to accept/remove codewords that violate the soft rules |||
|**6**|**Functional Requirements for codewords in a codeword set - Hard Rules**| | |
|6.1| The system SHALL NOT allow codewords which are violating the hard rules.|||
|6.2| The system SHALL notify the user with the reason why particular codeword violates hard rule |||
|6.3| The system SHALL NOT accept the duplicates from the codeword set |||
|6.4| The system SHALL NOT accept the codeword if the length of the codeword is less than 3|||
|6.4| The system SHALL NOT allow spaces, special characters, and digits while creating the codeword and all the words should be UpperCase ||
|**7**|**Functional requirements for an Admin Dashboard**| | |
|7.1| The system SHOULD allow admin to add another admin|||
|7.2| The system SHALL allow admin to approve/reject instructor privileges to those requested |||
|7.3| The system SHALL allow admin to delete an instructor |||
|7.4| The system SHALL allow admin to delete students |||
|7.4| The system SHALL NOT allow the admin to edit the courses| |








