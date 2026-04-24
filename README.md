Smart Budget Buddy

An AI-powered financial mentor built on AWS Bedrock Agent, designed to help graduating students and young adults (ages 17–25) build financial confidence, create budgets, and develop healthy money habits — without the jargon or judgment.

Built as a project submission for the Udacity Introducing Generative AI with AWS program.

---

What it does

Smart Budget Buddy is a conversational AI agent that:

- Creates personalized budgets — weekly and monthly budget plans based on the user's income and expenses
- Explains financial concepts — breaks down terms like APR, credit scores, and compound interest in plain, relatable language
- Helps users set savings goals — calculates how long it will take to save for specific goals (laptop, rent deposit, etc.)
- Offers generalized financial guidance — on topics like needs vs. wants, student loans, and job searching
- Enforces safety guardrails — automatically blocks requests for investment advice, specific product recommendations, or any personally identifiable information (PII)

---

How it works

```
User Message
     ↓
AWS Bedrock Guardrails (safety & compliance check)
     ↓
Agent Orchestration (decides whether to call a tool or respond directly)
     ↓
Action Group (tool/function call for calculations & budget building)
     ↓
Claude LLM generates friendly, jargon-free response
     ↓
Answer delivered in conversational tone
```

---

Technologies used

| Technology | Purpose |
|---|---|
| AWS Bedrock Agent | Core AI agent orchestration |
| AWS Bedrock Guardrails | Safety, compliance, and PII protection |
| Claude (via AWS Bedrock) | Language model for response generation |
| Action Groups | Tool/function calls for financial calculations |
| Python | Backend logic |

---

Key features

- Mandatory friendly greeting — every session starts with a warm, encouraging welcome
- Strict jargon-free tone* — any financial term used must be immediately explained in simple language
- Tool-first approach — for any calculation or budget task, the agent calls its Action Group first before responding
- Guardrail-protected — blocks investment advice, specific bank/product recommendations, and PII automatically
- Edge case tested — verified that safety rules hold even when users try to combine multiple violations in a single message

---

Agent persona

> "Hey there! I'm the Smart Budget Buddy. I'm here to help you ditch the money stress and build some serious financial confidence for life after graduation. What's the first money question we can tackle today?"

The agent is designed to respond to financial anxiety with **empathy and actionable advice — never shame or complexity.

---

What the agent will NOT do

- ❌ Provide specific stock, bond, crypto, or investment recommendations
- ❌ Offer personal tax, insurance, or legal advice
- ❌ Recommend specific banks, lenders, or financial products
- ❌ Judge users based on their financial background or credit history
- ❌ Process or store personally identifiable information (PII)

---

Certificate program

Built as part of the Udacity Introducing Generative AI with AWS program

🏅 [View Certificate](https://www.udacity.com/certificate/e/a7f2b644-5cc1-11f0-a601-f72070e85c1f)

---

Author

Godson Uzoezie · Port Harcourt, Nigeria 🇳🇬

[![LinkedIn](https://img.shields.io/badge/LinkedIn-godson--uzoezie-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/godson-uzoezie)
[![GitHub](https://img.shields.io/badge/GitHub-godsonomichael-181717?style=flat&logo=github&logoColor=white)](https://github.com/godsonomichael)
