---
layout: post
title: C# - Why can't I cast from a List<MyClass> to List<object>?
categories:
- C#
tags:
- C#
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/why-cant-i-cast-from-a-list-less-than-myclass-greater-than-to-list-less-than-object-greater-than
show_date: true
image: /images/blog/096/artem-belinski-EhdMZpCuW98-unsplash.jpg
description: I have a List of objects, which are of my type QuoteHeader and I want
  to pass this list as a list of objects to a method which is able to accept a List<object.
  My line of code reads... Tools.MyMethod((List<object)MyListO
excerpt: I have a List of objects, which are of my type QuoteHeader and I want to
  pass this list as a list of objects to a method which is able to accept a List<object.
  My line of code reads... Tools.MyMethod((List<object)MyListO
---

{% raw %}
I have a `List` of objects, which are of my type `QuoteHeader` and I want to pass this list as a list of objects to a method which is able to accept a `List<object>`.

My line of code reads...

>     Tools.MyMethod((List<object>)MyListOfQuoteHeaders);

But I get the following error at design time...

>     Cannot convert type 'System.Collections.Generic.List<MyNameSpace.QuoteHeader>' 
>     to 'System.Collections.Generic.List<object>'

Do I need to do anything to my class to allow this? I thought that all classes inherit from object so I can't understand why this wouldn't work?


>    IEnumerable<Object> myNewEnumerable = myEnumerable.Cast<Object>();
    
### Source:
    
[Why can't I cast from a List<MyClass> to List<object>? - https://stackoverflow.com/a/5881725/1694775](https://stackoverflow.com/a/5881725/1694775)
{% endraw %}
