---
layout: post
title: Getting the ng-object selected with ng-change
categories:
- angularjs
tags:
- Coding
- Javascript
- AngularJS
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/getting-the-ng-object-selected
show_date: false
description: <select ng-options="size as size.name for size in sizes" ng-model="item"
  ng-change="update()"</select Then in your update() method, $scope.item will be set
  to the currently selected item. And whatever code needed item.si
excerpt: <select ng-options="size as size.name for size in sizes" ng-model="item"
  ng-change="update()"</select Then in your update() method, $scope.item will be set
  to the currently selected item. And whatever code needed item.si
---

{% raw %}
>     <select ng-options="size as size.name for size in sizes" 
>     ng-model="item" ng-change="update()"></select>


Then in your `update()` method, `$scope.item` will be set to the currently selected item.

And whatever code needed `item.size.code`, can get that property via `$scope.item.code`.
{% endraw %}
