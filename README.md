# 🎙️ Google Drive Audio Transcription to Notion (n8n Workflow)

This **n8n** workflow listens for new audio files uploaded to a specific **Google Drive** folder, transcribes them using **OpenAI Whisper or GPT**, and automatically creates a **Notion page** with the transcription or summary.

---

**🔁 WHAT IT DOES (WORKFLOW STEPS)**

1. **Google Drive Trigger**  
   Detects when a new file is added to your Google Drive.

2. **Download File**  
   Downloads the audio file for processing.

3. **Transcribe Recording (OpenAI)**  
   Sends the audio to OpenAI Whisper or GPT for transcription.

4. **Message a Model (Optional)**  
   Enhances, summarizes, or analyzes the text using an AI model.

5. **Create a Page (Notion)**  
   Stores the final transcription or summary in a Notion page.

---

**🖼️ WORKFLOW PREVIEW**

![Workflow Screenshot](screenshot.png)


---

**🔧 SETUP INSTRUCTIONS**

1. **Import the JSON**  
   In n8n, click on `Import` and upload the `transcription-workflow.json` file.

2. **Connect Your Accounts**
   - Google Drive
   - OpenAI
   - Notion

3. **Configure Folder & Fields**
   - Set your Google Drive folder ID to monitor
   - Choose Whisper or GPT as needed
   - Link the output to your Notion workspace or database

---

**💡 USE CASES**

- Automatically transcribe meeting recordings into Notion  
- Voice memos → searchable Notion notes  
- Podcasts and interviews → documented and archived  
- Internal audio logs → summarized and stored

---

**📦 REQUIREMENTS**

- Active n8n instance (cloud or local)  
- Google Drive with audio uploads  
- OpenAI API key  
- Notion account and access to create pages

---


**📩 CONTACT / CONTRIBUTE**

Feel free to fork this repo, create issues, or suggest improvements.  
This workflow is a great starting point for automating voice-to-text pipelines using n8n and OpenAI.


