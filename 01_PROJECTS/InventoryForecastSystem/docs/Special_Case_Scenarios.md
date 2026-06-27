\# Special Case Scenario: Inventory Risk Status vs Reorder Required



\## Purpose



This section documents a business scenario where Inventory Risk Status and Reorder Required may produce different outcomes. This behavior is expected and reflects real-world inventory planning conditions.



\---



\## Background



The Inventory Forecast \& Replenishment Monitoring System calculates two independent indicators:



\### Inventory Risk Status



Purpose:



Determine the operational urgency of an inventory item.



Calculation Inputs:



\* Days Remaining

\* Lead Time Days



Current Formula Logic:



Critical Risk



\* Days Remaining <= Lead Time Days



High Risk



\* Days Remaining <= Lead Time Days × 1.5



Medium Risk



\* Days Remaining <= Lead Time Days × 2



Low Risk



\* Days Remaining > Lead Time Days × 2



\---



\### Reorder Required



Purpose:



Determine whether replenishment action should be taken.



Calculation Inputs:



\* Current Stock On Hand

\* Reorder Point



Formula Logic:



Reorder Required = YES



\* Current Stock On Hand <= Reorder Point



Reorder Required = NO



\* Current Stock On Hand > Reorder Point



\---



\## Special Scenario



Inventory Risk Status and Reorder Required evaluate different business conditions.



As a result, the outputs may not always align.



Example:



| Metric                | Value         |

| --------------------- | ------------- |

| Current Stock On Hand | 120           |

| Average Daily Sales   | 15            |

| Lead Time Days        | 10            |

| Safety Stock          | 20            |

| Days Remaining        | 8             |

| Reorder Point         | 170           |

| Inventory Risk Status | Critical Risk |

| Reorder Required      | YES           |



The item is considered Critical Risk because Days Remaining is lower than Lead Time Days.



The item is also flagged for replenishment because Current Stock is below Reorder Point.



\---



Additional Example:



| Metric                | Value    |

| --------------------- | -------- |

| Current Stock On Hand | 300      |

| Average Daily Sales   | 10       |

| Lead Time Days        | 10       |

| Safety Stock          | 20       |

| Days Remaining        | 30       |

| Reorder Point         | 120      |

| Inventory Risk Status | Low Risk |

| Reorder Required      | NO       |



The item has sufficient inventory coverage and does not require replenishment.



\---



\## Business Interpretation



Inventory Risk Status answers:



"How urgent is this inventory situation?"



Reorder Required answers:



"Should purchasing take action now?"



These indicators support different business decisions and should not be treated as interchangeable.



\---



\## Purchasing Department Guidance



For replenishment decisions:



Primary Indicator:



\* Reorder Required



Secondary Indicator:



\* Inventory Risk Status



Purchasing teams should prioritize Reorder Required when determining whether a purchase order should be created.



Inventory Risk Status should be used for:



\* Monitoring

\* Escalation

\* Management reporting

\* Inventory health dashboards



\---



\## Workflow Behavior



The Phase 1 n8n automation uses:



Reorder Required = YES



as the trigger condition for:



\* Inventory Alert Reports

\* Google Sheet Generation

\* Email Notifications

\* Purchase Recommendation Review



The workflow does not trigger based solely on Inventory Risk Status.



This design prevents unnecessary purchasing actions while still highlighting operational risk conditions.



\---



\## Lessons Learned During QA Validation



During dataset validation, a discrepancy was identified between:



\* Risk category assumptions used during sample data generation

\* Actual Airtable formula logic used for Inventory Risk Status



The validation process confirmed that:



1\. The Airtable formulas were functioning correctly.

2\. The generated dataset was valid.

3\. The mismatch was caused by differing business rule assumptions.



This scenario demonstrates the importance of validating generated data against implemented business rules before promoting a solution to production or portfolio publication.



\---



\## Phase 1 Design Decision



For Phase 1:



\* Inventory Risk Status remains an operational health indicator.

\* Reorder Required remains the purchasing action indicator.

\* Both values are intentionally preserved.

\* Automation logic will continue to use Reorder Required as the primary decision trigger.



Status:

APPROVED



