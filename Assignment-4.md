## Issue
[https://issues.apache.org/jira/browse/AIRAVATA-2554](https://issues.apache.org/jira/browse/AIRAVATA-2554)

## Pull Request
https://github.com/apache/airavata/pull/130

## Description
Currently there is no provision for admins to customize the dashboard to view the experiment details.

## Goal
To implement dashboard customization feature so that gateway admins will be able to view flexible statistics. Basically, the user should be able to save his preferences in the following way.
* After logging in, choose the attributes to be displayed while viewing Experiment Statistics (Exp Id, status, description ..etc) and save them.
* From the next time, the user should be able to see the attributes based on the saved preferences.

## Changes
Currently, airavata uses **profile-service** to store User profile details. Customized dashboard attributes can be added to the UserProfileEntity store the dashboard preferences of that particular user. Basically the following changes are done
* Add a new structure **CustomDashboard** to the UserProfile thrift datamodel and generate stubs.
* Create a new JPA entity **CUSTOMIZED_DASHBOARD** in the profile-service to store the values.
* Generate PHP stubs for the changes.

## Next Steps
* Modify PGA to use the profile service to store customized attributes and display views based on the values instead of the default.
