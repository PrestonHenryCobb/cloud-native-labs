# Cloud Native Labs

**Cloud Native & Kubernetes | Cloud Security | AI-Assisted Tooling**
CompTIA Security+ (Aug 2026) · Studying for CKAD

I'm Preston Cobb, an incoming Computer Science student at Georgia State University Perimeter College (January 2027). This repo holds my labs and write-ups, and links to projects that live in their own repos.

## Projects

### 1. [CKAD Labs](./ckad-labs) · In progress
Lab write-ups from my CKAD study. ReplicaSets, Deployments and Namespaces are done.

### 2. [BogusAI](https://github.com/PrestonHenryCobb/BogusAI) · Hackathon project
Checks job offers and recruiter messages for scam red flags and explains each one. Built in 48 hours by team LOCALHOST at HackLanta 2026, with AI assistance from Claude Code. [Live demo](https://bogus.biz) · [Devpost](https://devpost.com/software/bogusai-a-second-look)

**My role:** lead project manager, delegating tasks across the team. I also owned the challenge set and red-flag rules, security, and digital presentation.

- **Web app security:** 20,000-character input cap; Unicode normalization against lookalike letters, hidden characters and letter spacing; tested HTML escaping; pasted text isn't saved or logged by the app (the host keeps its own logs); Streamlit telemetry off; SHA-256 check on committed model files.
- **Challenge set:** 208 synthetic, AI-drafted examples (80 scams including 20 reworded versions, 80 legitimate, 48 tricky look-alikes).
- **Red-flag rules:** ten pattern rules that highlight suspicious phrases and explain why, skipping many employer anti-scam warnings.
- **Our testing:** we ran job descriptions with common wording the system might wrongly treat as malicious, to check for false positives.

### 3. [AI Tier 1 SOC Analyst Agent](./soc-tier1-ai-agent)
An AI assistant for first-pass triage in my labs: it identifies alert types, extracts indicators of compromise, maps behavior to MITRE ATT&CK and recommends next steps. A human analyst makes every final decision. Includes the system instructions and a plaintext knowledge base.

### 4. [Splunk & Wireshark Log Capture Lab](./splunk-wireshark-log-lab) · Paused
Lab structure, notes, sample SPL queries and an investigation template for practicing traffic and log analysis.

## Community and Leadership

**Five Nines:** a cloud and systems engineering student organization I'm building at Georgia State, planned to launch in Fall 2027. Its materials were built with AI assistance.

## Building Next
Planned, not yet done:

1. Containerize BogusAI with Docker and deploy it to Kubernetes
2. Secure that deployment: image scanning, access controls and secrets handling
3. Finish the CKAD Labs

## License
MIT - see [LICENSE](./LICENSE)
