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
### Permission #
Will contain a space(s), person, start date, end date, requestor, approver, time restriction, two boolean values indicating if card access is requested and granted, and two boolean values indicating 1st and 2nd level approval.

Permission Relationships: "are for" one or many persons; "approved by" one User; "are to" one or many spaces.

### User #
Will contain permissions and roles (system permissions for the user).  

User Relationships:  A person has one role (but roles inherit from each other).  Each User can have one or many permissions conferred.  Each User can have one or more permissions granted by them.

### Space #
Will contain Approvers and permissions and a boolean value if card access is an option.

Space Relationships: A space has one or many users (as approvers). A space has one or many permissions granted for it.

### Role #
Set of permissions and pages that drive what type of human user the User object reflects.

Role Relationships: A Role has one or many Users but a user has only one Role.  For the approver role, the role will have one or many Spaces that can be approved.

### Group #
A group of users that can be by class, year, major, commuter status..etc.  

Group Relationships: A user may or may not belong to a group and groups do not exist (locally these will come from existing AD groups) outside of permissions so a group must have at least one permission.

## Human Users #
### Public #
This can be anyone who is not signed into the system.  Anyone can request access to a space but if they request as a non-logged in user, they will not be able to track the progress of their request.  Users will be prompted to log in at the time of request with the option of continuing without in the case of non-community members.

Goals: Search for a space.  Request non-community permission. Log in.

Relationships to Other Human Users: Will be connected to one or many approver through a permission.

Relationships to Objects: May have one or many permissions (and thereby spaces). Has one role.

### Student #
Students can request access, request update, and view their current permissions only.

Goals: Search for a space. Request permission for a space. Request permission date/time extension. View current permissions approved/pending/denied for them.

Relationships to other Human Users: May have one or many approvers, May be connected to other Students and fac/staff through groups. Has one role.

Relationships to Objects: May have one or many permissions (and thereby spaces), may belong to one or many groups. Has one role.

### Fac/Staff #
Same as student but can have permission approved without an end date or time-restriciton assigned. May also request permission for an entire group of users.

Goals: Search for a space. Request permission for a space. Request permission date/time extension. Request permission for an entire group for a space.

Relationships to other Human Users: Same as student.

Relationships to other Objects: Same as student.

### Approver #
Same as Fac/Staff but can also approve access to spaces they control. Can also search and view all permissions for the space they control.

Goals: Same as Fac/Staff but additionally: Approve permission for their spaces. Enter permission for the spaces they approve without needing 1st level approval.  Do the same for an entire group. Notify requesting user of denials. View approved/pending/denied permissions for each space they control.

Relationships to other Human Users: Same as student.

Relationships to other Objects: Same as student except add: Approves one or many permissions.

### Dispatcher #
Same as Student but can also search and view all permissions to anyone.

Goals:  Same as Student but additionally: Search for individual or group permissions by individual, group, or space.

Relationships to other Human Users: Same as student.

Relationships to other Objects: Same as student.

### Officer #
Same as Fac/Staff but is a viewer for all permission requests that have not yet been approved.  Can also search and view all permissions to anyone.

Goals: All included in Fac/Staff and Dispatcher but additionally: View permissions approved by space approver, but not yet finally approved by Admin or ACC. View who is an approver for a space.

Relationships to other Human Users: Same as student.

Relationships to other Objects: Same as student.

### Admin #
Has view and edit, and delete on all.  Also has the ability to add/edit/delete space approvers to spaces, and spaces to the system. Approve (2nd tier) permissions already approved or submitted by the space approver.

Goals: All included in Officer but additionally: Add approver to a space. Change user roles for roles beyond Fac/Staff. Modify and delete existing permissions. Add spaces. Notify all users involved in a permission (requesting/approving) of granting/denial.

Relationships to other Human Users: Same as Approver.

Relationships to other Objects: Same as approver except add: Has one or many permissions provided 2nd tier approval/denial to.

### Access Control Coordinator #
Same as Admin but additionally has a queue page for card access spaces requests that are approved that need to be completed as well as admit permissions that have been already approved by space approvers.

Goals: All included in Admin but additionally: View Card access permissions not yet conferred. Complete/confer card access to a permission.

Relationships to other Human Users: Same as Admin.

Relationships to other Objects: Same as Admin except add: Has one or many permissions for which card access was conferred/denied.
