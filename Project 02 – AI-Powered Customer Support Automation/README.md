# AI Customer Support Automation

An AI-powered customer support workflow built using **n8n, Google Gemini, Gmail, and Google Sheets**.

## About the Project

This project was created to demonstrate how AI and workflow automation can help businesses handle customer support inquiries more efficiently.

When a customer submits a support request, the workflow automatically analyzes the message, identifies its category and priority, and generates a suggested response using AI.

Instead of immediately sending the AI-generated response to the customer, the system sends it to a human reviewer through Gmail. The reviewer can either approve or reject the suggested response.

If approved, the response is automatically sent to the customer. If rejected, the system does not send the response. Both decisions are recorded in Google Sheets for monitoring and tracking.

The main goal is to reduce repetitive support tasks while keeping human oversight in the communication process.

## Project Objectives

- Automate the initial handling of customer support inquiries.
- Use AI to classify support requests.
- Generate relevant and professional customer responses.
- Provide a human approval process before sending replies.
- Automatically send approved responses through Gmail.
- Record approved and rejected requests in Google Sheets.

## Tools and Technologies

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI classification and reply generation |
| Google Sheets | Customer support knowledge base and request logs |
| Gmail | Approval notifications and customer responses |
| n8n Form Trigger | Collect customer inquiries |

## How the Workflow Works

### 1. Customer Submits a Support Request
Customers submit their information through an n8n form, including their name, email address, subject, and concern.

### 2. AI Support Classification
Google Gemini analyzes the customer's message and identifies its category and priority.

The system uses four categories:
- Account Issue
- Payment Issue
- Technical Issue
- General Inquiry

It also assigns a priority level of High, Medium, or Low.

### 3. AI Reply Generation
The workflow generates a suggested response based on the customer's inquiry.

### 4. Knowledge Base Integration
The system retrieves relevant information from a Google Sheets knowledge base to help generate accurate and consistent responses.

### 5. Human Approval
The suggested response is sent to a reviewer through Gmail.

The reviewer can:
- Approve Reply – Allows the workflow to send the response to the customer.
- Reject Reply – Prevents the response from being sent.

### 6. Automated Customer Response
When the reviewer approves the suggested response, Gmail automatically sends it to the customer's email address.

Rejected responses are not sent to customers.

### 7. Google Sheets Logging
Both approved and rejected support requests are recorded in Google Sheets, including customer information, classification, suggested response, approval status, and response timestamp.

## Workflow Structure

```text
Customer Support Form
        |
        v
AI Support Classification
        |
        v
Retrieve Knowledge Base
        |
        v
AI Reply Generation
        |
        v
Human Approval via Gmail
        |
        v
Check Approval Decision
        |
       / \
      /   \
 Approved  Rejected
    |         |
    v         v
Send Reply  Do Not Send
    |         |
    v         v
Log Approved Log Rejected
       \     /
        Google Sheets
```

## Testing and Results

The workflow was tested using different customer support scenarios.

| Test Scenario | Expected Result | Status |
|---|---|---|
| Customer submits inquiry | Form receives customer details | Passed |
| AI classifies inquiry | Category and priority generated | Passed |
| AI generates response | Suggested reply generated | Passed |
| Knowledge base lookup | Relevant support information retrieved | Passed |
| Reviewer approves response | Approval received successfully | Passed |
| Approved response | Customer receives email | Passed |
| Reviewer rejects response | Rejection received successfully | Passed |
| Rejected response | No customer email sent | Passed |
| Approved request logging | Record saved in Google Sheets | Passed |
| Rejected request logging | Record saved in Google Sheets | Passed |

## What I Learned

Building this project helped me understand how different automation tools can work together to create a practical AI-powered business solution.

I gained hands-on experience with:
- Building multi-step workflows in n8n.
- Integrating Google Gemini into automation.
- Working with Google Sheets and Gmail integrations.
- Processing and mapping data between workflow nodes.
- Generating AI responses using a knowledge base.
- Implementing human approval and conditional branching.
- Recording workflow results for monitoring.

## Important Notes

This is a portfolio and learning project. The knowledge base contains sample support information for demonstration purposes and should be replaced with a company's actual support policies before real-world deployment.

## Project Status

**Completed – Portfolio Project**

Built as part of my journey toward becoming an AI Automation Specialist.