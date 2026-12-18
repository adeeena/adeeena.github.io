---
layout: post
title: C# - Can you get the column names from a SqlDataReader?
categories:
- c#
- coding
tags:
- Programming
- C#
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/c-get-column-names-of-datareader
show_date: false
description: After connecting to the database, can I get the name of all the columns
  that were returned in my SqlDataReader? Solution var reader = cmd.ExecuteReader();
  var columns = new List<string(); for(int i=0;i<reader.FieldCount;
excerpt: After connecting to the database, can I get the name of all the columns that
  were returned in my SqlDataReader? Solution var reader = cmd.ExecuteReader(); var
  columns = new List<string(); for(int i=0;i<reader.FieldCount;
---

{% raw %}
After connecting to the database, can I get the name of all the columns that were returned in my SqlDataReader?


### Solution

>     var reader = cmd.ExecuteReader();
>     
>     var columns = new List<string>();
>     
>     for(int i=0;i<reader.FieldCount;i++)
>     {
>        columns.Add(reader.GetName(i));
>     }

or

>     var columns = Enumerable.Range(0, reader.FieldCount)
>          .Select(reader.GetName).ToList();


### Mirror from
[StackOverflow - Can you get the column names from a SqlDataReader? - https://stackoverflow.com/questions/681653/can-you-get-the-column-names-from-a-sqldatareader](https://stackoverflow.com/questions/681653/can-you-get-the-column-names-from-a-sqldatareader)
{% endraw %}
