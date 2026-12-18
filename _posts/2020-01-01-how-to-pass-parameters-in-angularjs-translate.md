---
layout: post
title: How to pass parameters in angular-translate?
categories:
- angularjs
tags:
- Programming
- Javascript
- AngularJS
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/how-to-pass-parameters-in-angularjs-translate
show_date: false
description: 'This page concerns on how to pass parameters on angular-translate. Source
  text: ![](/images/blog/059/Annotation%202020-07-16%20094123.png) From codebehind:
  $translate.instant(translationKey, { ''MyTranslationVariable'': No'
excerpt: 'This page concerns on how to pass parameters on angular-translate. Source
  text: ![](/images/blog/059/Annotation%202020-07-16%20094123.png) From codebehind:
  $translate.instant(translationKey, { ''MyTranslationVariable'': No'
---

{% raw %}
This page concerns on how to pass parameters on angular-translate.


### Source text:
![](/images/blog/059/Annotation%202020-07-16%20094123.png)

### From codebehind:
>     $translate.instant(translationKey, { 'MyTranslationVariable': Notifications.MessagesCount }

![](/images/blog/059/Annotation%202020-07-16%20094542.png)

### From HTML:
>     {{ 'translation-key' | translate:{ MyTranslationVariable: Notifications.MessagesCount } }}
     
![](/images/blog/059/Annotation%202020-07-16%20094225.png)
{% endraw %}
