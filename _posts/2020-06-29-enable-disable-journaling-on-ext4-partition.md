---
layout: post
title: Enable / Disable Journaling on EXT4 partition
categories:
- linux
- ext4
tags:
- Linux
- Journaling
- Ext4
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/enable-disable-journaling-on-ext4-partition
show_date: true
description: '"^hasjournal" switched it off, "hasjournal" will switch it back on.
  The tune2fs command allows you to change options on a file system that already exists.
  To disable journaling: sudo mke2fs -t ext4 -O ^hasjournal /dev/sd'
excerpt: '"^hasjournal" switched it off, "hasjournal" will switch it back on. The
  tune2fs command allows you to change options on a file system that already exists.
  To disable journaling: sudo mke2fs -t ext4 -O ^hasjournal /dev/sd'
---

{% raw %}
"^has_journal" switched it off, "has_journal" will switch it back on.
The **tune2fs** command allows you to change options on a file system that already exists.


To disable journaling:

    sudo mke2fs -t ext4 -O ^has_journal /dev/sdb1

To (re)enable journaling:

    sudo tune2fs -O has_journal /dev/sdb1

The dumpe2fs command will let you see the state of the file system:

    sudo dumpe2fs -h /dev/sdb1
{% endraw %}
