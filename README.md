# Fully Automated Outbound Email System

##  Project Overview
The **Outbound Email Automation System** is a robust, no-code workflow designed to completely automate the process of finding and contacting potential leads. Built using **n8n** and managed entirely via **Google Sheets**, this project eliminates the need for manual data entry, email sequencing, and follow-up tracking.

##  Purpose
Manually scraping emails from websites, sending outreach messages, remembering to follow up, and tracking replies is incredibly time-consuming. The purpose of this project is to act as a "smart virtual assistant" that runs 24/7. You simply provide it with a list of target websites, and the system automatically extracts contact information, sends a personalized email sequence, and intelligently stops if the prospect replies or unsubscribes.

##  How It Works
This workflow acts as a bridge between a Google Sheet (your command center) and your email provider (Gmail/Outlook). 

### The 4-Step Process:
1. **Extraction (Lead Generation):** The system visits a list of URLs provided in the Google Sheet. It scans the webpages, extracts valid email addresses, removes duplicates, and filters out blacklisted domains.
2. **Initial Contact:** The workflow sends a highly personalized "Email 1" to the newly discovered contacts and logs the exact timestamp and unique `Message ID` in the spreadsheet.
3. **State Management & Delays:** The system pauses for a configured amount of time (e.g., 24 or 48 hours). 
4. **Intelligent Follow-up:** Before sending the next email, the system checks your inbox for replies or unsubscribe requests tied to the original `Message ID`. 
   - **If they replied/unsubscribed:** The sequence stops, and the contact is marked as "Replied" or "Unsubscribed" in the Google Sheet.
   - **If no reply:** The system automatically sends "Email 2" (and eventually "Email 3"), logging every step of the way.

##  Key Features
- **Centralized Control (Google Sheets):** You do not need to edit the automation workflow to change a campaign. Subject lines, email bodies, wait delays, and target URLs are all controlled from a simple Google Sheet.
- **Smart Reply Detection:** Uses specific `Message IDs` to scan the inbox. It guarantees that a prospect who has already replied will never receive an automated follow-up.
- **Built-in Error Handling:** If a webpage is down or an email bounces, the system doesn't crash. It logs the error and uses a backoff delay to retry up to 3 times.
- **Quiet Hours:** Configurable "Quiet Hours" ensure that emails are only sent during appropriate business hours, improving deliverability and open rates.

##  Tools Used
- **Automation Engine:** n8n
- **Database / UI:** Google Sheets
- **Email Provider:** Gmail (OAuth2 Integration)

##  Setup & Usage
1. **Google Sheets Setup:** 
   - Ensure your Google Sheet contains four tabs: `Sources`, `Config`, `Contacts`, and `Logs`.
   - Add your target website URLs to the `Sources` tab.
   - Fill out your email templates and wait delays in the `Config` tab.
2. **n8n Configuration:**
   - Import the `Email Automation Workflow.json` file into your n8n instance.
   - Connect your Google Sheets and Gmail credentials.
3. **Execution:**
   - For testing, set the `delay_hours` in your Config sheet to a small decimal (e.g., `0.01` for a few seconds).
   - For production, **activate** the workflow in n8n so it runs automatically in the background without timing out your browser.

---
*Built for efficiency. Designed to scale.*
