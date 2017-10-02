## Issue
[https://issues.apache.org/jira/browse/AIRAVATA-1870](https://issues.apache.org/jira/browse/AIRAVATA-1870)  
(sub-task)[https://issues.apache.org/jira/browse/AIRAVATA-2531](https://issues.apache.org/jira/browse/AIRAVATA-2531)

## Description
Currently in Experiment statistics only experiment status is getting displayed and not the job status.
* Go to 'Experiment Statistics'
* Click on 'Get Statistics'

Job status can be seen by clicking 'Check stats' of the particular experiment.

## Goal
To display the Job status in the Experiment statistics page.

## Changes
In order to do this, changes need to be done to the following files
    `libraries/ExperimentUtilities.php`  
`partials/experiment-container.blade.php`
