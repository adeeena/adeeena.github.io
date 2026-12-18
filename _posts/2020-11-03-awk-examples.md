---
layout: post
title: AWK examples
categories:
- linux
- bash
- awk
tags:
- Linux
- Text Processing
- Bash
- AWK
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/awk-examples
show_date: true
image: /images/blog/006/emily-bernal-r2F5ZIEUPtk-unsplash.jpg
description: 'Few examples for AWK text processor. Example 1 Input card 0: AudioCard4888
  [USB Audio Device] Output The card ID (in the example above: 0. Query echo "$(echo
  "card 0: AudioCard4888 [USB Audio Device]" | awk -F":" ''{print'
excerpt: 'Few examples for AWK text processor. Example 1 Input card 0: AudioCard4888
  [USB Audio Device] Output The card ID (in the example above: 0. Query echo "$(echo
  "card 0: AudioCard4888 [USB Audio Device]" | awk -F":" ''{print'
---

{% raw %}
Few examples for AWK text processor.


### Example 1

#### Input
>     card 0: AudioCard_4888 [USB Audio Device]

#### Output
The card ID (in the example above: `0`.

#### Query
>     echo "$(echo "card 0: AudioCard_4888 [USB Audio Device]" | awk -F":" '{print $1}' | awk -F" " '{print $2}')"



### Example 2

#### Input
>     card 0: AudioCard_4888 [USB Audio Device]

#### Output
The number after the AudioCard text (in the example above: `4888`.

#### Query
>     echo "$(echo "card 0: AudioCard_4888 [USB Audio Device]" | awk -F"_" '{print $2}' | awk -F" " '{print $1}')"
{% endraw %}
