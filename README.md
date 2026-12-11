# n8n AI Pre-Annotator & Active Learning Gatekeeper (Gemini + MCP + Label Studio)

![n8n AI Pre-Annotator & Active Learning Gatekeeper](./assets/youtube-thumbnail.jpg)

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

## Triggers & How to Invoke Them

### 1. Manual Trigger (`When Manually Triggered`)
* Click **Execute** in the n8n Editor to run the 2 built-in mock incidents (`INC-2026-0042` & `INC-2026-0043`).

### 2. Webhook Trigger (`When Webhook Triggered`)
* **Test URL** *(while listening in Editor)*: `http://localhost:5678/webhook-test/ai-preannotate-eval`
* **Production URL** *(when workflow is Published/Active)*: `http://localhost:5678/webhook/ai-preannotate-eval`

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

### 3. Error Trigger (`When Error Occurs`)
* Open **Workflow Settings (`...` -> Settings)** and set **Error Workflow** to this workflow to automatically catch and format runtime failures on Published/Active runs.

---

## Going Live with Label Studio (Closed-Loop Active Learning)

1. **Start Label Studio** (via Docker, included [`docker-compose.yml`](./docker-compose.yml), `pip install label-studio`, or Label Studio Cloud):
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
3. **Enable & Copy Your Legacy Token:**
   * In Label Studio: **Organization -> Settings -> Legacy Tokens (Enable)** -> **Account & Settings -> Legacy Token**.
4. **Update `Set Configuration Fields` in n8n:**
   * `dry_run_mode`: `false`
   * `label_studio_url`: `http://host.docker.internal:8080` *(when n8n runs in Docker)*
   * `label_studio_project_id`: `1`
   * `label_studio_api_key`: `<YOUR_LEGACY_TOKEN>`
5. **Connect Label Studio's Return Webhook (Cluster 5):**
   * In Label Studio (**Project -> Settings -> Webhooks -> Add Webhook**), set Payload URL to `http://host.docker.internal:5678/webhook/label-studio-feedback` and enable **`Annotation Created`**.
   * When a human clicks **Submit** in Label Studio, Cluster 5 computes AI-vs-Human agreement and outputs a fine-tuning-ready **JSONL** entry (which can optionally trigger **OpenAI Fine-Tuning**, **Hugging Face AutoTrain**, **Vertex AI**, or a **local Python/Ollama LoRA** endpoint).

---

## Execution Previews

### Manual Batch Execution
![Manual Trigger Execution](./assets/manual-trigger-execution.jpg)

### Webhook Trigger Execution
![Webhook Trigger Execution](./assets/webhook-trigger-execution.jpg)
