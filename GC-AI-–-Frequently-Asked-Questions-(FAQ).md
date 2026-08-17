
## 1. What is GC AI?

GC AI is a chat assistant built into this site. You can ask questions in plain language, and it can read and, when permitted, update your Frappe data to help answer them. You can access it from the **GC AI** page.

## 2. Which AI models can I talk to?

You can use whichever **Claude** and/or **OpenAI** models your administrator has enabled in **GC AI Settings**. Use the model picker in the chat window to switch between available models at any time. Different conversations can use different models.

## 3. How do I get an API key?

You can generate an API key from the respective AI provider's console and add it to **GC AI Settings**:

* **Claude:** [console.anthropic.com](https://console.anthropic.com/settings/keys)
* **OpenAI:** [platform.openai.com](https://platform.openai.com/api-keys)

Both providers require you to purchase credits on their platform before an API key will work. A free account alone is not sufficient.

## 4. Can GC AI see or change data I'm not allowed to access?

No. Every request runs strictly under your own **Frappe user permissions**, including the same roles, permission rules, and record-level restrictions that apply elsewhere in the system.

GC AI never acts with **Administrator-level access** on your behalf.

## 5. Will it make changes to my data without asking?

For destructive or data-changing actions — such as deleting, submitting, cancelling, or otherwise modifying a record — GC AI will ask for your confirmation before taking action.

Read-only questions such as **"show me," "how many,"** or **"summarize"** are answered directly.

## 6. Where are my conversations stored?

Each conversation and message is saved against your user account in this site's database and is visible only to you.

You can start a new conversation at any time from the sidebar in the GC AI chat window.

## 7. Can I delete a conversation?

Yes. Use the **Delete** option next to a conversation in the sidebar of the GC AI chat page.

Deleting a conversation permanently removes that conversation and its messages.

## 8. Is my data sent anywhere outside this site?

Yes. Your messages, along with any data GC AI reads to answer them, are sent to the selected AI provider (**Anthropic or OpenAI**) to generate a response.

No data is shared beyond the selected AI provider call.

## 9. I got an error talking to the AI provider. What do I do?

This usually means one of the following:

* The provider's API key is not configured.
* The API key has run out of credit.
* The selected AI model is temporarily unavailable.

Try switching to another model using the model picker. If the issue persists, contact your administrator and ask them to check **GC AI Settings**.

## 10. Who configures GC AI for this site?

Your **System Manager / Administrator** configures the enabled models, API keys, and access restrictions in **GC AI Settings**.

If you need a new model enabled or access granted, contact your System Manager or administrator.
