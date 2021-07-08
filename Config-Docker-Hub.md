# Config Docker Hub

# Get Dockerfile from GIT


# Import Docker Image from tar file 
## Delete all images
* docker rmi $(docker images -q)
## Show all images
* docker image ls
## Import image from tar
* docker load --input fedora.tar
