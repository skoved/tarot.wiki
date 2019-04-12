**Setup Page**

This page contains information on what is required to run and develop the Tarot web app

## Javascript
* node.js is used for the backend of the web app. I'm using version 10 (specifically version 10.15.3). Node.js also installs npm which is needed to install the dependencies for both the frontend and backend

## Docker
* check out the [Docker](github.com/skoved/tarot/wiki/Docker-Installation) page
* currently it is not being used but my goal is to dockerize both the client server and the backend so that the whole project can be deployed with just docker

## CI/CD
* I haven't decided on a CI tool to use (I'm probably going to use CircleCI or TravisCI). Since I haven't dockerized yet I'm not thinking about it tho
* Don't have a deployment environment. If I feel like spending money, I might buy a cloud vm