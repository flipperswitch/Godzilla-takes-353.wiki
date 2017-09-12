# Project Summary for CPS 353 #

## Project Description #

### Problem Statement #

A college/university that uses active directory for directory control and 25live for space control needs to keep track of requests by faculty and staff for students or other persons to have access permission to the spaces that they are in control of.  For example, if a faculty member was in charge of a computer lab, and wanted to grant permission for his class to have permission to be admitted to the lab during business hours, he needs a facility by which to request the access.  Additionally, students who have forgetful professors that need access, needs to be able to request access and the professor a way to grant access.

The police department consisting of dispatchers and officers need to be able to verify permission for a space before admitting a requesting student or before leaving them in the building when locking it for then night.

### Proposed Solution #

This project will solve the problem of managing access permissions for students and staff to various areas in a college/university setting.  To be deployed and kept by the police department, and accessing basic demographic information through the Active Directory API, and basic space information through the 25live API.  The project will be a web based application to be readily available to everyone in the community and community members can log in using their active directory credentials.

Students and members of the general public will be able to request access to spaces simply by searching for the space they need and selecting them to submit for access.  Requests for access will be approved by the appropriate space controller at which time restrictions can be added to the access such as time of day and start and end dates will be required of all non-faculty non-staff users. Final access approval will be made by the police department to ensure that the access is reasonable and appropriate within college access guidelines.  Once access is approved, access permission can be searched and viewed by officers and dispatchers at the police department in order to allow access.  Additionally students who are logged in may see what spaces they are approved to enter and under what date/time restrictions.  Students may request extensions to the time period/date on their access from their access listing page, which then goes through a similar approval process.

Space controllers can see what students and other persons have permission to access their spaces and under what restrictions and have the ability to extend end dates and times on those spaces.  If a space is electronically controlled, when any type of permission is granted, it will also notify and queue for the Access Control Coordinator who will assign card access to the space if card access is requested.  Once card access is granted, the space controller and students will be notified.

Space controllers can also request access for any group existing in active directory, most commonly a class of students.  When the course code is entered, the system will auto fill the names of the students in the class to assign permission to the entire class.  Majors/Minors will be handled similarly.

Administrators will be able to add an approver to a space, to add spaces to the system, administrative rights to other persons, designation of access controllers, and police level approvers.

## Domain Objects #
### Permissions #
Will contain a spaces, person, start date, end date, requestor, approver, time restriction, a boolean value indicating card access.
Permissions: "are for" one or many persons; "approved by" one approver; "are to" one or many spaces.
### Person #
Will contain permissions and roles
person: 
### Approver #
Will contain spaces and permissions assigned
### Space #
Will contain Approvers and permissions and a boolean value if card access is an option.

## Human Users #
### Public #
This can be anyone who is not signed into the system.  Anyone can request access to a space but if they request as a non-logged in user, they will not be able to track the progress of their request.  Users will be prompted to log in at the time of request with the option of continuing without in the case of non-community members.
### Student #
Students can request access, request update, and view their current permissions only.
### Fac/Staff #
Same as student but can have permission approved without an end date or time-restriciton assigned.
### Approver #
Same as Fac/Staff but can also approve access to spaces they control. Can also search and view all permissions for the space they control.
### Dispatcher #
Same as Student but can also search and view all permissions to anyone.
### Officer #
Same as Fac/Staff but is a final approver for all permission requests.  Can also search and view all permissions to anyone.
### Admin #
Has view and edit, and delete on all.  Also has the ability to add/edit/delete space approvers to spaces, and spaces to the system.
### Access Control Coordinator #
Same as Admin but additionally has a queue page for card access spaces requests that are approved that need to be completed.
