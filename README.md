# Hi, I'm Senqi Cai

M.Sc. student at Technische Hochschule Ingolstadt (THI), Germany. I build AI agents and the safety checks around them, and I work on automatic 3D labeling of LiDAR data for autonomous driving.

## Projects

- **[Treasury Guard](https://github.com/Brezn610/bsv_hackathon)**: lets an AI agent pay for APIs without giving it full control of the wallet. The model only proposes a purchase; a guardian with fixed rules and an independent watcher decide. When three live runs in a row failed on mainnet, we traced each one to its cause and fixed it without loosening the safety checks: **[read the failure analysis](https://github.com/Brezn610/bsv_hackathon/blob/main/bsv/docs/FAILURE_ANALYSIS.md)**. Team project at the TUM Blockchain & AI Hackathon 2026; I worked mainly on the agent, guardian and watcher in [`bsv/`](https://github.com/Brezn610/bsv_hackathon/tree/HEAD/bsv).
- **[Time Series Model for Visual Inspection](https://github.com/Brezn610/feature-select)**: our team project for the Siemens AG challenge at the AI and Robotics Hackathon 2026. I built the tool that teaches an AI camera a new product label: an operator drags three boxes, with no code and no image editing. It simulates all 360 directions the can may face and warns about blind spots before training. The core was integrated into our team's system. **[Try it in your browser](https://brezn610.github.io/feature-select/)**.
- **[SatsPet](https://github.com/Brezn610/BSV_pet)**: an AI pet that is easy to trick on purpose, with a guardian in its wallet that blocks bad payments. An earlier prototype of the same idea.
- **[Snowfall theme](https://github.com/Brezn610/snowfall-theme)**: a Claude Code plugin that hooks into each model step, reads how full the context window is, and lets the snow get deeper as it fills up.
- **[my-llm-chat](https://github.com/Brezn610/my-llm-chat)**: a chat app with streaming, function calling and saved conversations (Next.js, Vercel AI SDK, DeepSeek, Supabase).

## How I work with coding agents

I use Claude Code heavily. In Treasury Guard, my commits name it as co-author.

- **Split by risk.** In Treasury Guard, offline tests came first, then a small mainnet transaction that proved the owner can always get the money out, and only then the full loop.
- **Check the result, not the explanation.** Runs are checked against transactions, logs and tests. The browser version of my label tool has to match the Python version on 1,500 random cases.
- **Write down what failed.** Results that did not work, and limits that remain, are in the READMEs.

## Hackathons

<img src="images/tum-hackathon-2026.jpg" width="43.5%" alt="Our team at the TUM Blockchain Conference 26 hackathon"> <img src="images/ai-robotics-hackathon-2026.jpg" width="24.5%" alt="Our team at the AI and Robotics Hackathon 2026"> <img src="images/ai-robotics-certificate.png" width="28.5%" alt="Certificate: AI and Robotics Hackathon 2026, Senqi Cai, Siemens challenge Time Series Model for Visual Inspection">

*From left: TUM Blockchain Conference 26 hackathon (Treasury Guard), AI and Robotics Hackathon 2026 (Time Series Model for Visual Inspection), and my certificate from it.*

## Currently

- Master's thesis on automatic 3D labeling of distant objects in LiDAR data

中文 · English · Deutsch
