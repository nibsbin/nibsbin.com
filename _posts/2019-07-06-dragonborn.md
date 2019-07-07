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

I didn't see any familiar services so I visited the website and ran Dirbuster. The index had nothing interesting but Dirbuster found a subdirectory called 'Admin'.

![]({{site.baseurl}}/assets/media/beep_dirbuster.png)

Navigating here led me to an admin login page with the software version conveniently displayed.

![beep_admin.png]({{site.baseurl}}/assets/media/beep_admin.png)

I found a variety of vulnerabilities that could apply to FreePBX 2.8.1.4 with Searchsploit. This is where I got stuck. At this point, I still didn't understand Searchsploit - I thought it was an extension for Metasploit but it's actually a tool to search the independent [exploit-db](https://www.exploit-db.com/) database of independent tools and proof-of-concepts. I didn't know what a local file inclusion was and the `exploits/php/webapps/40614.py` script kept returning an SSL unsupported error even when SSLVerify is disabled.



Screw it, I turned to [IppSec's Beep walkthrough](https://www.youtube.com/watch?v=XJmBpOd__N8) to patch my knowledge gaps and accomplish my grind.
