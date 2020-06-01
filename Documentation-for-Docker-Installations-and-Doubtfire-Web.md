# Table of Contents

* Getting Started with Docker 
* OS requirements 
* Installation of Docker  
* Setting up of Doubtfire web 

## Getting Started with Docker 

Docker is an application that simplifies the process of managing application processes in containers. Containers let you run your applications in resource-isolated processes.  
They’re similar to virtual machines, but containers are more portable, more resource-friendly, and more dependent on the host operating system. 
When we want to use Docker to build our Docker image and run our container, we have to install Docker. 

## OS requirements 

To install Docker Engine, you need the 64-bit version of one of these Ubuntu versions: 
* Ubuntu Eoan 19.10 
* Ubuntu Bionic 18.04 (LTS) 
* Ubuntu Xenial 16.04 (LTS) 

Docker Engine is supported on x86_64 (or amd64), armhf, arm64, s390x (IBM Z), and ppc64le (IBM Power) architectures. 

## Uninstall old versions 

Older versions of Docker were called docker, docker.io, or docker-engine. If these are installed, uninstall them: 

```
$sudo apt-get remove docker docker-engine docker.io containerd runc
```

It’s OK if apt-get reports that none of these packages are installed. 
The contents of /var/lib/docker/, including images, containers, volumes, and networks, are preserved. The Docker Engine package is now called docker-ce. 

Link: https://docs.docker.com/engine/install/ubuntu/#prerequisites 

## Installation of Docker 

Before you install Docker Engine for the first time on a new host machine, you need to set up the Docker repository. Afterward, you can install and update Docker from the repository. 

### Set up the repository 

1. Update the apt package index and install packages to allow apt to use a repository over HTTPS: 

```
$sudo apt-get update

$sudo apt-get install \
   apt-transport-https \
   ca-certificates \
   curl \
   gnupg-agent \
   software-properties-common
```
