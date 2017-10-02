## Issue
[https://issues.apache.org/jira/browse/AIRAVATA-1870](https://issues.apache.org/jira/browse/AIRAVATA-1870)  
(sub-task)[https://issues.apache.org/jira/browse/AIRAVATA-2531](https://issues.apache.org/jira/browse/AIRAVATA-2531)

## Description
Currently in Experiment statistics only experiment status is getting displayed and not the job status.
* From the home page, Go to 'Experiment Statistics'
* Click on 'Get Statistics'

Job status can be seen by clicking 'Check stats' of the particular experiment.

Same can be seen in the Browse Experiments page
* Go to 'Experiments -> Browse'

## Goal
To display the Job status in the Experiment statistics and Browse pages along with the Experiment status.

## Changes
In order to do this, changes need to be done to the following files  
`libraries/ExperimentUtilities.php`  
`libraries/AdminUtilities.php`  
`partials/experiment-container.blade.php`

**Repo link**: [https://github.com/sachinkariyattin/airavata-php-gateway](https://github.com/sachinkariyattin/airavata-php-gateway)

## Pull Request
[https://github.com/apache/airavata-php-gateway/pull/72](https://github.com/apache/airavata-php-gateway/pull/72)

## Test
> Note: As it can be seen in the pull request that the changes to `partials/experiment-container.blade.php` are not included because the UI part is being handled by a different person working on the same issue. So, inorder to see the changes in the UI, kindly make the following changes to `partials/experiment-container.blade.php` for now  

    <th>Status</th>
    <th>Job Status</th> <!-- Add this line to the table -->
    @if( isset( $dashboard))
    <th>Check Stats</th>
    @endif
    .
    .
    .
    .
    .

    <td>
    <a class="{{ ExperimentUtilities::get_status_color_class( $experiment['expValue']['experimentStatusString'] ) }}" href="{{URL::to('/')}}/experiment/summary?expId={{urlencode($experiment['experiment']->experimentId)}}" target="_blank">
                            {{$experiment['expValue']['experimentStatusString'] }}
                        </a>
    </td>
    @if(sizeof($experiment["jobDetails"]) > 0)
       @foreach( $experiment["jobDetails"] as $index => $jobDetail)
          <td>
             {{$jobDetail->jobStatuses[0]->jobStateName }}
          </td>
       @endforeach
    @else
          <td></td>
    @endif
    .
    .
    .
    .
