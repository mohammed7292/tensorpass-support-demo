# TensorPass Bilingual Support Hub (English + Arabic RTL)

A lightweight, static customer support and troubleshooting hub powered by **TensorPass AI Connect** (`@tensorpass/aiconnect-elements`), designed to showcase bilingual (**English** + **Arabic RTL**) user support, clear troubleshooting playbooks, and structured bug reproduction workflows.

**Live Demo:** https://mohammed7292.github.io/tensorpass-support-demo/

## Features
- **Live AI Connect Chat (`@tensorpass/aiconnect-elements@0.1`)**: Embedded popup chat configured with a public TensorPass Site Key (`data-site-key`) and a bilingual support system prompt. Intentionally omits `mcp` per SDK guidance for static sites with no backend MCP server.
- **Full English / Arabic (RTL) Switching**: Instant UI, troubleshooting playbooks, and sample prompt switching with native right-to-left layout support.
- **Troubleshooting Playbooks**: Concise step-by-step checklists for AI Wallet browser extensions, AI account/API key errors, and site owner AI Connect setup.
- **Engineer-Ready Bug Reproduction Builder**: Structured escalation generator that captures platform, AI provider, version/URL, reproduction steps, and expected vs. actual behavior for fast handoff to engineering.
- **Operational Status Strip**: Clean status header reflecting TensorPass components.

## Tech Stack
- Pure static HTML, CSS, and vanilla JavaScript (zero build step, hosted on GitHub Pages)
- [`@tensorpass/aiconnect-elements@0.1`](https://github.com/tensorpass/aiconnect) via jsDelivr CDN

## Author
Built by **Mohammed Omran** ([@mohammed7292](https://github.com/mohammed7292)) using [TensorPass AI Connect](https://github.com/tensorpass/aiconnect).
