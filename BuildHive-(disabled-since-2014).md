[Building on BuildHive](https://buildhive.cloudbees.com/job/cgeo/job/cgeo/) has been disabled for the time being, because it does not have the necessary level19 target. When that target becomes available there, add these 2 webservice hooks in the API configuration of the github repository:

https://buildhive.cloudbees.com/github-webhook/

https://buildhive.cloudbees.com/github-pull-request-hook/