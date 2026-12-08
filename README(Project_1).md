\# CSIT.exe – AI Social Media Agent



An AI-powered social media content generation and human approval workflow built with \*\*n8n\*\*, \*\*Groq\*\*, \*\*Cloudflare Workers AI\*\*, \*\*Google Drive\*\*, \*\*Gmail\*\*, and \*\*Google Sheets\*\*.



The agent takes one content idea and generates platform-specific posts for LinkedIn, X (Twitter), and Instagram. It also generates a matching image, sends the content for human approval, and saves approved posts to Google Sheets.



The workflow follows this process:



1\. A user submits a content idea and post goal through an n8n form.

2\. Groq generates three platform-specific social media drafts and an image prompt.

3\. The output is checked to ensure the X post is under 280 characters.

4\. Cloudflare Workers AI generates a matching image.

5\. The image is converted into a file and uploaded to Google Drive.

6\. Gmail sends the generated posts and image link for human approval.

7\. If approved, the content is saved in Google Sheets.

8\. If declined, the content is not added to the approved-posts sheet.



\---



\## 2. Brand Information



\*\*Brand:\*\* CSIT.exe

\*\*Organization:\*\* Department of Computer Science \& Information Technology, NEDUET



\### Target Audience



\- Computer science and IT students

\- Junior developers

\- NEDUET CSIT alumni

\- People interested in technology and software development



\### Brand Voice



The generated content follows these guidelines:



\- Clear and easy to understand

\- Practical and informative

\- Builder-focused

\- Friendly and approachable

\- Free from unnecessary corporate language



\### Banned Words



The agent must avoid these words:



\- Delve

\- Game-changer

\- Revolutionary

\- Synergy

\- Unlock

\- Tapestry

\- Realm



\### Call to Action



Every platform post should end with a relevant call to action.



Examples:



\- Drop your thoughts below.

\- Tag a batchmate.

\- Share what you're building.

\- Register via the link in bio.



\---



\## 3. Technologies Used



| Technology            | Purpose                      |

| --------------------- | ---------------------------- |

| n8n Cloud             | Workflow automation          |

| Groq API              | AI text generation           |

| GPT-OSS 120B          | Generates social media posts |

| Cloudflare Workers AI | Image generation             |

| Google Drive          | Stores generated images      |

| Gmail                 | Sends approval requests      |

| Google Sheets         | Stores approved content      |





\### Multi-Platform Content Generation



The agent generates three different drafts from one idea.



\*\*LinkedIn\*\*



\- Professional but approachable tone

\- Two to three short paragraphs

\- Practical takeaway

\- Relevant call to action



\*\*X (Twitter)\*\*



\- Short and engaging content

\- Strictly under 280 characters, including spaces and punctuation

\- Includes a call to action



\*\*Instagram\*\*



\- Engaging opening hook

\- Concise caption

\- Relevant call to action

\- Three to five relevant hashtags

\- Includes `#CSITexe` and `#NEDUET`



\### AI Image Generation



The agent generates an image prompt related to the submitted idea and uses Cloudflare FLUX.1 Schnell to create a matching visual.



The intended image style is:



\- Modern and clean

\- High contrast

\- Technology and developer focused

\- Square 1:1 composition

\- No text inside the image



\### Human Approval



The generated content is sent to Gmail for human review.



\- Approved content is saved in Google Sheets.

\- Declined content follows the rejection path and is not saved as approved.



\### X Character Validation



The workflow checks the X post length before proceeding.



If the X post reaches 280 characters or more, the workflow stops with an error instead of continuing to image generation and approval.



\---



\## 5. Workflow Architecture



```text

User Submits Idea

&#x20;       |

&#x20;       v

n8n Form Trigger

&#x20;       |

&#x20;       v

Groq GPT-OSS 120B

&#x20;       |

&#x20;       v

Structured Output Parser

&#x20;       |

&#x20;       v

X Character Validation

&#x20;       |

&#x20;       +---- Invalid ----> Stop and Error

&#x20;       |

&#x20;       v

Cloudflare FLUX.1 Schnell

&#x20;       |

&#x20;       v

Convert Image to File

&#x20;       |

&#x20;       v

Upload Image to Google Drive

&#x20;       |

&#x20;       v

Send Gmail Approval Request

&#x20;       |

&#x20;       v

Human Approval

&#x20;       |

&#x20;       +---- Declined ----> No Operation

&#x20;       |

&#x20;       v

Approved

&#x20;       |

&#x20;       v

Save Approved Content

&#x20;       |

&#x20;       v

Google Sheets

```



\---



\## 6. Input Fields



The n8n form accepts two required inputs.



| Field     | Description               |

| --------- | ------------------------- |

| Idea      | The topic or content idea |

| Goal Post | The purpose of the post   |



Available post goals:



\- Event Announcement

\- Tech Tip

\- Student Spotlight

\- Project Showcase

\- Alumni Insight



\---



\## 7. Setup Instructions



\### Prerequisites



Before running the workflow, you need:



\- An n8n Cloud account

\- A Groq API account and API key

\- A Cloudflare account with Workers AI access

\- A Google account with Drive and Sheets access

\- A Gmail account connected through OAuth2



\### Step 1: Clone the Repository



```bash

git clone YOUR\_GITHUB\_REPOSITORY\_URL

```



\### Step 2: Import the Workflow



1\. Open your n8n Cloud workspace.

2\. Create a new workflow.

3\. Open the workflow menu.

4\. Select Import from File.

5\. Select the workflow JSON file from this repository.



\### Step 3: Configure Credentials



Connect the required credentials in n8n:



1\. Groq API

2\. Cloudflare API

3\. Google Drive OAuth2

4\. Gmail OAuth2

5\. Google Sheets OAuth2



Do not commit API keys, OAuth tokens, passwords, or private credentials to GitHub.



\### Step 4: Configure Cloudflare



Configure the Cloudflare Workers AI endpoint using your own Cloudflare Account ID and credentials.



The workflow uses:

The configured request uses four generation steps.



\### Step 5: Configure Google Drive



Select the Google Drive destination folder and configure the upload operation.



\### Step 6: Configure Gmail



Connect your Gmail account and configure the approval email recipient.



\### Step 7: Configure Google Sheets



Create a spreadsheet for approved content.



Recommended columns:



\- Timestamp

\- Idea

\- Goal Post

\- LinkedIn

\- X

\- Instagram

\- Image URL

\- Approval Status



Configure the append-row node to map the generated content to these columns.



\### Step 8: Test the Workflow



1\. Save the workflow.

2\. Submit a test idea through the n8n form.

3\. Check the generated social media posts.

4\. Verify the image in Google Drive.

5\. Review the Gmail approval request.

6\. Approve or decline the content.

7\. Verify the corresponding Google Sheets behavior.



Keep the workflow inactive until the tests are complete. Activate it only when it is ready for normal use.



\---



\## 8. Evaluation



The agent is evaluated against four brand checklist criteria.



| Criterion       | Pass condition                               |

| --------------- | -------------------------------------------- |

| Brand Tone      | Content follows the CSIT.exe brand voice     |

| Platform Length | X post is under 280 characters               |

| Banned Words    | No banned words are present                  |

| CTA             | Every platform post ends with a relevant CTA |



\### Evaluation Results



Run the workflow with 10 different content ideas and evaluate each generated set of drafts.



https://docs.google.com/spreadsheets/d/1ZMdlhFn64T8hFHYr9dH0PDCbLLveka0W-h8RiBNLOJU/edit?usp=sharing



\*\*Final evaluation results\*\*



\- Total ideas tested: 10

\- Ideas passed: 10

\- Ideas failed: 10

\- Pass rate: 100





\## 9. AI Usage and Estimated Cost



The workflow uses two AI services:



1\. Groq GPT-OSS 120B for text generation.

2\. Cloudflare FLUX.1 Schnell for image generation.



\### Groq Pricing



The model used is:



```text

openai/gpt-oss-120b

```



Pricing used for this estimate:



| Token Type    | Price per 1 Million Tokens |

| ------------- | -------------------------: |

| Input tokens  |                      $0.15 |

| Output tokens |                      $0.60 |



\### Cloudflare Image Pricing



The workflow uses FLUX.1 Schnell with four generation steps.



For the estimate, assume one 512 × 512 output image:



```text

Image cost = 4 steps × $0.0001056

&#x20;          = $0.0004224 per image

```



\### Estimated Usage Assumptions



Actual token consumption depends on the submitted idea, prompt size, generated response, and model reasoning.



For budgeting, this project uses the following illustrative assumption per run:



\- Input tokens: 700

\- Output tokens: 500

\- Generated images: 1

\- Image generation steps: 4



\### Estimated Cost Per Run



| Component        | Calculation             | Estimated Cost |

| ---------------- | ----------------------- | -------------: |

| Groq input       | 700 × $0.15 / 1,000,000 |      $0.000105 |

| Groq output      | 500 × $0.60 / 1,000,000 |      $0.000300 |

| Cloudflare image | 4 × $0.0001056          |     $0.0004224 |

| \*\*Total\*\*        |                         | \*\*$0.0008274\*\* |



\### Estimated Cost for 10 Runs



```text

$0.0008274 × 10 = $0.008274

```



\*\*Estimated AI API cost for 10 complete runs: approximately $0.0083 USD.\*\*



This is an estimate, not a measured invoice. Replace the assumed token counts with actual Groq usage data and Cloudflare usage records for an exact cost report.



The estimate excludes n8n subscription costs, Google services, taxes, currency conversion, and any usage beyond included free allocations.



\---



\## 10. Project Decisions and Limitations



\### Why n8n?



n8n provides a visual workflow builder that makes it easier to connect AI models, APIs, email, and storage services without building the entire integration layer from scratch.



\### Why Groq?



Groq provides fast inference for the selected GPT-OSS 120B model, which generates structured platform-specific drafts.



\### Why Human Approval?



AI-generated content may contain inaccurate information or fail to follow brand guidelines. Human approval provides a final quality-control step before content is treated as approved.



\### Current Limitations



\- Generated content still requires human review.

\- The evaluation depends on manual checklist scoring.

\- The workflow does not automatically publish or schedule posts.

\- Actual AI usage costs vary with token consumption and image generation usage.

\- The X character check is an automated length check; it does not replace full content review.



\##



\---



\## 12. Demo Video



The project demo should be approximately two minutes long.



Suggested demonstration:



1\. Introduce the CSIT.exe AI Social Media Agent.

2\. Submit an idea using the n8n form.

3\. Show the three generated social media drafts.

4\. Show the generated image in Google Drive.

5\. Show the Gmail approval request.

6\. Approve the content.

7\. Show the approved content saved in Google Sheets.



\*\*Demo Video:\*\* \[Add your YouTube Unlisted or Google Drive link here]





