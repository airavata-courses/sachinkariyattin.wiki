## Issue
https://issues.apache.org/jira/browse/AIRAVATA-2603

## Pull Request
https://github.com/apache/airavata/pull/148

## Description
- Currently group related API's like createGroup(), updateGroup() etc exist in the airavata-api module. The goal is to migrate these methods to profile-service module.
- Adding API methods for the new group roles methods in the profile-service module. Currently CPIs like addGroupAdmins(), removeGroupAdmins() etc exist in the sharing-registry module.

## Goal
* Add another service module - Group-Manager to profile-service. 
* Generate thrift stubs for the GroupManagerService.
* Add all the group related api methods to the GroupManagerServiceHandler from the AiravataServerHandler.
* Add API methods to the GroupManagerServiceHandler for the group roles CPI methods which exist in sharing-registry modules

[[https://github.com/airavata-courses/sachinkariyattin/blob/master/Assignment%201/images/group-manager.png]]  

## Changes
- Added GroupManagerService inside profile-service module.
- Migrated createGroup(), updateGroup, deleteGroup(), getGroup() and getAllGroupsUserBelongs() API methods from API server to GroupManagerService.
- Also, added the API methods for the new group roles(Owner, Admin, User) CPI's in sharing-registry module. So, the **GroupManagerService** contains the following methods

```
    createGroup()
    updateGroup
    deleteGroup()
    getGroup()
    getAllGroupsUserBelongs()
    transferGroupOwnership()
    addGroupAdmins()
    removeGroupAdmins()
    hasAdminAccess()
    hasOwnerAccess()
```
- Added tests for group roles in `SharingRegistryServiceTest `and `SharingRegistryServerHandlerTest`
- Added `GroupManagerSample (client)`  in profile-service-client-sdks module
   
    