# Enterprise AI Agents with SAP Joule Studio

This repository documents two enterprise AI agents I built and extended using SAP Joule Studio as part of my SAP Joule Developer certification.

The projects explore how AI agents can support financial operations through contextual data retrieval, business rule implementation, intelligent recommendations and workflow prioritisation.

## Projects

| Project                       | Development Approach          | Business Application                        |
|-------------------------------|-------------------------------|---------------------------------------------|
| Customer Billing Review Agent | Custom Conversational Agent   | Customer billing and contract analysis      |
| Financial Closing Assistant   | SAP-Delivered Agent Extension | Financial closing and escalation management |

---

## 1. Customer Billing Review Agent

### Overview

The Customer Billing Review Agent is a conversational AI agent designed to help finance teams review customer billing information, retrieve contractual payment terms and identify discrepancies between agreed payment conditions and actual payment behaviour.

### Business Problem

Finance teams often need to retrieve billing and contractual information separately to determine whether a customer is meeting their payment obligations. This process can be time-consuming and requires manual comparison across multiple sources.

### Solution

I built a conversational agent using SAP Joule Studio that selects the appropriate capabilities based on the user's request, retrieves relevant information and provides contextual recommendations.

### Key Capabilities

- Retrieve customer billing information.
- Retrieve contractual payment terms.
- Compare billing records against contractual obligations.
- Identify discrepancies requiring attention.
- Provide recommendations for further investigation.
- Handle requests outside its defined scope.

### Agent Tools

| Capability                   | Function                                           |
|------------------------------|----------------------------------------------------|
| Customer Billing Information | Retrieves current customer billing information     |
| Contract Information         | Retrieves contractual payment terms and conditions |

The agent can use either capability independently or combine both to provide a comprehensive customer review.

### Example Prompt

> Review the customer's current billing situation, compare their payment behaviour with the agreed contractual terms and highlight any discrepancies requiring attention.

### Operational Restrictions

The agent operates in read-only mode and cannot modify billing records, update contracts or initiate collection actions.

---

## 2. Extended Financial Closing Assistant

### Overview

This project extends the existing SAP Financial Closing Assistant with company-specific escalation rules to help finance teams identify and prioritise critical period-end closing issues.

### Business Problem

Financial closing involves multiple interdependent tasks, document postings and reconciliations. Delays in identifying critical issues can affect reporting deadlines and disrupt downstream activities.

### Solution

I extended the SAP-delivered Financial Closing Assistant using Joule Studio to incorporate custom business rules, prioritise closing issues and recommend appropriate next steps while preserving the assistant's existing functionality.

### Escalation Rules

| Priority | Condition                                                                       | Classification            |
|----------|---------------------------------------------------------------------------------|---------------------------|
| Critical | Posting errors involving amounts exceeding €100,000                             | Immediate Action Required |
| Urgent   | Incomplete closing tasks with fewer than four hours before the closing deadline | Deadline Imminent         |
| Flag     | Overdue closing tasks blocking downstream dependencies                          | Schedule Risk             |

### Expected Output

The extended assistant provides a prioritised closing escalation summary containing:

- Task or document reference.
- Escalation priority.
- Reason for escalation.
- Applicable business rules.
- Recommended next steps.

Where multiple escalation conditions apply to the same item, the assistant should identify all relevant conditions.

### Business Objective

Reduce the time required to identify and escalate critical financial closing issues from two hours to 15 minutes.

This represents the intended business outcome. Actual time savings have not been measured.

### Operational Restrictions

The extension operates in read-only mode and cannot:

- Post financial documents.
- Complete closing tasks.
- Approve financial entries.
- Modify closing schedules.

All recommendations remain advisory.

---

## Development Environment

- SAP Joule Studio
- SAP Build
- SAP-Delivered Agents
- Joule Agent Capabilities
- YAML
- Markdown

---

## Agent Development Concepts

These projects demonstrate the application of several enterprise AI development concepts.

- Conversational agent development
- Agent orchestration and capability selection
- Contextual information retrieval
- Custom agent instructions
- Business rule implementation
- SAP-delivered agent extensibility
- Clean-core extensibility
- Agent governance and operational restrictions
- Agent testing and validation
- Human oversight in financial decision-making

---

## Testing and Validation

The following scenarios define the expected behaviour of the agents.

| Test Scenario                       | Expected Behaviour                                   |
|-------------------------------------|------------------------------------------------------|
| Billing-only request                | Retrieve customer billing information                |
| Contract-only request               | Retrieve contractual payment information             |
| Complete customer review            | Combine both capabilities and identify discrepancies |
| Out-of-scope request                | Decline unsupported actions                          |
| High-value posting error            | Identify and classify critical financial issues      |
| Approaching closing deadline        | Identify urgent incomplete tasks                     |
| Overdue dependent task              | Flag downstream schedule risks                       |
| Multiple escalation conditions      | Identify all applicable escalation rules             |
| Request to modify financial records | Maintain read-only restrictions                      |

---

## Project Status

Both projects were developed as part of my SAP Joule Developer certification.

They are documented here for portfolio and educational purposes. The projects have not been deployed to a production environment.

---

## Author

**Amanda Ugwuoke**

SAP Certified Joule Developer | AI & Machine Learning

- [GitHub](https://github.com/AmandaUgwu)
- [LinkedIn](https://www.linkedin.com/in/amanda-ugwuoke-a21aa8296/)
- [Substack — Pretty Pipelines](https://substack.com/@prettypipelines)
