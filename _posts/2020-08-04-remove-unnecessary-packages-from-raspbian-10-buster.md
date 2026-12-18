---
layout: post
title: Remove unnecessary packages from Raspbian 10 Buster
categories: []
tags: []
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/remove-unnecessary-packages-from-raspbian-10-buster
show_date: true
description: Scripts to remove unnecessary packages coming with "Recommended" bundle
  with Raspbian installer. TL;DR Do the job in one go sudo apt-get remove bluej geany
  greenfoot wolfram-engine \ mu-editor nodered scratch sonic-pi py
excerpt: Scripts to remove unnecessary packages coming with "Recommended" bundle with
  Raspbian installer. TL;DR Do the job in one go sudo apt-get remove bluej geany greenfoot
  wolfram-engine \ mu-editor nodered scratch sonic-pi py
---

{% raw %}
Scripts to remove unnecessary packages coming with "Recommended" bundle with Raspbian installer.


### TL;DR Do the job in one go

>     sudo apt-get remove bluej geany greenfoot* wolfram-engine \
>      mu-editor nodered scratch* sonic-pi python-sense* thonny smartsim \
>      libreoffice* claws-mail teamviewer-host realvnc-vnc* \
>      python-minecraftpi python3-minecraftpi minecraft-pi python-pygame \
>      code-the-classics -y
>     sudo apt autoremove

### Programming

>     sudo apt-get remove bluej geany greenfoot* wolfram-engine mu-editor \
>      nodered scratch* sonic-pi python-sense* thonny -y
>     sudo apt autoremove

Before:

![](/images/blog/090/Annotation%202020-08-04%20101615.png)

After:

![](/images/blog/090/Annotation%202020-08-04%20102148.png)


### Education

>     sudo apt-get remove smartsim -y
>     sudo apt autoremove

Before:

![](/images/blog/090/Annotation%202020-08-04%20102924.png)

After:

![](/images/blog/090/Annotation%202020-08-04%20103022.png)

### Office

>     sudo apt-get remove libreoffice* -y
>     sudo apt autoremove     

Before:

![](/images/blog/090/Screen%20Shot%202020-08-08%20at%2011.39.59.png)

After:

![](/images/blog/090/Screen%20Shot%202020-08-08%20at%2011.41.56.png)

### Internet

>     sudo apt-get remove claws-mail teamviewer-host realvnc-vnc* -y
>     sudo apt autoremove

Before:

![](/images/blog/090/Screen%20Shot%202020-08-08%20at%2011.42.21.png)

After:

![](/images/blog/090/Screen%20Shot%202020-08-08%20at%2011.49.30.png)

### Games

_NOTE:_ The games Boing, Bunner, Cavern, Myriapod are in the `Code the Classics` package.

>     sudo apt-get remove python-minecraftpi python3-minecraftpi \
>      minecraft-pi python-pygame code-the-classics -y
>     sudo apt autoremove

Before:

![](/images/blog/090/Screen%20Shot%202020-08-08%20at%2011.52.48.png)

After:

![](/images/blog/090/Screen%20Shot%202020-08-08%20at%2012.08.47.png)
{% endraw %}
