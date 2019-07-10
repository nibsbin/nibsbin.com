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

But it didn't work :(. 

![hfs_metasploitfail.png]({{site.baseurl}}/assets/media/hfs_metasploitfail.png)

In retrospect, the exploit didn't workbecause I didn't set the local IP to my VPN address. Instead of realizing that, I decided to take the Metasploit training wheels off. I had to use a custom exploit and even understand it potentially. I dug into many exploit but eventually found the ticket. Getting `39719.py` to work was hard.

![39719.py.png]({{site.baseurl}}/assets/media/sinkorswim/39719.py.png)

The next day, a n00b like from work named Sam helped me pull off the exploit with the power of teamwork. We decoded the url-encoded VBS payload that `39719.py` injected into the site's unsanitized REGEX query and discovered it was attempting to to download nc.exe from an HTTP server.

![decodedVBS.png]({{site.baseurl}}/assets/media/sinkorswim/decodedVBS.png)

Then Sam did the unthinkable: he actually read the developer's comments. Soon we had a Python HTTP server ready to go on port 80 and netcat server on port 1234 - like what the comments said to do. Houston, we got a shell!

![ncshell.png]({{site.baseurl}}/assets/media/sinkorswim/ncshell.png)

Rooting the machine through this shell turned out to be infinitely more difficult. I didn't know where to go from a shell so I Googled for ways to upgrade to a Meterpreter session. Msfvenom generated the reverse_tcp payload but how do I run it on the machine? Thanks to [Stack Exchange](https://superuser.com/questions/25538/how-to-download-files-from-command-line-in-windows-like-wget-or-curl), I found out that certutil.exe can do the job.

![certutildownload.png]({{site.baseurl}}/assets/media/sinkorswim/certutildownload.png)

It worked! I ran `local_exploit_suggester` in Metasploit but neither of the two results worked. I still don't know what to look for when enumerating a system so I desperately need these automated exploit suggesters. Fortunately, I found GDSSecurity\Windows-Exploit-Suggester which generated [suggested these vulnerabilities]({{site.baseurl}}/assets/media/sinkorswim/windows-exploit-suggester_results.txt) based on the target's systeminfo.




