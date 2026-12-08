# One Idea, Three Posts

An n8n automation workflow that transforms a single content idea and tone into three platform-ready social media drafts—**LinkedIn**, **X**, and **Instagram**—returned as structured JSON and displayed directly to the user.

Features

* **Dynamic User Input:** Uses an n8n Built-in Web Form (`On form submission`) so any user can enter their own `Idea`, `Tone`, `Role or Niche`, and `Target Audience` without editing the workflow.

* **Platform-Native Generation:** Produces tailored drafts matching each platform's style and format:

  * **LinkedIn:** Professional tone, 2–3 short paragraphs with a clear takeaway.

  * **X:** Punchy and concise, strictly under 280 characters.

  * **Instagram:** Engaging caption with a hook and 3–5 relevant hashtags.

* **Structured JSON Output:** Enforces a strict `{ linkedin, x, instagram }` schema via n8n's **Structured Output Parser** (with Auto-Fix Format enabled).

* **Programmatic Length Guard:** An **IF** node verifies that the X draft is under 280 characters and fails loudly via a **Stop and Error** node if the limit is exceeded.

* **Instant Results:** Validated drafts are shown immediately on the **Form Ending** confirmation page.

## Workflow Architecture

```
On form submission (n8n Form Trigger)
  └── Basic LLM Chain
        ├── Model: Groq Chat Model (openai/gpt-oss-120b)
        └── Parser: Structured Output Parser (JSON: linkedin, x, instagram)
              └── IF (X length < 280 characters)
                    ├── True  ──▶ n8n Form (Form Ending — displays drafts)
                    └── False ──▶ Stop and Error (fails loudly)

```

## Prerequisites

* An **n8n** instance (Cloud or self-hosted).

* A **Groq API Key** (free tier available at [console.groq.com/keys](https://console.groq.com/keys)).

## Setup & Usage

1. **Import the Workflow:**

   * Open n8n and create a new workflow.

   * Click the **⋯** menu (top right) → **Import from File** → select the exported `.json` workflow file.

2. **Configure Credentials:**

   * Open the **Groq Chat Model** node.

   * Under **Credential to connect with**, select or create a new **Groq API** credential and paste your API key.

   * Confirm the model is set to `openai/gpt-oss-120b`.

3. **Run the Workflow:**

   * Click **Test workflow** in n8n.

   * Fill out the popup form with your **Idea**, **Tone**, and optional **Role or Niche** and **Target Audience**, then submit.

   * View your three tailored drafts on the confirmation screen (or inspect the raw structured JSON in the **Basic LLM Chain** output).

## Project Files

* `*.json` — Exported n8n workflow file.

* `AGENTS.md` — Detailed agent documentation, model configuration, runbook, and full prompt.

* `README.md` — Project overview and setup guide.

* `screenshots/` — Evidence of a complete end-to-end run from form input to structured output.