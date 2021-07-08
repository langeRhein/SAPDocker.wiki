# Config Docker Hub

# Get Dockerfile from GIT


# Import Docker Image from tar file 
## Delete all images
* docker rmi $(docker images -q)
## Show all images
* docker image ls
## Import image from tar
* docker load --input fedora.tar
## Rename image
* docker tag dataliquid/was_liberty:javaee7 123pl1794/dgcs
## Docker Login
docker login
## Push Docker image
* docker push 123pl1794/dgcs

