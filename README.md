# AidFlow AI

AidFlow AI is a small **no-code AI automation** that turns charity help requests into structured volunteer actions.

## How it works

**Google Form → Google Sheets → Make → AI → Google Sheets**

A person submits:
- what help is needed
- location
- whether there is an immediate safety risk

AI returns:
- Category
- Priority
- Required help
- Volunteer type
- Suggested action

If an immediate risk is marked **Yes**, the request is treated as **Critical** and requires human review.

## Tools

- Google Forms
- Google Sheets
- Make
- Make AI Toolkit
- OpenAI GPT-5.4 nano

## Screenshots

### Request form
![AidFlow AI form](screenshots/gform.png)

### Automation workflow
![AidFlow AI workflow](screenshots/mscenario.png)

### AI results
![AidFlow AI results](screenshots/gsresults.png)

## What I learned

This project helped me understand how a no-code automation can watch for new data, send it to an AI model, process the result, and write it back automatically.

## Scope

This is a **portfolio/demo project using synthetic data**. It is not an emergency, medical, or social-service system, and AI output should be reviewed by a person before real-world use.

## Possible next steps

- Match requests with available volunteers
- Send automatic notifications
- Add more request categories
- Test the workflow with a real charity organization
