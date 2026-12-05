---
title: "Adopting Xcode's Enhanced Security in an app with a Rust core"
category: "Tools"
date: "Dec 5, 2026"
excerpt: "<p>I turned on Xcode's Enhanced Security capability in a reading app I'm working on, an iOS and Mac Catalyst app whose parsing and indexing live in a Rust core behind UniFFI, and most of the work ende"
icon: "🛠️"
link: "https://dev.to/puritanic/adopting-xcodes-enhanced-security-in-an-app-with-a-rust-core-63d"
---

<p>I turned on Xcode's Enhanced Security capability in a reading app I'm working on, an iOS and Mac Catalyst app whose parsing and indexing live in a Rust core behind UniFFI, and most of the work ended up being around the checkbox rather than in it. This post goes through why pointer authentication had to stay off, why a simulator build can't show you whether the entitlements are there, and how to

## Read More

[Read the full article](https://dev.to/puritanic/adopting-xcodes-enhanced-security-in-an-app-with-a-rust-core-63d)
