# 🚀 Claude Code: The Complete Leaked Source Code & Guide

Welcome to the ultimate repository for exploring the inner workings of **Claude Code**, Anthropic's official AI coding CLI. This repository contains the raw, unminified Typescript source code originally exposed via a sourcemap leak, giving developers an unprecedented look into the internal architecture of a state-of-the-art AI coding agent.

If you are looking for the absolute best documentation on **how to use Claude Code's leaked source**, **how to unlock hidden features**, and **what you can build with it**, you are in the right place!

## 🌟 Why This Repo Is Different

Unlike other mirrors that just dump the code, this repository serves as a comprehensive guide for reverse-engineering. It highlights how to learn from the codebase and how to activate the hidden gems buried within Anthropic's implementations.

## 🛠️ What You Can Actually Do With This Code

Here is exactly what you can do with this repository today:

### 1. Unlock Unreleased Features (Feature Flag bypass)
Claude Code uses compile-time feature flags to hide upcoming functionalities. By tweaking the codebase and bypassing these checks, you can potentially force-enable these unreleased modes:
*   **BUDDY (Tamagotchi Mode)**: A terminal-based companion pet system (`buddy/` directory) with gacha mechanics and procedurally generated stats that reacts to your code.
*   **KAIROS (Always-On Mode)**: A persistent, proactive background agent (`assistant/` directory) that watches your workstation and takes autonomous actions without prompting.
*   **ULTRAPLAN**: A system for long-running (up to 30 mins) remote planning sessions.
*   **DREAM System**: Claude's background memory consolidation engine (`services/autoDream`) that "sleeps" and reflects on your sessions to index long-term memory.

*How to do it:* Search the codebase for `feature('...` or `tengu_` flags (e.g., `feature('BUDDY')`) and manually hardcode them to return `true` in your local build!

### 2. Learn State-of-the-Art Multi-Agent Orchestration
Study the `coordinator/` folder. It reveals how Anthropic designed "Coordinator Mode," where a master agent spawns and manages multiple parallel worker agents for research, synthesis, and implementation. This is a masterclass for anyone building AI agent swarms and looking for architectural inspiration.

### 3. Study Anthropic's Official System Prompts
Want to know how Anthropic prompts Claude for maximum coding efficiency? Look in the `constants/` folder. You will find:
*   The modular system prompt architecture.
*   "Cyber Risk Instructions" detailing security and safeguard boundaries used in production.
*   "Undercover Mode" (`utils/undercover.ts`)—prompts used by Anthropic employees to hide their AI usage when contributing to open-source projects!

### 4. Reverse Engineer the Tool System
Explore the `tools/` directory to see how 40+ native tools (Bash, File Operations, Web Fetch, AST parsing, Glob search) are structured, sandboxed, permitted, and explained to the large language model. 

## 🚀 How to Do Something "Special" With It

Want to take it to the next level? Here are a few advanced, special projects you can undertake using this repository:

**A. Build Your Own Open-Source "Claude Code" Clone:**
Extract the custom React-based terminal rendering engine (`main.tsx`, `interactiveHelpers.tsx`, and `ink/` components) to build your own CLI agent. You can rewire it to be powered by local models (like Llama 3 or Mistral) or OpenAI instead of Anthropic's API.

**B. Extract the "Dream" Memory Engine for Your Own Bots:**
The `services/autoDream` logic is an incredible paradigm. You can extract this architectural pattern to build a memory-consolidation microservice for your own custom chatbots, allowing them to summarize and index long-term conversations autonomously in the background.

**C. Port the "Buddy" System to Your Shell:**
The Tamagotchi pet logic is fully self-contained. You can rip out the Mulberry32 PRNG and ASCII sprite rendering and port it into your standard Zsh/Bash startup script just for fun—giving you a deterministic terminal pet without needing the AI attached!

## 📥 Getting Started

*(Note: Since this code deeply relies on Anthropic's internal APIs and telemetry systems, compiling and running a fully functional agent directly from this leak requires significant reverse engineering and stripping of auth checks.)*

1.  **Clone the Repo**: `git clone https://github.com/Kuberwastaken/claude-code.git`
2.  **Explore the Main Entry Points**: Start your deep dive in `main.tsx`, `QueryEngine.ts`, and `Tool.ts`.
3.  **Search for Secrets**: Use regex/grep to find `tengu_` (the internal codename prefix) to map out upcoming Claude functionality.

## ⚠️ Disclaimer
This repository is for educational, research, and archival purposes only. The original source code remains the property of its respective owners (Anthropic). 

---
*Optimized for developers building the future of AI agents. Star this repo to keep track of updates, bypasses, and community discoveries!*