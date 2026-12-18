# MCP Integration for AI Agent Templates

## Overview

This guide explains how to integrate your 15 n8n workflow templates with Model Context Protocol (MCP) servers, enabling programmatic access and automation capabilities.

## Available MCP Servers

### 1. GitHub MCP
- **Purpose**: Repository management, issue tracking, pull requests
- **Key Tools**: `create_or_update_file`, `list_issues`, `search_code`, `create_pull_request`
- **Use Case**: Version control your workflow customizations and track changes

### 2. Playwright MCP
- **Purpose**: Browser automation and web interaction
- **Key Tools**: `browser_navigate`, `browser_click`, `browser_type`, `browser_take_screenshot`
- **Use Case**: Testing workflows that interact with web applications

### 3. REA (Reverse Engineer Anything) MCP
- **Purpose**: Deep analysis of native apps, games, websites, and desktop applications
- **Key Tools**: `inspect_web_page`, `analyze_javascript_application`, `capture_browser_scenario`
- **Use Case**: Reverse engineering workflows for complex integrations

### 4. DuckDuckGo Search MCP
- **Purpose**: Web research and information gathering
- **Key Tools**: `duckduckgo_web_search`
- **Use Case**: Researching API documentation, troubleshooting, feature discovery

### 5. Voice Studio MCP
- **Purpose**: Text-to-speech, voice cloning, audio transcription
- **Key Tools**: `generate_speech`, `transcribe`, `list_voices`, `clone_voice`
- **Use Case**: Voice-enabled workflows and audio processing

## Installation & Configuration

### Step 1: Install MCP Server (Optional)

For advanced workflow management, you can install a dedicated MCP server:

```bash
# Using bionic_tool to install an MCP server
bionic_tool(
  name="mcp.install",
  args=[
    "--name", "AI-Agent-Workflows-MCP",
    "--url", "http://localhost:3001/mcp"
  ]
)
```

### Step 2: Configure Your Workflows

Each workflow in `workspace/ai-agent-templates` can be enhanced with MCP capabilities:

#### Example: Property Research Workflow + GitHub MCP

```bash
# Create a branch for your customized workflow
bionic_tool(
  name="GitHub",
  tool_name="create_branch",
  params_json='{"branch": "property-research-v2", "from_branch": "main", "owner": "mikejesus7", "repo": "ai-agent-templates"}'
)

# Update the workflow file with new parameters
bionic_tool(
  name="GitHub",
  tool_name="create_or_update_file",
  params_json='{"allow_symlink_write": true, "branch": "property-research-v2", "content": "...", "message": "Update property research workflow", "owner": "mikejesus7", "path": "workflows/property-research.json", "repo": "ai-agent-templates"}'
)
```

#### Example: Browser Agent + Playwright MCP

```bash
# Navigate to a target website for testing
bionic_tool(
  name="playwright",
  tool_name="browser_navigate",
  params_json='{"url": "https://example.com/property-search"}'
)

# Take a screenshot of the page
bionic_tool(
  name="playwright",
  tool_name="browser_take_screenshot",
  params_json='{"element": null, "target": null, "type": "fullPage", "filename": "property-search-screenshot.png"}'
)
```

#### Example: Voice AI + Voice Studio MCP

```bash
# Generate speech for a workflow notification
bionic_tool(
  name="voice studio",
  tool_name="generate_speech",
  params_json='{"text": "Property research complete! Found 15 matching listings.", "language": "en-US", "profile_id": null, "instruct": null, "speed": 1.0, "steps": 256, "format": "mp3"}'
)
```

## Workflow-Specific MCP Integrations

### Property Research Workflows
- **MCP Tools**: GitHub (version control), Playwright (web scraping), DuckDuckGo (market research)
- **Recommended Setup**: Use GitHub for tracking property data sources and market trends

### Email Outreach Workflows
- **MCP Tools**: GitHub (template management), Voice Studio (voice notes for follow-ups)
- **Recommended Setup**: Version control email templates in a dedicated repository

### WhatsApp Chatbot Workflows
- **MCP Tools**: Playwright (testing chat interfaces), REA (analyzing chatbot behavior)
- **Recommended Setup**: Use Playwright to simulate user interactions during testing

### Browser Agent Workflow
- **MCP Tools**: Playwright (primary browser automation), REA (deep analysis)
- **Recommended Setup**: Combine both for comprehensive browser task execution

## Tips for Sir Michael

1. **Start Simple**: Begin with GitHub MCP for version control before adding complexity
2. **Test Incrementally**: Add one MCP server at a time and validate each integration
3. **Document Changes**: Use GitHub to track which workflows use which MCP tools
4. **Environment Variables**: Store API keys in environment variables, not directly in workflow files

## Quick Reference

| Workflow Category | Recommended MCP Servers | Primary Use Case |
|-------------------|-------------------------|------------------|
| Property Research | GitHub + Playwright | Data tracking & web scraping |
| Email Outreach | GitHub + Voice Studio | Template management & notifications |
| WhatsApp Chatbots | Playwright + REA | Interface testing & analysis |
| Browser Automation | Playwright + REA | Task execution & deep inspection |
| Voice AI | Voice Studio | Text-to-speech & transcription |

## Next Steps

1. Choose which MCP servers to install based on your workflow needs
2. Create a GitHub repository for version control (optional but recommended)
3. Test each workflow with its corresponding MCP tools
4. Document any customizations made during testing

---

*Last updated: 2026-12-18 | Total MCP servers available: 5 | Integration status: Ready to configure*
