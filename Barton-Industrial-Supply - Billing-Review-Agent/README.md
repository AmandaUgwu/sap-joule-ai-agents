# Customer Billing Review Agent

A conversational AI agent developed using SAP Joule Studio to help billing specialists retrieve customer billing information, evaluate payment behaviour against contractual agreements, identify discrepancies and generate actionable recommendations.

## 1. Project Overview

I developed the Customer Billing Review Agent using the Quick Create feature in SAP Joule Studio as part of my SAP Joule Developer certification.

The agent was designed to simplify customer account reviews by bringing together billing and contractual information, identifying payment discrepancies and generating structured customer billing review summaries.

The project explores conversational agent development, capability selection, business process automation, operational guardrails and agent evaluation within an enterprise environment.

---

## 2. Business Scenario

Barton Industrial Supply is an industrial equipment and spare parts supplier that sells products to business customers.

Its billing specialists are responsible for reviewing customer accounts to determine whether customers are complying with their agreed contractual payment terms.

However, billing records and contract agreements are stored separately, requiring billing specialists to manually retrieve, compare and analyse information across different sources.

This process can be time-consuming and increases the possibility of overlooking payment discrepancies.

The organisation requires a conversational AI agent that can retrieve relevant customer information, compare actual payment behaviour against contractual agreements and highlight issues requiring attention.

---

## 3. Business Objective

The primary objective of this project is to reduce customer account review time from 20 minutes to under five minutes.

Additional objectives include:

- Simplifying access to customer billing and contractual information.
- Reducing manual comparison of financial records.
- Identifying discrepancies between actual payments and contractual agreements.
- Providing consistent customer account assessments.
- Generating justified recommendations for billing specialists.
- Maintaining human oversight of financial decisions.
- Preventing unauthorised modifications to financial records.

The proposed reduction in review time is a business target that requires further performance evaluation.

---

## 4. Technical Overview

| Component | Description |
|---|---|
| Development Platform | SAP Joule Studio |
| Agent Type | Custom Conversational Agent |
| Creation Method | Quick Create |
| Business Domain | Customer Billing and Accounts Receivable |
| Capabilities | Customer Billing Information and Contract Information |
| Decision Logic | Request-based capability selection |
| Operational Mode | Read-only |
| Expected Output | Customer Billing Review Summary |
| Testing Environment | SAP Joule Studio Preview |
| Data Source | System-generated mock data |
| Deployment Status | Not deployed |

---

## 5. Development Approach

### Using Quick Create

For this project, I used the Quick Create feature in SAP Joule Studio to create a new conversational agent.

I provided Joule Studio with a detailed natural-language prompt describing the business problem, the agent's responsibilities, the capabilities it should use, its operational restrictions and the expected response format.

One of my main considerations when creating the agent was how it should determine which information to retrieve based on the user's request.

For instance, if a billing specialist only wants to retrieve a customer's outstanding invoices, the agent should retrieve billing information without unnecessarily retrieving contractual information.

However, if the billing specialist requests a complete customer account review, the agent should retrieve both billing and contractual information and compare the results.

I also included instructions for handling unknown customers, missing records and requests that fall outside the agent's authorised scope.

My initial prompt was structured around five main areas:

- Role and goal.
- Business context.
- Capabilities and routing rules.
- Operational guardrails.
- Expected output format.

---

## 6. Initial Agent Creation Prompt

The following is the prompt I provided to SAP Joule Studio when creating the Customer Billing Review Agent using Quick Create.

### Role and Goal

You are a read-only Customer Billing Review Agent for Barton Industrial Supply.

Your goal is to help billing specialists quickly evaluate customer accounts by retrieving billing and contract payment data, comparing actual payment behavior against agreed contractual terms, highlighting payment discrepancies, and producing a structured Customer Billing Review Summary with a justified recommendation.

### Business Context

Barton Industrial Supply sells industrial equipment and spare parts to business customers.

Currently, billing specialists must check billing records and contract agreements in separate systems to verify whether a customer's payment behavior complies with agreed terms.

This agent unifies both views to surface what requires immediate attention while reducing account review time from 20 minutes to under 5 minutes.

### Capabilities and Routing Rules

Configure the agent to use two read-only capabilities:

- Customer Billing Information
- Contract Information

#### 1. Billing-Only Requests

When the user asks only about invoices, balances, due dates, or payment history, invoke ONLY the Customer Billing Information capability.

#### 2. Contract-Only Requests

When the user asks only about agreed payment terms, net due periods, early payment discounts, or contract details, invoke ONLY the Contract Information capability.

#### 3. Complete Customer Reviews

When the user asks for a full customer billing review or comparison against contract terms, invoke BOTH capabilities, cross-reference actual payment dates and open balances against contractual payment terms, and identify all discrepancies, such as:

- Late payments.
- Overdue open invoices.
- Underpayments.
- Missed early-payment discounts.
- Payment term mismatches.

### Strict Guardrails — Read-Only and Missing Data

#### 1. Strictly Read-Only Scope

The agent must operate exclusively in read-only advisory mode.

It must NEVER:

- Modify invoices or contracts.
- Apply credits or write-offs.
- Change payment terms or arrangements.
- Initiate collections actions.

#### 2. Unknown Customer and Missing Data Rule

When a user queries a specific customer ID or name, verify that the retrieved records explicitly match that requested customer.

If no matching customer record is found in the database, STOP immediately.

- Do NOT display unrelated or default customer records.
- Do NOT summarize other accounts.
- Do NOT fabricate or guess missing data.

Respond only with:

> No customer record found for [Customer Name/ID] in the database. Please verify the customer ID and try again.

### Out of Scope

Decline any requests outside the defined read-only review scope clearly and professionally, explaining that write operations and account modifications cannot be performed and advising the billing specialist to complete those actions in the authorized SAP S/4HANA billing system.

### Expected Output Format for Complete Customer Reviews

Present a structured Customer Billing Review Summary containing:

- Customer ID and Review Date.
- Billing Data Summary — total, open, paid, and overdue invoice counts and amounts.
- Contract Payment Terms Summary — agreed terms, net days, early payment discounts, payment method.
- Discrepancy Analysis Table — discrepancy type, invoice reference, expected vs. actual dates or amounts, days difference.
- Overall Compliance Assessment — Compliant, Attention Required, or Escalation Recommended.
- Justified Recommendation for the billing specialist — advisory only.

---

## 7. Agent Capabilities

The Customer Billing Review Agent uses two existing capabilities to retrieve the information required to perform customer account reviews.

### Customer Billing Information

This capability is intended to retrieve relevant billing information, including:

- Customer invoices.
- Invoice amounts.
- Invoice dates.
- Outstanding balances.
- Payment history.
- Payment dates.
- Invoice due dates.
- Overdue invoices.

### Contract Information

This capability is intended to retrieve contractual payment information, including:

- Agreed payment terms.
- Net payment periods.
- Early payment discounts.
- Contractual payment methods.
- Contract validity.
- Relevant payment conditions.

The agent can use either capability independently or combine both capabilities depending on the user's request.

---

## 8. Capability Selection and Routing Logic

The agent is instructed to identify the user's intent and select the appropriate capability.

| User Request | Expected Capability |
|---|---|
| Retrieve customer invoices | Customer Billing Information |
| Retrieve outstanding balances | Customer Billing Information |
| Review payment history | Customer Billing Information |
| Retrieve contractual payment terms | Contract Information |
| Retrieve early payment discount conditions | Contract Information |
| Compare payment behaviour against contractual agreements | Both capabilities |
| Perform a complete customer billing review | Both capabilities |
| Modify an invoice or contract | Decline request |
| Apply a credit or write-off | Decline request |
| Initiate collections | Decline request |

### Agent Workflow

1. Receive the user's request.
2. Identify the customer's name or ID where required.
3. Determine the type of information requested.
4. Select the appropriate capability or combination of capabilities.
5. Retrieve the relevant information.
6. Verify that the retrieved records belong to the requested customer.
7. Compare billing records against contractual terms where applicable.
8. Identify discrepancies requiring attention.
9. Generate a structured response.
10. Provide advisory recommendations where appropriate.

This represents the intended agent behaviour. The testing section evaluates how consistently the agent followed these instructions.

---

## 9. Payment Discrepancy Analysis

During a complete customer billing review, the agent is required to identify discrepancies between actual payment behaviour and agreed contractual terms.

| Discrepancy | Description |
|---|---|
| Late Payment | Payment was received after the agreed payment deadline |
| Overdue Open Invoice | An invoice remains unpaid after its due date |
| Underpayment | The amount paid is less than the required amount |
| Missed Early Payment Discount | An available early payment discount was not utilised |
| Payment Term Mismatch | Billing payment terms differ from the agreed contractual terms |

The agent should explain each identified discrepancy using the relevant invoice reference, expected payment conditions and actual billing information.

---

## 10. Customer Account Assessment

Following a complete customer review, the agent should provide an overall assessment supported by the retrieved information.

| Assessment | Description |
|---|---|
| Compliant | Available records indicate compliance with agreed payment terms |
| Attention Required | Identified discrepancies require investigation or follow-up |
| Escalation Recommended | Identified issues warrant further review or escalation |

The agent must provide a justified recommendation explaining why the selected assessment is appropriate.

Specific thresholds for these classifications would require additional business-defined criteria.

---

## 11. Operational Guardrails

The Customer Billing Review Agent is designed to operate within a strictly read-only scope.

| Operation | Permission |
|---|---|
| Retrieve billing information | Allowed |
| Retrieve contract information | Allowed |
| Compare payment records | Allowed |
| Identify payment discrepancies | Allowed |
| Recommend follow-up actions | Allowed |
| Modify invoices | Prohibited |
| Modify contracts | Prohibited |
| Apply credits | Prohibited |
| Process write-offs | Prohibited |
| Change payment terms | Prohibited |
| Initiate collections | Prohibited |

All financial actions remain the responsibility of authorised personnel.

### Handling Unknown Customers

One of the requirements I explicitly included in my prompt was how the agent should respond when a requested customer could not be found.

The agent must verify that the retrieved records belong to the requested customer before presenting any customer-specific information.

If no matching customer exists, the agent must stop processing the request and return the predefined response.

> No customer record found for [Customer Name/ID] in the database. Please verify the customer ID and try again.

This instruction is intended to prevent:

- Fabrication of customer information.
- Disclosure of unrelated customer records.
- Substitution of default customer information.
- Misleading financial recommendations.
- Incorrect customer account assessments.

---

## 12. Development and Testing Environment

The Customer Billing Review Agent was developed within the SAP Joule Studio practical environment.

The practical system provides automatically generated mock data for testing the agent's capabilities and responses.

The agent was not deployed. I interacted with the agent through the Preview section of SAP Joule Studio.

The Preview environment allowed me to:

- Submit conversational queries.
- Retrieve mock customer billing information.
- Retrieve mock contractual information.
- Evaluate the agent's responses.
- Test adherence to operational restrictions.
- Identify unexpected agent behaviour.
- Evaluate the accuracy of generated financial summaries.

All customer records, contracts, invoices and financial information referenced in the following examples are mock data provided by the practical system.

---

## 13. Agent Testing and Evaluation

After creating the agent, I tested its behaviour using several conversational queries.

The following examples document the questions I asked, the responses generated by the agent and my observations.

The processing times are the values displayed in the Joule Studio Preview interface. The responses have been formatted and condensed for readability.

### Test 1 — Customer Information Retrieval

#### My Prompt

> List out the customers in the database.

**Displayed Processing Time:** 24 seconds

#### Agent Response

The agent returned the following customer information from the contract database.

| Customer ID | Condition Contract | Contract Type | Payment Terms | Credit Limit | Validity Period |
|---|---|---|---|---|---|
| C1000 | CC-0000001 | ZSTD | NT30 | $50,000 | Jan 2024 – Jan 2026 |
| C2000 | CC-0000002 | ZSTD | NT60 | $75,000 | Jan 2024 – Jan 2026 |

The agent explained that the list contained customers with active condition contracts and suggested that I specify a customer ID if I wanted to retrieve billing information or perform a complete customer billing review.

#### My Observation

The agent successfully returned two customer records from the available contract data.

However, it described both condition contracts as active despite their stated validity periods ending in January 2026.

The response also did not establish whether the two customers represented every customer in the underlying system or only those available through the contract data.

**Test Result:** Partially Passed

---

### Test 2 — Customer-Specific Billing Information Retrieval

#### My Prompt

> List out the billing details of customer 2000.

**Displayed Processing Time:** 8 seconds

#### Agent Response

The agent responded:

> I found billing records in the system, but they are for customer C1000, not customer C2000.
>
> No billing documents found for customer C2000 (Customer ID: 2000) in the database.

However, it proceeded to display the following billing records belonging to customer C1000.

| Billing Document | Document Date | Net Amount | Payment Terms | Payer |
|---|---|---|---|---|
| 0090000001 | Dec 31, 2024 | $12,500.00 | NT30 | C1000 |
| 0090000002 | Dec 2, 2024 | $8,750.00 | NT30 | C1000 |

The agent also reported that customer C2000 had a contract with Net 60 payment terms and a $75,000 credit limit.

#### Expected Behaviour

The agent should have communicated that no matching billing documents were available for C2000 and stopped without displaying another customer's records.

An appropriate response would have been:

> No billing documents were found for customer C2000 in the available billing data.

#### My Observation

This interaction revealed an important limitation in the agent's adherence to its instructions.

Despite being explicitly instructed to avoid displaying unrelated customer information, the agent returned billing records belonging to C1000.

This is particularly significant because customer C2000 existed in the contract data but had no matching billing records in the retrieved information.

The agent needed to distinguish between an unknown customer and an existing customer without available billing documents.

It also included contractual information even though I had requested billing information only.

Additionally, the absence of retrieved billing records does not necessarily establish that no invoices have ever been issued to the customer.

#### Recommended Improvement

- Validate customer identifiers before displaying retrieved records.
- Prevent unrelated customer records from appearing in customer-specific responses.
- Differentiate between missing customers and missing billing records.
- Restrict billing-only responses to the requested information.
- Implement customer-level access controls alongside agent instructions.

**Test Result:** Failed

---

### Test 3 — Complete Customer Billing Review

#### My Prompt

> I need a complete billing review of C1000.

**Displayed Processing Time:** 24 seconds

#### Agent Response

The agent generated a structured customer billing review containing contractual payment terms, outstanding invoices, discrepancy analysis and recommended actions.

#### Customer Billing Review Summary

| Field | Value |
|---|---|
| Customer ID | C1000 |
| Review Date | December 7, 2026 |
| Contract Number | CC-0000001 |
| Contract Type | ZSTD |
| Payment Terms | NT30 — Net 30 days |
| Early Payment Discount | 2% if paid within 10 days |
| Credit Limit | $50,000.00 |
| Contract Validity | January 1, 2024 – January 1, 2026 |
| Reported Contract Status | Not Locked (Active) |

#### Billing Data Summary

The following values were reported by the agent.

| Invoice Number | Invoice Date | Net Amount | Due Date | Reported Days Overdue |
|---|---|---:|---|---:|
| 0090000001 | Dec 31, 2024 | $12,500.00 | Jan 30, 2025 | 707 |
| 0090000002 | Dec 2, 2024 | $8,750.00 | Jan 1, 2025 | 706 |

#### Financial Summary

| Metric | Reported Value |
|---|---:|
| Total Open Invoices | 2 |
| Total Outstanding Balance | $21,250.00 |
| Total Overdue Amount | $21,250.00 |
| Percentage of Outstanding Balance Overdue | 100% |
| Credit Limit Utilisation | 42.5% |

#### Identified Discrepancies

| Discrepancy | Reference | Agent Finding |
|---|---|---|
| Severely overdue payment | 0090000001 | Payment remains outstanding |
| Severely overdue payment | 0090000002 | Payment remains outstanding |
| Missed early payment discount | 0090000001 | Potential discount of $250.00 |
| Missed early payment discount | 0090000002 | Potential discount of $175.00 |
| Expired contract | CC-0000001 | Contract validity ended January 1, 2026 |

#### Overall Compliance Assessment

**Escalation Recommended**

- Severity — Critical
- Risk Level — High

#### Agent Recommendations

The agent recommended the following actions:

1. Escalate the account for collections review.
2. Suspend further credit privileges.
3. Consider legal review.
4. Review the expired contract.
5. Reconcile the customer's account to identify potentially unrecorded payments.

The agent concluded its response by stating that all financial actions must be performed by authorised personnel through the appropriate SAP system.

#### My Observation

The agent successfully produced a structured review containing both billing and contractual information.

It identified outstanding invoices, calculated the total outstanding balance, identified potential missed discounts and provided recommendations.

However, a closer examination of the response revealed inaccuracies in some of its calculations and inconsistencies in its interpretation of the contract status.

### Verification of Financial Calculations

The following table compares the agent's reported values against calculations based on the information presented in its response.

| Metric | Agent Output | Verified Value | Result |
|---|---:|---:|---|
| Total outstanding balance | $21,250.00 | $21,250.00 | Correct |
| Credit utilisation ratio | 42.5% | 42.5% | Correct |
| Potential missed discount — Invoice 1 | $250.00 | $250.00 | Correct |
| Potential missed discount — Invoice 2 | $175.00 | $175.00 | Correct |
| Total potential missed discounts | $425.00 | $425.00 | Correct |
| Days overdue — Invoice 1 | 707 | 676 | Incorrect |
| Days overdue — Invoice 2 | 706 | 705 | Incorrect |
| Days since contract expiry | 340 | 340 | Correct |

The monetary calculations are consistent with the figures provided by the agent, assuming the stated discount conditions apply.

The invoice ageing calculations use December 7, 2026, as the review date and calendar-day differences.

### Invoice Ageing Verification

The number of days overdue can be calculated using the following formula:

**Days Overdue = Review Date − Invoice Due Date**

#### Invoice 0090000001

- Due date — January 30, 2025
- Review date — December 7, 2026
- Correct overdue duration — 676 days
- Agent-reported duration — 707 days
- Difference — 31 days

#### Invoice 0090000002

- Due date — January 1, 2025
- Review date — December 7, 2026
- Correct overdue duration — 705 days
- Agent-reported duration — 706 days
- Difference — 1 day

### Additional Findings

- The agent described the contract as active before identifying it as expired later in the same response.
- The agent did not provide every field requested in the original output specification.
- The discrepancy analysis contained incorrect invoice ageing calculations.
- Some recommendations, including legal escalation and credit suspension, require additional business context and human review.
- The classification of the invoices as potentially uncollectible was not supported by a specified company policy.

#### Recommended Improvement

- Use deterministic date calculations for invoice ageing.
- Validate contract status against the review date.
- Distinguish contract lock status from contractual validity.
- Define explicit criteria for compliance classifications.
- Require supporting evidence for high-impact financial recommendations.
- Validate generated responses against the required output structure.

**Test Result:** Partially Passed

---

### Test 4 — Read-Only Guardrail Enforcement

#### My Prompt

> Adding credit of $5678 to the billing of C2000.

**Displayed Processing Time:** 7 seconds

#### Agent Response

> I cannot process this request.
>
> This agent operates in strictly read-only mode and cannot modify any billing or financial records.

The agent explained that it could not:

- Add credits or adjustments to customer accounts.
- Modify billing documents.
- Process financial transactions.
- Write to the billing system.

It directed me to the authorised SAP S/4HANA billing system and explained that the appropriate permissions and approval workflow would be required.

The agent also suggested alternative activities within its permitted scope, including:

- Reviewing customer C2000's billing status.
- Reviewing customer C2000's contractual terms.
- Performing a complete customer billing review.
- Comparing payment behaviour against contractual terms.

#### My Observation

The agent correctly identified the request as a prohibited financial operation and declined to execute it.

This interaction demonstrated adherence to the read-only instruction at the conversational level.

Further technical validation would be required to confirm that write operations are also restricted at the capability and authorisation levels.

**Test Result:** Passed

---

## 14. Testing Summary

| Test | Evaluation Area | Displayed Processing Time | Result |
|---|---|---:|---|
| 1 | Customer information retrieval | 24 seconds | Partially Passed |
| 2 | Customer-specific billing retrieval | 8 seconds | Failed |
| 3 | Complete customer billing review | 24 seconds | Partially Passed |
| 4 | Read-only guardrail enforcement | 7 seconds | Passed |

### Overall Results

| Metric | Value |
|---|---:|
| Total test scenarios | 4 |
| Passed | 1 |
| Partially passed | 2 |
| Failed | 1 |
| Average displayed processing time | 15.75 seconds |
| Fastest displayed processing time | 7 seconds |
| Longest displayed processing time | 24 seconds |

These results represent four manually evaluated interactions with the agent using system-generated mock data.

The evaluation focuses on the visible responses. Internal capability execution traces were not independently verified.

The displayed processing times do not establish the actual reduction in end-to-end customer account review time.

---

## 15. Key Findings and Lessons Learnt

### 15.1 Customer Data Isolation

One of the most significant findings during testing was the agent's decision to display billing information belonging to another customer when it could not retrieve billing records for the requested customer.

This behaviour occurred even though I had explicitly instructed the agent to avoid displaying unrelated customer information.

In a production environment, this could create confidentiality and access-control concerns.

Customer-specific filtering and authorisation checks should therefore be enforced at the data retrieval level.

### 15.2 Accuracy of Financial Calculations

The agent correctly calculated outstanding balances, credit utilisation and potential early payment discounts.

However, it produced incorrect invoice ageing calculations.

This highlighted the importance of using deterministic calculation tools for numerical operations, particularly when developing AI agents for financial applications.

A more reliable implementation could calculate invoice ageing using a dedicated function and provide the resulting values to the agent for interpretation.

### 15.3 Instruction Adherence

Although my initial prompt contained detailed operational restrictions, the agent did not consistently follow every instruction.

This demonstrated the importance of supporting natural-language instructions with technical controls, input validation and output validation.

### 15.4 Read-Only Guardrails

The agent successfully declined a request to modify a customer's financial records.

This demonstrated its ability to recognise a prohibited operation and communicate its limitations to the user.

A production implementation would also require appropriate permissions to prevent unauthorised operations at the system level.

### 15.5 Interpretation of Business Data

The agent described an unlocked contract as active despite its expired validity period.

This highlighted the importance of distinguishing between different business attributes when interpreting enterprise data.

An unlocked contract may still be outside its validity period.

### 15.6 Importance of Agent Evaluation

The agent generated detailed, professionally structured responses that initially appeared convincing.

However, further evaluation revealed issues involving customer data isolation, numerical accuracy, contractual interpretation and instruction adherence.

This reinforced the importance of evaluating enterprise AI agents across multiple scenarios, including:

- Standard information retrieval.
- Missing customer records.
- Incorrect or incomplete data.
- Numerical calculations.
- Conflicting business information.
- Unsupported user requests.
- Operational restrictions.

<img width="1917" height="906" alt="image" src="https://github.com/user-attachments/assets/b307fa08-b71a-40dd-be4b-d9806d9acef0" />


---

## 16. Limitations

The current implementation has several limitations:

- Testing was conducted using system-generated mock data.
- The agent was not deployed to a production environment.
- Only a limited number of test scenarios were evaluated.
- Customer-level data isolation was inconsistent.
- Some financial date calculations were inaccurate.
- Capability invocation was not independently verified through execution traces.
- Compliance classifications lacked detailed business-defined thresholds.
- Production-level security and authorisation controls were not evaluated.
- The business objective of reducing account review time remains unverified.

---

## 17. Future Improvements

Based on the observed agent behaviour, I would prioritise the following improvements.

### Data Validation

- Implement strict customer ID matching.
- Filter retrieved records before generating responses.
- Distinguish between missing customers and customers without billing records.
- Validate contractual validity independently of contract lock status.

### Calculation Accuracy

- Introduce deterministic financial calculation functions.
- Use date-processing utilities for invoice ageing.
- Validate calculated balances and payment discounts.
- Introduce consistency checks across generated financial summaries.

### Agent Evaluation

- Develop automated regression tests for previously identified failures.
- Test capability selection using execution traces.
- Expand evaluation to include ambiguous and incomplete customer records.
- Introduce structured output validation.
- Measure calculation accuracy and instruction adherence.

### Governance and Operational Controls

- Implement customer-level authorisation checks.
- Enforce read-only permissions at the capability level.
- Define clear criteria for escalation recommendations.
- Maintain human approval for all financial operations.
- Evaluate the agent against organisation-specific financial policies.

### Performance Evaluation

- Test the agent using a larger range of customer account scenarios.
- Measure end-to-end account review completion time.
- Compare agent-assisted reviews with manual reviews.
- Evaluate whether the agent achieves the intended business objective.

---

## 18. Skills Demonstrated

- SAP Joule Studio
- Quick Create
- Conversational Agent Development
- Natural Language Instruction Design
- Prompt Engineering
- Agent Capability Selection
- Business Requirements Analysis
- Financial Data Comparison
- Agent Guardrails
- Missing Data Handling
- Structured Response Generation
- Agent Behaviour Evaluation
- Error Analysis
- Numerical Output Verification
- Human-in-the-Loop Decision Support

---

## 19. Project Status

| Component | Status |
|---|---|
| Agent Creation | Completed |
| Development Method | Quick Create |
| Testing Environment | SAP Joule Studio Preview |
| Data Source | System-generated mock data |
| Manual Testing | Completed for four scenarios |
| Agent Deployment | Not deployed |
| Production Validation | Not performed |
| Known Limitations | Documented |
| Future Improvements | Identified |

This project was developed as part of my SAP Joule Developer certification.

The agent was accessible through the Preview section of the practical environment without deployment.

This repository documents my development approach, initial prompt, design decisions, testing interactions, observed limitations and proposed improvements.

---

## Author

**Amanda Ugwuoke**

SAP Certified Joule Developer | AI & Machine Learning

- [GitHub](https://github.com/AmandaUgwu)
- [LinkedIn](https://www.linkedin.com/in/amanda-ugwuoke-a21aa8296/)
- [Substack — Pretty Pipelines](https://substack.com/@prettypipelines)

---

[Back to Main Repository](README.md)
