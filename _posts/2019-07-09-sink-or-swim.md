---
layout: post
date: '2019-07-09 13:11 -1000'
published: false
title: Sink or Swim
tags:
  - OSCP
  - Exploit
  - Web
subtitle: branching out
---
I spent the last three days on one "easy" box called Optimum. This was because I lacked many hacker basics: didn't understand netcat, how to use binary or PoC exploits, or Msfvenom payloads for different PC architectures. To give an idea of how much I struggled and many things I tried, here's the folder I threw everything Optimum-related into. Not to self: work on folder organization.

![sinkorswim_messy_folder.png]({{site.baseurl}}/assets/media/sinkorswim_messy_folder.png)

Yesterday, I finally rooted and looted this box for a chestful of experience. Here's what happened.

The nmap completed efficiently, discovered that only port 80 was open.

![scan.png]({{site.baseurl}}/assets/media/sink_or_swim/scan.png)

The webpage: 
![webpage.png]({{site.baseurl}}/assets/media/sinkorswim/webpage.png)

The server hosts HTTPFileServer 2.3. Searchsploit showed the following vulnerabilities:

![hfs_vuln.png]({{site.baseurl}}/assets/media/sinkorswim/hfs_vuln.png)

Score! An exploit existed in Metasploit.

![hfs_metasploit.png]({{site.baseurl}}/assets/media/sinkorswim/hfs_metasploit.png)

But it didn't work :(

