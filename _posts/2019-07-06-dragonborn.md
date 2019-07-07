---
layout: post
date: '2019-07-06 19:01 -1000'
published: false
title: Dragonborn
tags:
  - OSCP
  - Exploit
  - Web
subtitle: A warrior with the body of a mortal and soul of a dragon
---
Like many video games, learning how to hack boxes is a progressive grind. The thing I'm most starved for is experience: hours of hands-on keyboard-mashing information dump. No more rabbit holes. I'm going to work down the list of Easy boxes and use walkthroughs whenever I exhaust my limited knowledge cache.

![htb_list.png]({{site.baseurl}}/assets/media/htb_list.png)

### Legacy
My first solo attempt was an easy kill. I ran nmap and discovered that ports 139 and 445 open - it's probably a Windows device running SMB. 

![scan.png]({{site.baseurl}}/assets/media/scan.png)

In the 24 AF Cyber Shoot, ms17_10 External Blue vulnerabilities were littered across the environment so I'm familiar with exploting this vulnerability. `exploit/windows/smb/ms17_010_psexec` in metasploit did the trick and gave me root access. Unfortunately, I forgot to take a screenshot of my work in my rush to take advantage of something I know. I'll try to be more conscious about documentation for future exploits.

### Devel
This box taught me foundational lessons in web backdooring.

![]({{site.baseurl}}/assets/media/devel_scan.png)

I played around with php backdoors in the Cyber Shoot but never got anyhwere. Devel gave me the opportunity to upload a reverse TCP shell through FTP.

`msfvenom`, Metasploit's `exploit/multi/handler`, and .aspx files were unfamiliar territory for me but [IppSec's walkthrough](https://www.youtube.com/watch?v=2LNyAbroZUk) guided me through smoothly.

### Beep
So far, this is the most interesting box I can comprehend. Beep is an Elastix (PBX, email, faxing, etc.) server with a variety of attack surfaces exposed.

![beep_scan.png]({{site.baseurl}}/assets/media/beep_scan.png)

I didn't see any familiar services so I visited the website and ran Dirbuster.

![]({{site.baseurl}}/assets/media/beep_index.png)

![]({{site.baseurl}}/assets/media/beep_dirbuster.png)

Interestingly, Dirbuster found a folder called `Admin`. Navigating here led me to an admin login page with the software version displayed.


I found a variety of vulnerabilities with Searchsploit. This is where I got stuck. At this point, I still didn't understand Searchsploit - I thought it was an extension for Metasploit but it's actually a tool to search the independent exploit-db. 







