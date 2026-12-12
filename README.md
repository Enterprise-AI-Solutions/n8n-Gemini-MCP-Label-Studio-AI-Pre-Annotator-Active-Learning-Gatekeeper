# n8n AI Pre-Annotator & Active Learning Gatekeeper (Gemini + MCP + Label Studio)

[![n8n Template](https://img.shields.io/badge/n8n%20Official%20Template-%2324298-FF6D5A?style=for-the-badge)](https://n8n.io/workflows/24298)
[![YouTube Walkthrough](https://img.shields.io/badge/YouTube-Walkthrough-red?style=for-the-badge&logo=youtube)](https://youtu.be/IqAd5MVojFo)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](./LICENSE)

A production-ready, zero-friction **n8n template** (`workflow.json`) combining **Google Gemini 3 Flash**, **Model Context Protocol (MCP)**, **Type-Safe Runtime Validation**, **Severity Escalation**, and a **Closed-Loop Active Learning** pipeline with **Label Studio** ([Website](https://labelstud.io) | [GitHub](https://github.com/HumanSignal/label-studio) | [HumanSignal Cloud](https://app.heartex.com/)).

---

## Architecture (6 Clusters & Every Node)

```text
[Cluster 1: Trigger & Batch Intake]
  ├── When Manually Triggered ──┐
  └── When Webhook Triggered  ──┴──► Set Configuration Fields ──► Prepare & Split Batch Items
                                                                        │
[Cluster 2: AI Pre-Annotation Agent (v3 + MCP)]                          ▼
  Pre-Annotation AI Agent ◄── Gemini Chat Model AI + MCP Client Interface (optional) + Parse Structured Outputs
        │
[Cluster 3: Type-Safe Validation, Eval & Severity Gate]                 ▼
  Validate and Score Evaluation
        ├──► If Human Review Needed
        │       ├── True  ──► [Cluster 4] If Not Dry Run Mode
        │       │                 ├── True  ──► Post Pre-Annotation to Label Studio
        │       │                 └── False ──► Set Dry-Run Preview Data
        │       └── False ──► [Cluster 4] Set Auto-Approved Data
        └──► If High or Critical Severity
                └── True  ──► [Cluster 4] Format Urgent Escalation Alert

[Cluster 5: Closed-Loop Active Learning (Label Studio -> ML/LLM Training)]
  Label Studio Feedback Webhook ──► Compute AI vs Human Diff (JSONL) ──► Optional: Trigger ML/LLM Fine-Tuning

[Cluster 6: Error Handling]
  When Error Occurs ──► Set Error Alert Data
```

---

## All Workflow Execution Scenarios (Cluster & Node Reference)

### Scenario 1: Manual Trigger — Without Label Studio (`dry_run_mode: true`)
1. In **`Cluster 1 -> Set Configuration Fields`**, keep `dry_run_mode` set to `true` (default) and `eval_confidence_threshold` set to `0.80`.
2. Click **Execute workflow** on **`Cluster 1 -> When Manually Triggered`**.
3. **`Cluster 1 -> Prepare & Split Batch Items`** loads 2 built-in `mockBatch` items:
   * `INC-2026-0042` (clear hydraulic press incident)
   * `INC-2026-0043` (ambiguous odor near Storage Bay 3)
4. **`Cluster 2 -> Pre-Annotation AI Agent`** (using **`Cluster 2 -> Gemini Chat Model AI`** and **`Cluster 2 -> Parse Structured Outputs`**) classifies both items.
5. **`Cluster 3 -> Validate and Score Evaluation`** scores both items and routes them:
   * `INC-2026-0042` (`confidence_score >= 0.80`) → **`Cluster 3 -> If Human Review Needed`** (`False`) → **`Cluster 4 -> Set Auto-Approved Data`**.
   * `INC-2026-0043` (`confidence_score < 0.80`) → **`Cluster 3 -> If Human Review Needed`** (`True`) → **`Cluster 4 -> If Not Dry Run Mode`** (`False`) → **`Cluster 4 -> Set Dry-Run Preview Data`** (outputs `DRY_RUN_QUEUED_FOR_HUMAN_REVIEW` with the exact `label_studio_payload` preview, with **no Label Studio instance required**).

### Scenario 2: Manual Trigger — With Label Studio (`dry_run_mode: false`)
1. In **`Cluster 1 -> Set Configuration Fields`**, set:
   * `dry_run_mode`: `false`
   * `label_studio_url`: `http://host.docker.internal:8080` *(local Docker)* or `https://app.heartex.com` *(HumanSignal Cloud)*
   * `label_studio_project_id`: `1`
   * `label_studio_api_key`: `<YOUR_LEGACY_TOKEN>`
2. Click **Execute workflow** on **`Cluster 1 -> When Manually Triggered`**.
3. `INC-2026-0042` (`>= 0.80`) auto-approves at **`Cluster 4 -> Set Auto-Approved Data`**.
4. `INC-2026-0043` (`< 0.80`) routes through **`Cluster 4 -> If Not Dry Run Mode`** (`True`) → **`Cluster 4 -> Post Pre-Annotation to Label Studio`**, creating a live pre-annotated task in Label Studio.
5. **Changing `eval_confidence_threshold` from `0.80` to `1.0`:**
   * If you raise `eval_confidence_threshold` to `1` in **`Cluster 1 -> Set Configuration Fields`**, **both** `mockBatch` items (`INC-2026-0042` and `INC-2026-0043`) have `confidence_score < 1.0`, so **2 items** fire to **`Cluster 4 -> Post Pre-Annotation to Label Studio`**.

### Scenario 3: Webhook Trigger (`Cluster 1 -> When Webhook Triggered`) — With & Without Label Studio
* **`dry_run_mode: true` (Without Label Studio):**
  * Clear records (`>= 0.80`) route to **`Cluster 4 -> Set Auto-Approved Data`**.
  * Ambiguous records (`< 0.80`) route to **`Cluster 4 -> Set Dry-Run Preview Data`**.
* **`dry_run_mode: false` (With Label Studio):**
  * Ambiguous records (`< 0.80`, or `< 1.0` if threshold is raised) route through **`Cluster 4 -> If Not Dry Run Mode`** (`True`) → **`Cluster 4 -> Post Pre-Annotation to Label Studio`** and appear immediately in your Label Studio project.
* **Customizing Mock vs. Live Data:**
  * For manual tests, edit `mockBatch` inside **`Cluster 1 -> Prepare & Split Batch Items`**.
  * For production webhooks, **`Cluster 1 -> Prepare & Split Batch Items`** automatically bypasses `mockBatch` whenever your live payload includes `text`, `raw_text`, or `records`.
* **Test URL** *(while listening in Editor)*: `http://localhost:5678/webhook-test/ai-preannotate-eval`
* **Production URL** *(when Published/Active)*: `https://<your-n8n-domain>/webhook/ai-preannotate-eval`
* **Supported Payloads:**
  * **Single:** `{"sample_id": "INC-99", "text": "Chemical drum label torn near Loading Bay 2."}`
  * **Batch:** `{"records": [{"sample_id": "T-1", "text": "..."}, {"sample_id": "T-2", "text": "..."}]}`
* **Trigger Commands:**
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

### Scenario 4: Cluster 5 Execution via Label Studio Webhook (`Cluster 5 -> Label Studio Feedback Webhook`)
1. **Publish / Activate** the workflow in n8n for continuous background execution.
2. In Label Studio, open **Project -> Settings -> Webhooks -> Add Webhook**:
   * **Background Production URL:** `http://host.docker.internal:5678/webhook/label-studio-feedback` *(local Docker)* or `https://<your-n8n-domain>/webhook/label-studio-feedback` *(Cloud)* — runs automatically in the background whenever a human clicks **Submit** or **Update** (view runs under the **Executions** tab in n8n).
   * **Live Green Editor Canvas URL:** `http://host.docker.internal:5678/webhook-test/label-studio-feedback` — click **Listen for test event** on **`Cluster 5 -> Label Studio Feedback Webhook`**, then click **Submit** or **Update** in Label Studio to watch Cluster 5 turn green live on the canvas.
3. **Standalone Test (PowerShell / `curl` / Postman directly to `Cluster 5 -> Label Studio Feedback Webhook`):**
   ```powershell
   Invoke-RestMethod -Uri "http://localhost:5678/webhook-test/label-studio-feedback" `
     -Method POST -ContentType "application/json" `
     -Body '{"task":{"id":1,"data":{"sample_id":"INC-2026-0043","text":"Unusual odor noticed near Storage Bay 3."}},"predictions":[{"result":[{"from_name":"category","value":{"choices":["Safety_Incident"]}},{"from_name":"severity","value":{"choices":["Medium"]}}]}],"annotation":{"result":[{"from_name":"category","value":{"choices":["Safety_Incident"]}},{"from_name":"severity","value":{"choices":["High"]}}]}}'
   ```

---

## How to Run & Sign In to Label Studio (Official Options)

### Label Studio Open Source (`labelstud.io`) vs. HumanSignal Cloud (`app.heartex.com`)
* **Label Studio Open Source** ([Website](https://labelstud.io/) | [GitHub](https://github.com/HumanSignal/label-studio)) is the free, self-hosted edition you run locally or on your own server.
* **HumanSignal Cloud** ([`app.heartex.com`](https://app.heartex.com/)) is the managed Cloud edition from the same team (formerly Heartex), with a 14-day Starter Cloud trial.

### Ways to Install & Run Label Studio (per Official Repo)
1. **Docker (Recommended for local n8n testing):**
   ```powershell
   docker run -it -p 8080:8080 -e SSRF_PROTECTION_ENABLED=false -v label_studio_data:/label-studio/data heartexlabs/label-studio:latest
   ```
2. **Docker Compose (from official `HumanSignal/label-studio` repo):**
   Clone [`HumanSignal/label-studio`](https://github.com/HumanSignal/label-studio) and run `docker-compose up -d`.
3. **Python (`pip`):**
   ```bash
   pip install label-studio
   label-studio start
   ```
4. **Conda / Homebrew / Poetry (Source):**
   * **Homebrew (macOS):** `brew install humansignal/tap/label-studio && label-studio`
   * **Conda:** `conda create --name label-studio && conda activate label-studio && pip install label-studio && label-studio start`
5. **HumanSignal Cloud:** Sign up at [`https://app.heartex.com/`](https://app.heartex.com/) with zero local setup.

### Sign-In, Project XML & Legacy Token Setup
1. Open `http://localhost:8080` (or `https://app.heartex.com/`) and **Sign Up / Log In** with your email and password.
2. Create a Project and paste this XML under **Project -> Settings -> Labeling Interface -> Code**:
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
3. **Enable & Copy Your Legacy Token:**
   * Go to **Organization -> Settings -> Legacy Tokens (Enable)**, then **Account & Settings -> Legacy Token**, and paste it into `label_studio_api_key` in **`Cluster 1 -> Set Configuration Fields`**.

---

## Nodes That Execute with Empty Output or Are Deactivated by Default (Real Scenarios & Advantages)

Several nodes in this workflow intentionally receive **0 items (empty output)** on certain runs or ship **deactivated** so 1-click testing works out of the box:

| Cluster & Node | Why Empty / Deactivated by Default | Real-World Production Additions | Key Advantages |
| :--- | :--- | :--- | :--- |
| **`Cluster 2 -> MCP Client Interface`** | Deactivated by default so testing works without an external MCP server | Connect via SSE to internal SOP wikis, equipment maintenance history (CMMS/Maximo), or CRM/ERP lookup MCP servers | Gives **`Cluster 2 -> Pre-Annotation AI Agent`** live enterprise context before scoring confidence, cutting false human escalations |
| **`Cluster 4 -> Set Auto-Approved Data`** | Empty (`0 items`) when all batch records score `< 0.80` | Wire downstream to CRM/ERP write-back nodes (Odoo, ERPNext, HubSpot, Zoho, Salesforce) or PostgreSQL/Snowflake | Automates high-confidence tickets/records end-to-end with zero human bottleneck |
| **`Cluster 4 -> Format Urgent Escalation Alert`** | Empty (`0 items`) when no record is classified `High` or `Critical` | Wire downstream to **Slack**, **Microsoft Teams**, **Email**, or **PagerDuty** | Guarantees immediate human alerting on safety, clinical, or SLA-critical incidents |
| **`Cluster 4 -> Post Pre-Annotation to Label Studio`** / **`Cluster 4 -> Set Dry-Run Preview Data`** | Only the active `dry_run_mode` branch receives items (`If Not Dry Run Mode` sends 0 items to the other branch) | Connect **`Cluster 4 -> Set Dry-Run Preview Data`** to an internal audit log or staging queue during shadow testing | Enables safe shadow-mode validation before pushing live tasks to annotators |
| **`Cluster 5 -> Optional: Trigger ML/LLM Fine-Tuning`** | Deactivated by default so Cluster 5 works without external ML/LLM credentials | Connect to **Hugging Face Inference / AutoTrain**, **OpenAI Fine-Tuning**, **Google Vertex AI**, or a local **Ollama / Unsloth LoRA** server | Closes the active-learning loop by turning every human correction into model training or benchmarking |
| **`Cluster 6 -> When Error Occurs`** -> **`Cluster 6 -> Set Error Alert Data`** | Idle (`0 items`) during healthy runs | Wire downstream to Slack/Email/PagerDuty and set this workflow as **Error Workflow** in n8n settings | Centralizes production reliability monitoring across automated runs |

---

## Hugging Face ML & LLM Integration (`Cluster 5 -> Optional: Trigger ML/LLM Fine-Tuning`)

Right-click **`Cluster 5 -> Optional: Trigger ML/LLM Fine-Tuning`** -> **Activate**, set `Authorization: Bearer <HF_TOKEN>` (from [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens)), and configure either endpoint:

### 1. Hugging Face ML Endpoint (Zero-Shot Text Classifier — `facebook/bart-large-mnli`)
* **Method:** `POST`
* **URL:** `https://router.huggingface.co/hf-inference/models/facebook/bart-large-mnli`
* **JSON Body (Expression):**
  ```js
  ={{ JSON.stringify({ inputs: $json.fine_tuning_jsonl_entry.messages[0].content, parameters: { candidate_labels: ["Safety_Incident", "Equipment_Maintenance", "Clinical_Triage", "Customer_Support", "Other"] } }) }}
  ```

### 2. Hugging Face LLM Endpoint (OpenAI-Compatible Chat Completions — `Qwen/Qwen2.5-7B-Instruct`)
* **Method:** `POST`
* **URL:** `https://router.huggingface.co/v1/chat/completions`
* **JSON Body (Expression):**
  ```js
  ={{ JSON.stringify({ model: "Qwen/Qwen2.5-7B-Instruct", messages: [{ role: "user", content: $json.fine_tuning_jsonl_entry.messages[0].content }] }) }}
  ```

### 3. Other Supported Training Targets (`Cluster 5 -> Optional: Trigger ML/LLM Fine-Tuning`)
* **OpenAI Fine-Tuning API:** `POST https://api.openai.com/v1/fine_tuning/jobs`
* **Google Vertex AI (Gemini Supervised Tuning):** `POST https://us-central1-aiplatform.googleapis.com/v1/projects/<PROJECT_ID>/locations/us-central1/tuningJobs`
* **Local Python / Unsloth QLoRA / Ollama:** `POST http://host.docker.internal:8000/train`

### Advantages of Using `Cluster 5 -> Optional: Trigger ML/LLM Fine-Tuning`
* **Continuous Accuracy Improvement:** Every human correction captured by **`Cluster 5 -> Compute AI vs Human Diff (JSONL)`** feeds directly into model training or evaluation.
* **Cost & Latency Distillation:** Accumulate verified JSONL examples to fine-tune smaller, faster open-source models (e.g., Qwen, Llama, or lightweight BERT/BART classifiers) that replace expensive frontier LLM calls at scale.
* **Multi-Model Benchmarking:** Compare **`Cluster 2 -> Gemini Chat Model AI`** predictions against Hugging Face ML/LLM models and human ground truth side by side.
* **Proprietary Domain Dataset:** Builds an auditable, domain-specific golden dataset over time.

---

## Real-World Production Data Sources (Enterprise Systems & Custom Applications)

In production **ML, LLM/RAG, and Agentic AI** deployments, organizations extract data from these systems and route records into **`Cluster 1 -> When Webhook Triggered`** (normalized in **`Cluster 1 -> Prepare & Split Batch Items`**) or expose them as lookup tools via **`Cluster 2 -> MCP Client Interface`**:

| Category | Enterprise Systems & Custom Applications | Typical Data Extracted for ML / LLM / Agents |
| :--- | :--- | :--- |
| **ERP & Finance** | **SAP (S/4HANA, ECC), Oracle NetSuite, Odoo, ERPNext, Microsoft Dynamics 365** | Purchase orders, vendor invoices, inventory stock levels, BOMs, production work orders, ledger entries |
| **CRM & Revenue** | **Salesforce, HubSpot, Zoho CRM, GoHighLevel (GHL)** | Accounts, deals, call transcripts, email logs, lead activity, customer health notes |
| **ITSM & Customer Support** | **ServiceNow, Jira / Jira Service Management, Zendesk, Freshdesk, Intercom** | Incident tickets, problem records, change requests, chat transcripts, resolution notes, KB articles |
| **Maintenance & EAM / CMMS** | **IBM Maximo, SAP PM, Odoo Maintenance, ERPNext Maintenance** | Asset hierarchies, equipment failure logs, inspection reports, preventive maintenance schedules, SOPs |
| **Knowledge & Collaboration** | **Confluence, SharePoint, Notion, Google Drive, Slack, Microsoft Teams** | Engineering manuals, compliance PDFs, internal wikis, incident Slack/Teams threads |
| **Data Warehouses & Lakehouses** | **Snowflake, Databricks (Unity Catalog / MLflow), PostgreSQL (`pgvector`), BigQuery** | Consolidated cross-system tables, feature stores, vector embeddings, historical logs |
| **HR / HCM** | **Workday** (and BambooHR / SAP SuccessFactors) | Employee profiles, org hierarchies, policy documents, onboarding requests |
| **Custom Applications** | **Custom MES / SCADA / IoT telemetry gateways, internal FastAPI/Node/GraphQL portals, mobile inspection apps** | Sensor anomaly events, operator shift notes, custom form submissions, scanned document OCR text |

---

## Execution Previews

### 1. Full Workflow Canvas (`Editor` View)
![Full Workflow Canvas](./assets/01-editor-canvas-overview.jpg)

### 2. Manual Trigger Execution (`Cluster 1 -> When Manually Triggered` to `Cluster 4`)
![Manual Trigger Execution](./assets/02-manual-trigger-execution.jpg)

### 3. Webhook Trigger Execution (`Cluster 1 -> When Webhook Triggered` to `Cluster 4`)
![Webhook Trigger Execution](./assets/03-webhook-trigger-execution.jpg)

### 4. Cluster 5 Live Canvas Execution (`Cluster 5 -> Label Studio Feedback Webhook` Test Mode)
![Cluster 5 Live Canvas Execution](./assets/04-cluster5-live-canvas-execution.jpg)

### 5. Cluster 5 Background Execution (`Executions` Tab)
![Cluster 5 Background Executions Tab](./assets/05-cluster5-background-executions-tab.jpg)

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
