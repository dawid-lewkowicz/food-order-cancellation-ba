# Food Order Cancellation: Business Analysis Documentation

**Tools used:** Camunda Modeler (BPMN 2.0), draw.io (UML use case diagram), Gherkin (acceptance criteria), Markdown, Git and GitHub

## Table of contents

1. [Project overview](#project-overview)
2. [Problem](#problem)
3. [Context](#context)
4. [Stakeholders](#stakeholders)
5. [Business rules](#business-rules)
6. [Scope](#scope)
7. [Order statuses](#order-statuses)
8. [AS-IS process](#as-is-process)
9. [TO-BE process](#to-be-process)
10. [Use case diagram](#use-case-diagram)
11. [Functional requirements](#functional-requirements)
12. [Non-functional requirements](#non-functional-requirements)
13. [User stories with acceptance criteria](#user-stories-with-acceptance-criteria)
14. [Assumptions](#assumptions)
15. [Author](#author)

## Project overview

This case study analyses how customers cancel online-paid orders in FoodApp, a fictional food-delivery marketplace. It defines when an order can be cancelled and how much money the customer gets back. It also models the cancellation process before and after the proposed changes. The deliverables are business rules, order and refund statuses, AS-IS and TO-BE process diagrams (BPMN), a use case diagram (UML), requirements and user stories with acceptance criteria written in Gherkin.

> **Scenario note:** FoodApp, its current (AS-IS) process and its business rules are fictional and were created for this case study. The AS-IS scenario is defined by assumptions, most importantly that the FoodApp customer app has no easily accessible cancellation option.

## Problem

**Current situation:** The customer app has no self-service cancellation and no fixed cancellation rules. Every cancellation request is handled manually by customer support, and agents check order status and decide on cancellation and refunds case by case, so similar cases can end with different outcomes.

**Impact on customers:** While the request waits for an available customer support agent, the restaurant may start preparing the order, which makes the refund smaller or cancellation impossible. Customers cannot quickly see whether they can cancel or how much they will get back, and refunds depend on an agent triggering them manually.

**Impact on FoodApp and partners:** Routine cancellations take up customer support capacity that complex issues need. Restaurants and couriers are notified last, which leads to wasted food and lost preparation and delivery time.

## Context

**Business context:** FoodApp is a three-sided marketplace where customers order from many restaurants in one app and FoodApp couriers deliver the food. A cancellation costs every party something: the customer loses money or the meal, the restaurant loses food and kitchen time, the courier loses a trip, and the platform loses commission and handles support tickets. The proposed cancellation policy (TO-BE) balances these losses: the customer gets a full refund before preparation, a partial refund during preparation, and cannot cancel once the food is ready (see [Business rules](#business-rules)).

**Business perspective:** The analysis is written for FoodApp's product team, which owns the customer app and the order flow.

**Payment methods:** Online (via payment gateway). Cash on delivery exists on the platform but is out of scope for this project.

**Systems involved:** Customer app, restaurant panel, courier app, customer support tool, payment gateway.

**Scenario basis:** The AS-IS process is fictional and defined by the assumptions listed in [Assumptions](#assumptions).

## Stakeholders

| Stakeholder | Role in the process | Interest | Impact of a cancellation |
| --- | --- | --- | --- |
| Customer | Places the order, requests the cancellation, receives the refund | Cancel easily and know the refund amount before confirming | Loses part of the money (during preparation) or cannot cancel (after preparation) |
| Restaurant | Accepts and prepares the order, receives the cancellation notification | Not to lose money on food that was already being prepared | Loses food and kitchen time |
| Courier | Picks up and delivers the order, receives the cancellation notification if already assigned | Not to waste time on a trip for a cancelled order | Loses a trip and earning time (if assigned) |
| Customer support | AS-IS: handles every cancellation manually via chat. TO-BE: views cancellation and refund details, handles failed refunds | Few cancellation-related tickets and clear refund information | More tickets when refunds fail or rules are unclear |
| FoodApp product team | Owns the customer app and the order flow; recipient of this analysis | Clear cancellation rules that reduce disputes and support load | Lost commission and customer trust when cancellation is handled badly |

## Business rules

Proposed rules (TO-BE) explaining when cancellation is possible and whether the money is refunded for online-paid orders.

| ID | Phase | Cancellation | Refund |
| --- | --- | --- | --- |
| BR-01 | Before preparation | Possible | 100% of the order value |
| BR-02 | During preparation | Possible | 50% of the food value + 100% of the delivery fee |
| BR-03 | Ready for pickup | Not possible | – |
| BR-04 | During delivery | Not possible | – |
| BR-05 | Delivered | Not possible | – |

| ID | Rule |
| --- | --- |
| BR-06 | The refund amount shown to the customer is guaranteed for 2 minutes from the moment it is displayed. The quote is valid if the system receives the customer's confirmation no later than 2 minutes after the amount is displayed. If the customer confirms the cancellation within this time, the order is cancelled and this amount is refunded, even if the order status changes in the meantime, including a change to a status in which cancellation is not possible. If the quote has expired, the system recalculates the refund from the current order status and shows it again for a new decision. Once the cancellation is confirmed, the order is locked and the restaurant can no longer start preparing it. |
| BR-07 | The customer must select exactly one cancellation reason from a fixed list before confirming the cancellation (collecting data for analytics). |

### Cancellation reasons (BR-07)

1. Ordered by mistake
2. Wrong address or items in the order
3. Waiting too long
4. Changed my mind
5. Found a better option
6. Other

## Scope

**In scope:**

- Cancellation rules for online-paid orders
- Showing the customer a refund amount that is guaranteed for 2 minutes, and recalculating it when the quote expires
- Capturing the cancellation reason
- Notifying the restaurant (and the courier, if assigned) about the cancellation
- Full and partial refunds of cancelled orders through the payment gateway
- Confirming the cancellation and refund status to the customer
- Handling failed refunds by customer support (when the payment gateway rejects the refund or does not confirm it within 5 minutes)

**Out of scope:**

- Cancellation by the restaurant or courier
- Automatic cancellation by the system when the restaurant does not confirm the order
- Cancellation of cash-on-delivery orders (highly dependent on the refusal-at-door process)
- Partial cancellation (single items)
- Refund rate depending on how long preparation has lasted
- Settlement with the restaurant for orders cancelled during preparation, including food prepared within the quote validity window
- Abuse of cancellations

## Order statuses

Order statuses used in the business rules and user stories. An order is created only after successful payment.

| Status | Phase | Cancellation rule |
| --- | --- | --- |
| Waiting for confirmation | Before preparation | BR-01 (100% refund) |
| Accepted | Before preparation | BR-01 (100% refund) |
| Preparing | During preparation | BR-02 (50% food and 100% delivery refund) |
| Ready for pickup | Ready for pickup | BR-03 (cancellation not possible) |
| In delivery | During delivery | BR-04 (cancellation not possible) |
| Delivered | Delivered | BR-05 (cancellation not possible) |
| Cancelled | – (end status) | – |

### Refund status

Refund statuses are introduced in the TO-BE process. The refund of a cancelled order is tracked separately from the order status.

| Refund status | Meaning |
| --- | --- |
| Pending | Refund initiated, not confirmed by the payment gateway yet |
| Completed | Payment gateway confirmed the refund, either directly or after customer support resolved a failed refund |
| Failed | Payment gateway rejected the refund or did not confirm it within 5 minutes; the case goes to customer support |

## AS-IS process

![AS-IS process](diagrams/as_is.png)

Diagram source: [diagrams/as_is.bpmn](diagrams/as_is.bpmn)

The current cancellation process is entirely handled by customer support:

1. The customer contacts customer support via chat to request cancellation.
2. An agent checks the order status and cancellation possibility.
3. If cancellation is possible, the agent decides the refund amount and presents it to the customer.
4. If the customer accepts, the agent handles the cancellation, notifies the relevant partners and initiates the refund manually.
5. The customer is informed about the outcome.

### Pain points

The same IDs are used in the annotations of the AS-IS diagram.

| ID | Pain point | Who is affected | Basis |
| --- | --- | --- | --- |
| PP-01 | The app has no cancellation option; the customer has to contact customer support via chat | Customer, customer support | Task "Contact customer support via chat and request cancellation" |
| PP-02 | The customer waits in the support queue; meanwhile the order may move into preparation, so cancellation may become more expensive or impossible | Customer, restaurant | Flow between the customer's request and "Check order status and cancellation possibility" |
| PP-03 | The customer does not know whether cancellation is possible until an agent checks the order | Customer | Task "Check the order status and cancellation possibility" |
| PP-04 | The customer does not know the refund amount until an agent presents it | Customer | Task "Decide the refund amount and present it to the customer" |
| PP-05 | Refund amounts are decided case by case, so customers in the same situation can get different outcomes | Customer, customer support, FoodApp product team | Task "Decide the refund amount and present it to the customer" |
| PP-06 | Support contacts the restaurant and the courier one by one and waits for each confirmation, so the restaurant and the courier learn about the cancellation late | Customer support, restaurant, courier | Tasks "Inform the restaurant about the cancelled order" to "Abandon the delivery and confirm to the support" |

## TO-BE process

![TO-BE process](diagrams/to_be.png)

Diagram source: [diagrams/to_be.bpmn](diagrams/to_be.bpmn)

In the proposed process, the customer cancels the order in the app and the FoodApp system applies the business rules:

1. The customer selects "Cancel order" in the app, and the system checks whether the order can be cancelled.
2. If it can, the system shows the refund amount, guaranteed for 2 minutes.
3. The customer selects a cancellation reason and accepts the refund amount.
4. The system locks the order, notifies the restaurant and the courier, and sends the refund request to the payment gateway.
5. The customer is informed about the refund; failed refunds go to customer support.

### Changes vs AS-IS

| Pain point ID | Change in TO-BE |
| --- | --- |
| PP-01 (no cancellation option) | Self-service cancellation: the customer selects "Cancel order" in the order details |
| PP-02 (waiting in the queue) | No support queue: the system checks the order status immediately, the quote is guaranteed for 2 minutes, and the order is locked as soon as the customer confirms, so it cannot move into preparation afterwards |
| PP-03 (no accessible cancellation possibility info) | The system tells the customer immediately whether the order can be cancelled |
| PP-04 (no accessible refund amount info) | The refund amount is calculated from the rules and shown in the app right after the customer selects "Cancel order", without waiting for a customer support agent |
| PP-05 (no fixed refund amount rules) | Cancellation and refunds follow fixed rules applied by the system instead of case-by-case decisions |
| PP-06 (waiting for all confirmations) | The restaurant and the courier are notified automatically and in parallel right after the order is locked; the refund does not wait for their actions |
| – | Refunds are tracked (Pending, Completed, Failed), and only failed refunds reach customer support |
| – | Each cancellation records a reason for analysis |

## Use case diagram

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/use_case_dark.png">
  <img alt="Use case diagram" src="diagrams/use_case_light.png">
</picture>

Diagram source: [diagrams/use_case.drawio](diagrams/use_case.drawio)

## Functional requirements

| ID | Requirement |
| --- | --- |
| FR-01 | When the customer requests to cancel an order in the customer app, the system shall check whether the order can be cancelled according to the business rules. |
| FR-02 | If the order cannot be cancelled, the system shall reject the request and inform the customer why. |
| FR-03 | If the order can be cancelled, the system shall display the refund amount that is guaranteed for 2 minutes. |
| FR-04 | The system shall require the customer to select exactly one cancellation reason from a fixed list before confirming the cancellation, and shall save the selected reason with the cancelled order. |
| FR-05 | If the system receives the customer's confirmation within 2 minutes of displaying the refund amount, the system shall lock the order and change its status to "Cancelled". |
| FR-06 | When the order is cancelled, the system shall confirm to the customer in the customer app the cancellation, the guaranteed refund amount and the refund status "Pending". |
| FR-07 | If the system receives the customer's confirmation after the quote has expired, it shall check again whether the order can be cancelled. If it can, the system shall display a new refund amount, guaranteed for 2 minutes, and require the customer to confirm it before cancelling the order. Otherwise, it shall inform the customer why the order can no longer be cancelled. |
| FR-08 | If the customer declines the cancellation, the system shall inform the customer that the order stays active. If the customer declines or the quote expires without confirmation, the system shall allow normal order processing to continue. |
| FR-09 | When the order is cancelled, the system shall initiate a refund of the guaranteed amount through the payment gateway and set the refund status to "Pending". |
| FR-10 | When the order is cancelled, the system shall notify the restaurant about the cancellation in the restaurant panel. |
| FR-11 | When the order is cancelled and a courier is assigned, the system shall notify the courier about the cancellation in the courier app. |
| FR-12 | When the payment gateway confirms the refund, the system shall set the refund status to "Completed" and inform the customer that the refund has been completed. |
| FR-13 | If the payment gateway rejects the refund or does not respond within 5 minutes of the refund request, the system shall set the refund status to "Failed". |
| FR-14 | When the refund status changes to "Failed", the system shall inform the customer that the refund is delayed. |
| FR-15 | When the refund status changes to "Failed", the system shall create a case for customer support in the customer support tool with the order and refund details. |
| FR-16 | When customer support confirms that the payment gateway has completed a failed refund, the system shall set the refund status to "Completed" and inform the customer that the refund has been completed. |
| FR-17 | The system shall allow customer support to view the cancellation details of cancelled orders in the customer support tool: order status, cancellation reason, refund amount and refund status. |

## Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Performance | The system shall show the customer whether the order can be cancelled, and the refund amount if it can, within 2 seconds of the request in 95% of cases. |
| NFR-02 | Performance | The system shall deliver the cancellation notification to the restaurant panel and, if a courier is assigned, to the courier app within 10 seconds of the cancellation in 99% of cases. |
| NFR-03 | Performance | The system shall send the refund request to the payment gateway within 5 seconds of the cancellation in 95% of cases. |
| NFR-04 | Data consistency | The system shall decide whether a quote is valid by the server time at which it receives the customer's confirmation, not the time on the customer's device. It shall process a cancellation confirmation and an order status change for the same order one at a time, so a status update cannot move a cancelled order to "Preparing" or a later status. |
| NFR-05 | Reliability | The system shall not lose a refund request: every order with the status "Cancelled" shall have a refund status. If sending the refund request fails, the system shall retry it without creating duplicate refunds; if sending still fails within 5 minutes of the cancellation, the system shall set the refund status to "Failed". |
| NFR-06 | Availability | The cancellation function shall be available 99.5% of the time each month. |
| NFR-07 | Security | Customers shall view and cancel only their own orders. Only authenticated customer support agents with the required permissions shall view cancellation details or resolve failed refunds in the customer support tool. |
| NFR-08 | Auditability | The system shall log every change of order status and refund status with the time and who or what made the change. |

## User stories with acceptance criteria

**User story 1:** As a customer, I want to cancel my order directly in the app, so that I don't have to wait for an available customer support agent.

**Acceptance criteria**

```gherkin
Scenario: Customer confirms the cancellation
  Given the order status is "Accepted"
  And the customer has selected "Cancel order" and a cancellation reason in the customer app
  And the refund amount is displayed
  When the customer confirms the cancellation within 2 minutes
  Then the order status changes to "Cancelled"

Scenario: Customer declines the cancellation
  Given the order status is "Accepted"
  And the customer has selected "Cancel order" and a cancellation reason in the customer app
  And the refund amount is displayed
  When the customer declines the cancellation
  Then the order status stays "Accepted"
  And the customer is informed that the order stays active
  And the restaurant and the courier are not notified
  And no refund is initiated

Scenario: Customer does not confirm the cancellation within 2 minutes
  Given the order status is "Accepted"
  And the customer has selected "Cancel order" and a cancellation reason in the customer app
  And the refund amount is displayed
  When 2 minutes pass since the refund amount was displayed without the customer's confirmation
  Then the order status stays "Accepted"
  And the restaurant and the courier are not notified
  And no refund is initiated
```

**User story 2:** As a customer, I want to see immediately whether I can cancel my order and how much I will get back, so that I can decide whether to cancel or not.

**Acceptance criteria**

```gherkin
Scenario Outline: Order cannot be cancelled
  Given the order status is "<status>"
  When the customer selects "Cancel order" in the customer app
  Then the customer is informed that the order cannot be cancelled because its status is "<status>"
  And the order status stays "<status>"

  Examples:
    | status           |
    | Ready for pickup |
    | In delivery      |
    | Delivered        |

Scenario Outline: Order can be cancelled and the refund amount depends on the order status
  Given the order status is "<status>"
  And the order has a food value of 50.00 PLN and a delivery fee of 10.00 PLN
  When the customer selects "Cancel order" in the customer app
  Then the refund amount of <refund> PLN is displayed
  And the customer is informed that the refund amount is guaranteed for 2 minutes
  And the customer can confirm or decline the cancellation

  Examples:
    | status                   | refund |
    | Waiting for confirmation | 60.00  |
    | Accepted                 | 60.00  |
    | Preparing                | 35.00  |
```

**User story 3:** As a customer, I want the refund amount to stay valid for 2 minutes, so that I know exactly how much I will get back if I confirm in time.

**Acceptance criteria**

```gherkin
Scenario: Customer confirms within 2 minutes after the order status has changed
  Given the order has a food value of 50.00 PLN and a delivery fee of 10.00 PLN
  And the refund amount of 60.00 PLN was displayed while the order status was "Accepted"
  And the customer has selected a cancellation reason
  And the order status has changed to "Preparing"
  When the customer confirms the cancellation within 2 minutes of the refund amount being displayed
  Then the order status changes to "Cancelled"
  And a refund of 60.00 PLN is initiated

Scenario: Order becomes ready for pickup while the refund amount is guaranteed
  Given the order has a food value of 50.00 PLN and a delivery fee of 10.00 PLN
  And the refund amount of 35.00 PLN was displayed while the order status was "Preparing"
  And the customer has selected a cancellation reason
  And the order status has changed to "Ready for pickup"
  When the customer confirms the cancellation within 2 minutes of the refund amount being displayed
  Then the order status changes to "Cancelled"
  And a refund of 35.00 PLN is initiated

Scenario: Customer confirms after 2 minutes and the order can still be cancelled
  Given the order has a food value of 50.00 PLN and a delivery fee of 10.00 PLN
  And the refund amount of 60.00 PLN was displayed more than 2 minutes ago
  And the customer has selected a cancellation reason
  And the order status is "Preparing"
  When the customer confirms the cancellation
  Then the order status stays "Preparing"
  And a new refund amount of 35.00 PLN is displayed
  And the customer can confirm or decline the new refund amount

Scenario: Customer confirms after 2 minutes and the order cannot be cancelled
  Given the refund amount was displayed more than 2 minutes ago
  And the order status is "Ready for pickup"
  When the customer confirms the cancellation
  Then the customer is informed that the order cannot be cancelled because its status is "Ready for pickup"
  And the order status stays "Ready for pickup"
```

**User story 4:** As a customer, I want to know that my order is cancelled and what is happening with my refund, so that I don't have to contact customer support to check it.

**Acceptance criteria**

```gherkin
Scenario: Customer is informed about the cancellation
  Given the customer has confirmed the cancellation within 2 minutes
  When the order status changes to "Cancelled"
  Then the customer is informed in the customer app that the order is cancelled
  And the customer sees the refund amount and the refund status "Pending"

Scenario: Customer is informed about a completed refund
  Given the order status is "Cancelled"
  And the refund status is "Pending"
  When the payment gateway confirms the refund
  Then the refund status changes to "Completed"
  And the customer is informed that the refund has been completed
  And no case is created in the customer support tool

Scenario: Customer is informed about a delayed refund
  Given the order status is "Cancelled"
  And the refund status is "Pending"
  When the refund status changes to "Failed"
  Then the customer is informed that the refund is delayed
```

**User story 5:** As a restaurant staff member, I want to be notified as soon as an order is cancelled, so that I can avoid starting or continuing work on it.

**Acceptance criteria**

```gherkin
Scenario: Restaurant is notified when an accepted order is cancelled
  Given the order status is "Accepted"
  When the order status changes to "Cancelled"
  Then the restaurant is notified about the cancellation in the restaurant panel

Scenario: Restaurant is notified when an order is cancelled during preparation
  Given the order status is "Preparing"
  When the order status changes to "Cancelled"
  Then the restaurant is notified about the cancellation in the restaurant panel

Scenario: Restaurant cannot start preparing a cancelled order
  Given the order status is "Cancelled"
  When the restaurant tries to change the order status to "Preparing"
  Then the status change is rejected
  And the order status stays "Cancelled"
```

**User story 6:** As a courier, I want to be notified as soon as an order assigned to me is cancelled, so that I can avoid an unnecessary trip to the restaurant.

**Acceptance criteria**

```gherkin
Scenario: Courier is notified when an assigned order is cancelled
  Given a courier is assigned to the order
  When the order status changes to "Cancelled"
  Then the courier is notified about the cancellation in the courier app

Scenario: No courier is notified when no courier is assigned
  Given no courier is assigned to the order
  When the order status changes to "Cancelled"
  Then no courier is notified about the cancellation
```

**User story 7:** As a customer support agent, I want only failed refunds to reach me, together with the order and refund details, so that I can resolve them quickly.

**Acceptance criteria**

```gherkin
Scenario: Payment gateway rejects the refund
  Given the order status is "Cancelled"
  And the refund status is "Pending"
  When the payment gateway rejects the refund
  Then the refund status changes to "Failed"
  And a case with the order and refund details is created in the customer support tool

Scenario: Payment gateway does not respond within 5 minutes
  Given the order status is "Cancelled"
  And the refund status is "Pending"
  When the payment gateway does not respond within 5 minutes of the refund request
  Then the refund status changes to "Failed"
  And a case with the order and refund details is created in the customer support tool

Scenario: Customer support resolves a failed refund
  Given the refund status is "Failed"
  And a case for the refund exists in the customer support tool
  When the customer support agent confirms that the payment gateway has completed the refund
  Then the refund status changes to "Completed"
  And the customer is informed that the refund has been completed

Scenario: Customer support views the details of a cancelled order
  Given the order status is "Cancelled"
  And the cancellation reason is "Waiting too long"
  And the refund amount is 60.00 PLN
  And the refund status is "Pending"
  When the customer support agent opens the order in the customer support tool
  Then the agent sees the order status "Cancelled", the cancellation reason "Waiting too long", the refund amount of 60.00 PLN and the refund status "Pending"
```

**User story 8:** As a member of the FoodApp product team, I want to collect cancellation reasons, so that I can identify the most common causes of order cancellations and improve the ordering experience.

**Acceptance criteria**

```gherkin
Scenario: Customer confirms the cancellation without selecting a reason
  Given the order status is "Accepted"
  And the customer has selected "Cancel order" in the customer app
  And the customer has not selected a cancellation reason
  When the customer confirms the cancellation
  Then the customer is informed that selecting a cancellation reason is required
  And the order status stays "Accepted"

Scenario: Selected reason is saved with the cancelled order
  Given the order status is "Accepted"
  And the customer has selected "Cancel order" in the customer app
  And the customer has selected the cancellation reason "Waiting too long"
  When the customer confirms the cancellation within 2 minutes
  Then the order status changes to "Cancelled"
  And the reason "Waiting too long" is saved with the cancelled order
```

## Assumptions

| ID | Assumption |
| --- | --- |
| A-01 | The 50% refund rate is a simplified flat rate. A real platform would set it based on cost data. |
| A-02 | The payment gateway confirms or rejects a refund within 5 minutes. If there is no answer after 5 minutes, the refund is marked as Failed and passed to customer support. The time for the money to reach the customer's account after confirmation depends on the bank and is outside of FoodApp's control. |
| A-03 | An order is created only after the online payment is successful, so no order waits for payment confirmation. |
| A-04 | In the current (AS-IS) process, the FoodApp customer app has no easily accessible cancellation option for customers. |
| A-05 | In the AS-IS process, customer support decides case by case whether an order can be cancelled and how much is refunded; there are no fixed cancellation or refund rules. |
| A-06 | In the AS-IS process, customer support contacts the restaurant and the courier manually, one at a time, and continues only after each of them confirms. |
| A-07 | The 2-minute validity of the refund quote is a simplified value: long enough for the customer to decide, short enough to limit the restaurant's risk. |
| A-08 | If the restaurant starts preparing the order while a refund quote is still valid, FoodApp bears the cost of the prepared food; the settlement with the restaurant is out of scope. |

## Author

Authored by Dawid Lewkowicz
