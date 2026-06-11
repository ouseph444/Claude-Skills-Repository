# 🤖 Claude Advanced Skills & Tools Repository

A curated collection of custom Model Context Protocol (MCP) servers, advanced system prompts, and computational workflows designed to expand Claude's capabilities. This repository focuses on bridging the gap between LLM reasoning and complex local environments—specifically optimized for data science pipelines, high-performance computing (HPC) management, and advanced mathematical workflows.

---

## 📂 Repository Structure

| Directory | Type | Description |
| :--- | :--- | :--- |
| `📂 mcp-servers/` | Code (Python/Node) | Custom Model Context Protocol servers for local file execution, database queries, and environment bridging. |
| `📂 system-prompts/` | Markdown / XML | Contextual system framing files for complex reasoning modes (e.g., strict math derivation, data architecture auditing). |
| `📂 tools/` | JSON Scripts | Schema definitions for Claude's tool-calling/function-calling interfaces. |
| `📂 workflows/` | Python / Bash | Automation scripts that orchestrate multi-turn Claude API pipelines. |

---

## ⚡ Featured Skills & Capabilities

### 1. Data Pipeline Auditor (`/system-prompts/data-auditor.md`)
Forces Claude into an aggressive data integrity inspection mode. It systematically scans Python/Pandas workflows for silent failures, data leakage, lookahead bias in time-series arrays, and tensor shape mismatch risks before code execution.

### 2. Mathematical Symbol & LaTeX Optimizer (`/system-prompts/math-optimizer.md`)
An XML-structured framing prompt that instructs the model to parse, validate, and emit mathematically rigorous proofs, handling multi-index tensor contractions and quantum/statistical mechanical formulations with zero notation drifting.

### 3. Local Environment MCP Server (`/mcp-servers/local-env/`)
A lightweight Python-based MCP server that safely exposes targeted local terminal utilities, directory structures, and environment logs directly to Claude's context window.

---

## ⚙️ Configuration & Setup

To integrate these skills into your Claude Desktop application or API pipeline, follow the deployment sequence below.

<Sequence>
  <Step title="Clone the Repository" subtitle="Terminal">
    Clone this repository locally to your development environment where Claude Desktop or your API environment runs:
```bash
    git clone [https://github.com/yourusername/claude-skills.git](https://github.com/yourusername/claude-skills.git)
    cd claude-skills
    ```
  </Step>
  <Step title="Install MCP Server Dependencies" subtitle="Python Environment">
    Navigate to the targeted MCP server directory and install the required protocol packages:
```bash
    cd mcp-servers/local-env
    pip install -r requirements.txt
    ```
  </Step>
  <Step title="Update Claude Desktop Configuration" subtitle="JSON Editing">
    Open your local Claude Desktop configuration file:
    * **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
    * **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
    
    Append the custom server configuration to the `mcpServers` block:
```json
    {
      "mcpServers": {
        "local-env-skills": {
          "command": "python",
          "args": ["/absolute/path/to/claude-skills/mcp-servers/local-env/server.py"]
        }
      }
    }
    ```
  </Step>
  <Step title="Restart and Verify" subtitle="Application">
    Relaunch the Claude Desktop client. Look for the **Hammer Icon** (Tools) in the bottom right corner of the chat input area to confirm the custom tool specifications have loaded successfully.
  </Step>
</Sequence>

---

## 🛠️ Usage Example (Tool Calling)

Once the local environment server is active, Claude can directly ingest tasks requiring local execution context.

**User Prompt:**
> "Audit the data distribution changes in `astronomical_data_v2.csv` and report any extreme anomalies using the data auditor skill."

**Claude Tool Invocations:**
1. `local-env-skills__read_file_schema` ➔ Evaluates the data columns.
2. `local-env-skills__run_statistical_summary` ➔ Computes skewness, kurtosis, and missing values.
3. **Output Generation:** Emits a structured anomaly report using the exact formatting guidelines defined in `/system-prompts/data-auditor.md`.

---

## 🤝 Contributing

Contributions of new system prompts, schema templates, or innovative MCP implementations are welcome. 
1. Fork the repository.
2. Create your feature branch (`git checkout -b skill/new-mcp-tool`).
3. Ensure all prompt templates utilize explicit XML parsing tags (`<context>`, `<rules>`, `<output_format>`) for maximum LLM compliance.
4. Submit a Pull Request.

---
<p align="center">
  <sub>Built for advanced reasoning optimization. Proudly open-source.</sub>
</p>
