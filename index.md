---
layout: page
title: 
sitemap:
  priority: 0.9
---

Hi, I'm John. My faith used to be in rocky soil. God used the wilderness of addiction to plant those seeds deeper. I try to live for Him now.

I also love building things. I dropped out of high school to make video games--cobbling together Stack Overflow code into the [Lockstep Framework](https://github.com/nibsbin/LockstepFramework). As an enlisted Airman, I modernized IT across 12 bases with a suite of automation scripts. At the Air Force Academy, I made the art behind [birdorbs.com](https://birdorbs.com) in Dr. Hadfield's class. At Carnegie Mellon, I started [Quillmark](https://github.com/birdorbs/quillmark) while working on my [MITS Capstone Project](https://www.cmu.edu/cmist/news-archive/news/2026/july/mits-students-turn-technical-expertise-into-real-world-impact.html). It currently supports 63k authenticated users on the U.S. Air Force's [enterprise document platform](https://airmark.omni.af.mil).

I started this blog in 2019 to document my OSCP journey. Reading those old posts in 2026 has me cringing and laughing. I'm going to keep writing about random stuff probably related to software, hacking, and faith. Please enjoy!

<br>

<ul class="list-posts">
    {% for post in site.posts %}
        <li class="post-teaser">
            <a href="{{ post.url | prepend: site.baseurl }}">
                <span class="post-teaser__title">{{ post.title }}</span>
                <span class="post-teaser__date">{{ post.date | date: "%d %B %Y" }}</span>
            </a>
        </li>
    {% endfor %}
</ul>
