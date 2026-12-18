---
layout: post
title: C# - Math statistics with Linq
categories:
- c#
- useful extensions
- coding
- linq
tags:
- Programming
- C#
- C# Useful extensions
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/c-math-stats-with-linq
show_date: true
description: I have a collection of person objects (IEnumerable) and each person has
  an age property. I want to generate stats on the collection such as Max, Min, Average,
  Median, etc on this age property. What is the most elegant wa
excerpt: I have a collection of person objects (IEnumerable) and each person has an
  age property. I want to generate stats on the collection such as Max, Min, Average,
  Median, etc on this age property. What is the most elegant wa
---

{% raw %}
I have a collection of person objects (IEnumerable) and each person has an age property.

I want to generate stats on the collection such as Max, Min, Average, Median, etc on this age property.

What is the most elegant way of doing this using LINQ?


### Max
>     var max = persons.Max(p => p.age);

### Min
>     var min = persons.Min(p => p.age);

### Average
>     var average = persons.Average(p => p.age);

### Median
>     int count = persons.Count();
>     var orderedPersons = persons.OrderBy(p => p.age);
>     float median = orderedPersons.ElementAt(count/2).age + orderedPersons.ElementAt((count-1)/2).age;
>     median /= 2;

### Extension method

>     public class CollectionExtensions
>     {
>     	public double Median(this IList<int> items)
>     	{
>     		int count = items.Count();
>     	    var ordered = items.OrderBy(p => p.age);
>          	double median = items.ElementAt(count/2).age + items.ElementAt((count-1)/2).age;
>     	    return median /= 2;
>     	}
>     }


### Mirror from
[StackOverflow - Math stats with Linq - https://stackoverflow.com/questions/4134366/math-stats-with-linq/10738416#10738416](https://stackoverflow.com/questions/4134366/math-stats-with-linq/10738416#10738416)
{% endraw %}
