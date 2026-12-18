---
layout: post
title: FFMpeg - How to create a thumbnail from the middle of a video?
categories:
- ffmpeg
tags:
- ffmpeg
- Linux
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/ffmpeg-how-to-create-a-thumbnail-from-the-middle-of-a-video
show_date: true
description: Is there a way to grab a video thumbnail in FFmpeg? I'd like to grab
  the middle-most frame as the video and use that as the thumbnail. Video duration
  is unknown. ffmpeg -ss ffmpeg -i input.mp4 2&1 | grep Duration | awk '
excerpt: Is there a way to grab a video thumbnail in FFmpeg? I'd like to grab the
  middle-most frame as the video and use that as the thumbnail. Video duration is
  unknown. ffmpeg -ss ffmpeg -i input.mp4 2&1 | grep Duration | awk '
---

{% raw %}
Is there a way to grab a video thumbnail in FFmpeg?

I'd like to grab the middle-most frame as the video and use that as the thumbnail. Video duration is unknown.


>     ffmpeg -ss `ffmpeg -i input.mp4 2>&1 | grep Duration | awk '{print $2}' | tr -d , | awk -F ':' \
>      '{print ($3+$2*60+$1*3600)/2}'` -i input.mp4  -y -f image2 -vcodec mjpeg -vframes 1  output.jpg

### Mirror from
[SuperUser - How to create a thumbnail from the middle of a video with FFmpeg - https://superuser.com/questions/477340/how-to-create-a-thumbnail-from-the-middle-of-a-video-with-ffmpeg](https://superuser.com/questions/477340/how-to-create-a-thumbnail-from-the-middle-of-a-video-with-ffmpeg)
{% endraw %}
