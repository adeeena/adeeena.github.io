---
layout: post
title: C# - WPF/XAML - How to make all text upper case in TextBlock?
categories:
- c#
- coding
- wpf
- xaml
tags:
- Programming
- C#
- WPF
- XAML
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/c-wpf-how-to-make-all-text-uppercase
show_date: false
description: I want all characters in a TextBlock to be displayed in uppercase <TextBlock
  Name="tbAbc" FontSize="12" TextAlignment="Center" Text="Channel Name" Foreground="{DynamicResource
  {x:Static r:RibbonSkinResources.RibbonGroupL
excerpt: I want all characters in a TextBlock to be displayed in uppercase <TextBlock
  Name="tbAbc" FontSize="12" TextAlignment="Center" Text="Channel Name" Foreground="{DynamicResource
  {x:Static r:RibbonSkinResources.RibbonGroupL
---

{% raw %}
I want all characters in a TextBlock to be displayed in uppercase

>     <TextBlock Name="tbAbc"
>            FontSize="12"
>            TextAlignment="Center"
>            Text="Channel Name"
>            Foreground="{DynamicResource {x:Static
>               r:RibbonSkinResources.RibbonGroupLabelFontColorBrushKey}}" />

The strings are taken through Binding. I don't want to make the strings uppercase in the dictionary itself.


### Solution

Implement a custom converter.

>     using System.Globalization;
>     using System.Windows.Data;
>     // ...
>     public class StringToUpperConverter : IValueConverter
>     {
>         public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
>         {
>             if (value != null && value is string )
>             {
>                 return ((string)value).ToUpper();
>             }
>     
>             return value;
>         }
>     
>         public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
>         {
>             return null;
>         }
>     }

Then include that in your XAML as a resource:

>     <local:StringToUpperConverter  x:Key="StringToUpperConverter"/>

And add it to your binding:

>     Converter={StaticResource StringToUpperConverter}

### Mirror from
[StackOverflow - WPF/XAML: How to make all text upper case in TextBlock? - https://stackoverflow.com/questions/24956046/wpf-xaml-how-to-make-all-text-upper-case-in-textblock/24956232#24956232](https://stackoverflow.com/questions/24956046/wpf-xaml-how-to-make-all-text-upper-case-in-textblock/24956232#24956232)
{% endraw %}
