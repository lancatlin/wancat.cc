+++
title = "Synchan"
date = 2024-08-01
categories = []
tags = []
draft = false
showToc = true 
summary = ""
cover.image = "synchan.jpg"
weight = 2
year = "2024 – 2025"
technologies = ["TypeScript", "Electron", "React", "tRPC", "WebSocket", "Redux"]
+++

## Synchan

2024 - 2025

![](./synchan.jpg)
[Image: Lin Pei-Yao. Triangular Relationship / Three-Channel Loop Video / 03'39" / 2021](https://peiyao.run/2024-the-dual-double-channel/)

Multichannel video synchronization tool that works across devices and platforms, with mobile support.

## Background

Multichannel video playing is a common needs in modern art exhibitions.
The usual way to implement it is using dual monitors connected to the same computer,
and use proprietary video player to control it.

However, this method requires different monitors to be physically connected,
and doesn't allow using mobile devices as display.

Therefore, I developed a Web-based system to allow multidevice multichannel video synchronisation.

## Structure

The system consists of two parts: Server and Client

* **Server**
  * NodeJS, TypeScript, Electron, tRPC, Express, Socket.io
  * Store the video files
  * Manage the current playhead
  * Calculate the latency to each connected client
  * Periodically update current playhead to every client via WebSocket
  * Provide a tRPC and RESTful interface for control
  * Wrapped inside an Electron desktop application to simplify starting.
* **Clients**
  * TypeScript, ReactJS, Vite, tRPC, Socket.io, Redux
  * Connect to the server instance, load available videos
  * Dynamically syncing current playhead to the remote
  * Provide Admin interface when open inside Electron

## Real-Time Sync Engine

* Monitor the latency from server to each clients
* Use the latency to calculate the real playhead
* Use small speed up / slow down (1.05x - 0.95x) to match the playhead
* Can minimise the latency of multidevices to under 5ms (indistinguishable by human ear)

## Performance Optimisation via Preloading

* Preload and cache the file in client side (IndexedDB)
* Ensure stability during playback

## Cross-Platform Clients

* Clients: Support every platform with a browser, both desktops and mobile
  * Supported headless VLC client designed for Raspberry Pi
* Servers: Linux, MacOS, and Windows are supported
  * Headless version also available

## Easy-to-Use Interface

* Easy-to-use desktop interface to manage the video
* Autostart and play: Designed for unattended exhibition starting
* Independent to Internet: 100% works under local network

## Show Cases

### [Lin Pei-Yao Solo Exhibition: The Dual Double-Channel (2024)](https://yao-bite.github.io/exhibitions/2024-the-dual-double-channel/#gaze-triangle)

Used in work **Gaze Triangle**

* 3 video channels + 2 audio channels
* Server: Raspberry Pi 4
* Clients
  * Raspberry Pi 4 (same machine, connected monitor)
  * Mac Mini (projector + Bluetooth headset)
  * Android Phone (play audio by built-in speaker)

![](./synchan.jpg)
![](./synchan-3.webp)
![](./synchan-4.webp)

### [Lin Pei-Yao Solo Exhibition: Who is the speaker? (2025)](https://yao-bite.github.io/exhibitions/2025-who-is-the-speaker/#inter-view-with-a-philosopher)

Used in work **Inter-view with a Philosopher**

* 1 video + 2 audio channels
* Server: Mac Mini
* Clients
  * Mac Mini (same machine): Video + audio
  * Raspberry Pi 4 (audio only VLC client)
* Extra time-code control with [Actionwire](/en/projects/actionwire)

![](./who-is-the-speaker.webp)

## Want to Try?

Currently available by invitation only. For inquiries, please contact wancat@wancat.cc
