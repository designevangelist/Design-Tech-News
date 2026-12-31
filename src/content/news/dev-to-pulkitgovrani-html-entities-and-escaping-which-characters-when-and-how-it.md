---
title: "HTML Entities and Escaping: Which Characters, When, and How It Stops XSS"
category: "Tools"
date: "Dec 31, 2026"
excerpt: "<p>Somebody signs up with the display name <code><img src=x onerror=alert(1)></code>, and the welcome page runs their JavaScript. Or a product description shows a literal <code>&amp;amp;amp;</code> be"
icon: "🛠️"
link: "https://dev.to/pulkitgovrani/html-entities-and-escaping-which-characters-when-and-how-it-stops-xss-36fi"
---

<p>Somebody signs up with the display name <code><img src=x onerror=alert(1)></code>, and the welcome page runs their JavaScript. Or a product description shows a literal <code>&amp;amp;amp;</code> because it was escaped twice. Both come from the same gap: not knowing exactly when text needs to be turned into HTML entities, and when it doesn't.</p> <h2> What an HTML entity is </h2> <p>An entity (f

## Read More

[Read the full article](https://dev.to/pulkitgovrani/html-entities-and-escaping-which-characters-when-and-how-it-stops-xss-36fi)
