---
layout: post
title: 'C# - .NET Core: Remove null fields from API JSON response'
categories:
- c#
- api
- JSON
tags:
- C#
- .NET Core
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/c-net-core-remove-null-fields-from-api-json-response
show_date: false
image: /images/blog/023/clark-van-der-beken-lNCJD6NXc2U-unsplash.jpg
description: On a global level in .NET Core (all API responses), how can I configure
  Startup.cs so that null fields are removed/ignored in JSON responses? Using Newtonsoft.Json,
  you can apply the following attribute to a property, bu
excerpt: On a global level in .NET Core (all API responses), how can I configure Startup.cs
  so that null fields are removed/ignored in JSON responses? Using Newtonsoft.Json,
  you can apply the following attribute to a property, bu
---

{% raw %}
On a global level in .NET Core (all API responses), how can I configure `Startup.cs` so that null fields are removed/ignored in JSON responses?

Using `Newtonsoft.Json`, you can apply the following attribute to a property, but I'd like to avoid having to add it to every single one:

>     [JsonProperty(NullValueHandling = NullValueHandling.Ignore)]
>     public string FieldName { get; set; }
>     [JsonProperty(NullValueHandling = NullValueHandling.Ignore)]
>     public string OtherName { get; set; }


### Solution

#### .NET Core 1.0

In `Startup.cs`, you can attach `JsonOption`s to the service collection and set various configurations, including removing null values, there:

>     public void ConfigureServices(IServiceCollection services)
>     {
>          services.AddMvc()
>                  .AddJsonOptions(options => {
>                     options.SerializerSettings.NullValueHandling = NullValueHandling.Ignore;
>          });
>     }

#### .NET Core 3.1

Instead of this line:

>     options.SerializerSettings.NullValueHandling = NullValueHandling.Ignore;

Use:

>     options.JsonSerializerOptions.IgnoreNullValues = true;

#### .NET 5.0

Instead of both variants above, use:

>     options.JsonSerializerOptions.DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull;

The variant from .NET Core 3.1 still works, but it is marked as `NonBrowsable` (so you never get the IntelliSense hint about this parameter), so it is very likely that it is going to be obsoleted at some point.

### Source
[StackOverflow - .NET Core: Remove null fields from API JSON response - https://stackoverflow.com/questions/44595027/net-core-remove-null-fields-from-api-json-response](https://stackoverflow.com/questions/44595027/net-core-remove-null-fields-from-api-json-response)
{% endraw %}
