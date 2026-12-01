---
permalink: /
title: "Seongjun Hong"
author_profile: true
---

Hi! I'm **Seongjun Hong** (navytuner), a 4th-year undergraduate student in Electrical and
Computer Engineering (ECE) at **Seoul National University**.

I'm deeply fascinated by the low-level side of computing. I love exploring 
how systems really work beneath their abstractions, and how devices communicate with each other.
My research interest lies in **RDMA-based distributed systems**, with a focus on **live migration of virtual machines**. 
I especially enjoy digging into real-world software, reading source code to understand how a system is actually built.

I'm also a **fingerstyle guitar player**. I love making music
with other people, so if you'd like to play together, please feel free to
reach out!

<!-- ## Research interests -->
<!---->
<!-- - **RDMA-based distributed systems** -->
<!---->
<!-- - **Live migration of virtual machines** -->

## News

<ul>
{% assign news = site.data.news | sort: "date" | reverse %}
{% for item in news %}
  <li><strong>{{ item.date | date: "%b %Y" }}</strong> — {{ item.text | markdownify | remove: "<p>" | remove: "</p>" }}</li>
{% endfor %}
</ul>
