---
layout: post
date: '2019-07-09 13:11 -1000'
published: true
title: Try Harder Next Time
tags:
  - OSCP
  - Exploit
  - Web
subtitle: 'Mission failed, we''ll get ''em next time'
---
I spent the last three days on one "easy" box called Optimum. This was because I lacked many hacker basics: didn't understand netcat, how to use binary or PoC exploits, or Msfvenom payloads for different PC architectures. To give an idea of how much I struggled and many things I tried, here's the folder I threw everything Optimum-related into. Note to self: work on folder organization.

![sinkorswim_messy_folder.png]({{site.baseurl}}/assets/media/sinkorswim_messy_folder.png)

Yesterday, I finally rooted and looted Optimum for a chestful of XP. Here's what happened.

The nmap discovered that only port 80 was open.

![scan.png]({{site.baseurl}}/assets/media/sink_or_swim/scan.png)

Webpage: 
![webpage.png]({{site.baseurl}}/assets/media/sinkorswim/webpage.png)

The server hosts HTTPFileServer 2.3. Searchsploit showed the following vulnerabilities:

![hfs_vuln.png]({{site.baseurl}}/assets/media/sinkorswim/hfs_vuln.png)

Score! An exploit existed in Metasploit.

![hfs_metasploit.png]({{site.baseurl}}/assets/media/sinkorswim/hfs_metasploit.png)

But it didn't work :(. 

![hfs_metasploitfail.png]({{site.baseurl}}/assets/media/hfs_metasploitfail.png)

In retrospect, the exploit didn't work because I didn't set the local IP to my VPN address. Instead of realizing that, I decided to take the Metasploit training wheels off. I had to use a custom exploit and even understand it potentially. I dug into many exploit but eventually found the ticket: `39719.py`. Getting `39719.py` to work was hard.

![39719.py.png]({{site.baseurl}}/assets/media/sinkorswim/39719.py.png)

The next day, a n00b like me from work helped me pull off the exploit with the power of teamwork. Sam and I decoded the url-encoded VBS payload that `39719.py` injected into the site's unsanitized REGEX query and discovered it was attempting to to download nc.exe from an HTTP server.

![decodedVBS.png]({{site.baseurl}}/assets/media/sinkorswim/decodedVBS.png)

Then Sam did the unthinkable: he actually read the developer's comments. Soon we had a Python HTTP server ready to go on port 80 and netcat server on port 1234 - like what the comments said to do. Houston, we have a shell!

![ncshell.png]({{site.baseurl}}/assets/media/sinkorswim/ncshell.png)

Rooting the machine through this shell turned out to be even more difficult. I didn't know where to go from a shell so I Googled for ways to upgrade to a Meterpreter session. Msfvenom generated the reverse_tcp payload but how do I run it on the machine? Thanks to [Stack Exchange](https://superuser.com/questions/25538/how-to-download-files-from-command-line-in-windows-like-wget-or-curl), I found out that certutil.exe can do the job.

![certutildownload.png]({{site.baseurl}}/assets/media/sinkorswim/certutildownload.png)

It worked! I ran ```local_exploit_suggester``` in Metasploit but neither of the two results worked. I still don't know what to look for when enumerating a system so I desperately need these automated exploit suggesters. Fortunately, I found GDSSecurity\Windows-Exploit-Suggester which suggested [these vulnerabilities]({{site.baseurl}}/assets/media/sinkorswim/windows-exploit-suggester_results.txt) based on the target's systeminfo.

Unfortunately, many of them were proof-of-concept. I spent several hours trying to use [Local Privilege Escalation (MS16-032) (PowerShell)](https://www.exploit-db.com/exploits/39719/) because I'm familiar with PowerShell, but did not succeed. On Monday evening, I gave up. All the tools and information were in front of me but I didn't want to "try harder" to figure out the solution myself.

After Googling the box, I discovered that other players experienced the same issue of Metasploit modules not working as expected against Optimum. I found the solution on [Raj Chandel's blog](https://www.hackingarticles.in/hack-the-box-challenge-optimum-walkthrough/): use [Microsoft Windows 8.1 (x64) - RGNOBJ Integer Overflow (MS16-098)](https://www.exploit-db.com/exploits/41020/) manually to escalate privileges; rooting with this exploit was as easy as uploading the binary then running it in a cmd shell!

![rooting.png]({{site.baseurl}}/assets/media/sinkorswim/rooting.png)

--------

I tried swimming on my own but ultimately, I didn't believe myself and sank into the cold embrace of ~~failure~~ walkthroughs. I learned a lot about the basics - using common tools like netcat,  deploying Msfvenom payloads, dissecting exploit scripts, and working outside of Metasploit - but I will believe in myself more in the future. At the moment, giving up means using a walkthrough. On the OSCP exam, giving up means losing points. I had the solution staring at me from the Windows-Exploit-Suggester output. If I tried harder and iterated down the list, I could have solved this box without the answer.
