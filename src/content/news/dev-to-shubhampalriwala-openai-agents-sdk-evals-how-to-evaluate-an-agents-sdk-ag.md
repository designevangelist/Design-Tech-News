---
title: "OpenAI Agents SDK evals: how to evaluate an Agents SDK agent after the hosted Evals shutdown"
category: "Tools"
date: "Dec 29, 2026"
excerpt: "<p><strong>To evaluate an OpenAI Agents SDK agent, write test cases in code: run each input through <code>Runner.run</code>, assert on <code>result.final_output</code>, check the tool calls and handof"
icon: "🛠️"
link: "https://dev.to/shubhampalriwala/openai-agents-sdk-evals-how-to-evaluate-an-agents-sdk-agent-after-the-hosted-evals-shutdown-16o8"
---

<p><strong>To evaluate an OpenAI Agents SDK agent, write test cases in code: run each input through <code>Runner.run</code>, assert on <code>result.final_output</code>, check the tool calls and handoffs in <code>result.new_items</code>, grade open-ended answers with an LLM judge, and run the suite on every change.</strong> The SDK records model calls, tool calls, guardrails and handoffs in its tra

## Read More

[Read the full article](https://dev.to/shubhampalriwala/openai-agents-sdk-evals-how-to-evaluate-an-agents-sdk-agent-after-the-hosted-evals-shutdown-16o8)
