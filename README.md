📌 Summary

This project is a complete AI Assistant Agent built using n8n, capable of chatting with users on Telegram, accessing real-time web data, managing Google Calendar events, storing tasks in Google Sheets, sending emails via Gmail, reading health data from APIs, and using vector memory for long-term knowledge.
The workflow combines Google Gemini AI, conversation memory, external APIs, and automation tools to create a powerful, smart, and personalized assistant for everyday tasks.


🤖 Smart AI Assistant Agent — n8n Workflow
This project is an advanced AI Assistant Agent built using n8n, integrating multiple services such as Google Sheets, Google Calendar, Gmail, vector embeddings, health data, and Telegram as the chat interface.
The workflow allows the agent to interact with users in real-time, process their messages, access external data, store memory, and perform automated tasks.

🚀 Features of the AI Assistant

✅ 1. Telegram AI Chatbot
The user interacts with the bot through Telegram.
Messages are received using Telegram Trigger.
The agent replies using Send a Text Message node.


✅ 2. Smart AI Assistant Brain
Powered by Google Gemini Chat Model, using:
Chat memory
User context
Knowledge vector store
Multiple external tools

This allows the agent to:
✔ Understand user intent
✔ Recall past conversations
✔ Store user-specific details
✔ Give personalized responses


🧠 3. Conversation Memory
Stores ongoing user details:
Preferences
Tasks
Context
Past questions
This helps the AI respond like a real assistant.


📅 4. Google Calendar Automation
The agent can:
Create calendar events
Retrieve existing events
Sync reminders
Understand natural language like:
“Add a meeting tomorrow at 5 PM”
Nodes used:
Google Calendar Tool — create event
Google Calendar Tool — get event


📊 5. Google Sheets Integration
The workflow supports:
Storing AI logs
Storing user data
Creating a “To-Do List”
Adding new rows automatically

Nodes:
Get row(s) in sheet
Append row in sheet
The AI can say:
“Your task has been added to Google Sheets.”


🌐 6. SerpAPI – Web Search Tool
Allows the AI to fetch real-time information from the Internet:
News
Weather
Definitions
Global search results

Node:
Google search in SerpAPI


❤️ 7. Health API Integration
Pulls activity/fitness data from a health API:
Steps
Calories
Sleep
Heart rate
Node:
Health Data API Tool (GET request)
Works for any REST API that supports authorization.


📧 8. Gmail Automation
The agent can:
Fetch emails
Send emails
Generate message drafts
Nodes:
Send a message in Gmail
Read message (optional)


📚 9. Vector Knowledge Base
You can upload documents or text, which get stored as embeddings for long-term memory:
Policies
Notes
User manuals
Instructions

Nodes:
Document Loader
Text Splitter
Google Gemini Embeddings
Knowledge Base Vector Store
This allows the AI to answer from your documents like:
“According to your uploaded policy file…”


🗂 10. User Context Storage
Long-term memory for user:
Preferences
Profile
Past tasks
Routine data

Node:
Store User Context
Used by the AI to give personalized responses every time.


⏰ 11. Schedule Trigger Tasks
The workflow can run on a schedule:
Daily reminders
Automatic messages
Routine checks

Node:
Schedule Trigger
🔧 Workflow Overview
🔹 Telegram Trigger
Receives message → sends to Switch

🔹 Switch
Checks message type → routes to “AI Assistant Agent”

🔹 Smart AI Assistant Agent
The heart of the system → connects to:
Chat Model
Memory
Calendar
Sheets
Gmail
Search
Health API
Vectoc Store

🔹 Output
AI response → sent back to user on Telegram.

📂 Folder Structure (Suggested)

├── workflow.json     # Export of your n8n workflow
├── docs/             # Optional documentation
│   └── architecture.png
└── assets/
    └── screenshots/

🎯 Conclusion

This workflow turns n8n into a powerful multi-tool AI assistant capable of:
Intelligent conversation
Real-world automation
Smart data storage
External tool actions
Personalized responses
It is ideal for daily productivity, health monitoring, automation, and an all-purpose AI assistant.
