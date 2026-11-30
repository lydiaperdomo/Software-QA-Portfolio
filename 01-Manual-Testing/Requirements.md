
# Sauce Demo — Inferred Functional Requirements

## 1. Purpose

This document identifies the expected functional
behavior of the Sauce Demo application to support
manual software testing and test case development.

## 2. Requirements Source

The requirements documented below are inferred
from application exploration, observed functionality,
and standard e-commerce business practices.

No official business requirements document (BRD)
or software requirements specification (SRS) was
provided.

These requirements represent testing assumptions
and have not been formally validated or approved
by application stakeholders.

## 3. Functional Requirements

| ID | Inferred Requirement | Source | Risk |
|---|---|---|---|
| REQ-001 | Valid users shall be able to authenticate. | Inferred | High |
| REQ-002 | Invalid credentials shall be rejected. | Inferred | High |
| REQ-003 | Locked-out users shall be denied access. | Inferred | High |
| REQ-004 | Product inventory shall be displayed after login. | Inferred | High |
| REQ-005 | Users shall be able to add products to the cart. | Inferred | High |
| REQ-006 | Users shall be able to remove products from the cart. | Inferred | Medium |
| REQ-007 | Cart contents shall accurately reflect selected products. | Inferred | High |
| REQ-008 | Checkout shall validate required fields. | Inferred | High |
| REQ-009 | Order calculations shall be accurate. | Inferred | High |
| REQ-010 | Users shall be able to complete a purchase. | Inferred | High |
| REQ-011 | Users shall be able to sort products. | Inferred | Medium |
| REQ-012 | Users shall be able to log out. | Inferred | High |

## 4. Limitations

Any deviation from these inferred requirements
will be investigated as a potential defect rather
than automatically classified as a confirmed defect.

## 5. Project Classification

Independent software QA portfolio project.
```

## Why we use the word "shall"

In professional requirements documentation, **shall** is commonly used to describe an expected or mandatory system behavior.

| Informal wording | Professional requirement |
|---|---|
| Users can log in. | The system shall allow valid users to authenticate. |
| The cart shows products. | The system shall display all products added to the cart. |
| You can't leave fields empty. | The system shall validate required checkout fields. |

## Understanding requirements sources

In a professional QA environment, requirements can come from several sources.

| Source | Example |
|---|---|
| Documented | Official business requirements document |
| Stakeholder | Product owner confirms expected behavior |
| User story | Acceptance criteria documented in Jira |
| Inferred | Expected behavior identified through exploration |
| Regulatory | HIPAA or other applicable regulatory requirements |

For this project, we're using **inferred requirements** because we don't have official specifications.

## Your independent exercise

Before committing the file, identify two additional requirements yourself:

- `REQ-013`
- `REQ-014`

Explore the application and look at features such as product sorting, product details, checkout cancellation or the navigation menu.

Try writing these without my assistance first. This will help you practice **test analysis**, which is an important ISTQB concept.

## Save to GitHub

**Filename:** `01-Manual-Testing/Requirements.md`

**Commit message:**
`Document inferred functional requirements and product risks`

💡 **Professional QA tip:** Just because an application behaves differently from what you expect does not automatically mean it contains a defect. You must first establish what the correct behavior should be. This distinction is particularly important when working with incomplete requirements.
