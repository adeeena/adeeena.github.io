---
layout: post
title: C# - Using ping
categories:
- c#
- useful extensions
- ping
tags:
- C#
- C# Useful extensions
- Coding
- Networking
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/c-using-ping
show_date: true
description: using System.Net.NetworkInformation; public static bool PingHost(string
  nameOrAddress) { bool pingable = false; Ping pinger = null; try { pinger = new Ping();
  PingReply reply = pinger.Send(nameOrAddress); pingable = repl
excerpt: using System.Net.NetworkInformation; public static bool PingHost(string nameOrAddress)
  { bool pingable = false; Ping pinger = null; try { pinger = new Ping(); PingReply
  reply = pinger.Send(nameOrAddress); pingable = repl
---

{% raw %}
>     using System.Net.NetworkInformation;
>     
>     public static bool PingHost(string nameOrAddress)
>     {
>         bool pingable = false;
>         Ping pinger = null;
>     
>         try
>         {
>             pinger = new Ping();
>             PingReply reply = pinger.Send(nameOrAddress);
>             pingable = reply.Status == IPStatus.Success;
>         }
>         catch (PingException)
>         {
>             // Discard PingExceptions and return false;
>         }
>         finally
>         {
>             if (pinger != null)
>             {
>                 pinger.Dispose();
>             }
>         }
>     
>         return pingable;
>     }
>     

### Mirror from
[StackOverflow - Using ping in c# - https://stackoverflow.com/questions/11800958/using-ping-in-c-sharp/11804416#11804416](https://stackoverflow.com/questions/11800958/using-ping-in-c-sharp/11804416#11804416)
{% endraw %}
