---
layout: post
title: How to run Docker and Docker Compose on Raspbian / Raspberry Pi
categories:
- docker
- docker-compose
- raspbian
- raspberry pi
tags:
- Docker
- Devops
- Raspberry Pi
- Raspbian
- Linux
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/how-to-install-docker-compose-on-raspbian
show_date: false
description: Installing Docker curl -fsSL get.docker.com -o get-docker.sh && sh get-docker.sh
  sudo groupadd docker sudo gpasswd -a pi docker docker run hello-world Installing
  Docker Compose sudo apt-get update sudo apt-get install -y
excerpt: Installing Docker curl -fsSL get.docker.com -o get-docker.sh && sh get-docker.sh
  sudo groupadd docker sudo gpasswd -a pi docker docker run hello-world Installing
  Docker Compose sudo apt-get update sudo apt-get install -y
---

{% raw %}
### Installing Docker

>     curl -fsSL get.docker.com -o get-docker.sh && sh get-docker.sh
>     sudo groupadd docker
>     sudo gpasswd -a pi docker
>     docker run hello-world
     
### Installing Docker Compose

>     sudo apt-get update
>     sudo apt-get install -y python python-pip
>     sudo pip install docker-compose
    
### Mirror from
[HOW TO RUN DOCKER AND DOCKER-COMPOSE ON RASPBIAN - https://manre-universe.net/how-to-run-docker-and-docker-compose-on-raspbian/](https://manre-universe.net/how-to-run-docker-and-docker-compose-on-raspbian/)
{% endraw %}
