---
layout: post
title: C# - How to call TryParse dynamically for each DateTime format?
categories:
- c#
- coding
- useful extensions
tags:
- C#
- DateTime
- TryParse
- C# Useful extensions
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/c-how-to-call-tryparse-dynamically-for-each-datetime-format
show_date: false
description: You could call the TryParse method dynamically using Reflection. This
  way you won't get a time consuming Exception if the conversion fails. public static
  DateTime? TryConvertValue(string stringValue) { DateTime converted
excerpt: You could call the TryParse method dynamically using Reflection. This way
  you won't get a time consuming Exception if the conversion fails. public static
  DateTime? TryConvertValue(string stringValue) { DateTime converted
---

{% raw %}
You could call the `TryParse` method dynamically using Reflection. This way you won't get a time consuming Exception if the conversion fails.


>     public static DateTime? TryConvertValue(string stringValue)
>     {
>         DateTime convertedValue = null;
>     
>         if (string.IsNullOrEmpty(stringValue))
>         {
>             return null;
>         }
>         
>         Type[] argTypes = { typeof(string), targetType.MakeByRefType() };
>         var tryParseMethodInfo = typeof(DateTime).GetMethod("TryParse", argTypes);
>         if (tryParseMethodInfo == null)
>         {
>             return null;
>         }
>     
>         object[] args = { stringValue, null };
>         var successfulParse = (bool)tryParseMethodInfo.Invoke(null, args);
>         if (!successfulParse)
>         {
>             return null;
>         }
>     
>         convertedValue = (T)args[1];
>         return null;
>     }
>     

### Mirror from
[StackOverflow - How to call TryParse dynamically - https://stackoverflow.com/questions/11481853/how-to-call-tryparse-dynamically](https://stackoverflow.com/questions/11481853/how-to-call-tryparse-dynamically)

[Archive.is mirror - https://archive.vn/NF662](https://archive.vn/NF662)
{% endraw %}
