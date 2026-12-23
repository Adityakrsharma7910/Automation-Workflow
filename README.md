# Automation Workflow

A combined collection of AI-powered **n8n** workflow automation projects built with **Groq LLMs**, **LangChain**, and **REST API integrations**.

## Projects Included

### 1. [Customer Support AI Agent (`n8n-customer-support-ai-agent/`)](n8n-customer-support-ai-agent/README.md)
An AI-powered customer support agent workflow built with n8n, Groq LLM (`GPT-OSS-120B`), and HTTP Request Tools to handle customer queries about orders, products, and accounts.

- **Workflow file:** [`n8n-customer-support-ai-agent/customer-support-ai-agent-n8n.json`](n8n-customer-support-ai-agent/customer-support-ai-agent-n8n.json)
- **Preview:**
  ![Customer Support AI Agent Workflow](n8n-customer-support-ai-agent/feedback-agent-github-preview.png)
- **Source repository:** https://github.com/Adityakrsharma7910/n8n-customer-support-ai-agent

---

### 2. [Customer Feedback Analysis & AI Reply Automation (`n8n-Workflow-Automation/`)](n8n-Workflow-Automation/README_n8n_feedback_automation.md)
An AI-powered customer feedback automation workflow built with n8n, Groq LLMs (`GPT-OSS-20B` & `GPT-OSS-120B`), and LangChain to analyze sentiment, topic, urgency, extract key issues, and automatically generate replies.

- **Workflow file:** [`n8n-Workflow-Automation/Customer_Feedback_AI_Automation.json.json`](n8n-Workflow-Automation/Customer_Feedback_AI_Automation.json.json)
- **Preview:**
  ![Customer Feedback AI Automation Workflow](n8n-Workflow-Automation/workflow-preview.png.png)
- **Source repository:** https://github.com/Adityakrsharma7910/n8n-Workflow-Automation

---

## Repository Structure

```text
Automation-Workflow/
├── README.md
├── n8n-customer-support-ai-agent/
│   ├── README.md
│   ├── customer-support-ai-agent-n8n.json
│   └── feedback-agent-github-preview.png
└── n8n-Workflow-Automation/
    ├── README_n8n_feedback_automation.md
    ├── Customer_Feedback_AI_Automation.json.json
    └── workflow-preview.png.png
```

## Quick Start

1. Download the workflow `.json` file you want to use from either project folder.
2. Open your **n8n** instance and choose **Import from File**.
3. Configure your own **Groq API** credentials and any required **HTTP Header Auth** credentials inside n8n.
4. Review API endpoint URLs and replace placeholder values (such as `YOUR_ASSESSMENT_ID`) with valid values before running.

## Security & Privacy

- Never commit API keys, passwords, or authentication tokens.
- Configure all credentials securely inside n8n.
- Use dummy customer/order data when testing.

## Author

**Aditya Kumar Sharma**
- GitHub: [@Adityakrsharma7910](https://github.com/Adityakrsharma7910)
