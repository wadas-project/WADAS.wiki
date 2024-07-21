This section will list WADAS software requirements.

## High-Level requirements ##
* [HLR1] The system shall be able to detect the presence of an animal given an input frame (picture, foto or video stream snapshot).
* [HLR2] When an animal is detected by the system, the system shall be able to provide an alert (external to the system) to advise the presence of the detected animal to the user (e.g., authorities).
    * [HLR2.1] The system shall provide configuration option for email alert notification.
    * [HLR2.2] The system shall provide configuration option to specify target email address(es) for email alert notification.
    * [HLR2.3] When email based alert notification is selected, the system shall propagate animal detection alert via email to selected mail address(es).
* [HLR3] The system shall process images privided in input from selectable interface(s) (e.g., USB, ethernet/internet, etc). 
    * [HLR3.1] The system shall process images provided from USB Camera input.
    * [HLR3.2] The system shall process images provided from ethernet input (TBD supported protocols).
* [HLR4] The system shall allow the user to select on which of the supported interface(s) run the animal recognition algorithm.
* [HLR5] The system shall label each input with unique identifier (e.g., Tunnel entrance 1 camera).
* [HLR6] The system shall store the location information of a camera (e.g., street number@km or railway tunnel #).
* [HLR7] The system shall log detection episodes into local db (or file).


## Use case1: Tunnel monitoring - requirements ##
* [UC1HLR1] The system shall be equipped with two cameras per tunnel entrance (one facing out, une facing in).
* [UC1HLR2] The system shall differentiate images coming from cameras facing the tunnel entrance vs cameras facing the inside of the tunnel.
* [UC1HLR3] The system shall provide a configurability option to enable "tunnel mode" detection.

## Performance requirements ##