# AI-Friend Chat

This project implements a simple chat with an AI-friend capable of maintaining conversations, storing user context, and sending personalized “Ping” reminders after a period of inactivity.

---
## 🔗 Features

1. **AI-Friend Chat**
- Users can chat with an AI-friend about their day, thoughts, or experiences.
- User-specific data is persisted in Supabase tables:
  - UniqueUsers — stores unique Telegram users.
  - ConversationMemory — stores important data (name, age, etc).

2. **“Ping” Feature**
- After 24 hours of silence from the user, the system can trigger a personalized reminder message (“Ping”).
- The Ping is manually triggerable for demonstration purposes.
- The Ping message is personalized based on the saved context in Supabase.
---

## 🔗 Ping Trigger Endpoint

To manually trigger a ping, call:
```
https://n8n.us2h.com/webhook/ping-user?telegram_id=123456

```
- ``` https://n8n.us2h.com/webhook/ping-user ``` - webhook path
- ``` ?telegram_id=123456 ``` - query parameter used to identify the user to ping (user id)

The workflow retrieves user records from Supabase and composes a contextual, friendly reminder from the AI-friend.

## 🔗 Technologies Used

- n8n - workflow automation
- OpenAI (o4-mini)
- Supabase - storage for user and memory data
- Telegram Bot API

## 🔗 Workflow 
![alt text](./images/ai-bot-workflow.png)

![alt text](./images/ai-ping.png)