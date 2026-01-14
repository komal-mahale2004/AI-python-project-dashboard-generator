# AI-python-project-dashboard-generator

# 📊 Google Sheets → LLM → Email Automation Workflow

This project is an automation workflow that listens to updates in **Google Sheets**, processes the data using **JavaScript and an LLM (OpenAI Chat Model)**, optionally calls an **external HTTP API**, merges all results, and finally **sends an email using Gmail**.

The workflow is built using a **visual, node-based automation platform**.

<img width="1912" height="943" alt="Screenshot 2026-01-05 095033" src="https://github.com/user-attachments/assets/058e72f4-57b1-42de-8c53-432b2fdefa7e" />

---

## 🚀 Project Overview

Whenever a Google Sheet is updated:

1. Google Sheets trigger activates the workflow  
2. Data is cleaned and transformed using JavaScript  
3. An LLM (OpenAI Chat Model) processes the data  
4. An external API is called using HTTP request (optional)  
5. All outputs are merged  
6. A final email is sent via Gmail  

This automation helps reduce manual work and adds AI-based intelligence to spreadsheet data.

---

## 🧩 Workflow Components

### 1️⃣ Google Sheets Trigger
- Trigger Type: `anyUpdate`
- Automatically starts the workflow when any change is made in the connected Google Sheet

---

### 2️⃣ JavaScript Code (Pre-processing)
- Cleans raw Google Sheets data  
- Extracts required fields  
- Converts data into a structured format  

---

### 3️⃣ JavaScript Code (Business Logic)
- Applies custom rules  
- Prepares prompts or payloads  
- Decides what data is sent to the LLM or API  

---

### 4️⃣ Basic LLM Chain
- Manages interaction between workflow and AI model  
- Sends formatted prompts to the OpenAI Chat Model  

---

### 5️⃣ OpenAI Chat Model
- Core AI engine  
- Performs:
  - Text summarization  
  - Data interpretation  
  - AI-generated responses  

---

### 6️⃣ HTTP Request Node
- Sends POST request to an external API  
- Used for:
  - Webhooks  
  - Data storage  
  - Third-party integrations  

---

### 7️⃣ Merge Node
- Combines outputs from:
  - LLM response  
  - HTTP API response  
  - Processed spreadsheet data  
- Merge strategy: **Append**

---

### 8️⃣ JavaScript Code (Final Formatting)
- Formats merged data  
- Creates a clean email message  
- Prepares final output  

---

### 9️⃣ Gmail – Send Message
- Sends the final message via Gmail  
- Can include AI-generated summaries and alerts  

---

## 🔁 Workflow Execution

- Manual execution using **Execute Workflow**  
- Automatic execution via Google Sheets trigger  
- Execution logs available in Logs panel  

---

## 🛠️ Technologies Used

- Google Sheets API  
- JavaScript  
- OpenAI Chat Model (LLM)  
- HTTP APIs  
- Gmail API  
- Workflow Automation Platform  

---

## 📌 Use Cases

- AI-powered spreadsheet monitoring  
- Automated email alerts  
- Smart reporting systems  
- Business data analysis  
- No-code / Low-code AI automation  

---

## 📄 License

This project is intended for learning and automation purposes.  
Feel free to customize and extend it as needed.
