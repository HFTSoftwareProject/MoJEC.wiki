# Introduction
This page briefly describes what needs to be done in order to get a local moodle instance up and running for development purposes.

# Getting Moodle
Pull the code from the Git repository:  
```
git clone -b MOODLE_31_STABLE git://git.moodle.org/moodle.git
```
this fetches a complete copy of the Moodle repository and then switches to the 3.1 Stable branch.


# Setup Infrastructure
When it comes to infrastructure setup you can just follow the instructions on the [Moodle installation guide](https://docs.moodle.org/31/en/Installation_quick_guide). This though, involves download, installation and configuration of several components like web server, database and PHP (incl. several extensions). A more convenient way is shown in the next section.

## Moodle via Docker
This solution provides a running Moodle installation with an apache server and a mysql database all packaged up in a docker container. For installation instructions just follow the steps here: [Moodle Docker Installation](https://github.com/playlyfe/docker-moodle)

Even though this solution is preferable in order to get up and running quickly, it might still be a good idea to at least skim through the official Moodle installation guide ;)

This solution worked well on Ubuntu as host system. For everyone using Windows this [Link](https://rominirani.com/docker-on-windows-mounting-host-directories-d96f3f056a2c#.bda82vwxq) on mounting host directories on windows might come in handy.

Installation of Docker: [Docker installation](https://docs.docker.com/engine/installation/)

