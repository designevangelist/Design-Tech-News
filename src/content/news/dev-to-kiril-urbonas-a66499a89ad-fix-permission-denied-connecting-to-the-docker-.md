---
title: "Fix 'Permission Denied' Connecting to the Docker Daemon"
category: "Tools"
date: "Dec 31, 2026"
excerpt: "<p>Fix 'permission denied while trying to connect to the Docker daemon socket' by adding your user to the <code>docker</code> group with <code>sudo usermod -aG docker $USER</code>, then running <code>"
icon: "🛠️"
link: "https://dev.to/kiril_urbonas_a66499a89ad/fix-permission-denied-connecting-to-the-docker-daemon-3ha6"
---

<p>Fix "permission denied while trying to connect to the Docker daemon socket" by adding your user to the <code>docker</code> group with <code>sudo usermod -aG docker $USER</code>, then running <code>newgrp docker</code> or logging back in. The socket is readable only by root and that group. On shared machines, use rootless Docker instead, because the group is root-equivalent.</p> <blockquote> <p>

## Read More

[Read the full article](https://dev.to/kiril_urbonas_a66499a89ad/fix-permission-denied-connecting-to-the-docker-daemon-3ha6)
