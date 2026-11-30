---
case: case-235-en-open-source
language: en
invented: true
---

# Policy on the Use of Open-Source Software

## Purpose and scope

This policy sets the rules under which open-source components enter the software of the Organisation.
It applies to every Developer, every Team Lead and the Legal Counsel.
It covers all software that Developers write for the Organisation.
It does not cover the publication of the Organisation's own code under an open-source licence.
No role may grant an exception to this policy.

## Definitions

A component is any open-source library, tool or code fragment, and each dependency that a component brings with it is a separate component.
A product is software that the Organisation delivers to customers or operates for customers, and its payroll and accounting software.
An internal tool is any other software that Developers write for the Organisation.
The Licence Register is the list in which the Legal Counsel records each licence by name and by licence type.
The Component Inventory is the record, kept per team, of every component in use and of every addition request.
A working day is a day on which the Organisation's offices are open.

## Approved licence types

The Licence Register assigns each licence to exactly one of three licence types.

- A permissive licence requires only that the copyright notice and the licence text are kept.
- A file-level reciprocal licence requires the publication of changes made to the component's own files and of nothing else.
- A strong reciprocal licence is any other licence, such as one that requires the publication of the source code of the whole software that includes the component.

A licence that is not in the Licence Register is an unclassified licence.

A component under a permissive licence may be added to a product or an internal tool with the approval of the Team Lead.
A component under a file-level reciprocal licence may be added to a product or an internal tool with the approval of the Team Lead, provided that its files stay unchanged.
If the Developer intends to change the files of such a component, the approval of the Legal Counsel is required in addition to the approval of the Team Lead.
A component under a strong reciprocal licence may be added to an internal tool with the approval of both the Team Lead and the Legal Counsel.
A component under a strong reciprocal licence must not be added to a product.
A component must not be added to any software while its licence is unclassified or if it has no licence.

## Duties of the Developer

Before adding a component, the Developer looks up the licence of the component in the Licence Register.
If a licence is unclassified, the Developer sends a classification request to the Legal Counsel.
The Developer submits, for each component, an addition request in the Component Inventory that states the component's name, version and licence, the software that will include it, and whether its files will be changed.
The Developer adds the component only after every approval required by the section "Approved licence types" is recorded in the Component Inventory.
The Developer keeps the copyright notice and the licence text of every component that the Developer adds.
Before moving to a new version of a component, the Developer checks the licence of that version.
If the licence is the same, the Developer moves and updates the version in the Component Inventory within 2 working days of the move.
If the licence is different, the Developer submits a new addition request and moves only after every approval required by the section "Approved licence types" is recorded in the Component Inventory.

## Duties of the Team Lead

The Team Lead approves or refuses each addition request of the team within 5 working days of its submission.
The Team Lead approves a request only if it is complete and the licence type allows the addition under the section "Approved licence types".
The Team Lead records the decision, and the reason for a refusal, in the Component Inventory.
Where the approval of the Legal Counsel is also required, the Team Lead forwards the approved request to the Legal Counsel within 1 working day of approving it.
Within the first 10 working days of each quarter, the Team Lead compares the team's Component Inventory with the components in the team's repositories.
If the Team Lead finds a component that has no approved addition request, the Team Lead assigns a Developer, who submits an addition request within 2 working days of the assignment.
If that request is refused, the assigned Developer removes the component within 10 working days of the refusal.
When a Team Lead wishes to add a component, the Team Lead acts as a Developer, and the Head of Engineering performs the duties of the Team Lead for that request.

## Duties of the Legal Counsel

The Legal Counsel maintains the Licence Register.
The Legal Counsel enters a licence in the Licence Register within 10 working days of receiving a classification request and informs the requesting Developer on the day of entry.
The Legal Counsel approves or refuses each forwarded addition request within 5 working days of receiving it.
The Legal Counsel records the decision, and the reason for a refusal, in the Component Inventory.
An approval or a refusal takes effect on being recorded in the Component Inventory.
