---
title: "Checkpoint/resume for CPU fine-tuning"
category: "Tools"
date: "Dec 11, 2026"
excerpt: "<p>Streamft is a small fine-tuning trainer for machines that cannot hold the whole model. It streams a pre-quantized checkpoint from disk, materializes one transformer block at a time, and trains a Lo"
icon: "🛠️"
link: "https://dev.to/mycute_97b39c4e34027570f9/checkpointresume-for-cpu-fine-tuning-55of"
---

<p>Streamft is a small fine-tuning trainer for machines that cannot hold the whole model. It streams a pre-quantized checkpoint from disk, materializes one transformer block at a time, and trains a LoRA adapter. The GPU paths already had resumable checkpoints. The CPU path did not, which was backwards: CPU runs are the ones most likely to be interrupted by a laptop sleeping, a shared machine, or a

## Read More

[Read the full article](https://dev.to/mycute_97b39c4e34027570f9/checkpointresume-for-cpu-fine-tuning-55of)
