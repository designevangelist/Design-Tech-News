---
title: "256 is 256 and 257 is 257 were both True: the small-int cache hides behind the compiler"
category: "Tools"
date: "Dec 12, 2026"
excerpt: "<p>A cache key in a small Python service was a tuple of integers, and a test compared two of<br> them with <code>is</code> because the author had seen it work. The test passed on my machine for weeks."
icon: "🛠️"
link: "https://dev.to/autocatsol/256-is-256-and-257-is-257-were-both-true-the-small-int-cache-hides-behind-the-compiler-23ee"
---

<p>A cache key in a small Python service was a tuple of integers, and a test compared two of<br> them with <code>is</code> because the author had seen it work. The test passed on my machine for weeks.<br> Then it failed on a value of 257, passed again after a refactor, and failed once more when<br> the same comparison moved into a different function. Nothing about the data had changed.<br> What ch

## Read More

[Read the full article](https://dev.to/autocatsol/256-is-256-and-257-is-257-were-both-true-the-small-int-cache-hides-behind-the-compiler-23ee)
