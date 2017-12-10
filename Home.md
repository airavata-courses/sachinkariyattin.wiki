# **Final Report**  
  
![Apache Airavata](http://airavata.apache.org/assets/img/airavata-brand.png)
 
# Apache Airavata

## Science Gateway Architectures Fall '17 - Airavata Contributions  
This wiki lists the contributions made by me to Apache Airavata as part of the SGA Fall '17 course. The details of the assignments and the problems that I worked on throughout the course are given below. For more details, please refer the links given in each of the assignments.

## Git Commits  
Please find my commit history [here](https://github.com/apache/airavata/commits/develop?author=sachinkariyattin)

## Assignment 3

### Problem Statement  
> **airavata-PGA** 

In Admin Dashboard experiment statistics when searched display job status as well.  
https://issues.apache.org/jira/browse/AIRAVATA-1870  

Currently in Experiment Statistics --> Get Statistics (Search experiments) we only display experiment status. Here since the job could be failed even when the experiment is COMPLETED we need to display the job status so gateway admins can do further investigations.

### Solution Method
**Jira Issue:** https://issues.apache.org/jira/browse/AIRAVATA-2531  
**Pull Request:** https://github.com/apache/airavata-php-gateway/pull/72  

As this was the first time that I was working with one of the Airavata components, the first step for me was to understand the PHP Laravel framework in which the PHP Gateway for Airavata has been developed. Then, I was able to trace the code and identify which part of the code (files) needed changes. I implemented the solution by making coding changes in the experiment container blade and the experiment utilities files.

[[https://github.com/airavata-courses/sachinkariyattin/blob/master/Assignment%201/images/dashboard.PNG]]

### Evaluation  
Tested locally. The pull request contains the screen shot of the new UI after changes were made.

### Related Wiki  
https://github.com/airavata-courses/sachinkariyattin/wiki/Assignment-3

### Communications related to the task  
https://issues.apache.org/jira/browse/AIRAVATA-2525  

Since Neeraj was working on another sub task related to the same issue, I communicated the changes that I made so that he can integrate it to the front end 

## Assignment 4

### Problem Statement  
> **airavata-profile-service** and **airavata-PGA**  

Allow admins to customize the dashboard by storing customized dashboard attributes using profile service.  

Currently a default view containing the experiment details is displayed. There is no provision for admins to customize the dashboard to view the experiment details.

### Solution Method  
**Jira Issue:** https://issues.apache.org/jira/browse/AIRAVATA-2554  
**Pull Request:** https://github.com/apache/airavata/pull/130 (**_Merged_**)

[[https://github.com/airavata-courses/sachinkariyattin/blob/master/Assignment%201/images/custom-dashboard.png]]

The customized attributes for each user(admin) needed to be stored in the backend such that the experiment statistics are displayed based on it. Instead of creating a new module just to persist this specific information, I choose to make changes to the already existing _profile-service_ based on Suresh's suggestion. I implemented the solution by adding a new 'CustomizedDashboard' thrift data model and linked the object to the already existing UserProfile data model. Then, generated the new thrift stubs for the profile service and added a new OpenJPA entity (CustomizedDashBoardEntity) to store user preferences.

### Evaluation  
Tested locally. The PR was also reviewed and merged to the develop branch.

### Related Wiki  
https://github.com/airavata-courses/sachinkariyattin/wiki/Assignment-4  

### Communications related to the task  
The next task would be to access this particular service from the client to store the customized dashboard attributes. Changes are required in the PGA side in order achieve this. The following sub task has been added for the future implementation https://issues.apache.org/jira/browse/AIRAVATA-2576

## Assignment 5

### Problem Statement  
> **airavata-profile-service**

Code review of the profile-service module and adding a README for the code walk through

### Solution Method  
**Jira Issue:** https://issues.apache.org/jira/browse/AIRAVATA-2584  
**Pull Request:** https://github.com/apache/airavata/pull/137  (**_Merged_**)

Added a README file explaining the modules of profile-service. A new developer might find it easy to work on if he starts after referring this doc.

### Related Wiki
https://github.com/airavata-courses/sachinkariyattin/wiki/Assignment-5

## Assignment 6

### Problem Statement  
> **airavata-sharing-registry-module**

Add Group Roles capabilities to groups  

Currently, the group members do not have fine-grained roles so only the owner can add users to this group.
It will be better to add group-member-roles:  
- The owner who creates the group initially. This ownership should be transferable to a different user. Only owners should be allowed to delete the groups.  
- ADMIN - a user role which will allow to add more users or remove users from the group.  
- user - all users added to the group are by default in this role.  

[[https://github.com/airavata-courses/sachinkariyattin/blob/master/Assignment%201/images/sharing.PNG]]

### Solution Method  
**Jira Issue:** https://issues.apache.org/jira/browse/AIRAVATA-2591  
**Pull Request:**   
- https://github.com/apache/airavata/pull/141  (**_Merged_**)
- https://github.com/apache/airavata/pull/144  (**_Merged_**)

The sharing registry module contained only the data model for USER as of now. Implemented the solution by adding new data model for ADMIN and the CPI's based on the requirement. Generated thrift stubs for the newly added CPIs. Added the logic for the generated CPI methods like transferGroupOwnership(), addGroupAdmins(), removeGroupAdmins(), hasAdminAccess(), hasOwnerAccess() in the handler. Finally added the unit tests for the same methods in the sharing-registry module tests.

### Evaluation  
Successful execution of unit tests. PR was reviewed and merged after implementing the suggested changes.

### Related Wiki  
https://github.com/airavata-courses/sachinkariyattin/wiki/Assignment-6

## Assignment 7

### Problem Statement  

> **airavata-sharing-registry-module** and **airavata-profile-service**

Adding/Migrating new and existing group related API methods to profile service module  

The group related API methods like createGroup(), updateGroup() etc existed in the airavata-api-server module. The goal was to create a new service in the profile-service module and migrate these methods. Also, adding API methods in the profile-service module for the new group roles CPIs that existed in the sharing-registry module.  

### Solution Method  
**Jira Issue:** https://issues.apache.org/jira/browse/AIRAVATA-2603  
**Pull Request:** https://github.com/apache/airavata/pull/148  (**_Review in progress_**)  

[[https://github.com/airavata-courses/sachinkariyattin/blob/master/Assignment%201/images/group-manager.png]]

The goal was to add a new service module in the profile-service along with IAMAdminService, UserprofileService and TenantProfileService. Added GroupMangerService in the profile service module and added all the group related methods as APIs using the thrift IDL. Generated thrift stubs for the same. Added sharing registry service dependency on the profile-service. Linked all the APIs with the respective CPIs in the GroupManagerServiceHandler. Implemented a sample client to test the GroupManagerService.

### Evaluation  
Tested using sample client.

### Related Wiki  
https://github.com/airavata-courses/sachinkariyattin/wiki/Assignment-7





