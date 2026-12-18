---
layout: post
title: C# - How can I generate random alphanumeric strings?
categories:
- c#
- useful extensions
- coding
- .net
- random
tags:
- Programming
- C#
- C# Useful extensions
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/c-random-8-characters-string
show_date: false
description: 'How can I generate a random 8 character alphanumeric string in C? private
  static Random random = new Random(); public static string RandomString(int length)
  { const string chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"; '
excerpt: 'How can I generate a random 8 character alphanumeric string in C? private
  static Random random = new Random(); public static string RandomString(int length)
  { const string chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"; '
---

{% raw %}
How can I generate a random 8 character alphanumeric string in C#?


>     private static Random random = new Random();
>     public static string RandomString(int length)
>     {
>         const string chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
>         return new string(Enumerable.Repeat(chars, length)
>           .Select(s => s[random.Next(s.Length)]).ToArray());
>     }

(Note: The use of the `Random` class makes this unsuitable for anything security related, such as creating passwords or tokens. Use the `RNGCryptoServiceProvider` class if you need a strong random number generator.)

### Mirror from
[StackOverflow - C# - How can I generate random alphanumeric strings? - https://stackoverflow.com/questions/1344221/how-can-i-generate-random-alphanumeric-strings/1344242#1344242](https://stackoverflow.com/questions/1344221/how-can-i-generate-random-alphanumeric-strings/1344242#1344242)
{% endraw %}
