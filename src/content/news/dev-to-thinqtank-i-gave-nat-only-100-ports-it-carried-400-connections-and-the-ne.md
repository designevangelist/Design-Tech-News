---
title: "I Gave NAT Only 100 Ports. It Carried 400 Connections, and the Next One Hung for 134 Seconds."
category: "Tools"
date: "Dec 24, 2026"
excerpt: "<p><strong>TL;DR:</strong> I built a small Linux router that NATs (PAT, or 'overload' in Cisco terms) a whole inside network onto <strong>one public IP with only 100 ports</strong>. With one destinati"
icon: "🛠️"
link: "https://dev.to/thinqtank/i-gave-nat-only-100-ports-it-carried-400-connections-and-the-next-one-hung-for-134-seconds-58dl"
---

<p><strong>TL;DR:</strong> I built a small Linux router that NATs (PAT, or "overload" in Cisco terms) a whole inside network onto <strong>one public IP with only 100 ports</strong>. With one destination, connection 101 died exactly where you'd expect. Spread the same traffic across four destinations and that pool carried <strong>400 connections at the same time</strong>, because a public port only

## Read More

[Read the full article](https://dev.to/thinqtank/i-gave-nat-only-100-ports-it-carried-400-connections-and-the-next-one-hung-for-134-seconds-58dl)
