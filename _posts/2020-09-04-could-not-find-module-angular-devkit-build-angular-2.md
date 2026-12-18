---
layout: post
title: 'bash / Git: How to enter command with password for git pull?'
categories:
- git
- bash
tags:
- Git
- Bash
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/could-not-find-module-angular-devkit-build-angular-2
show_date: true
description: 'I want to do this command in one line: git pull && [my passphrase] How
  to do it? I found one way to supply credentials for a https connection on the command
  line. You just need to specify the complete URL to git pull and'
excerpt: 'I want to do this command in one line: git pull && [my passphrase] How to
  do it? I found one way to supply credentials for a https connection on the command
  line. You just need to specify the complete URL to git pull and'
---

{% raw %}
I want to do this command in one line:

>     git pull && [my passphrase]

How to do it?


I found one way to supply credentials for a https connection on the command line. You just need to specify the complete URL to git pull and include the credentials there:

>     git pull https://username:password@mygithost.com/my/repository

You do not need to have the repository cloned with the credentials before, this means your credentials don't end up in `.git/config`. (But make sure your shell doesn't betray you and stores the command line in a history file.)

### Mirror from
[bash - Git - How to enter command with password for git pull - https://stackoverflow.com/questions/11506124/how-to-enter-command-with-password-for-git-pull](https://stackoverflow.com/questions/11506124/how-to-enter-command-with-password-for-git-pull)
{% endraw %}
