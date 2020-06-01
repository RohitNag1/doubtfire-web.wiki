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
2. Add Docker’s official GPG key: 
 
```
$curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-ke
```
Verify that you now have the key with the fingerprint 9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88, by searching for the last 8 characters of the fingerprint.

```
$sudo apt-key fingerprint 0EBFCD88

pub  rsa4096 2017-02-22 [SCEA]
     9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88
uid          [ unknown] Docker Release (CE deb) <docker@docker.com>
sub  rsa4096 2017-02-22 [s]
```
## Installing Docker Engine 

1. Update the apt package index, and install the latest version of Docker Engine and containerd, or go to the next step to install a specific version: 

```
$sudo apt-get update
$sudo apt-get install docker-ce-cli containerd.io
```

* If there are multiple Docker repositories? 

If you have multiple Docker repositories enabled, installing or updating without specifying a version in the apt-get install or apt-get update command always installs the highest possible version, which may not be appropriate for your stability needs. 

2. To install a specific version of Docker Engine, list the available versions in the repo, then select and install: 

a. List the versions available in your repo: 

```
$ apt-cache madison docker-ce

  docker-ce | 5:18.09.1~3-0~ubuntu-xenial | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
  docker-ce | 5:18.09.0~3-0~ubuntu-xenial | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
  docker-ce | 18.06.1~ce~3-0~ubuntu       | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
  docker-ce | 18.06.0~ce~3-0~ubuntu       | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
```
b. Install a specific version using the version string from the second column, for example, ```5:18.09.1~3-0~ubuntu-xenial.```

```
$ sudo apt-get install docker-ce=<VERSION_STRING> docker-ce-cli=<VERSION_STRING> containerd.io
```

3. Verify that Docker Engine is installed correctly by running the hello-world image. 

```
$ sudo docker run hello-world
```
This command downloads a test image and runs it in a container. When the container runs, it prints an informational message and exits. 

Docker Engine is installed and running. The docker group is created but no users are added to it. You need to use sudo to run Docker commands. 

### Upgrade Docker Engine

To upgrade Docker Engine, download the newer package file and repeat the installation procedure, pointing to the new file. 

## Setting up of Doubtfire web: 

If you will be using Docker, follow the instructions there. 

Before you get started, make sure you have the Doubtfire API up and running. You will need to do this before continuing. 

First, clone the web repository, and change to the root directory: 

```
$git-clone https://github.com/doubtfire-lms/doubtfire-web.git
$cd ./doubtfire-web
```
You can automate the installation process by running the automated setup script: 

```
$ ./setup.sh
```

### Creating Dockerfile: 
By going into the same folder of the application, we need to create a Dockerfile without an extension.By going into the terminal and run the command, touch Dockerfile, a Dockerfile is going to be created. 

```touch Dockerfile```

```
FROM debian:stretch

ENV DEBIAN_FRONTEND noninteractive

# Install build dependencies. Note that python is required to build Node.
RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y --no-install-recommends \
    autoconf \
    bison \
    build-essential \
    ca-certificates \
    curl \
    git-core \
    libcurl4-openssl-dev \
    libffi-dev \
    libgdbm3 \
    libgdbm-dev \
    libreadline-dev \
    libncurses5-dev \
    libsqlite3-dev \
    libssl-dev \
    libxml2-dev \
    libxslt1-dev \
    libyaml-dev \
    python \
    sqlite3 \
    zlib1g-dev \
    software-properties-common

RUN curl -sL https://deb.nodesource.com/setup_12.x | bash -

RUN apt-get install nodejs

RUN node -v && npm -v

# Clone everything, and setup the path.
RUN git clone https://github.com/rbenv/rbenv.git /root/.rbenv && \
    git clone https://github.com/rbenv/ruby-build.git /root/.rbenv/plugins/ruby-build


ENV PATH /root/.rbenv/shims:/root/.rbenv/bin:$PATH

ARG RUBY_VERSION=2.5.1

ENV RUBY_VERSION=${RUBY_VERSION}

RUN rbenv install ${RUBY_VERSION}

RUN CONFIGURE_OPTS="--disable-install-doc" rbenv global ${RUBY_VERSION} && \
    gem install bundler

WORKDIR /doubtfire-web

EXPOSE 4200

ENV NODE_ENV docker

# Ruby required for SASS
RUN gem install sass

# To rebuild Docker image faster, copy dependency information files only
COPY package.json package-lock.json /doubtfire-web/

RUN npm install

CMD npm start
```
The FROM command is an important Docker command, allowing you to pull dependencies from other images, in this case, the stretch version of Debian. 

ENV sets an environment variable available within the container, useful for setting variables that software needs to run. 

RUN issues commands used to prepare the container for use  

WORKDIR has been set to /doubtfire-web to define the working directory of the docker container 

package-lock.json will avoid the general behavior of installing updated minor version so when someone clones your repo and run npm install in their machine.  

NPM will look into package-lock.json and install exact versions of the package as the owner has installed so it will ignore the ^ and ~ from package.json. 

EXPOSE 4200 - the EXPOSE instruction informs Docker that the container listens on the specified network port at runtime. 

### Creating a Docker image: 

When running this command, Docker will create your image. This can take a while, depending on the power of your computer. 

```
docker image build [OPTIONS] PATH | URL |-
```
When running this command, Docker will create your image. This can take a while, depending on the power of your computer. 

```
docker image ls
```

Link:https://docs.docker.com/engine/reference/commandline/image_build/ 
