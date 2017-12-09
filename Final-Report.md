
# Assignment 3

### Problem Statement  
> **airavata-PGA** 

In Admin Dashboard experiment statistics when searched display job status as well.  
https://issues.apache.org/jira/browse/AIRAVATA-1870  

**Description:** Currently in Experiment Statistics --> Get Statistics (Search experiments) we only display experiment status. Here since the job could be failed even when the experiment is COMPLETED we need to display the job status so gateway admins can do further investigations.

### Solution Method
**Jira Issue:** https://issues.apache.org/jira/browse/AIRAVATA-2531  
**Pull Request:** https://github.com/apache/airavata-php-gateway/pull/72  

As this was the first time that I was working with one of the Airavata components, the first step for me was to understand the PHP Laravel framework in which the PHP Gateway for Airavata has been developed. Then, I was able to trace the code and identify which part of the code (files) needed changes. I implemented the solution by making coding changes in the experiment container blade and the experiment utilities files.

### Evaluation  
Tested locally. The pull request contains the screen shot of the new UI after changes were made.

## Related Wiki  
https://github.com/airavata-courses/sachinkariyattin/wiki/Assignment-3

### Communications related to the task  
https://issues.apache.org/jira/browse/AIRAVATA-2525  

Since Neeraj was working on another sub task related to the same issue, I communicated the changes that I made so that he can integrate it to the front end 


