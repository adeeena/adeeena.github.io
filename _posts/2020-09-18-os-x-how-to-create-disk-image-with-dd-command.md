---
layout: post
title: OS X - How To Create Disk Image with dd command
categories:
- osx
- dd
- backup
tags:
- Macintosh
- OS X
- dd
- Backup
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/os-x-how-to-create-disk-image-with-dd-command
show_date: true
description: 'How do I create or write to images to disk on Apple Mac OS X (macOS)
  Unix operating system with dd command? The procedure is as follows: Open the Terminal
  app Get disk list with the diskutil list To create the disk image'
excerpt: 'How do I create or write to images to disk on Apple Mac OS X (macOS) Unix
  operating system with dd command? The procedure is as follows: Open the Terminal
  app Get disk list with the diskutil list To create the disk image'
---

{% raw %}
How do I create or write to images to disk on Apple Mac OS X (macOS) Unix operating system with dd command?


The procedure is as follows:

* Open the Terminal app
* Get disk list with the `diskutil list`
* To create the disk image: `dd if=/dev/DISK of=image.dd bs=512`
* To write the disk image: `dd if=image.dd of=/dev/DISK`

### Mirror from
[CIberciti.biz - https://www.cyberciti.biz/faq/how-to-create-disk-image-on-mac-os-x-with-dd-command/](https://www.cyberciti.biz/faq/how-to-create-disk-image-on-mac-os-x-with-dd-command/)

[Archive.is mirror - https://archive.vn/dS8b0](https://archive.vn/dS8b0)
{% endraw %}
