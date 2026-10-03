# 📖 User Guide: PJ, the AI architecture for job searching

v 0.1 note: **This** is a job search architecture that's designed to be used with any AI. Right now, it can be used with on-device AI via LM-Studio, with ChatGPT desktop via a project, or with Claude Pro via a project. I'm working on simplifying it down to 3 files so it can be used with web-based Claude, ChatGPT, or whatever. v 0.2, the three file architecture, should be done shortly.

## Install Notes:
1. Download the whole thing (or fork or whatever your pleasure is).
2. Save it somewhere on your computer. Unzip if needed, put the whole structure where you want to work with it.
3. Start a new project in ChatGPT or LM Studio or whatever you use. Sorry, Claude (free) isn't available just yet but should be shortly.
4. Add the folder to your project.
5. Locate a master resume.
6. Locate something you've written; preferably something professional or from college.
7. Tell the project to "Read concierge.md" and follow the wizard's instructions.
8. Read the rest of this for some awesome pro-tips to supercharge your job search.
9. If the AI doesn't know, tell it where to put new drafts. Don't tell it to edit your master. It doesn't want to, by default.
10. Your AI may not be able to edit a .CSV if you choose the built-in .CSV file. You're more than welcome to tell it to use a different spreadsheet, database, Airtable, whatever. Make all the changes you want; this is yours.

Everything is inspectable. It could be faster or more efficient if it were Python, but I want anyone with any level of technical skill to be able to audit their own data.

It work best if you define two folders on your computer: one for master (originals, don't mess with them) and the other for derivatives or drafts. Make a third for archive, and move resumes and cover letters into that folder when you reject them or they reject you.

**Big note**: If you use this to search jobs for you, it will burn through tokens. One job title with one board isn't bad; seven job titles with fourteen job boards is a lot of tokens. If you're short on cash, limit the amount of automated searching, or use HiringCafe to feed jobs into the system. You can give any agent a URL or a copy-paste of text to add it to the Prospects section.

**Second big note**: Need to customize this? Just do it. Tell your AI how you want to change things. It's yours. I ask nothing except that you make the world a better place.

**Design philosophy**:

This project is designed around a **Master & Derivative** philosophy. You maintain one "Source of Truth" (your Master Resume and Evidence Bank), and the AI helps you create optimized "Derivatives" (Tailored Resumes and Cover Letters) for specific opportunities.

## 🧠 The Core Philosophy: "The Evidence Bank"
The most important part of this system is your files: Your resume and evidence bank.
- **The Master Resume** is your static history.
- **The Evidence Bank** is your dynamic, conversational collection of "wins," metrics, and expanded context. At any point, you can tell an agent to add something to your evidence bank. Be specific; numbers help. Pull fresh analytics if you can.
- **The Goal:** Every interaction with an agent should attempt to move a "vague" achievement from your resume into a "quantifiable" achievement in your evidence bank. Then, you can use those to determine where you really score against a job listing.

---

## 🔄 The Workflow Lifecycle

You can run this as multiple chats in a project or one chat. How you do is up to you. If you run in multiple chats, tell a chat to initiate a certain kernel (Scout, Researcher, Evaluator, Editor, or Ellis) and keep it that way. If you use one chat, direct your comments to a specific agent, like it's a Slack chat; "Ellis, I'm feeling burnt out. Talk to me about coping strategies," or "Scout, find me Director of Ecommerce jobs on my saved job boards".

### Phase 1: Direction & Intelligence (The Editor)
Before you start with anything, use the **Editor** to define your target.
1.  **Title Discovery:** Ask the Editor to suggest job titles and career fields based on your Master Resume. *You can skip this*, as it was partially done during setup, but the Editor will do a more in-depth reading.
2.  **Parameter Setting:** Once you have titles, refine your search terms and ask for job board recommendations. Always tell the agent to write things to storage if you want to use them more than once.
3.  **Goal:** Establish a clear "Search Profile" to feed into the next phase.

### Phase 2: Prospecting (The Scout)
Use **Scout** to find the actual opportunities.
1.  **Search & Collate:** Provide a title and job board(s). Scout will find, de-duplicate, and provide a preliminary rating.
2.  **The 55 Rule:** Scout only presents jobs with a fit score of **55/100 or higher** as prospects.
3.  **Tracking:** If you like the prospects, tell Scout to write them to your tracking system (CSV or custom) as prospects.

### Phase 3: Deep Analysis & Gap Filling (The Evaluator)
This is where the most critical work happens.
1.  **The 65 Rule:** The **Evaluator** only performs full analyses on jobs scored **65/100 or higher** by Scout. You can change this if you want. **Note**: The evaluator is very stringent. Most jobs won't make it to 70/100. If a job hits 70 or above it is a strong match. 80 is a very strong match.
2.  **Gap Analysis:** The Evaluator compares the job listing against your Master Resume and Evidence Bank. It will present a side-by-side gap analysis.
3.  **Evidence Harvesting (Crucial):** The Evaluator will ask you to fill specific gaps. 
    *   *Example:* If you say "I increased traffic," the Evaluator will prompt you for **metrics**: *"By what percentage? Over what timeframe?"*
    *   Once you provide these details, the Evaluator will ask to add them to your **Evidence Bank**.
    *   Expect it to be very hard on you. That is its job.
4. If you decide to apply, tell the agent to mark that job as applying or applied or whatever your preferred status is.

### Phase 4: Tailoring & Execution (The Editor)
Once the gaps are filled, it is time to create your application materials.
1.  **Resume Tailoring:** Ask the Editor for advice on specific bullet points. The Editor can generate drafts, but **the user should always perform the final edits** to maintain authentic voice. *This is how you avoid an AI agent lying on your resume: You write it.*
2.  **Cover Letters:** The Editor is highly capable of suggesting tailoring strategies for cover letters to match specific job requirements. It can even help you write, but it has strong opinions on the parts you should write. Ultimately, if the Editor writes something, make sure you re-write it. Human voice wins.

### Phase 5: Deep Research (The Researcher)
If a job listing is complex, you suspect there might be a controversy, or a company is new to you, use the **Researcher**. Because the system maintains job IDs and URLs, the Researcher can perform deep-dives into company culture, industry trends, or specific job requirements.

### Phase 6: Logging
Tell any agent to log or update a job with a particular status; prospect, applied, not applied, rejected, whatever. Then ask the AI to tell you what your prospects are, or tell it that you have an interview, or whatever it is. All that dat goes into the CSV. You can perform meta-analyses and see what your response rate is on certain types of resumes, or certain job titles, or certain scores, if you take the CSV and put it into whatever AI or spreadsheet software you prefer.

### 🛡️ Emotional Support (Ellis)
Career hunting is taxing. If you feel overwhelmed, discouraged, or just need to vent, **Ellis** is always available. Ellis will use your actual evidence, listen to your concerns, and validate you. Ellis will never do toxic positiviy. Your feelings are real. Job searches are hard.

### Feedback
Want to suggest an improvement? Email [me](ben@theframeworkfile.com) and I'll take a look. I don't ask for money for this; just get a job that you love and make the world better.
