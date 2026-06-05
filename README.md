# 🎙️ WhatsApp Voice Assistant

![WhatsApp Voice Assistant](AI%20WhatsApp%20Assisstance.PNG)

## 📌 Overview
The **WhatsApp Voice Assistant** is an advanced n8n automation that allows users to interact with an AI directly via WhatsApp voice notes. It transcribes audio messages, performs live web research, generates intelligent responses, and replies with a synthesized voice note.

## ✨ Features
- **Audio Processing:** Downloads and processes voice messages received on WhatsApp.
- **Speech-to-Text:** Uses ElevenLabs to accurately transcribe the user's voice message.
- **Intelligent Research & Chat:** Leverages Google Gemini and Perplexity AI tools to understand the query, conduct real-time research, and formulate a concise, human-like response.
- **Text-to-Speech:** Converts the AI's response back into high-quality audio using ElevenLabs.
- **Voice Replies:** Sends the final generated voice note back to the user on WhatsApp.

## 🛠️ Prerequisites
Ensure the following credentials are set up in your n8n workspace:
- **WhatsApp API / OAuth**
- **ElevenLabs Account**
- **Google Gemini (PaLM) API Account**
- **Perplexity Account**

## 🚀 Setup & Usage
1. Import `WhatsApp Voice Assistant.json` into n8n.
2. Authenticate all required services (WhatsApp, ElevenLabs, Gemini, Perplexity).
3. Activate the workflow and send a voice note to your configured WhatsApp number to test the assistant!
