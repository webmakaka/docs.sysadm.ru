---
layout: page
title: Скачать запись стрима с твича в ubuntu
description: Скачать запись стрима с твича в ubuntu
keywords: linux, ubuntu, youtube, скачать, playlist, yt-dlp
permalink: /desktop/linux/ubuntu/twitch-download-stream/
---

# Скачать запись стрима с твича в ubuntu

<br/>

**Делаю:**  
2026.11.08

<br/>

```shell
$ twitch-dl download -s 00:23:06 -e 00:25:44 https://www.twitch.tv/videos/28354
```

<br/>

**Делаю:**  
2026.12.04

### Оказалось, что можно запустить стрим в плеере

Когда под раздачу ограничений роскомнадзора попали трансляции твича и вместо видео был черный квадрат с бесконечно крутящимся кружком, помог данный способ.

<br/>

https://twitch.tv/aurateur - стрим который нужно запустить

```shell
$ streamlink --twitch-disable-ads --player=mpv https://twitch.tv/aurateur best
```
