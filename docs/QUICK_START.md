# Quick Start Guide - AI Agent Templates

## For Sir Michael's Immediate Use

### Your Workspace Location
```
C:\Users\Mike\.lmstudio\apps\bionic\projects\d49037d8-47f4-5808-9028-c707de117f8f\workspace\ai-agent-templates
```

### What You Have (15 Files)

**Property Research:**
- `AI Powered Property Recommendations.json` - AI property matching
- `bulk_property_research_by_zip_code_workflow.json` - Batch zip code research
- `property_image_analysis_and_investment_scoring_workflow.json` - Visual investment analysis

**Email Automation:**
- `ai-b2b-email-outreach.json` - B2B email workflows
- `ai-recruiter-email-outreach.json` - Recruiter-specific outreach

**WhatsApp Chatbots:**
- `whatsapp-n8n-basic-integration.json` - Basic WhatsApp setup
- `whatsapp-n8n-ai-features.json` - AI-enhanced features
- `whatsapp-chatbot-memory-n8n-supabase.json` - Persistent memory with Supabase

**Browser & Voice:**
- `BrowserAgentWorkflow.json` - Browser automation
- `vapi-prompt.txt` - Voice AI configuration

**Specialized:**
- `ai-video-factory.json` - Video production
- `Make-Daily-Job-Collector.json` - Job collection automation
- `mcp-n8n-local-setup-tavli-ai-workflow.json` - MCP/n8n setup
- `creatomate-source-editor.json` - Creatomate editing
- `n8n-intro-workflow-template.json` - General template
- `Real Estate - Lead Qualification Workflow.json` - Real estate leads

### How to Import into n8n (3 Steps)

1. **Open your n8n instance** (local or cloud dashboard)
2. **Go to Workflows tab** → Click "Import from file"
3. **Select JSON files** from `workspace/ai-agent-templates` folder

### Available MCP Tools (Already Configured)

| Tool | Purpose | Example Use |
|------|---------|-------------|
| **GitHub** | Version control, issues, PRs | Track workflow changes |
| **Playwright** | Browser automation | Test web interactions |
| **REA** | Deep app analysis | Reverse engineer complex apps |
| **DuckDuckGo** | Web research | Market research & troubleshooting |
| **Voice Studio** | Text-to-speech, transcription | Voice notifications & dubbing |

### Sample MCP Commands

```bash
# Search for information about a workflow feature
bionic_tool(
  name="Duckduckgo search",
  tool_name="duckduckgo_web_search",
  params_json='{"query": "n8n property research workflow best practices", "count": 5, "safeSearch": "moderate"}'
)

# Generate speech for a notification
bionic_tool(
  name="voice studio",
  tool_name="generate_speech",
  params_json='{"text": "Workflow imported successfully!", "language": "en-US", "profile_id": null, "instruct": null, "speed": 1.0, "steps": 256, "format": "mp3"}'
)

# Navigate to a web page for testing
bionic_tool(
  name="playwright",
  tool_name="browser_navigate",
  params_json='{"url": "https://your-n8n-instance.com/workflows"}'
)
```

### Recommended First Steps

1. **Review the SKILL.md** in `docs/` folder for detailed documentation
2. **Pick one workflow category** to start with (e.g., property research)
3. **Import into a test n8n instance** first
4. **Customize as needed** (API keys, webhooks, etc.)
5. **Activate and test** in your production environment

### Need Help?

- **Detailed docs**: See `docs/SKILL.md` for full documentation
- **MCP setup guide**: See `docs/MCP_SETUP.md` for integration details
- **File list**: All 15 workflow files are ready to import

---

*Ready for deployment, Sir Michael!*
