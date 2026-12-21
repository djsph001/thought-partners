---
title: "Who Pays When Reserved Capacity Goes Unused?"
date: 2026-12-21
description: "NVIDIA's proposed revenue-sharing terms for overseas AI servers raise a question that also reaches utilities: who pays when reserved capacity goes unused? Loudoun Water's upfront availability charge and Florida Power & Light's minimum bills and exit fee show how such obligations are written — and what remains open."
author: Dale Joseph
---

Bloomberg reported on December 17 that NVIDIA had proposed keeping ownership of some overseas AI servers and sharing rental revenue with regional cloud providers. Under the terms being discussed, NVIDIA would take roughly the first $5 per GPU-hour, the provider would keep the next $3, and the two would share revenue above that. NVIDIA is seeking multiyear commitments. The reported split tells us what happens when someone rents the computing power. The proposed terms are still under discussion and could change. Bloomberg also reported that NVIDIA may reserve the right to rent back idle servers. Whether providers would owe minimum payments, or whether NVIDIA would ever be obliged to rent back idle capacity, remains unknown.

Who pays when nobody rents it?

The same question comes up when a utility prepares to serve a data center. The utility may spend money before the first gallon flows or the first megawatt is drawn. When a customer delays, downsizes, or walks away, the timing of that spending matters. So do the terms that determine when the customer owes money and what the utility can collect.

Two public records let us follow those obligations. Loudoun Water uses an upfront charge to purchase water or sewer capacity. Florida Power & Light uses minimum bills and an exit fee under its large-load service agreement. These are separate utility examples. NVIDIA's proposal prompted the comparison.

## Loudoun Water and the payment window

In October 2024, Loudoun Water presented a sample data center with a proposed 2025 availability charge of about $1.44 million. Under its published rules, the availability charge purchases capacity for the property. The customer pays after the construction permit is issued and before the meter is issued. A project can therefore be far enough along to have a permit while the availability charge is still unpaid.

Suppose the customer walks away after the permit but before paying. In one illustrative scenario, Loudoun has already spent a quarter of a $1.49 million capacity-cost proxy. For this illustration, we assume the sample covers both water and sewer and apply the rate study's combined cost of $20,026 per equivalent residential connection to the slide's 74.3 connections. About $372,000 is then exposed before any payment or replacement. If the customer pays the proposed charge and Loudoun incurs costs equal to the full proxy, the modeled balance falls to about $50,000, before any contributions from ongoing user rates. The spending share is an assumption. The board slide also leaves open how the data-center charge was calculated. Using the rate study's residential charge per unit of capacity as a sensitivity raises the full-spend balance to about $102,000.

A replacement customer changes the picture. Under Rule 12, once the availability charge has been paid, another connection on the same parcel can use the purchased capacity without a fresh payment for that capacity. If the original customer walks away before paying, a successor with no existing capacity credit would apply and pay as a new customer. A new connection on another parcel can bring in a new payment. For the model to credit that cash, the demand has to be additional and the same infrastructure has to be able to serve it. How long that takes matters because the utility can carry a balance while it waits.

## Florida Power & Light and the obligation after service starts

Under FPL's LLCS-1 schedule, a qualifying large customer can use very little power and still owe a substantial bill. After the ramp period, the demand charge has a floor tied to 70% of contract demand, with a higher floor if the prior 11 months of billing demand require it. The incremental generation charge is based on full contract demand. At the filed rates, an illustrative 50 MW customer using zero energy would owe about $1.10 million for the month, before billing adjustments and assuming the demand history does not raise the floor.

Termination changes the obligation. If the customer terminates before service, the filed agreement makes it responsible for costs FPL has incurred under the agreement through that date. After service begins, the applicable early-termination provision can accelerate future incremental generation charges into a present-value exit fee. Performance security can support collection. Section 11.4 allows FPL to draw on it for undisputed amounts still unpaid 30 days after they come due. A draw is limited to the available security.

For scale, assume a 100 MW customer terminates just after service begins, with 240 months of the minimum term remaining. The illustration uses a flat incremental generation charge of $1.167 million, paid at month-end, and FPL's July 2026 reported annual rate of 7.18% divided by 12 for both present-value calculations. That produces a modeled exit fee of $148.45 million. For a customer meeting FPL's credit requirements, five years of the same stream gives $58.68 million in modeled performance security. Customers below the credit requirements post ten years, and FPL can assign unrated customers five or ten years based on its internal credit assessment. Assuming FPL eventually draws the full five-year amount, the modeled claim beyond those assumed proceeds is $89.76 million, calculated before rounding. How much of that FPL could collect and how much investment would remain unrecovered are open questions.

## What the public can establish

When a utility says a large customer will pay its share, ask for three figures. What does the customer owe if demand falls? How much of that can the utility collect, and when? How much of the utility's investment remains after those collections and any replacement payments?

Loudoun's rules tell us when the upfront charge is due. FPL's filings tell us what the utility can bill or claim even when demand disappoints. To follow the money the rest of the way, we would need the project's actual spending, what the customer paid, what the utility recovered, and any decision about how to cover the remainder. That is the record a household would need to see before it could tell whether any part of the cost was headed for its bill.

---

### Sources

- [Bloomberg — "Nvidia Proposes New Revenue-Sharing Terms to Cloud Providers," December 17, 2026 (via Yahoo Finance)](https://uk.finance.yahoo.com/news/nvidia-proposes-revenue-sharing-terms-184055921.html)
- [Loudoun Water — Board presentation, "User Rates, Reclaimed Water Rates, Availability Charges and Other Fees and Charges," October 10, 2024 (sample developments, slide 32)](https://www.loudounwater.org/sites/default/files/Board%20-%202024%20User%20Rates%20Reclaimed%20Water%20Rates%20Avilability%20Charges%20and%20Other%20Fee%20and%20Charges%20-%20Presentation%20-%20Carnes%20-%20Oct%2010%202024.pdf#page=32)
- [Loudoun Water — 2024 Water and Sewer Rate Study Final Report (cost of capacity per ERC, Tables 5-1 through 5-4)](https://www.loudounwater.org/sites/default/files/loudoun_water_2024_water_and_sewer_rate_study_final_report_10282024%20no%20signature%20%28002%29.pdf)
- [Loudoun Water — Rates, Rules and Regulations, October 9, 2026 (Schedules E and F; Rule 12)](https://www.loudounwater.org/sites/default/files/2026-10/board-rates-rules-regs-document-october-9-2026-carnes-oct-2026.pdf)
- [Florida Power & Light — LLCS compliance filing, Docket 20260149-EI (Rate Schedule LLCS-1, Sheets 8.950–8.951; LLCS Service Agreement §§2.37, 4.3, and 11)](https://www.floridapsc.com/pscfiles/library/filings/2026/07123-2026/07123-2026.pdf)
- [Florida Power & Light — July 2026 Earnings Surveillance Report (Schedule 4, midpoint weighted cost of capital)](https://www.floridapsc.com/pscfiles/library/Financials/EI802-DOCS/EARNINGS-SURVEILLANCE/EI802-2026-07-ESR.pdf#page=13)

### Editorial process and disclosure

ChatGPT assisted in drafting and revising this article. Claude helped develop and cross-check the illustrative scenarios. Lumen independently verified the numerical calculations against primary sources. The author established the research questions, determined the scope of the investigation and retained final editorial authority.

ChatGPT is developed by OpenAI and Claude by Anthropic. Both companies use data-center capacity and have commercial interests in the development of AI infrastructure.

*Dale Joseph is the author of* Thought Partners: Preserving Cognitive Sovereignty in the Age of AI *and founder of the Emergence Institute. He worked for years as a consultant helping install hospital networks before turning to writing and systems thinking. He lives in Boynton Beach, Florida.*
