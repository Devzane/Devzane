# Abdulmuiz Sulaiman

### AI Automation Engineer · Python · API Integrations · Backend

I build Python automations that connect language models, APIs and business tools, so that repetitive work gets handled and people can get on with the work that needs them.

📍 Lagos, Nigeria · 🌍 Open to remote and international opportunities

[![Email](https://img.shields.io/badge/Email-Get_in_touch-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:sulaimanabdulmuheez@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square)](https://www.linkedin.com/in/abdulmuiz-sulaiman/)

---

## Focus areas

- **AI workflows and assistants:** agents, conversational AI and LLM-powered business processes
- **Backend automation:** FastAPI services, webhooks and third-party API integrations
- **Deployment:** Docker, AWS and Nginx, to get applications running and keep them maintainable

**How I approach a problem:** understand it first, find the repetitive or inefficient step, then build the simplest solution that works. Automation should take the predictable work, leaving people the judgment, creativity and human interaction.

---

## Featured project

### 📞 [Agency Bot: AI-powered missed-call and lead capture](https://github.com/Devzane/Missed-call-text-back-bot)

**Problem:** A service business can lose an inquiry when nobody is available to answer it.

**Solution:** An assistant that takes the customer's message, uses Google Gemini to interpret it and reply, records the lead and notifies the business owner.

```mermaid
flowchart LR
    C([Customer SMS]) --> T[Twilio webhook] --> A[FastAPI service]
    A <--> G[Google Gemini]
    A --> D[(SQLite)]
    A --> S[Google Sheets]
    A --> O([Owner notification])
```

**What it does**

- Handles inbound SMS through Twilio webhooks
- Interprets customer messages and generates responses with Gemini
- Extracts lead details and stores them in SQLite
- Syncs to Google Sheets and notifies the business owner
- Packaged with Docker and deployed on Render

**Status:** SMS functionality has been tested. Voice interaction (Twilio and speech processing) is experimental and still being evaluated, partly because of international telephony costs and limitations.

`Python` `FastAPI` `Twilio` `Google Gemini` `SQLite` `SQLAlchemy` `Google Sheets API` `Docker` `Render`

---

## Collaborative engineering

### 🚨 UrgenQ: emergency help-finder platform

A team project built during the **IOTB TECH Fellowship**. **My responsibility was deployment and infrastructure**; other parts of the platform were my teammates' work.

**My contributions**

- Set up Docker-based deployment, with scripts to automate it
- Configured Nginx and HTTPS, and the AWS deployment
- Managed secure configuration with AWS Systems Manager Parameter Store
- Troubleshot Nginx and Let's Encrypt certificate issues

**Result:** Estimated deployment time reduced from **20–30 minutes to 4–6 minutes**.

`Docker` `AWS` `Nginx` `Let's Encrypt` `Python` `AWS Systems Manager`

<!-- TODO: Add the UrgenQ repository or demo link here, if you have permission to share it. -->

---

## Technical skills

| Area | Tools and skills |
| :--- | :--- |
| **Programming** | Python |
| **AI integration** | Google Gemini, LLM APIs, prompt engineering |
| **Automation** | Python scripting, workflow automation, API integrations |
| **Backend** | FastAPI, SQLAlchemy |
| **Database** | SQLite |
| **Communication APIs** | Twilio |
| **Cloud and infrastructure** | AWS, AWS Systems Manager, Nginx |
| **Containers and deployment** | Docker, Render |
| **Version control** | Git, GitHub |

---

## Background

- 🎓 Mechatronics Engineering student at **Bayero University Kano**, Nigeria
- 🧠 Practical machine-learning projects, including image classification and a breast cancer classification model
- ⚙️ Interested in how hardware, software, automation and intelligent systems work together

<!-- TODO: Link the image classification and breast cancer classification repositories in the list above. -->

---

## Open to opportunities

I'm looking for **remote and international** work:

- **Internships and junior roles:** AI Automation Engineering, Backend Engineering
- **Python automation:** developer roles
- **AI development:** AI workflow and agent work
- **Freelance and collaboration:** automation gigs and technical projects

Have a repetitive process that should be automated, or a team that could use a junior automation engineer? **[Email me](mailto:sulaimanabdulmuheez@gmail.com)** or **[connect on LinkedIn](https://www.linkedin.com/in/abdulmuiz-sulaiman/)**.
