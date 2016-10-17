# MoJEC Webservice Architecture

# Purpose
TODO: Soap? Rest?

WIP: The MoJEC webservice provides a RESTful API which is used to call an Ant Script which runs a JUnit test script on provided Java programming hand-ins.

# Authentication
An API-Key based authentication on API level is used to allow access only to the known Moodle Plugin and to prevent any oother unauthorized access.
For a per user based authentication a token based authentication will be needed. The token should be provided by the Moodle system.

# Work flow and Architecture
## Create Assignment
When creating an assignment we need to create a folder structure in the backend for the JUnit tests provided by the teacher and for the results created by the ant script.

## Hand-In assignment
The student's hand-in file(s) need to be moved to the created folder structure.

Afterwards the Ant script needs to be triggered with the respective paths as a command line option

## (Student) Retrieve test result
Specific REST resource will be called for polling the result of the provided hand-in

## (Teacher) Retrieve aggregated test result
Specific REST resource for retrieving all test results for a given testId.

# Possible expansions
**Persistance:** At first we're going to use the files / file structure provided by the ant script. This won't be possible anymore when the system needs to provide concurrent usage. The needed database could be setup in the backend or also in the Moodle frontend

**Push based results:** For the student it would be nice to be notified as soon as the JUnit test finished. This could be possible to implement with a socket connection. Depending on the moodle plugin possibility.