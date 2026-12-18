---
layout: post
title: How to run Docker and Docker Compose on Debian 10
categories:
- docker
- docker-compose
- debian
- debian 10
tags:
- Linux
- Docker
- Devops
- Debian
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/how-to-install-docker-compose-on-debian
show_date: false
description: 'Installing Docker sudo apt-get install apt-transport-https ca-certificates
  curl gnupg-agent software-properties-common curl -fsSL https://download.docker.com/linux/debian/gpg
  | sudo apt-key add - sudo add-apt-repository '
excerpt: 'Installing Docker sudo apt-get install apt-transport-https ca-certificates
  curl gnupg-agent software-properties-common curl -fsSL https://download.docker.com/linux/debian/gpg
  | sudo apt-key add - sudo add-apt-repository '
---

{% raw %}
### Installing Docker

>     sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common
>     curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -
>     sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/debian $(lsb_release -cs) stable"
>     sudo apt-get update
>     sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose
>     sudo usermod -aG docker your-user
>     sudo reboot

.. after reboot ..

>     docker un hello-world

![](/images/blog/055/Annotation%202020-07-21%20141335.png)
     
### Mirror from
[Docker - Install Docker Engine on Debian - https://docs.docker.com/engine/install/debian/](https://docs.docker.com/engine/install/debian/)
{% endraw %}
