# n8n GitHub MCP Assistant

An n8n AI Agent workflow that connects **DeepSeek Chat Model** with the **GitHub Copilot MCP (Model Context Protocol)** server, allowing you to interact with your GitHub repositories through a built-in chat interface.

## Features

- **Search Repositories:** Find repositories across GitHub.
- **Read Repository Files:** Inspect file contents directly from chat.
- **Search Source Code:** Locate specific code snippets, functions, or references.
- **Review Issues & Pull Requests:** Summarize and review open issues and PRs.
- **Built-in Safety Guardrails:**
  - Always explains what it is going to do before acting.
  - Never deletes repositories, branches, or files.
  - Asks for explicit user approval before performing any write operations.
- **Conversational Memory:** Remembers previous messages within the session using a window buffer.

## Workflow Architecture

| Node Name | Node Type | Role |
| :--- | :--- | :--- |
| **mcp chat** | Chat Trigger (`chatTrigger`) | Entry point that receives user chat messages. |
| **AI Agent** | AI Agent (`agent`) | Orchestrates reasoning, enforces safety rules, and invokes tools. |
| **DeepSeek Chat Model** | DeepSeek Chat Model (`lmChatDeepSeek`) | Language model powering the agent's responses. |
| **Simple Memory** | Window Buffer Memory (`memoryBufferWindow`) | Maintains short-term chat history for context. |
| **MCP Client** | MCP Client Tool (`mcpClientTool`) | Connects to `https://api.githubcopilot.com/mcp/` via Bearer Auth. |

## Prerequisites

- An active **n8n** instance (Cloud or self-hosted) supporting LangChain & MCP nodes.
- A **DeepSeek API** key (or n8n AI Gateway access).
- A **GitHub Personal Access Token (PAT)** with the appropriate repository permissions for the GitHub MCP endpoint.

## Setup Instructions

1. **Import the Workflow**
   - Open your n8n workspace.
   - Click **Workflows** → **Add Workflow** → **Import from File** and select `n8n MCP.json`.

2. **Configure DeepSeek Credentials**
   - Open the **DeepSeek Chat Model** node.
   - Select or create your **DeepSeek API** credential.

3. **Configure GitHub MCP Authentication**
   - Open the **MCP Client** node.
   - Confirm the **Endpoint URL** is set to:
     ```
     https://api.githubcopilot.com/mcp/
     ```
   - Under **Authentication**, select **Bearer Auth** and add a credential containing your GitHub Personal Access Token.

4. **Activate & Test**
   - Save the workflow and click **Open Chat** on the **mcp chat** trigger node (or toggle the workflow to **Active** to use the hosted chat URL).

## Example Prompts

- *"Search my repositories for n8n workflows."*
- *"Read the README.md file from `username/repo-name`."*
- *"Search for `handleSubmit` in `username/repo-name`."*
- *"Review the open pull requests in `username/repo-name` and summarize the changes."*