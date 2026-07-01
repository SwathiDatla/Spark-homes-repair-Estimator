# One-page writeup notes

## Most interesting UX/design decision
I designed the estimator around a sticky running total and room-specific repair checklist so an acquisition agent can walk through a property on a phone without losing sight of the current repair estimate.

## Broken or fragile
The MVP stores data in localStorage, so it is device-specific. Very large photo sets may use significant browser storage. Offline export depends on export libraries being cached after the first successful load.

## Creative addition
Deal Analyzer with Maximum Offer Calculator and Risk Flags: the user can enter ARV, purchase price, holding costs, closing costs, target profit, and a safety buffer. The app combines those values with the live repair estimate to calculate expected profit, maximum allowable offer, and whether the current purchase price is above or below that offer. It also automatically flags high-impact repair selections such as HVAC, electrical, structural, plumbing, roof, and high-dollar line items. I chose this because Spark Homes' acquisition decision depends on whether the numbers work and because missed high-risk repairs can quickly destroy the margin.

## What I would ship next with two more days
I would add OCR/serial number parsing for HVAC and appliance photos, better global price management, PDF summary export, and stronger mobile install testing on Android and iOS.

## AI tools
AI tools were used to plan the architecture, generate scaffolding, and debug implementation details. I manually reviewed and tested the final behavior.


## Audit note
After comparing the implementation to the brief, I tightened the grouping logic, added global price update support, true per-project item removal, and PWA icon files for mobile install testing.
