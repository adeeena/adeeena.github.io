---
layout: post
title: Linux Bash - Adding timestamp to a filename with mv in BASH
categories:
- linux
- bash
- timestamp
tags:
- Linux
- Programming
- Bash
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/linux-bash-adding-timestamp-to-a-filename-with-mv-in-bash
show_date: true
description: I've got a program that adds to a log file while it's running. Over time
  that log file gets huge. I'd like to create a startup script which will rename and
  move the log file before each run, effectively creating separate
excerpt: I've got a program that adds to a log file while it's running. Over time
  that log file gets huge. I'd like to create a startup script which will rename and
  move the log file before each run, effectively creating separate
---

{% raw %}
I've got a program that adds to a log file while it's running. Over time that log file gets huge. I'd like to create a startup script which will rename and move the log file before each run, effectively creating separate log files for each run of the program.


>     mv server.log logs/$(date -d "today" +"%Y%m%d%H%M").log

There **must not** be a space between the plus sign and the double quotes.

### Mirror from

[StackOverflow - Adding timestamp to a filename with mv in BASH - https://stackoverflow.com/questions/8228047/adding-timestamp-to-a-filename-with-mv-in-bash/8229220#8229220](https://stackoverflow.com/questions/8228047/adding-timestamp-to-a-filename-with-mv-in-bash/8229220#8229220)
{% endraw %}
