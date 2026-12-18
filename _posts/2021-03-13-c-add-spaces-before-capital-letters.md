---
layout: post
title: C# - Add spaces before Capital Letters
categories:
- c#
- c# useful extensions
tags:
- C#
- C# Useful extensions
- Text Processing
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/c-add-spaces-before-capital-letters
show_date: true
image: /images/blog/007/christina-deravedisian-6wHMi9xXPeQ-unsplash.jpg
description: Given the string "ThisStringHasNoSpacesButItDoesHaveCapitals" what is
  the best way to add spaces before the capital letters. So the end string would be
  "This String Has No Spaces But It Does Have Capitals" Here is my att
excerpt: Given the string "ThisStringHasNoSpacesButItDoesHaveCapitals" what is the
  best way to add spaces before the capital letters. So the end string would be "This
  String Has No Spaces But It Does Have Capitals" Here is my att
---

{% raw %}
Given the string "ThisStringHasNoSpacesButItDoesHaveCapitals" what is the best way to add spaces before the capital letters. So the end string would be "This String Has No Spaces But It Does Have Capitals"

Here is my attempt with a RegEx:

>     System.Text.RegularExpressions.Regex.Replace(value, "[A-Z]", " $0")


### Solution

This function

>     public static string AddSpacesToSentence(this string text, bool preserveAcronyms = false)
>     {
>             if (string.IsNullOrWhiteSpace(text))
>                return string.Empty;
>             StringBuilder newText = new StringBuilder(text.Length * 2);
>             newText.Append(text[0]);
>             for (int i = 1; i < text.Length; i++)
>             {
>                 if (char.IsUpper(text[i]))
>                     if ((text[i - 1] != ' ' && !char.IsUpper(text[i - 1])) ||
>                         (preserveAcronyms && char.IsUpper(text[i - 1]) && 
>                          i < text.Length - 1 && !char.IsUpper(text[i + 1])))
>                         newText.Append(' ');
>                 newText.Append(text[i]);
>             }
>             return newText.ToString();
>     }
     

Will do it 100,000 times in 2,968,750 ticks, the regex will take 25,000,000 ticks (and thats with the regex compiled).

It's better, for a given value of better (i.e. faster) however it's more code to maintain. "Better" is often compromise of competing requirements.

### Source
[StackOverflow - C# - Add spaces before Capital Letters - https://stackoverflow.com/questions/272633/add-spaces-before-capital-letters](https://stackoverflow.com/questions/272633/add-spaces-before-capital-letters)

[Archive link - https://archive.ph/DvhAJ](https://archive.ph/DvhAJ)
{% endraw %}
