## Install Docker Engine And Docker Compose
- Follow the instructions on this [page](https://docs.docker.com/engine/install/) to install Docker on your server
- Always install the **latest** Docker engine!
- Also install docker compose!

## Security preparations
- Create a new user called "azzybot" and the respective group
- Assign the docker group to the newly created user

## Download the docker.zip
- Go to the [releases](https://github.com/Sella-GH/AzzyBot/releases) page
- Create a new folder called "AzzyBot" on your server
- Upload the file into the folder
- Extract the file and delete it
- Transfer ownership of this folder recursively to the newly created user
- Set the permissions of the folder recursively to 777