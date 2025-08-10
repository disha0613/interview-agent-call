# Smallest.ai Interview Call Agent Workflow

This repository contains the workflow configuration JSON for a call agent built using [Smallest.ai](https://smallest.ai) to conduct structured interviews.

## Overview

This workflow defines an automated interview process where an AI agent named **Sophia** interacts with candidates by:

- Greeting and introducing the interview process  
- Asking a sequence of interview questions  
- Recording and transcribing candidate answers  
- Asking clarifying follow-ups if answers are unclear  
- Wrapping up the interview with final questions and next steps  
- Sending a summary report to HR via a webhook API call  

The workflow is designed to automate preliminary interviews, streamline candidate screening, and generate actionable insights for recruiters.

## Workflow Structure

- **Greeting & Introduction**: Confirm candidate readiness  
- **Interview Questions**: Ask 3 main questions with answer recording and transcription  
- **Clarification Loop**: Request repeats if answers are unclear  
- **Wrap-up**: Thank candidate and explain next steps  
- **End Call**: Close the interview session  
- **Post-Call API**: Send interview report via HTTP POST to HR webhook  

## How to Use

1. Import the `workflow.json` file into your Smallest.ai dashboard to create the call agent workflow.  
2. Customize interview questions and logic as needed within Smallest.ai's workflow editor.  
3. Build a frontend and backend to interact with this workflow (e.g., trigger calls, send audio, receive transcripts).  
4. Use the provided webhook URL or update it to your own HR system API for post-interview reports.

## JSON Structure

The workflow JSON includes:  
- `nodes`: Interview steps and actions (greeting, questions, end call, API call)  
- `edges`: Transitions between nodes based on user responses and conditions  

## Extending the Workflow

- Add more interview questions or follow-up logic  
- Integrate AI-powered scoring or sentiment analysis  
- Connect to real-time candidate dashboards via API/webhooks  

## License

This project is open for personal and educational use. Please credit appropriately if used commercially.

---

If you want help building the frontend or backend to integrate with this workflow, check out my other repos or contact me.

---

*Created with ❤️ for automated interview solutions*

