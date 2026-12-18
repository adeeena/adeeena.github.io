---
layout: post
title: Javascript - Resetting a setTimeout
categories:
- resetting setTimeout
- setTimeout
- vanilla js
tags:
- Programming
- Javascript
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/javascript-resetting-a-settimeout
show_date: true
description: 'I have the following: window.setTimeout(function() { window.location.href
  = ''file.php''; }, 115000); How can I, via a .click function, reset the counter
  midway through the countdown? You can store a reference to that time'
excerpt: 'I have the following: window.setTimeout(function() { window.location.href
  = ''file.php''; }, 115000); How can I, via a .click function, reset the counter
  midway through the countdown? You can store a reference to that time'
---

{% raw %}
I have the following:

>     window.setTimeout(function() {
>         window.location.href = 'file.php';
>     }, 115000);

How can I, via a .click function, reset the counter midway through the countdown?


You can store a reference to that timeout, and then call clearTimeout on that reference.

>     // in the example above, assign the result
>     var timeoutHandle = window.setTimeout(...);
>     
>     // in your click function, call clearTimeout
>     window.clearTimeout(timeoutHandle);
>     
>     // then call setTimeout again to reset the timer
>     timeoutHandle = window.setTimeout(...);

### Mirror from
[StackOverflow - Resetting a setTimeout - https://stackoverflow.com/questions/1472705/resetting-a-settimeout/1472717#1472717](https://stackoverflow.com/questions/1472705/resetting-a-settimeout/1472717#1472717)
{% endraw %}
