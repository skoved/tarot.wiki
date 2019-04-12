This page contains information on what is required to run and develop the Tarot web app

## Javascript
* node.js is used for the backend of the web app. I'm using version 10 (specifically version 10.15.3). Node.js also installs npm which is needed to install the dependencies for both the frontend and backend
* react is used on the fronted which is installed through npm

## Docker
* check out the [Docker](github.com/skoved/tarot/wiki/Docker-Installation) page
* docker is required to run both the frontend and the backend. actually the project won't run properly if it's not run through docker
* in addition to docker you will also need docker-compose. Installation instructions also on the [Docker](github.com/skoved/tarot/wiki/Docker-Installation) page

## CI/CD
* I haven't decided on a CI tool to use (I'm probably going to use CircleCI or TravisCI). Since I haven't dockerized yet I'm not thinking about it tho
* Don't have a deployment environment. If I feel like spending money, I might buy a cloud vm