Welcome to the ISDproject wiki!

# Project description
An online Course platform, where partners can publish their high-quality courses, and students can enroll in courses and watch videos.

# Project requirements
Users: 
* Student, Lecturer, University, Admin(Program Manager)
 	1.  Home(Landing Page)/ Main Page people see. 
 		* Sign in/Log in
 		* Search 
 		* Links to other menus
 			1.  About us
 			2.  Subjects/Categories
 			3.  Courses
* Partners: Universities and partners (Partners can also be individuals or some institutes/organizations specializing in delivery of the courses)

# Use Cases modeling
**Use Case:** Student browsing courses
The student clicks on the course menu. The system retrieves the list of courses. Display the list of courses. The student clicks on one course. The system retrieves the course details. Display details of the course. 

**Use Case:** Student Enrolls for a course
The student clicks on the course. Display course detail page. The student clicks on the enroll button. Enrollment is successful. Display the Course page.

_Alternative Course:_
The student clicks on the enroll button. System checks if they are logged in. The student is not logged in. Display the login page.

**Use case:** Partner creates an account
Partner clicks on "Sign up". Display account options (Student, Partner). Partner clicks on the partner account button. Display partner registration page. The partner fills out the details. Partner clicks submit. The system uploads the new partner details in the admin dashboard. Admin decides to approve and grants permissions to view a limited admin panel to upload content. Display the login page for the partner. The partner enters the login details and selects the login button. Display partner dashboard. 

_Alternative Course:_
Partner is not approved, permissions not granted

**Use case:** Create a Course
The partner opens the partner dashboard. Display partner dashboard (Django admin panel with limited access). Partner clicks on courses link in the side menu. The partner clicks on to create a new course button. Display the new course template. The partner fills in all details of the template. Partner uploads all videos and materials within the template. The partner clicks the "save" button. The system creates a new course.