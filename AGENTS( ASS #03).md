# Assignment 3: One Idea, Three Posts

## What This Workflow Does

This n8n workflow takes a single content idea, tone, role/niche, and target audience from any user via a built-in web form (`On form submission`) and generates three platform-specific social media drafts:

* **LinkedIn:** Professional tone, 2 to 3 short paragraphs with a clear takeaway.

* **X:** Punchy and concise, strictly under 280 characters.

* **Instagram:** Engaging caption with a hook and 3 to 5 relevant hashtags.

The workflow enforces structured JSON output (`linkedin`, `x`, `instagram`) using a **Structured Output Parser** (with Auto-Fix Format enabled) and includes a deterministic **IF** node length check that fails loudly via a **Stop and Error** node if the X draft is 280 characters or more. Valid drafts are displayed directly back to the user on the **Form Ending** screen.

## Model Used

* **Provider:** Groq

* **Model:** `openai/gpt-oss-120b`

## How to Run It

1. Open n8n and create a new workflow.

2. Click the **⋯** menu → **Import from File** → select the exported `.json` workflow file.

3. Open the **Groq Chat Model** node and attach your own Groq API credential under **Credential to connect with** (you can create a free API key at `https://console.groq.com/keys`).

4. Click **Test workflow**.

5. Fill out the popup form with an **Idea**, **Tone**, and optional **Role or Niche** and **Target Audience**, then submit.

6. View the three generated drafts on the confirmation screen, or inspect the structured JSON output in the **Basic LLM Chain** and **IF** nodes.

## Prompt Used

````
Role: You are an expert social media strategist writing on behalf of a {{ $json['Role or Niche'] || 'content creator' }}.

Task: Turn the following idea into three ready-to-post drafts tailored for {{ $json['Target Audience'] || 'a general audience' }} using the requested tone.
Idea: {{ $json.Idea }}
Tone: {{ $json.Tone }}

Format & Platform Limits:
- linkedin: Professional tone, 2 to 3 short paragraphs, clear takeaway.
- x: Punchy and concise, strictly under 280 characters total (including spaces and punctuation).
- instagram: Engaging caption with a hook and 3 to 5 relevant hashtags at the end.

CRITICAL OUTPUT RULES:
- Return ONLY a raw, valid JSON object with exact keys: "linkedin", "x", "instagram".
- Do NOT wrap the JSON in ```json or markdown code blocks.
- Do NOT include any introductory or closing text.
- Use \n for line breaks inside the linkedin and instagram strings (no raw unescaped newlines).

Return ONLY valid JSON with the keys: linkedin, x, instagram.
````