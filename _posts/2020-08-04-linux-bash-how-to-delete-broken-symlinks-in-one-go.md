---
layout: post
title: Linux Bash - How to delete broken symlinks in one go?
categories:
- linux
- bash
tags:
- Linux
- Bash
- symlinks
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/linux-bash-how-to-delete-broken-symlinks-in-one-go
show_date: true
description: 'How do I get rid of all the broken symlinks I just created in a single
  fell swoop? This simple one liner does the job quite fast, requires GNU find: find
  . -xtype l -delete A bit of explanation: -xtype l tests for links '
excerpt: 'How do I get rid of all the broken symlinks I just created in a single fell
  swoop? This simple one liner does the job quite fast, requires GNU find: find .
  -xtype l -delete A bit of explanation: -xtype l tests for links '
---

{% raw %}
How do I get rid of all the broken symlinks I just created in a single fell swoop?


This simple one liner does the job quite fast, requires GNU find:

>     find . -xtype l -delete

A bit of explanation:

`-xtype l` tests for links that are broken (it is the opposite of `-type`)

`-delete` deletes the files directly, no need for further bothering with `xargs` or `-exec`

NOTE: `-xtype l` means `-xtype low case L`.

### Mirror from

[Unix/Linux StackExchange - bash- How to delete broken symlinks in one go?](https://unix.stackexchange.com/questions/314974/how-to-delete-broken-symlinks-in-one-go)
{% endraw %}
