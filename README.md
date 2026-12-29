# Purchase request automation (n8n)

A demo workflow that takes a purchase request from form to decision. It replaces retyping, budget lookups and chasing approvals, while a manager still makes the decision.

**[Watch the demo video](https://www.loom.com/share/e5d4f7cf6e574cadbc10e0462375bc1e)**

![Workflow in n8n](purchase-request-flow.png)

All companies, people, suppliers and amounts are fictional.

## How it works

1. An employee fills in a form.
2. The workflow checks that the supplier, amount and reason are complete.
3. It compares the amount with the budget left for that area.
4. The manager sees the request and approves or rejects it.
5. Every request is saved with its status and reason.

## When something goes wrong

- **Missing information:** the request is logged and the employee is told what to add.
- **Over budget:** the manager sees a warning before deciding.
- **Budget check fails:** the request is saved for manual review. To see this, choose the Facilities area, which has no budget on purpose.

## Try it

Tested with n8n 2.50.21.

1. In n8n, create a workflow and choose **Import from file**.
2. Select `purchase-request-demo.json`.
3. Select **Execute** and fill in the form.
4. Open **Data tables** and then `purchase_requests` to see the log.

No accounts or API keys are needed.

## Limits and next steps

In this version, the same person sees the request form and the manager's page. Next steps:

- Send approvals by email
- Save the log in Google Sheets
- Use AI to read requests that arrive by email

## About

Built by Jhuliana Hernandez with AI assistance. [LinkedIn](https://www.linkedin.com/in/jhuliana-hernandez-0420823a/)
