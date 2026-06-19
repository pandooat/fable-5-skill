# 🎭 Claude Fable 5 - Massive Skill Deployment Guideline

[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/your-username/fable5-skill/graphs/commit-activity)
[![AI Compatibility](https://img.shields.io/badge/AI--Compatibility-Claude%20%7C%20Codex%20%7C%20zCode-blueviolet)](https://anthropic.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Standardized system instructions (*System Prompt*) to maximize logical synthesis, file automation, and zero-fluff code execution across your AI Desktop & CLI ecosystem.

---

## 🚀 Why Use This Guideline?

When deploying AI at scale across a team or large-scale projects, inconsistent formatting and a lack of deep critical thinking are common bottlenecks. The **Fable 5 `SKILL.md`** guideline reprograms your AI agent to:
* 🧠 **Think Methodically:** Forces the AI to perform problem analysis, check underlying assumptions, and mitigate edge cases internally before writing a single line of code.
* 📦 **Object-Oriented Automation:** Autonomously separates when to respond inside the chat interface (*inline prose*) and when to create/modify physical files directly on your machine (*standalone artifacts*).
* ⚡ **Zero-Fluff Execution:** Eliminates conversational filler ("Sure, here is the code...", "Let me know if you need anything else!"), saving tokens and significantly accelerating operational throughput.

---

## 🛠️ Mass Integration Guide

Choose the appropriate integration method based on your team's current tooling ecosystem:

### 1. Claude Desktop (Via MCP Filesystem)
For local desktop environments where Claude has direct, secure access to your workspace directories:
1. Copy the `SKILL.md` file into your team's global shared directory (e.g., `C:\AI_Skills\` or `/Users/shared/ai_skills/`).
2. Open the user-specific `claude_desktop_config.json` configuration file on each team member's machine.
3. Map that folder into the allowed directories block of your MCP Filesystem server configuration:
   ```json
   {
     "mcpServers": {
       "filesystem": {
         "command": "npx",
         "args": ["-y", "@modelcontextprotocol/server-filesystem", "C:\\AI_Skills"]
       }
     }
   }