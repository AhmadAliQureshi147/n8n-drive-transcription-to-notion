\# 🎙️ Google Drive Audio Transcription to Notion (n8n Workflow)



This \*\*n8n\*\* workflow listens for new audio files uploaded to a specific \*\*Google Drive\*\* folder, transcribes them using \*\*OpenAI Whisper (or GPT)\*\*, and automatically creates a \*\*Notion page\*\* with the transcribed text.



---



\## 🔁 \*\*What It Does (Workflow Steps)\*\*



1\. \*\*Google Drive Trigger\*\* – Detects when a new file is added.

2\. \*\*Download File\*\* – Downloads the new audio file.

3\. \*\*Transcribe Recording (OpenAI)\*\* – Sends the audio to OpenAI Whisper or GPT for transcription.

4\. \*\*Message a Model (Optional)\*\* – Enhances, summarizes, or analyzes the text.

5\. \*\*Create a Page (Notion)\*\* – Stores the final transcription or summary in a Notion page.



---



\## 🖼️ \*\*Workflow Preview\*\*



!\[Workflow Screenshot](screenshot.png)



---



\## 🔧 \*\*Setup Instructions\*\*



1\. \*\*Import the JSON\*\*  

&nbsp;  In n8n, click on `Import` and upload `transcription-workflow.json`.



2\. \*\*Connect Your Accounts\*\*

&nbsp;  - Google Drive

&nbsp;  - OpenAI

&nbsp;  - Notion



3\. \*\*Configure Folder \& Models\*\*

&nbsp;  - Set your Google Drive folder ID to monitor

&nbsp;  - Choose Whisper for transcription or GPT for summarization

&nbsp;  - Set your Notion database or page structure



---



\## 💡 \*\*Use Cases\*\*



\- Meeting recordings → auto transcribed into Notion

\- Voice memos → converted into structured text

\- Podcast or interview audio → archived \& searchable

\- Team updates → shared automatically



---



\## 📦 \*\*Requirements\*\*



\- Active n8n instance (local or cloud)

\- Google Drive with audio uploads

\- OpenAI API key (for transcription or enhancement)

\- Notion integration and workspace access



---



\## 📩 \*\*Contact / Contribute\*\*



Feel free to fork this repo, create issues, or suggest improvements. This project is a great starting point for audio automation using n8n and AI.



---





