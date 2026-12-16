# BPMN Process Modeling (ADONIS)

Business process models created in ADONIS following the BPMN 2.0 standard.

## Modeled Processes

### 1. Auction Portal Process (`models/auction_portal_process.bpmn`)
Models an online auction and fixed-price purchasing workflow across **Buyer**, **Seller**, and **auction portal** lanes:
* **Search & Evaluation:** The buyer logs into the portal, searches for an item, assesses the seller, and ends the flow with `Search abandoned` if expectations are not met.
* **Purchasing Path:** Once a suitable item is found, the buyer either places a bid (`Place bid`) or buys immediately at a fixed price (`Buy Now`).
* **Bid Tracking & Completion:** Bids are monitored for higher offers; dropping out ends in `Auction lost`, while winning or buying directly leads through payment, shipping, product receipt, and feedback to `Process finalized`.

### 2. My Morning Routine (`models/my_morning_routine.bpmn`)
A BPMN 2.0 process model capturing daily morning routine steps and sequence flow.

## Repository Structure

* `models/auction_portal_process.bpmn` — Auction and purchasing process BPMN model
* `models/my_morning_routine.bpmn` — Morning routine BPMN model

## Tooling

* **Modeling Tool:** ADONIS (BPMN 2.0 XML)
