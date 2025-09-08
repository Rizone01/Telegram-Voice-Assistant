# Telegram Voice Assistant (n8n Workflow)

This project is an n8n workflow for a Telegram-based voice assistant. It integrates Telegram, OpenAI, Gmail, and Google Calendar to provide a smart assistant experience via chat and voice messages.

## Features
- **Telegram Integration**: Listens for text and voice messages from users.
- **Voice Transcription**: Uses OpenAI to transcribe voice messages.
- **AI Assistant**: Processes user requests and generates responses using OpenAI's language model.
- **Google Calendar**: Creates and manages calendar events based on user input.
- **Gmail Integration**: Sends emails as requested by the user.

## Workflow Overview
1. **Telegram Trigger**: Starts the workflow when a message is received.
2. **Switch Node**: Determines if the message is text or voice.
3. **Voice Handling**: Downloads and transcribes voice messages.
4. **AI Agent**: Processes the message and generates a response.
5. **Google Calendar & Gmail**: Handles event creation and email sending.
6. **Telegram Response**: Sends the AI-generated response back to the user.

## Setup Instructions
1. Import the workflow JSON file into your n8n instance.
2. Configure credentials for Telegram, OpenAI, Gmail, and Google Calendar.
3. Activate the workflow.

## Requirements
- n8n (self-hosted or cloud)
- Telegram Bot API credentials
- OpenAI API key
- Gmail and Google Calendar OAuth credentials

## File Structure
- `Telegram Voice Assitant.json`: Main workflow file.

## License
This project is for educational and personal use.
