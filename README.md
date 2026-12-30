# AI Cover Letter Maker

An n8n workflow that writes a short cover letter from a simple form, using Google Gemini.

## Flow
Form -> Write Letter (Gemini) -> Show Result

![Workflow](screenshots/workflow.png)

## Features
- Takes name, job title, skills and experience
- Writes a cover letter in simple English
- Writes it for a fresher if experience is left empty

## Setup
1. In n8n, create a workflow and import `workflow.json`.
2. Open **Gemini Model** and add your own Google Gemini API key as a credential.
3. Model used: `models/gemini-3.5-flash-lite`.
4. Click **Execute workflow**, fill in the form and submit.

## Sample Output
![Result](screenshots/result.png)

## Tools
n8n Cloud, Google Gemini
