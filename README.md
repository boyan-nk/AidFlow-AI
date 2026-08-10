# AidFlow AI

AidFlow AI is a small no-code workflow that turns charity help requests into structured volunteer actions.

## Workflow

**Google Form -> Google Sheets -> Make -> AI -> Google Sheets**

A request includes:
- help needed
- location
- immediate safety risk

The AI returns:
- Category
- Priority
- Required help
- Volunteer type
- Suggested action

If immediate risk is marked **Yes**, the request is treated as **Critical** and sent for human review.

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

I learned how to connect a form, spreadsheet, automation platform and AI model into one working no-code flow.

## Scope

Portfolio demo using synthetic data only. It is not an emergency, medical or social-service system. Real requests should be reviewed by a person.

## Next steps

- Match requests with volunteers
- Add automatic notifications
- Add more request categories
