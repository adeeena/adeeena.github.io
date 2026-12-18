---
layout: post
title: Angular 2+ - How to route?
categories:
- angular
- routing
tags:
- Angular 2+
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/angular-2-how-to-route
show_date: true
image: /images/blog/001/jack-delulio-y8vqhMsKLuA-unsplash.jpg
description: I have an angular 2+ project and when I run it from localhost:4200/route-a,
  it works fine and when I refresh the browser, all works well as expected. However,
  when I build it with ng build and run it from a web server, n
excerpt: I have an angular 2+ project and when I run it from localhost:4200/route-a,
  it works fine and when I refresh the browser, all works well as expected. However,
  when I build it with ng build and run it from a web server, n
---

{% raw %}
I have an angular 2+ project and when I run it from `localhost:4200/route-a`, it works fine and when I refresh the browser, all works well as expected. However, when I build it with `ng build` and run it from a web server, navigating to `localhost/route-a` returns a 404. Here is my code for routing:
 
>      imports: [BrowserModule, HttpModule, FormsModule, RouterModule.forRoot([
>         { path: 'home', component: HomeComponent },
>         { path: 'route-a', component: RouteAComponent },
>         { path: '', redirectTo: '/home', pathMatch: 'full' }
>       ])]


### Solution

In the import of the `RouterModule` where there is something like:

>     RouterModule.forRoot( routes )

You can add the `useHash` this way:

>     RouterModule.forRoot( routes, { useHash: true } )

then rebuild your project with the production flag and the URLs now will be like:

>     http://yourserver/#/page1/

this way, thanks to the hash, the app will work without any problems and the only thing needed is setting the `useHash` on the `RouterModule` and rebuilding your app.

### Source
[StackOverflow - How to route in angular 4 - https://stackoverflow.com/questions/44819308/how-to-route-in-angular-4](https://stackoverflow.com/questions/44819308/how-to-route-in-angular-4)

[Archive.ph link - https://archive.ph/wip/3LPBT](https://archive.ph/3LPBT)
{% endraw %}
