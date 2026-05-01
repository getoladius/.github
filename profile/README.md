<div align="center">

# Oladius

**Fast WordPress. AI-managed. Zero plugins.**

[![Theme](https://img.shields.io/badge/Theme-GPL%20v2-blue?style=flat-square)](https://github.com/getoladius/oladius-theme)
[![Connector](https://img.shields.io/badge/Connector-GPL%20v2-blue?style=flat-square)](https://github.com/getoladius/oladius-connector)
[![CLI](https://img.shields.io/badge/CLI-MIT-green?style=flat-square)](https://github.com/getoladius/oladius)

</div>

---

## The Problem

A typical WordPress/WooCommerce site runs **20-30 plugins**, resulting in 2-4s TTFB, 3-5 MB pages, and zero AI compatibility.

## The Solution

Oladius is an ecosystem of three components that replaces the plugin chaos with a fast, AI-manageable WordPress site:

| Component | What it does | Replaces |
|-----------|-------------|----------|
| [**Oladius Theme**](https://github.com/getoladius/oladius-theme) | WooCommerce theme (Tailwind + Alpine.js) with 15-20 plugin features built in | Elementor, Yoast, ACF, CF7, WP Rocket, and ~15 more plugins |
| [**Oladius Connector**](https://github.com/getoladius/oladius-connector) | WP plugin extending REST API for AI agents | Nothing — adds what's missing |
| [**Oladius CLI**](https://github.com/getoladius/oladius) | Universal AI agent toolkit: CLI + MCP Server | Manual wp-admin management |

## Results

| Metric | Typical WP (20-30 plugins) | Oladius (2-3 plugins) |
|--------|---------------------------|----------------------|
| TTFB | 2-4 seconds | **200-400ms** |
| Page size | 3-5 MB | **200-500 KB** |
| HTTP requests | 80-120 | **15-25** |
| Core Web Vitals | 🔴 Fail | 🟢 Pass |
| AI-manageable | ❌ No | ✅ Any agent |

## Quick Start

```bash
# Connect any AI agent to your WordPress site in 2 minutes
npx -y oladius init --url=https://mysite.com
```

Works with **Cursor**, **Claude Code**, **OpenAI Codex**, **Antigravity**, and any MCP-compatible agent.

## Links

- 🌐 [oladius.com](https://oladius.com)
- 📖 [Documentation](https://github.com/getoladius/oladius/wiki)
- 💬 [Discussions](https://github.com/orgs/getoladius/discussions)

---

<div align="center">
  <sub>Oladius: WordPress = fast theme + AI agent. Zero plugins. Any agent.</sub>
</div>
