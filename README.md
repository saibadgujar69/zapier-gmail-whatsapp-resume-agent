# Resume-Referenced Gmail & WhatsApp Alert Agent (Zapier)

No-code **Zapier Agent** workflow triggered on new **Gmail** messages, configured with a resume data source and connected to **WhatsApp Notifications** to send alerts and manual-review prompts when messages require attention.

## How the Agent Works
* **Trigger (`Gmail: New Email`):** Monitors incoming Gmail messages and passes email context into the Zapier Agent[cite: 96, 97].
* **Agent Instructions & Resume Context:** Evaluates incoming email intent/content against instructions and a connected resume reference (`resume new (2).pdf`), with preview/approval steps during testing and loop-prevention awareness[cite: 97].
* **Action (`WhatsApp Notifications: Send Message`):** Sends formatted WhatsApp alerts (`Work Alert - New Message`) flagging emails needing manual review along with quick action links, while also surfacing `Zap Error` alerts when manual attention is needed[cite: 93, 97].

## Screenshots

### Zapier Agent Setup & Configuration
![New Agent Creation](AgenticAI2.jpg)
![Agent Template Selection](AgenticAI3.jpg)
![Zapier Agent Trigger, Resume Source & Preview](AgenticAI4.jpg)[cite: 95, 96, 97]

### WhatsApp Alert Output
![Zapier WhatsApp Alerts](Whatsapp%20Msg.jpeg)[cite: 93]

## Notes & Scope
* This showcase documents the **Zapier** Gmail-to-WhatsApp agent setup and alert outputs without custom backend code.
* If you share screenshots publicly in the future, consider masking sender/recipient details or personal info in chat previews.
