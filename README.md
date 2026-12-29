# Apollo Hospitals Website Demo with AI Chatbot

An Apollo Hospitals-inspired demo website integrated with an AI chatbot using **n8n and Google Gemini**. The chatbot helps visitors explore general hospital information, understand available services, navigate website sections, and get appointment booking guidance.

## Project Overview

This project demonstrates how an AI chatbot can be integrated into a hospital website to improve user navigation and provide quick assistance with general website enquiries.

The chatbot is connected to an n8n workflow and uses Google Gemini to generate responses based on the website information and configured instructions.

**Note:** This is an independent educational demonstration inspired by Apollo Hospitals' website. It is not the official Apollo Hospitals website and is not affiliated with or endorsed by Apollo Hospitals.

## Features

- Apollo Hospitals-inspired website design
- AI chatbot integration with n8n
- Google Gemini-powered chatbot responses
- General hospital information assistance
- Guidance on medical specialties and healthcare services listed on the demo website
- Website navigation assistance
- Appointment booking guidance
- Website-specific chatbot instructions
- Chat interface for interactive user queries

## Technologies Used

- HTML
- CSS
- JavaScript
- n8n Workflow Automation
- Google Gemini AI

## Project Architecture

The chatbot workflow consists of the following nodes:

1. **When Chat Message Received** – Receives user messages through the n8n chat trigger.
2. **Basic LLM Chain** – Processes the user query and applies the chatbot's configured instructions.
3. **Google Gemini Chat Model** – Generates a response to the user's query.

### Workflow

Website Chat Interface → n8n Chat Trigger → Basic LLM Chain → Google Gemini → Chatbot Response

## Project Files

| File | Description |
|---|---|
| `apollo-hospitals-demo.html` | Hospital website demo |
| `n8n-workflow.json` | Exported n8n chatbot workflow |
| `workflow-screenshot.png` | Screenshot of the n8n workflow |
| `chatbot-demo.mp4` | Project demonstration video |

## Workflow Screenshot

The n8n workflow connects the chat trigger with a Basic LLM Chain and Google Gemini Chat Model to process visitor queries and generate chatbot responses.

## How to Run

### Website

1. Download or clone this repository.
2. Open `apollo-hospitals-demo.html` in your browser.
3. Explore the website and chatbot interface.

### n8n Chatbot

1. Open your n8n workspace.
2. Import the `n8n-workflow.json` file.
3. Configure the required Google Gemini credentials.
4. Review the chatbot prompt and workflow settings.
5. Test the workflow using the n8n chat interface.
6. Connect the chatbot to the website using your configured n8n endpoint.

**Important:** Do not publish API keys, credentials, or private webhook URLs in your GitHub repository.

## Chatbot Guidelines

The chatbot is configured to:

- Answer questions using the available Apollo Hospitals demo website information.
- Assist with general website navigation and service enquiries.
- Provide appointment booking guidance.
- Avoid inventing hospital details or unsupported information.
- Redirect unrelated questions to website-related assistance.
- Avoid medical diagnosis, prescriptions, and personalized medical advice.

## Limitations

- This is a demonstration website, not an official Apollo Hospitals platform.
- Appointment requests are for demonstration purposes only.
- No real hospital appointment is submitted or confirmed.
- Doctor availability, hospital services, and appointment details must be verified directly with the hospital.
- The chatbot is an informational assistant and not a substitute for professional medical advice.

## Author

**Amulya Dudam**

GitHub: [AmulyaDudam](https://github.com/AmulyaDudam)

---

*This project was developed for learning and demonstration purposes to explore website development, AI chatbot integration, and workflow automation using n8n and Google Gemini.*
