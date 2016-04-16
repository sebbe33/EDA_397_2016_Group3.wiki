# Continuous Integration
To support continuous integration, anytime a change is made to this Git repository, Circle CI (a 3rd party program) initiates a new build to check that the project is buildable and that all tests pass. This is to make sure that the shared code base amongst all developers is valid. 

The development branch and the master branch must always be buildable and pass all tests. Code that breaks that must not be pushed to these branches. If, for some reason, the development branch or the master branch are broken, they must be fixed as soon as possible.

Notification of build status will be posted on the #circleci channel of the developers' Slack portal


## Current status of branches
Development branch: ![alt text](https://circleci.com/gh/sebbe33/EDA_397_2016_Group3/tree/development.svg?style=shield&circle-token=:circle-token)

Master branch: ![alt text](https://circleci.com/gh/sebbe33/EDA_397_2016_Group3/tree/master.svg?style=shield&circle-token=:circle-token)

