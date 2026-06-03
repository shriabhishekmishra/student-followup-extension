# 📚 Student Follow-up Automation

> Chrome Extension + n8n workflow that automatically sends brochure emails to non-responsive students with follow-ups on Day 3 and Day 7 — built for EdTech companies.

---

## 🎯 Problem This Solves

EdTech counselors spend hours manually following up with students who:
- ❌ Don't pick up phone calls
- ❌ Don't respond on WhatsApp
- ❌ Ignore manual follow-up messages

This system automates the entire follow-up process so counselors focus on students who actually respond.

---

## ✅ How It Works
Student doesn't respond to calls or WhatsApp
→ Counselor opens Chrome Extension (30 seconds)
→ Fills student name, email, course, phone
→ Clicks "Send Email & Setup Follow-ups"
→ Brochure email sent automatically
→ Day 3 → follow-up email automatically
→ Day 7 → final follow-up automatically
→ Everything tracked in Google Sheet

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| Chrome Extension | UI for counselors to add students |
| n8n | Automation workflow engine |
| Google Sheets | Student tracking and status |
| Google Drive | Brochure PDF storage |
| Gmail | Email sending |

---

## 📁 Project Structure
📁 student-followup-extension/
├── manifest.json        → Chrome Extension config
├── popup.html           → Extension UI form
├── popup.js             → Webhook connection logic
├── style.css            → Extension styling
├── icon.png             → Extension toolbar icon
└── student-followup.json → n8n workflow (import this)

---

## 🔄 Workflow Structure
Webhook (receives data from extension)
├── Respond to Webhook (instant reply)
└── Log to Google Sheet
└── Download Brochure from Drive
└── Send Initial Email (Day 0)
└── Wait 3 Days
└── Send Follow-up 1 (Day 3)
└── Wait 4 More Days
└── Send Follow-up 2 (Day 7)
└── Update Sheet — Completed

---

## 📊 Google Sheet Columns

| Column | Header | Description |
|--------|--------|-------------|
| A | Student Name | Student full name |
| B | Student Email | Student email address |
| C | Phone Number | Student phone number |
| D | Course Interested | Course they enquired about |
| E | Counselor Name | Counselor who added student |
| F | Initial Email Date | Date first email was sent |
| G | Follow-up 1 Date | Date of Day 3 follow-up |
| H | Follow-up 2 Date | Date of Day 7 follow-up |
| I | Status | Current status of follow-up |
| J | Timestamp | Exact time student was added |

---

## ⚙️ Setup Guide

### Step 1 — Install Chrome Extension
1. Download all extension files
2. Open Chrome → go to `chrome://extensions`
3. Turn ON **Developer mode** (top right toggle)
4. Click **Load unpacked** → select extension folder
5. Pin the extension in Chrome toolbar ✅

### Step 2 — Setup n8n Workflow
1. Import `student-followup.json` into n8n
2. Connect **Gmail** credential to all 3 email nodes
3. Connect **Google Sheets** credential to sheet nodes
4. Connect **Google Drive** credential to download node
5. Click **Publish** to activate ✅

### Step 3 — Update Extension Settings
Open `popup.js` and update these 2 lines:
```javascript
const WEBHOOK_URL = 'YOUR_N8N_WEBHOOK_URL';
const BROCHURE_URL = 'YOUR_GOOGLE_DRIVE_FILE_URL';
```

### Step 4 — Setup Google Sheet
1. Create a new Google Sheet
2. Add column headers exactly as shown above
3. Share the sheet with your Google account used in n8n ✅

---

## 📧 Email Timeline

| Day | Email | What it Contains |
|-----|-------|-----------------|
| Day 0 | Initial Email | Introduction + Brochure PDF attached |
| Day 3 | Follow-up 1 | Gentle reminder + offer to connect |
| Day 7 | Follow-up 2 | Final follow-up + best wishes |

---

## 🚀 Business Impact

| Before | After |
|--------|-------|
| 1 counselor handles 10 students/day | 1 counselor handles 50+ students/day |
| Manual follow-ups every 3-7 days | 100% automated follow-ups |
| Students tracked in personal notes | All students tracked in Google Sheet |
| Inconsistent follow-up timing | Perfect timing every time |

---

## 👤 Author

**Abhishek Mishra**
📧 abhram333@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/YOUR-PROFILE)
💻 [GitHub](https://github.com/YOUR-USERNAME)

---

## 📌 Related Projects

🎬 [YouTube Auto-Post Workflow](https://github.com/YOUR-USERNAME/youtube-n8n-automation)
📧 [Auto CV Email Blast](https://github.com/YOUR-USERNAME/cv-email-automation)
