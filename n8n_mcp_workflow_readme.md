# n8n GitHub MCP Assistant

An AI-powered GitHub assistant built with **n8n**, **DeepSeek**, and the **Model Context Protocol (MCP)**. This workflow allows you to interact with GitHub repositories, source code, issues, and pull requests directly through a chat interface.

---

## ✨ Features

* **Repository & Code Search:** Quickly locate repositories and search through source code using natural language.
* **File Inspection:** Read and analyze files directly from GitHub repositories.
* **Issue & PR Review:** Summarize, inspect, and review open issues and pull requests.
* **Conversational Memory:** Remembers context across multiple messages in a chat session.
* **Built-in Safety Guardrails:**
  * Explains its planned actions before executing tools.
  * Strictly prohibited from deleting repositories, branches, or files.
  * Requires explicit user approval before performing any write operations.

---

## 🏗️ Workflow Architecture

The workflow (`n8n MCP.json`) consists of five main nodes:

| Node Name | Type | Description |
| :--- | :--- | :--- |
| **mcp chat** | Chat Trigger | Entry point that provides a built-in chat interface to interact with the assistant. |
| **AI Agent** | LangChain AI Agent | Orchestrates the conversation, enforces the GitHub assistant system prompt, and decides when to call MCP tools. |
| **DeepSeek Chat Model** | DeepSeek LLM | The underlying language model powering the AI Agent's reasoning and responses. |
| **Simple Memory** | Window Buffer Memory | Retains recent chat history so you can ask follow-up questions naturally. |
| **MCP Client** | MCP Client Tool | Connects to the GitHub MCP endpoint (`https://api.githubcopilot.com/mcp/`) to expose GitHub tools to the agent. |

---

## 📋 Prerequisites

Before importing and running this workflow, ensure you have:

1. **An n8n instance** (Cloud or Self-Hosted) with LangChain and MCP nodes supported.
2. **DeepSeek API Key** (or an n8n AI Gateway-managed DeepSeek connection).
3. **GitHub Personal Access Token (PAT)** with appropriate repository/code/issue read permissions (and write permissions if you plan to approve write actions) to authenticate with the GitHub MCP server.

---

## 🚀 Setup & Installation

### 1. Import the Workflow
1. Open your n8n dashboard.
2. Click **Add Workflow** (or open an existing empty workflow).
3. Click the **Menu (`...`)** in the top-right corner and select **Import from File...**.
4. Select `n8n MCP.json`.

### 2. Configure Credentials
You will need to link two credentials before running the workflow:

* **DeepSeek Chat Model:**
  1. Open the **DeepSeek Chat Model** node.
  2. Select your existing DeepSeek API credential or create a new one with your DeepSeek API key.
* **MCP Client (Bearer Auth):**
  1. Open the **MCP Client** node.
  2. Under **Credentials**, create or select an **HTTP Bearer Auth** credential.
  3. Paste your GitHub Personal Access Token (PAT) as the Bearer Token.
  4. Verify that the **Endpoint URL** is set to `https://api.githubcopilot.com/mcp/`.

### 3. Test the Workflow
1. Click the **Open Chat** button at the bottom of the n8n canvas (linked to the **mcp chat** trigger).
2. Send a message to start interacting with your GitHub assistant.
3. *(Optional)* Toggle the workflow to **Active** if you want to expose the chat webhook for external use.

---

## 💬 Example Prompts

Try asking the assistant:
* *"Search for repositories related to `n8n-nodes`."*
* *"Read the `README.md` file in `owner/repo` and summarize the setup steps."*
* *"Find all open pull requests in `owner/repo` and list their titles."*
* *"Search for `handleAuth` in the `owner/repo` codebase and explain how it works."*

---

## 🛠️ Customization

* **Modify System Instructions:** Open the **AI Agent** node and edit the **System Message** to adjust the assistant's tone, capabilities, or safety rules.
* **Swap the LLM:** Disconnect the **DeepSeek Chat Model** node and connect any other supported n8n Chat Model (e.g., OpenAI, Anthropic, Google Gemini) to the AI Agent's `Model` input.
* **Adjust Memory Length:** Open the **Simple Memory** node to configure the context window length if you need longer conversational history.