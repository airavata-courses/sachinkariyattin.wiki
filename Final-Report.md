
# Assignment 3

### Problem Statement  
> **airavata-PGA** 

In Admin Dashboard experiment statistics when searched display job status as well.  
https://issues.apache.org/jira/browse/AIRAVATA-1870  

Currently in Experiment Statistics --> Get Statistics (Search experiments) we only display experiment status. Here since the job could be failed even when the experiment is COMPLETED we need to display the job status so gateway admins can do further investigations.

### Solution Method
**Jira Issue:** https://issues.apache.org/jira/browse/AIRAVATA-2531  
**Pull Request:** https://github.com/apache/airavata-php-gateway/pull/72  

As this was the first time that I was working with one of the Airavata components, the first step for me was to understand the PHP Laravel framework in which the PHP Gateway for Airavata has been developed. Then, I was able to trace the code and identify which part of the code (files) needed changes. I implemented the solution by making coding changes in the experiment container blade and the experiment utilities files.

### Evaluation  
Tested locally. The pull request contains the screen shot of the new UI after changes were made.

### Related Wiki  
https://github.com/airavata-courses/sachinkariyattin/wiki/Assignment-3

### Communications related to the task  
https://issues.apache.org/jira/browse/AIRAVATA-2525  

Since Neeraj was working on another sub task related to the same issue, I communicated the changes that I made so that he can integrate it to the front end 

# Assignment 4

### Problem Statement  
> **airavata-profile-service**

https://issues.apache.org/jira/browse/AIRAVATA-2554  
Allow admins to customize the dashboard by storing customized dashboard attributes using profile service.  

Currently a default view containing the experiment details is displayed. There is no provision for admins to customize the dashboard to view the experiment details.

### Solution Method  
**Jira Issue:** https://issues.apache.org/jira/browse/AIRAVATA-2554  
**Pull Request:** https://github.com/apache/airavata/pull/130 (**_Merged_**)

The customized attributes for each user(admin) needed to be stored in the backend such that the experiment statistics are displayed based on it. Instead of creating a new module just to persist this specific information, I choose to make changes to the already existing _profile-service_ based on Suresh's suggestion. I implemented the solution by adding a new 'CustomizedDashboard' thrift data model and linked the object to the already existing UserProfile data model. Then, generated the new thrift stubs for the profile service and added a new OpenJPA entity (CustomizedDashBoardEntity) to store user preferences.

### Evaluation  
Tested locally. The PR was also reviewed and merged to the develop branch.

### Related Wiki  
https://github.com/airavata-courses/sachinkariyattin/wiki/Assignment-4  

### Communications related to the task  
The next task would be to access this particular service from the client to store the customized dashboard attributes. Changes are required in the PGA side in order achieve this. The following sub task has been added for the future implementation https://issues.apache.org/jira/browse/AIRAVATA-2576

# Assignment 5

### Problem Statement  
> **airavata-profile-service**

https://issues.apache.org/jira/browse/AIRAVATA-2584  
Code review of the profile-service module and adding a README for the code walk through

### Solution Method  
**Jira Issue:**https://issues.apache.org/jira/browse/AIRAVATA-2584
**Pull Request:** https://github.com/apache/airavata/pull/137  
