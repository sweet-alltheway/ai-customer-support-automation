# AI-Powered Lead Management and Notification Automation

*A practical AI automation project built with n8n, Google Gemini, Google Sheets, and Gmail.*

## About the Project

Managing customer inquiries can become time-consuming, especially when a business receives multiple messages every day. Some customers are ready to purchase, others need technical support, while some are simply asking general questions.

I built this project to explore how AI and workflow automation can make that process easier.

Using n8n and Google Gemini, I created an automated system that receives customer inquiries, understands their messages, identifies their priority, and organizes the information automatically. It can also generate suggested replies and notify the business owner when an inquiry is considered high priority.

The main idea is simple: instead of manually reviewing every inquiry, let automation handle the initial work so business owners can focus on the customers who need their attention most.

This is one of my hands-on projects as I continue learning AI automation and building practical solutions for real business problems.

## What Can It Do?

Here are the main things this automation can do:

- Collect customer information and inquiries through an online form.
- Use Google Gemini to understand and classify customer messages.
- Identify whether an inquiry is Sales, Support, or General.
- Assign a priority level: High, Medium, or Low.
- Generate a short explanation of the AI's decision.
- Create a suggested response for each customer inquiry.
- Save customer information and AI results in Google Sheets.
- Send an email notification when a high-priority inquiry is received.
- Send an error notification when a connected workflow fails.

## Tools and Technologies

| Tool | How I Used It |
|---|---|
| n8n | Built and connected the automation workflows |
| Google Gemini API | Analyzed customer inquiries and generated suggested replies |
| n8n Form Trigger | Collected customer information |
| Google Sheets | Stored customer inquiries and AI results |
| Gmail API | Sent high-priority lead notifications and error alerts |
| OAuth 2.0 | Connected Google services securely |

## How the Automation Works

### 1. Customer submits an inquiry

The process begins when someone submits the customer inquiry form.

The form collects basic information such as the customer's name, email address, budget (if provided), and inquiry.

Once submitted, the information is passed to the n8n workflow.

### 2. Customer information is prepared

The Edit Fields node organizes the submitted information and prepares it for the next steps.

This helps keep the data consistent and makes it easier to work with the information throughout the workflow.

### 3. Gemini analyzes the inquiry

This is where the AI integration happens.

I connected Google Gemini to n8n using a Basic LLM Chain. Gemini reads the customer's message and determines its category and priority.

For example:

- A customer asking about purchasing a premium package may be classified as Sales.
- A customer reporting a problem with a service may be classified as Support.
- Someone asking about business hours may be classified as General.

Gemini also determines whether the inquiry is High, Medium, or Low priority.

Aside from classification, it provides a short explanation and generates a suggested reply that the business owner can review.

### 4. AI results are organized

Gemini returns its response in JSON format.

I used an Edit Fields node with JSON parsing to separate the AI response into individual fields:

- Category
- Priority
- Reason
- Suggested Reply

This makes the information easier to use in the next workflow steps.

### 5. Customer records are saved in Google Sheets

The workflow saves every customer inquiry in Google Sheets, together with the AI-generated results.

The spreadsheet contains the customer's information, inquiry, category, priority, explanation, suggested reply, and submission date.

This gives the business owner a simple and organized way to review incoming leads.

### 6. High-priority inquiries trigger Gmail notifications

After saving the information, the workflow uses an IF node to check the priority level.

If the priority is High, the Gmail node automatically sends an email notification to the business owner.

The notification includes the customer's information, inquiry, AI classification, reason, and suggested reply.

If the inquiry is Medium or Low, no high-priority notification is sent. However, the inquiry is still saved in Google Sheets.

This allows the business owner to focus on important leads without losing track of other inquiries.

## Error Monitoring

I also created a separate workflow to monitor automation failures.

It uses the n8n Error Trigger and Gmail nodes.

When a connected workflow encounters an execution error, the Error Trigger starts the monitoring workflow, which sends an email notification containing available error details.

To make sure this works, I created a separate test workflow using a Webhook and Stop And Error node. I used it to simulate a failure and confirmed that the error notification was successfully received.

## Testing the Project

I tested the automation using different customer inquiry scenarios to make sure each part worked as expected.

| Test | What Happened | Result |
|---|---|---|
| High-priority inquiry | Saved in Sheets and Gmail notification received | Passed |
| Low-priority inquiry | Saved in Sheets without sending Gmail notification | Passed |
| AI classification | Gemini generated category and priority | Passed |
| Suggested reply | AI-generated reply was saved in Sheets | Passed |
| Error monitoring | Error notification email received during testing | Passed |

All the main workflow tests were successful.

## What I Learned

Building this project helped me understand how different applications can work together through automation.

Some of the things I practiced and learned include:

- Building workflows using n8n.
- Connecting external services through APIs and OAuth 2.0.
- Working with Google Gemini for AI-powered tasks.
- Writing prompts that guide AI responses.
- Handling JSON data and expressions.
- Using IF nodes to create conditional workflows.
- Integrating Google Sheets and Gmail.
- Testing workflows and troubleshooting errors.
- Creating error notifications for workflow monitoring.

One of the most valuable lessons was learning that building an automation is not just about connecting nodes. It is also about making sure the data moves correctly, handling unexpected errors, and testing different situations.

## Future Improvements

There are still many ways I would like to improve this project as I continue learning.

Some features I would like to explore include:

- Integrating a CRM platform to manage leads more professionally.
- Adding automatic follow-up reminders for customers.
- Creating a dashboard to monitor lead statistics.
- Adding human approval before sending AI-generated replies.
- Preventing duplicate customer records.
- Adding retry mechanisms when an API request fails.
- Connecting additional communication channels.

## Final Thoughts

This project started as a learning exercise, but it helped me see how AI automation can solve actual business problems.

I was able to bring together AI, data management, conditional logic, email notifications, and error monitoring into one working system.

More importantly, this project gave me practical experience with tools and concepts that I want to continue developing as I work toward becoming an AI Automation Specialist.

**Project Status:** Completed and tested.

**Project Type:** Personal AI Automation Portfolio Project