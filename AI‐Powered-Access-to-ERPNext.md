# AI-Powered Access to ERPNext

AI enables users to access and analyse ERPNext data using plain-language conversations. It can be used either inside ERPNext or through external AI platforms such as ChatGPT and Claude.

## Available Options

### 1. AI Assistant Inside ERPNext

Use AI-powered analytics directly within ERPNext without creating custom reports.

**Best suited for:** Department Heads, Process Heads, and regular ERPNext users.

**Key benefits:**

- Get quick departmental and operational insights.
- Improve efficiency and decision-making.
- Track user-wise AI token usage.
- Maintain logs of AI queries.
- Monitor API credits and token limits.
- Access data according to existing ERPNext user permissions.

**Prerequisites:**

- Claude or OpenAI API account.
- Pre-purchased API credits.

### 2. Access ERPNext from AI Platforms

Access authorized ERPNext data directly from ChatGPT or Claude without regularly logging in to ERPNext.

**Best suited for:** CXOs and Management.

**Key benefits:**

- View team activities and business operations from an AI chat window.
- Get management-level analytics quickly.
- Combine ERPNext data with information from other sources.
- Access data according to the connected ERPNext user’s permissions.

**Prerequisites:**

- Claude Pro plan or higher; or
- ChatGPT Plus plan or higher.

## AI Subscription Requirements

| Usage method | Required subscription | Billing link |
|---|---|---|
| AI Assistant inside ERPNext using Claude | Claude API with prepaid credits | [Claude API Billing](https://platform.claude.com/settings/billing) |
| AI Assistant inside ERPNext using OpenAI | OpenAI API with prepaid credits | [OpenAI API Billing](https://platform.openai.com/settings/organization/billing) |
| Access ERPNext from Claude | Claude Pro plan or higher | [Claude Pricing](https://claude.com/pricing) |
| Access ERPNext from ChatGPT | ChatGPT Plus plan or higher | [ChatGPT Pricing](https://chatgpt.com/pricing/) |

> **Important:** API credits and platform subscriptions are separate. ChatGPT Plus does not include OpenAI API credits, and Claude Pro does not include Claude API credits.

## Security and Data Access

- GC AI follows the user’s existing Frappe roles and permissions.
- It cannot access ERPNext data that the connected user is not authorized to view.
- Sensitive or data-changing actions require user confirmation.
- Relevant messages and ERPNext data are sent to the selected AI provider to generate responses.

