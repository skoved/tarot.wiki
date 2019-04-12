**We're gonna be using docker, so you should install it**
- [Docker for Mac](https://docs.docker.com/docker-for-mac/install/)
- [Docker for Fedora](https://docs.docker.com/install/linux/docker-ce/fedora/)
- [Docker for Windows](https://docs.docker.com/docker-for-windows/install/)
- [Docker for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

I'm on version 18.09 but I'm sure any version close to this will be fine. Make sure that you can run the docker hello-world properly before moving on.

**For Linux:** After Docker is installed run this command to start docker (if you don't do this docker won't work)
`sudo systemctl start docker`

To verify that docker is installed correctly try this
`sudo docker run hello-world`

## Adding current user to Docker user group
This allows you to run docker commands without having to add sudo to the beginning (less typing is always better)

## Installing docker-compose
This is used to create and stand up all of the services. having docker installed and working is a pre-req