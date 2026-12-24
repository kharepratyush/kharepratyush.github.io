---
layout: journal
permalink: /blogs.html
title: "Writing | Pratyush Khare"
description: "Search my Medium archive and read selected LinkedIn posts about machine learning, experimentation and life in Dubai."
---
<header class="dark"><div class="wrap"><nav aria-label="Main"><a href="/" class="brand" aria-label="Pratyush Khare"><span class="full">Pratyush Khare</span><span class="short" aria-hidden="true">PK</span></a><div class="navlinks"><a href="/">Home</a><a href="/about.html">About</a><a href="/blogs.html" aria-current="page">Writing</a><a href="/consulting.html">Consulting</a><a href="#contact">Contact</a></div></nav><div class="top"><span class="tag">Posts and articles</span><h1>Writing</h1><p class="intro">My notes on search, recommendations, machine learning and the occasional detour into life outside work.</p></div></div></header>
<main id="main"><section class="wrap"><div class="bar"><div><span class="tag">LinkedIn</span><h2>Selected posts</h2></div></div><div class="grid"><a class="card" href="https://www.linkedin.com/feed/update/urn:li:activity:7540672721647529984/"><span class="tag">LinkedIn · AI agents</span><h3>How we cut fraud advisory time to one week</h3><p>What statistical models recommended, what the AI agent explained and why fraud experts kept the final say.</p><span class="arrow">Read on LinkedIn ↗</span></a><a class="card" href="https://www.linkedin.com/feed/update/urn:li:activity:7538136051719086080/"><span class="tag">LinkedIn · Evaluation</span><h3>The problem with calling a player “normal”</h3><p>An unflagged player can still be cheating. Here’s how that gap in the labels changed the way we evaluated our anti-cheat system.</p><span class="arrow">Read on LinkedIn ↗</span></a></div></section><div class="tint"><section class="wrap" id="archive"><div class="bar"><div><span class="tag">Medium</span><h2>Article archive</h2></div></div><div class="filter" id="filter" hidden><input type="search" id="search" aria-label="Search articles" placeholder="Search titles, topics or keywords"><span id="count" role="status"></span></div>
{% assign sorted_posts = site.data.medium_posts | sort: 'published_on' | reverse %}
{% for post in sorted_posts %}
<a class="story" href="{{ post.url | escape }}" data-tags="{{ post.tags | join: ' ' | escape }}"><div><time datetime="{{ post.published_on }}">{{ post.published_on | date: "%d %b %Y" }}</time><br><small>{{ post.read_time | ceil }} min read · Medium ↗</small></div><div><h3>{{ post.title | escape }}</h3><p>{{ post.subtitle | escape }}</p></div></a>
{% endfor %}
</section></div><script>
const search=document.getElementById('search'), stories=Array.from(document.querySelectorAll('.story'));
function filterWriting(){const q=search.value.trim().toLowerCase().split(/\s+/);let n=0;stories.forEach(a=>{const s=(a.textContent+' '+a.dataset.tags).toLowerCase();a.hidden=!q.every(word=>s.includes(word));if(!a.hidden)n++});document.getElementById('count').textContent=n===0?'No matches. Try another topic.':n+(n===1?' article':' articles')}
document.getElementById('filter').hidden=false;search.addEventListener('input',filterWriting);filterWriting();
</script></main>
<footer id="contact"><div class="wrap foot"><div><span class="tag">Dubai · UAE</span><h2>Get in touch</h2></div><div class="navlinks"><a href="mailto:mailbox.pratyush@gmail.com">Email</a><a href="https://www.linkedin.com/in/kharepratyush/">LinkedIn ↗</a><a href="https://github.com/kharepratyush">GitHub ↗</a><a href="https://kharepratyush.medium.com/">Medium ↗</a></div></div></footer>
