---
layout: post
title: Forced password change at next logon and RDP
categories:
- rdp
- remote desktop
- security
tags:
- Microsoft
- Password Change
- RDP
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/forced-password-change-at-next-logon-and-rdp
show_date: true
description: 'If your AD account has the “User must change password at next logon”
  option enabled: ![](/images/blog/047/clipimage001thumb.png) and you try to logon
  to a RDP session (with correct credentials): ![](/images/blog/047/imag'
excerpt: 'If your AD account has the “User must change password at next logon” option
  enabled: ![](/images/blog/047/clipimage001thumb.png) and you try to logon to a RDP
  session (with correct credentials): ![](/images/blog/047/imag'
---

{% raw %}
If your AD account has the “User must change password at next logon” option enabled:

![](/images/blog/047/clip_image001_thumb.png)

and you try to logon to a RDP session (with correct credentials):

![](/images/blog/047/image_thumb2.png)

you might encounter this error message:

![](/images/blog/047/image_thumb3.png)

### Client side

Well, if the server allows it, you can temporary disable “Credential Security Support Provider (CredSSP)” in the RPD client. This disables Network Layer Authentication, the pre-RPD-connection authentication, and therefore enables you to change your password via RDP. CredSSP is enabled by default in the RDP client on Windows Vista and forward.

There is no option to disable CredSSP in the RDP client, so here is how you have to do it:

* Start mstsc.exe
* Click Show Options
* Click Save As

![](/images/blog/047/image_thumb4.png)

* Call it **ChangePassword.rpd** (or anything you’d like, but avoid the name **Default.rdp**)
* Open the saved **ChangePassword.rpd** in Notepad
* Add a new row at the end with the following text:
**enablecredsspsupport:i:0**


![](/images/blog/047/clip_image003_thumb.png)

* Save the rdp file
* Double-click the rdp file
* Enter the name/IP of a domain connected computer with RDP enabled


Instead of the local Windows Security prompt (the second image in the blog post) you should see a Windows Logon screen on the remote computer (if not, read on anyway):

![](/images/blog/047/image_thumb5.png)

If the account you log on with at this point has the “User must change password at next logon” option enabled, you get notified about that:

![](/images/blog/047/image_thumb6.png)

By clicking OK, you have the possibility to change the password.
After changing the password you get confirmation about the change.

Clicking OK logs you in.

([Source: https://mssec.wordpress.com/2015/12/26/forced-password-change-at-next-logon-and-rdp/](https://mssec.wordpress.com/2015/12/26/forced-password-change-at-next-logon-and-rdp/)
{% endraw %}
