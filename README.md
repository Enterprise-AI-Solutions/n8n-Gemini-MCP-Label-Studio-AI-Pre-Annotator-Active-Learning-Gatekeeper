# n8n AI Pre-Annotator & Active Learning Gatekeeper (Gemini + MCP + Label Studio)

[![Watch the Full Walkthrough on YouTube](./assets/youtube-thumbnail.jpg)](https://youtu.be/IqAd5MVojFo)

> Click the thumbnail above to watch the 7-minute walkthrough on YouTube (`https://youtu.be/IqAd5MVojFo`). GitHub Markdown does not render inline `<iframe>` video players like n8n's canvas (`@[youtube](IqAd5MVojFo)`), so a clickable thumbnail is used here.

[![n8n Template](https://img.shields.io/badge/n8n%20Official%20Template-%2324298-FF6D5A?style=for-the-badge)](https://n8n.io/workflows/24298)
[![YouTube Walkthrough](https://img.shields.io/badge/YouTube-Walkthrough-red?style=for-the-badge&logo=youtube)](https://youtu.be/IqAd5MVojFo)

A production-ready, zero-friction **n8n template** combining **Google Gemini 3 Flash**, **Model Context Protocol (MCP)**, **Type-Safe Runtime Validation**, **Severity Escalation**, and a **Closed-Loop Active Learning** pipeline with **Label Studio** ([Website](https://labelstud.io) | [GitHub](https://github.com/HumanSignal/label-studio)).

> **Official n8n Library:** [https://n8n.io/workflows/24298](https://n8n.io/workflows/24298)  
> **Video Walkthrough:** [https://youtu.be/IqAd5MVojFo](https://youtu.be/IqAd5MVojFo)

---

## Architecture Overview (28 Nodes, 6 Clusters)

```text
[1. Manual Batch (2 mock items) / Production POST Webhook]
           │
           ▼
[2. Pre-Annotation AI Agent (v3)] ◄── Gemini 3 Flash + MCP Client (optional) + Structured Output Parser
           │
           ▼
[3. Validate & Score Evaluation] ──► Type-safe checks + eval_score + severity check
     ├── High/Critical Severity ──► [Format Urgent Escalation Alert]
     ├── Confidence >= 0.80 ──────► [Set Auto-Approved Data]
     └── Confidence < 0.80 ───────► [Post Pre-Annotation to Label Studio] (or Dry-Run Preview)
                                           │
                                           ▼ (Human submits correction in Label Studio)
[5. Label Studio Feedback Webhook] ──► [Compute AI vs Human Diff (JSONL)] ──► [Optional: Trigger ML/LLM Fine-Tuning]
```

---

## Quick Test Instructions (60 Seconds)

1. **Import [`workflow.json`](./workflow.json)** into your n8n instance (`Workflows` -> `Import from File`), or click **Use Template** directly at [n8n.io/workflows/24298](https://n8n.io/workflows/24298).
2. **Configure `Gemini Chat Model AI`:** Select your Google AI Studio API credential (free tier supported) and pick **Gemini 3 Flash** (or any Gemini Flash model).
3. *(Optional)* `MCP Client Interface` and `Optional: Trigger ML/LLM Fine-Tuning` are **deactivated by default** so you can test immediately with zero connection errors.
4. Click **Execute** (`When Manually Triggered`):
   - `dry_run_mode` is `true` by default, so both mock items run end-to-end (1 auto-approved, 1 queued for dry-run HITL preview) without needing a live Label Studio server.

---

## Triggers & How Data Flows (Mock vs. Live Production)

### 1. Manual Trigger (`When Manually Triggered`) — Customizing Mock Data
* Clicking **Execute** runs the workflow using pre-loaded mock data so anyone can test without connecting external apps.
* **Where to edit the mock data:** Open **`Prepare & Split Batch Items`** (Code node in Cluster 1) and edit the `mockBatch` array to match your own domain (e.g., clinic triage notes, support tickets, or QA logs):
  ```javascript
  const mockBatch = [
    {
      sample_id: 'YOUR-ID-001',
      raw_text: 'Paste your own domain text or incident record here.'
    },
    {
      sample_id: 'YOUR-ID-002',
      raw_text: 'Paste an ambiguous edge-case record here to test HITL routing.'
    }
  ];
  ```

### 2. Webhook Trigger (`When Webhook Triggered`) — Live Server / External System Data
* In production, **no mock data is used**—whenever your live server, CRM (HubSpot/Salesforce/Zoho), ITSM (ServiceNow/Jira), or custom app sends a `POST` request with `text` or `records`, `Prepare & Split Batch Items` automatically bypasses `mockBatch` and processes your live payload.
* **Test URL** *(while listening in Editor)*: `http://localhost:5678/webhook-test/ai-preannotate-eval`
* **Production URL** *(when workflow is Published/Active)*: `https://<your-n8n-domain>/webhook/ai-preannotate-eval`
* **Supported Live Payloads:**
  * **Single Record:** `{"sample_id": "TICKET-1042", "text": "..."}`
  * **Batch Records:** `{"records": [{"sample_id": "T-1", "text": "..."}, {"sample_id": "T-2", "text": "..."}]}`

* **curl (macOS / Linux / Git Bash):**
  ```bash
  curl -X POST http://localhost:5678/webhook-test/ai-preannotate-eval \
    -H "Content-Type: application/json" \
    -d '{"sample_id": "INC-99", "text": "Chemical drum label torn near Loading Bay 2."}'
  ```
* **curl.exe (Windows PowerShell):**
  ```powershell
  curl.exe -X POST http://localhost:5678/webhook-test/ai-preannotate-eval -H "Content-Type: application/json" -d '{\"sample_id\": \"INC-99\", \"text\": \"Chemical drum label torn near Loading Bay 2.\"}'
  ```
* **PowerShell (`Invoke-RestMethod`):**
  ```powershell
  Invoke-RestMethod -Uri "http://localhost:5678/webhook-test/ai-preannotate-eval" `
    -Method POST -ContentType "application/json" `
    -Body '{"sample_id": "INC-99", "text": "Chemical drum label torn near Loading Bay 2."}'
  ```
* **Postman:** `POST` -> URL above -> Body (`raw` JSON): `{"sample_id": "INC-99", "text": "Chemical drum label torn near Loading Bay 2."}`

### 3. Workflow Execution via Webhook from Label Studio (Cluster 5 & Optional Cluster 1)
* **How Label Studio triggers n8n automatically:**
  1. **Publish / Activate this workflow in n8n** so the Production webhook URLs (`/webhook/...`) stay listening continuously (not just `/webhook-test/...`).
  2. In Label Studio, open **Project -> Settings -> Webhooks -> Add Webhook**.
  3. Set **Payload URL** to:
     * **Local Docker (Label Studio -> n8n):** `http://host.docker.internal:5678/webhook/label-studio-feedback` *(do not use `localhost` inside Docker)*
     * **Cloud / Public n8n (e.g., `app.heartex.com`):** `https://<your-n8n-domain>/webhook/label-studio-feedback`
     > **Troubleshooting `Runtime error: URL resolves to a reserved network address (block: 192.168.0.0/16)`:**
     > Label Studio enables SSRF protection by default, which blocks private/Docker IPs like `host.docker.internal`.
     > * **Fix A (Local Docker):** Start Label Studio with `-e SSRF_PROTECTION_ENABLED=false` (already included in [`docker-compose.yml`](./docker-compose.yml)).
     > * **Fix B (No container restart):** Expose n8n via `ngrok http 5678` or `cloudflared tunnel --url http://localhost:5678` and paste `https://<your-tunnel-url>/webhook/label-studio-feedback`.
  4. Enable **Send Payload** and select **`Annotation Created`** (`ANNOTATION_CREATED`), then save.
  5. **Execute from Label Studio:** Open any task in Label Studio, verify/edit the AI pre-annotation, and click **Submit**.
     * **Production / Background Mode (`/webhook/label-studio-feedback`):** With the workflow Published/Active, Cluster 5 runs automatically in the background—open n8n's **Executions** tab to view the run (it will not light up green on the Editor canvas).
     * **Live Green Editor Canvas Testing (`/webhook-test/label-studio-feedback`):** To watch Cluster 5 turn green live on the Editor canvas, temporarily change the Label Studio webhook URL to `http://host.docker.internal:5678/webhook-test/label-studio-feedback`, click **Listen for test event** on **`Label Studio Feedback Webhook`** in n8n, and click **Submit** in Label Studio. Switch the URL back to `/webhook/label-studio-feedback` when finished.
  * *(Optional — Trigger Cluster 1 from Label Studio:)* You can also add a Label Studio webhook for **`Tasks Created`** (`TASKS_CREATED`) pointing to `http://host.docker.internal:5678/webhook/ai-preannotate-eval` if you want new tasks uploaded directly in Label Studio to trigger the main AI pre-annotation flow (normalize `tasks[].data.text` into `text` or `records` in `Prepare & Split Batch Items`).
* **Test URL** *(while clicking Listen / Execute in Editor)*: `http://localhost:5678/webhook-test/label-studio-feedback`
* **Standalone Test (without Label Studio — `curl` / PowerShell / Postman):**
  * **PowerShell (`Invoke-RestMethod`):**
    ```powershell
    Invoke-RestMethod -Uri "http://localhost:5678/webhook-test/label-studio-feedback" `
      -Method POST -ContentType "application/json" `
      -Body '{"action":"ANNOTATION_CREATED","task":{"id":1,"data":{"sample_id":"INC-2026-0043","text":"Unusual odor noticed near Storage Bay 3."}},"annotation":{"result":[{"from_name":"category","value":{"choices":["Safety_Incident"]}},{"from_name":"severity","value":{"choices":["High"]}}]}}'
    ```
  * **curl:**
    ```bash
    curl -X POST http://localhost:5678/webhook-test/label-studio-feedback \
      -H "Content-Type: application/json" \
      -d '{"action":"ANNOTATION_CREATED","task":{"id":1,"data":{"sample_id":"INC-2026-0043","text":"Unusual odor noticed near Storage Bay 3."}},"annotation":{"result":[{"from_name":"category","value":{"choices":["Safety_Incident"]}},{"from_name":"severity","value":{"choices":["High"]}}]}}'
    ```
  * **Postman:** `POST` -> URL above -> Body (`raw` JSON) with the JSON payload above.

### 4. Error Trigger (`When Error Occurs`)
* Open **Workflow Settings (`...` -> Settings)** and set **Error Workflow** to this workflow to automatically catch and format runtime failures on Published/Active runs.

---

## `dry_run_mode` Explained (`true` vs. `false`) — Manual & Webhook Flows

> **Where to change `dry_run_mode`:** Always open **`Set Configuration Fields`** in **Cluster 1 (Trigger & Batch Intake)** and change `dry_run_mode` there (`true` or `false`). Do **not** edit the condition inside `If Not Dry Run Mode` (Cluster 4)—that node only reads the value coming from Cluster 1.

| Setting | Behavior on Manual Trigger & Intake Webhook (`POST /ai-preannotate-eval`) | Label Studio Required? | Cluster 5 Callback Webhook (`POST /label-studio-feedback`) |
| :--- | :--- | :---: | :--- |
| **`dry_run_mode: true`** *(Default)* | Runs Gemini AI + Type-Safe Eval Gate. High-confidence items (`>= 0.80`) go to **`Set Auto-Approved Data`**. Uncertain items (`< 0.80`) go to **`Set Dry-Run Preview Data`** and return `DRY_RUN_QUEUED_FOR_HUMAN_REVIEW` with the exact `label_studio_payload` preview. | **No** | Can still be tested standalone by sending a sample `ANNOTATION_CREATED` JSON `POST` via PowerShell/`curl`/Postman. |
| **`dry_run_mode: false`** *(Live Mode)* | Uncertain items (`< 0.80`) route to **`Post Pre-Annotation to Label Studio`** (`POST {label_studio_url}/api/projects/{id}/import`), creating a live task in Label Studio with Gemini's pre-selected `category` & `severity`. | **Yes** | Fires **automatically** from Label Studio when a human reviewer verifies/fixes the label and clicks **Submit**. |

---

## Going Live with Label Studio (Closed-Loop Active Learning)

### Label Studio (`labelstud.io`) vs. HumanSignal (`app.heartex.com`) — Which One Should You Use?
Many first-time users notice two different websites and get confused—they are the **same product** from the same company (originally **Heartex**, now rebranded to **HumanSignal**):

| Edition | Website / Repo | Cost & Hosting | `label_studio_url` in Cluster 1 (`Set Configuration Fields`) |
| :--- | :--- | :--- | :--- |
| **Label Studio Open Source** *(Recommended for local dev)* | [`labelstud.io`](https://labelstud.io/) / [`HumanSignal/label-studio`](https://github.com/HumanSignal/label-studio) | **100% Free** (self-hosted on your machine via Docker, `docker-compose`, or `pip`) | `http://host.docker.internal:8080` *(if n8n is in Docker)* or `http://localhost:8080` |
| **HumanSignal / Label Studio Cloud** | [`app.heartex.com`](https://app.heartex.com/) | **Managed Cloud** (14-day Starter Cloud free trial, then paid) | `https://app.heartex.com` *(no Docker needed; works directly with public/cloud n8n)* |

Both editions use the **exact same REST API**, Labeling Interface XML, and Legacy Token authentication.

1. **Start Label Studio** (via Docker, included [`docker-compose.yml`](./docker-compose.yml), `pip install label-studio`, or sign in at [`app.heartex.com`](https://app.heartex.com/)):
   ```powershell
   docker run -d --name label-studio -p 8080:8080 heartexlabs/label-studio:latest
   ```
2. **Create a Project & Paste the Labeling Interface XML** (**Settings -> Labeling Interface -> Code**):
   ```xml
   <View>
     <Text name="text" value="$text"/>
     <Header value="Category"/>
     <Choices name="category" toName="text" choice="single">
       <Choice value="Safety_Incident"/>
       <Choice value="Equipment_Maintenance"/>
       <Choice value="Clinical_Triage"/>
       <Choice value="Customer_Support"/>
       <Choice value="Other"/>
     </Choices>
     <Header value="Severity"/>
     <Choices name="severity" toName="text" choice="single">
       <Choice value="Low"/>
       <Choice value="Medium"/>
       <Choice value="High"/>
       <Choice value="Critical"/>
     </Choices>
   </View>
   ```
3. **Enable & Copy Your Legacy Token (Required!):**
   * In Label Studio / HumanSignal: **Organization -> Settings -> Legacy Tokens (Enable)** -> **Account & Settings -> Legacy Token**.
4. **Update `Set Configuration Fields` in Cluster 1 (`n8n`):**
   * `dry_run_mode`: `false`
   * `label_studio_url`: `http://host.docker.internal:8080` *(local Docker)* or `https://app.heartex.com` *(HumanSignal Cloud)*
   * `label_studio_project_id`: `1` *(check your project URL `/projects/<ID>/`)*
   * `label_studio_api_key`: `<YOUR_LEGACY_TOKEN>`

> **Troubleshooting `Authorization failed — Invalid token.` in `Post Pre-Annotation to Label Studio`:**
> If you see **`Authorization failed - please check your credentials / Invalid token.`** (even with `dry_run_mode: false`), you pasted Label Studio's newer **Personal Access Token (`eyJhbGci...`)** instead of the **Legacy Token**.
> * **Fix:** Enable **Organization -> Settings -> Legacy Tokens**, then copy the short **Legacy Token** from **Account & Settings -> Legacy Token** into `label_studio_api_key` in **`Set Configuration Fields` (Cluster 1)**, keeping `Token {{ $('Set Configuration Fields').first().json.label_studio_api_key }}` in the header.
5. **Connect Label Studio's Return Webhook (Cluster 5):**
   * In Label Studio (**Project -> Settings -> Webhooks -> Add Webhook**), set Payload URL to `http://host.docker.internal:5678/webhook/label-studio-feedback` *(or your public n8n URL if using `app.heartex.com`)* and enable **`Annotation Created`**.
   * When a human clicks **Submit** in Label Studio, Cluster 5 computes AI-vs-Human agreement and outputs a fine-tuning-ready **JSONL** entry (`fine_tuning_jsonl_entry`).

---

## Optional: Enable MCP Client Interface (Cluster 2 Tool Enrichment)

In Cluster 2, **`MCP Client Interface`** (`@n8n/n8n-nodes-langchain.mcpClientTool`) connects the **`Pre-Annotation AI Agent`** to external **Model Context Protocol (MCP)** servers over **SSE**.

* **Why it is deactivated by default:** Keeping it disabled lets anyone run 1-click dry-run tests immediately without needing an external MCP server.
* **When to enable it:** Activate it when you want Gemini to look up live enterprise context *before* assigning `category`, `severity`, and `confidence_score`—for example:
  * Querying an equipment/asset maintenance history or SOP database
  * Looking up prior incident tickets, safety thresholds, or customer account tiers
* **How to enable & test:**
  1. Right-click **`MCP Client Interface`** in Cluster 2 → **Activate**.
  2. Set **SSE Endpoint** to your MCP server URL (e.g., `http://host.docker.internal:8001/sse` for local Docker, or your hosted HTTPS SSE endpoint) and configure authentication if required.
  3. Select which tools to expose (**All** or specific read-only lookup tools), then run the workflow—the AI Agent will call MCP tools automatically whenever extra context is needed.

---

## Optional: Trigger ML/LLM Fine-Tuning (Step-by-Step + Examples)

In Cluster 5, **`Compute AI vs Human Diff (JSONL)`** outputs a standardized chat fine-tuning object:
```json
{
  "messages": [
    { "role": "user", "content": "Unusual odor noticed near Storage Bay 3..." },
    { "role": "assistant", "content": "{\"category\":\"Safety_Incident\",\"severity\":\"High\"}" }
  ]
}
```
The **`Optional: Trigger ML/LLM Fine-Tuning`** node is **deactivated by default** so 1-click testing never fails. To enable automated training:

1. Right-click **`Optional: Trigger ML/LLM Fine-Tuning`** -> **Activate**.
2. *(Recommended for production)* Accumulate at least **50–100+ verified JSONL entries** (e.g., appending each `fine_tuning_jsonl_entry` to a Google Sheet, S3, or local `.jsonl` file) before launching a training job.
3. Configure **`Optional: Trigger ML/LLM Fine-Tuning`** for your chosen platform:

### Option A: OpenAI Fine-Tuning API
* **Step 1:** Upload your accumulated `.jsonl` file to `POST https://api.openai.com/v1/files` (`purpose: "fine-tune"`) to get `file-abc123`.
* **Step 2:** Set **`Optional: Trigger ML/LLM Fine-Tuning`** to:
  * **URL:** `https://api.openai.com/v1/fine_tuning/jobs`
  * **Header:** `Authorization: Bearer <OPENAI_API_KEY>`
  * **JSON Body:**
    ```json
    {
      "model": "gpt-4o-mini-2024-07-18",
      "training_file": "file-abc123"
    }
    ```

### Option B: Google Vertex AI (Gemini Supervised Tuning)
* **URL:** `https://us-central1-aiplatform.googleapis.com/v1/projects/<PROJECT_ID>/locations/us-central1/tuningJobs`
* **Header:** `Authorization: Bearer <GCP_OAUTH_TOKEN>`
* **JSON Body:**
  ```json
  {
    "baseModel": "gemini-2.5-flash",
    "supervisedTuningSpec": {
      "trainingDatasetUri": "gs://<YOUR_BUCKET>/training_data.jsonl"
    },
    "tunedModelDisplayName": "incident-preannotator-v1"
  }
  ```

### Option C: Hugging Face AutoTrain / Hub Dataset
* Append each `fine_tuning_jsonl_entry` to your Hugging Face Dataset repository via the Hub API, or trigger an AutoTrain space/job webhook (`POST https://api.autotrain.huggingface.co/...`) with your `HF_TOKEN`.

### Option D: Local Python / Ollama / Unsloth LoRA Microservice
* Run a lightweight FastAPI server on your GPU machine (`http://host.docker.internal:8000/train`) that appends each incoming `fine_tuning_jsonl_entry` to `dataset.jsonl` and triggers an **Unsloth / QLoRA** script once `N` new human corrections are collected, then exports the GGUF weights to **Ollama** (`ollama create incident-classifier -f Modelfile`).

---

## Execution Previews

### Published n8n Template (with Embedded YouTube Player)
![Published n8n Template with Embedded YouTube Player](./assets/published-n8n-template.jpg)

### Full Workflow Canvas (Editor View with Embedded YouTube Player)
![Full Workflow Canvas with Embedded YouTube Player](./assets/canvas-with-youtube-embed.jpg)

### Manual Batch Execution
![Manual Trigger Execution](./assets/manual-trigger-execution.jpg)

### Webhook Trigger Execution
![Webhook Trigger Execution](./assets/webhook-trigger-execution.jpg)

> **Note:** The Manual and Webhook execution screenshots above were captured prior to adding the YouTube embed (`@[youtube](IqAd5MVojFo)`) to the Overview sticky note, while the published n8n template preview at the top of this section shows the final live canvas with the embedded player.

---

## Support, Feedback & Share

If this template helped you build safer Human-in-the-Loop AI pipelines:
* **Star this repository** on GitHub so others can discover it!
* **Comment / Open an Issue or Discussion** if you have questions, suggestions, or want to share how you adapted it for your domain.
* **Share** the [Official n8n Template (#24298)](https://n8n.io/workflows/24298) and the [YouTube Walkthrough](https://youtu.be/IqAd5MVojFo) with your team or community.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

---

## About the Author

**Enterprise AI Solutions** — Built by a solutions architect with **15+ years of hands-on experience** across **Manufacturing, Industrial Maintenance, CRM, and ERP (SAP)**, transitioning into **Enterprise Agentic AI & ML**, **RAG & LLM Evaluation**, **Human-in-the-Loop (HITL) Active Learning** (Label Studio, CVAT, Labelbox), **Computer Vision ML** (including engineering/P&ID workflows), **n8n Automation**, and **AI Apps**.

* **n8n Official Template:** [n8n.io/workflows/24298](https://n8n.io/workflows/24298)
* **GitHub:** [Enterprise-AI-Solutions](https://github.com/Enterprise-AI-Solutions)
* **YouTube Walkthrough:** [youtu.be/IqAd5MVojFo](https://youtu.be/IqAd5MVojFo)
