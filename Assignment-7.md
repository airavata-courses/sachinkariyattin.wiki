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

## Changes
> In Progress
   
    