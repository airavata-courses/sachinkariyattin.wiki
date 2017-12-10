## Issue
https://issues.apache.org/jira/browse/AIRAVATA-2591

## Pull Request
https://github.com/apache/airavata/pull/141

## Description
Currently, the group members do not have fine-grained roles so only the owner can add users to this group.
It will be better to add group-member-roles:
The owner who creates the group initially. This ownership should be transferable to a different user. Only owners should be allowed to delete the groups.
admin - a user role which will allow to add more users or remove users from the group.
user - all users added to the group are by default in this role.

## Goal
* Create entities for each of the users OWNER, ADMIN, USER (Already exists)
* Generate thrift stubs (Thrift IDL)
* Add handler methods (CPI's for transferring ownership, assigning roles etc.)

[[https://github.com/airavata-courses/sachinkariyattin/blob/master/Assignment%201/images/sharing.PNG]]


## Changes
* Added the Admin and Owner models by making changes to the existing thrift files.
* Added the following CPI methods and generated the thrift stubs  
```
     transferGroupOwnership()  
     addGroupAdmins()  
     removeGroupAdmins()
     hasAdminAccess()  
     hasOwnerAccess()  
```
* Added new persistence entities - Admin and Owner
   
    