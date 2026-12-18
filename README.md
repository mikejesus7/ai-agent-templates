# AI Agent Templates - n8n Workflow Automation Suite

A curated collection of **15 production-ready n8n workflow templates** for various AI-powered automation tasks.

## 📦 What's Inside

### Property Research & Analysis (3 workflows)
- AI Powered Property Recommendations
- Bulk Property Research by Zip Code
- Property Image Analysis & Investment Scoring

### Email Outreach Automation (2 workflows)
- B2B Email Outreach
- Recruiter Email Outreach

### WhatsApp Chatbot Integrations (3 workflows)
- Basic WhatsApp Integration
- WhatsApp with AI Features
- WhatsApp with Supabase Memory

### Browser & Voice Automation (2 workflows)
- Browser Agent Workflow
- VAPI Voice AI Prompt

### Specialized Workflows (5 workflows)
- AI Video Factory
- Daily Job Collector
- MCP/n8n Local Setup with Tavily AI
- Creatomate Source Editor
- n8n Intro Template
- Real Estate Lead Qualification

## 🚀 Quick Start

1. **Import into n8n**: Open your n8n instance → Workflows tab → Import from file
2. **Review documentation**: See `docs/QUICK_START.md` for immediate use guide
3. **Customize & Deploy**: Update API keys, webhooks, and parameters as needed

## 📁 File Structure

```
ai-agent-templates/
├── README.md                    # This file - overview and quick start
├── docs/
│   ├── SKILL.md                 # Full skill documentation (YAML frontmatter)
│   ├── MCP_SETUP.md             # Detailed MCP integration guide
│   ├── QUICK_START.md           # Quick reference for immediate use
│   └── mcp-config.json          # MCP configuration file
├── *.json                       # 15 workflow files
└── vapi-prompt.txt              # Voice AI prompt configuration
```

## 🔧 MCP Integration

This repository is integrated with the following MCP servers:

- **GitHub**: Version control, issues, PRs, file management
- **Playwright**: Browser automation, web testing, screenshots
- **Voice Studio**: Text-to-speech, voice cloning, transcription
- **REA (Reverse Engineer Anything)**: Deep app analysis, native inspection
- **DuckDuckGo Search**: Web research, market intelligence

## 📊 Quick Reference by Category

| Category | Files | Recommended MCP | Use Cases |
|----------|-------|-----------------|-----------|
| Property Research | 3 | GitHub + Playwright | Market research, data tracking, web scraping |
| Email Outreach | 2 | GitHub + Voice Studio | Template management, voice notifications |
| WhatsApp Chatbots | 3 | Playwright + REA | Interface testing, behavior analysis |
| Browser & Voice | 2 | Playwright + Voice Studio | Browser automation, voice AI integration |
| Specialized | 5 | GitHub + REA | Video production, job collection, source editing |

## 🎯 Next Steps

1. **Pick a workflow category** to start with (e.g., property research)
2. **Import into your n8n instance** and review the structure
3. **Customize as needed** (API keys, webhooks, parameters)
4. **Test in sandbox** before deploying to production
5. **Use MCP tools** for enhanced capabilities (optional but recommended)

---

*Last updated: 2026-12-18 | Total workflows: 15 | Format: n8n JSON workflows*
