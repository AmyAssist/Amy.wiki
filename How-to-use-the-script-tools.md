The project has various helper scripts located in [scripts](https://github.com/AmyAssist/Amy/tree/dev/scripts).

# Overview
| Script         | Description           | Type  |
| -------------- | --------------------- | ----- |
| [fixSingleFileComment](#fixSingleFileComment) | Replaces the file comment of the given file with the contents of `correctFileComment.txt` | bash |
| [fixAllFileComments](#fixAllFileComments) | Searches all java files in the project directory and runs [fixSingleFileComment](#fixSingleFileComment) on them | bash |
| [distributeEclipseSettings](#distributeEclipseSettings) | Copies all supplied files into all `.settings` directorys in the project. | bash |
| [deployGH-Pages](#deployGH-Pages) | Does the necessary steps to generate the content for the github pages after a commit. | bash |
| [deployDocker](#deployDocker) | Tags the docker image named amy-master-node with the correct name and pushes it to the docker hub. | bash |
| [systemtest](#systemtest) | Runs a systemtest with the help of docker. | bash |

# fixSingleFileComment
Type: `bash`  
Code: [scripts/fixSingleFileComment.sh](https://github.com/AmyAssist/Amy/blob/dev/scripts/fixSingleFileComment.sh)
### Description
This script replaces the file comment of the given file with the correct file comment. The correct file comment is stored in [`correctFileComment.txt`](https://github.com/AmyAssist/Amy/blob/dev/scripts/correctFileComment.txt). The scripts overwrites everything before the string `package de.unistuttgart.iaas.amyassist.amy`
### Requirements
The file [`correctFileComment.txt`](https://github.com/AmyAssist/Amy/blob/dev/scripts/correctFileComment.txt) exists.
### Parameters
One parameter is required: The path of the file to be fixed.

# fixAllFileComments
Type: `bash`  
Code: [scripts/fixAllFileComments.sh](https://github.com/AmyAssist/Amy/blob/dev/scripts/fixAllFileComments.sh)
### Description
This script replaces the file comment in all java files of the project. For that it searches all files ending in `.java` and runs [fixSingleFileComment](#fixSingleFileComment) on them. 
### Requirements
The file [`correctFileComment.txt`](https://github.com/AmyAssist/Amy/blob/dev/scripts/correctFileComment.txt) exists.
### Parameters
No parameter.

# deployGH-Pages
Type: `bash`  
Code: [scripts/deployGH-Pages.sh](https://github.com/AmyAssist/Amy/blob/dev/scripts/deployGH-Pages.sh)
### Description
This script generates all the content for the Github Pages. It mainly generates the dependency overview of maven.
### Requirements
The correct project structure.
### Parameters
No parameter.

# deployDocker
Type: `bash`  
Code: [scripts/deployDocker.sh](https://github.com/AmyAssist/Amy/blob/dev/scripts/deployDocker.sh)
### Description
This script deploys the already built docker container to the docker hub.
For that it first tags the container named `amy-master-node` as `amyassist/amy:dev` and then pushes it to the docker hub.
### Requirements
A docker engine, a built container named `amy-master-node` and the variables `$DOCKER_PASSWORD` and `$DOCKER_USERNAME` set appropriately.
### Parameters
No parameter.

# systemtest
Type: `bash`  
Code: [scripts/systemtest/systemtests.sh](https://github.com/AmyAssist/Amy/blob/dev/scripts/systemtest/systemtests.sh)
### Description
This script runs a system test in a docker container with the help of docker-compose.
The compose file is located at [scripts/systemtest/docker-compose.yml](https://github.com/AmyAssist/Amy/blob/dev/scripts/systemtest/docker-compose.yml) and contains the main container and a mqtt broker.
The systemtest first starts the two containers and waits for 20 seconds. Then it checks if the webserver is online. Then it stops the containers again. Finally it checks that the exit code of the container is correct and that no errors are in the logs of the container.
### Requirements
A docker engine, docker-compose, and curl.
### Parameters
No parameter.

