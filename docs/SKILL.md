---
name: ai-agent-templates
display-name: AI Agent Templates (n8n Workflows)
description: Access and deploy n8n workflow templates for various AI-powered automation tasks including property research, email outreach, WhatsApp chatbots, browser agents, and more.
---

# AI Agent Templates Skill

The user has configured a collection of **15 n8n workflow templates** in `workspace/ai-agent-templates`. These are JSON-based workflow definitions ready to be imported into n8n for automation tasks.

## Overview

These templates cover diverse use cases:

### Property Research & Analysis
- **AI Powered Property Recommendations** - AI-driven property matching and recommendations
- **Bulk Property Research by Zip Code** - Batch research properties across multiple zip codes
- **Property Image Analysis & Investment Scoring** - Visual analysis of property images for investment potential

### Email Outreach Automation
- **ai-b2b-email-outreach** - B2B email automation workflows
- **ai-recruiter-email-outreach** - Recruiter-specific email outreach templates

### WhatsApp Chatbot Integrations
- **whatsapp-n8n-basic-integration** - Basic WhatsApp chatbot setup with n8n
- **whatsapp-n8n-ai-features** - AI-enhanced WhatsApp features (sentiment analysis, smart replies)
- **whatsapp-chatbot-memory-n8n-supabase** - Persistent memory using Supabase backend

### Browser & Voice Automation
- **BrowserAgentWorkflow** - Browser automation and agent workflows
- **vapi-prompt.txt** - Voice AI prompt configuration for VAPI integration

### Specialized Workflows
- **ai-video-factory** - AI-powered video production workflow
- **Make-Daily-Job-Collector** - Automated job collection and processing
- **mcp-n8n-local-setup-tavli-ai-workflow** - MCP/n8n local setup with Tavily AI
- **creatomate-source-editor** - Creatomate source editing automation
- **n8n-intro-workflow-template** - General n8n introduction/template workflow
- **Real Estate - Lead Qualification Workflow** - Real estate lead qualification

## Location

All templates are stored in: `workspace/ai-agent-templates`

Also available on GitHub: https://github.com/mikejesus7/ai-agent-templates

## Usage

### Importing into n8n

1. Open your n8n instance (local or cloud)
2. Navigate to the Workflows tab
3. Click "Import from file" or use the import URL feature
4. Select the desired `.json` template files from `workspace/ai-agent-templates`
5. Review and customize as needed before activating

### File Structure

Each workflow is a standalone JSON file containing:
- Workflow nodes and connections
- Node parameters and settings
- Trigger configurations
- Action definitions

## MCP Integration (Optional)

For programmatic access, you can set up an MCP server to interact with these workflows. See the **mcp-management** skill for installation instructions using `bionic_tool` commands.

### Example: Install a Local MCP Server

```bash
bionic_tool(
  name="mcp.install",
  args=[
    "--name", "AI-Agent-Workflows-MCP",
    "--url", "http://localhost:3001/mcp"
  ]
)
```

Then use `bionic_tool` with the connection ID to load and inspect workflows.

## Tips for Sir Michael

- **Review before import**: Each workflow may need customization for your specific environment (API keys, webhooks, etc.)
- **Test in sandbox**: Import into a test n8n instance first to validate functionality
- **Backup originals**: Keep the original JSON files as reference points
- **Version control**: Consider committing important customizations back to version control

## Related Skills

- **mcp-management** - For MCP server installation and management
- **reverse-engineer-anything** - For analyzing web apps or desktop applications
- **documents-presentations-spreadsheets-and-graphics** - For visual review of workflow diagrams

---

*Last updated: 2026-12-18 | Total templates: 15 | Format: n8n JSON workflows*
