---
title: "UUID v4 vs v7 in Python: Which One Sorts as a Database Key"
category: "Tools"
date: "Dec 30, 2026"
excerpt: "<blockquote> <p><strong>TL;DR</strong></p> <ul> <li>A v4 UUID is 122 random bits plus fixed version and variant fields. A v7 starts with a 48-bit millisecond timestamp, so in Python's generator every "
icon: "🛠️"
link: "https://dev.to/dan_lumatic/uuid-v4-vs-v7-in-python-which-one-sorts-as-a-database-key-33g8"
---

<blockquote> <p><strong>TL;DR</strong></p> <ul> <li>A v4 UUID is 122 random bits plus fixed version and variant fields. A v7 starts with a 48-bit millisecond timestamp, so in Python's generator every new v7 sorts after the ones before it, and a v4 almost never does.</li> <li>Python 3.14 generates v7 with <code>uuid.uuid7()</code>; earlier versions raise AttributeError. JavaScript's <code>crypto.ra

## Read More

[Read the full article](https://dev.to/dan_lumatic/uuid-v4-vs-v7-in-python-which-one-sorts-as-a-database-key-33g8)
