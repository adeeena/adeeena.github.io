---
layout: post
title: Mac OS X Yosemite - Show hidden files
categories:
- osx
- yosemite
tags:
- Macintosh
- OS X
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/mac-os-x-yosemite-show-hidden-files
show_date: true
image: /images/blog/076/eberhard-grossgasteiger-deQe17KA95s-unsplash.jpg
description: 'To enable hidden files/folders in finder windows: Open Finder Open the
  Utilities folder Open a terminal window Copy and paste the following line in: defaults
  write com.apple.finder AppleShowAllFiles -boolean true Press r'
excerpt: 'To enable hidden files/folders in finder windows: Open Finder Open the Utilities
  folder Open a terminal window Copy and paste the following line in: defaults write
  com.apple.finder AppleShowAllFiles -boolean true Press r'
---

{% raw %}
To enable hidden files/folders in finder windows:

* Open Finder
* Open the Utilities folder
* Open a terminal window
* Copy and paste the following line in:

>     defaults write com.apple.finder AppleShowAllFiles -boolean true

* Press return
* Now hold ‘alt’ on the keyboard and right click on the Finder icon
* Click on `Relaunch`.

You should find you will now be able to see any hidden files or folders.

One you are done, perform the steps above however, replace the terminal command in step 4 with:
 

>     defaults write com.apple.finder AppleShowAllFiles -boolean false

### Source
[Zendesk - Show hidden files Mac OS X Yosemite - https://bimotech.zendesk.com/hc/en-gb/articles/222133288-Show-hidden-files-Mac-OS-X-Yosemite](https://bimotech.zendesk.com/hc/en-gb/articles/222133288-Show-hidden-files-Mac-OS-X-Yosemite)

[Archive link - https://archive.ph/vsIzx](https://archive.ph/vsIzx)
{% endraw %}
