# XChange

**A Customer-to-Customer Marketplace for New and Pre-Owned Products**

CSE 3100 Project Proposal, Department of Computer Science and Engineering, Ahsanullah University of Science and Technology

> **Status:** Proposal stage. The team plans to build and test the features, API endpoints and screens described below.

## Table of Contents

- [Team](#team)
- [Problem Statement](#problem-statement)
- [Our Solution](#our-solution)
- [Features](#features)
- [CRUD Operations](#crud-operations)
- [API Endpoints](#api-endpoints)
- [System Workflow](#system-workflow)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [UI Design](#ui-design)
- [Milestones](#milestones)
- [Conclusion](#conclusion)

## Team

| Name | Student ID |
| --- | --- |
| Nur Rabby | 00724105101037 |
| Irfan Afzal Khan | 00724105101038 |
| Rahatul Ashekin | 00724105101049 |

**Software Development Lab · Spring 2026**

## Problem Statement

A student lists a used laptop for BDT 30,000. One buyer offers BDT 25,000, another offers BDT 27,000, and the seller replies to both in separate conversations. Which offer is still open? If two buyers confirm at once, who gets the laptop?

When people negotiate in separate messages, the listing can stay visible after a sale. Buyers may also miss a revised price or an auction deadline.

## Our Solution

XChange lets each seller choose one sale method per listing. A buyer can pay the listed price, negotiate privately or compete in a timed auction. Each method leads to one order that records the buyer, listing and final price. The listing then becomes unavailable to other buyers.

## Features

| Feature | What users can do |
| --- | --- |
| Accounts | Register, sign in and use one account to buy and sell. |
| Product listings | Add photos, a description, condition, category and sale method. |
| Search and filters | Find available items by keyword, category, condition and price. |
| Fixed price | Confirm a purchase at the advertised price. |
| Negotiation | Make, counter, accept or decline an offer on the product page. |
| Timed auctions | Set a starting price and closing time or place a qualifying bid. |
| Orders | View purchases and sales, mark an item as handed over and confirm receipt. |
| Administration | Manage categories and hide inappropriate listings. |

## CRUD Operations

CRUD stands for create, read, update and delete. XChange will preserve records that explain how a sale was completed.

| Resource | Create | Read | Update | Delete |
| --- | --- | --- | --- | --- |
| Listings | Post an item | Browse products | Edit before offers or bids arrive | Remove an unused draft |
| Categories | Add a category | Browse categories | Rename a category | Remove an unused category |
| Offers | Submit a price or counteroffer | View a private exchange | Accept, decline or withdraw | Keep previous offers |
| Bids | Place a bid | View the leading price | Keep submitted amounts fixed | Keep accepted bids |
| Orders | Record a sale | View purchases or sales | Confirm handover and receipt | Keep completed orders |

## API Endpoints

The React interface will send requests to the Laravel API. The paths below are proposed routes.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/register` | Create an account |
| POST | `/api/login` | Sign in and receive a JWT |
| GET | `/api/listings` | Search and filter listings |
| POST | `/api/listings` | Publish a product |
| GET | `/api/listings/{id}` | Load product details and current availability |
| PATCH | `/api/listings/{id}` | Edit an eligible listing |
| DELETE | `/api/listings/{id}` | Delete an unused draft |
| POST | `/api/listings/{id}/purchase` | Confirm a fixed-price purchase |
| POST | `/api/listings/{id}/offers` | Send a private offer |
| POST | `/api/offers/{id}/counter` | Propose a replacement price |
| PATCH | `/api/offers/{id}` | Accept, decline or withdraw an active offer |
| POST | `/api/auctions/{id}/bids` | Submit a bid before closing |
| GET | `/api/orders` | Retrieve the signed-in user’s purchases and sales |
| PATCH | `/api/orders/{id}` | Record handover or receipt |

## System Workflow

1. The seller lists an item and selects a sale method.
2. A buyer finds the item and checks its condition, price and availability.
3. The sale method determines the final price.
   - **Fixed price.** The buyer confirms the listed amount.
   - **Negotiation.** The buyer offers BDT 25,000 for a laptop listed at BDT 30,000. The seller counters at BDT 28,000. The buyer proposes BDT 27,000 and the seller accepts. Only the latest offer in that exchange can be accepted.
   - **Timed auction.** The first bid must meet the starting price. Later bids must exceed the leading bid. The highest valid bid at closing wins. An auction with no valid bids closes without an order.
4. Laravel checks availability, creates the order and closes competing offers in one database transaction.
5. The seller records the handover. The buyer confirms receipt to complete the order.

## System Architecture

The React interface displays products and collects user actions. Laravel checks permissions, applies pricing rules and reads or writes PostgreSQL records.

```mermaid
flowchart TD
    A[React interface] -->|HTTP requests| B[Laravel REST API]
    B --> C[PostgreSQL]
    D[Laravel scheduler] -->|Close expired auctions| B
```

**Preventing duplicate sales.** Laravel will lock the listing row and recheck availability before creating an order. A unique constraint on the listing ID in the orders table will prevent two orders for the same item.

**Auction timing.** React will periodically fetch the leading price. Laravel will use server time to reject late bids even if the browser still shows time remaining. A scheduled task will close expired auctions.

## Technology Stack

| Layer | Technology |
| --- | --- |
| Frontend | React.js and plain CSS |
| Backend | PHP and Laravel |
| Database | PostgreSQL |
| Authentication | JSON Web Tokens (JWT) |
| Auction processing | Laravel scheduler and periodic HTTP requests |
| Version control | Git and GitHub |

## UI Design

| Screen | Main actions |
| --- | --- |
| Marketplace | Search listings and apply filters. |
| Product details | Inspect photos and condition, then buy, negotiate or bid according to the sale method. |
| Listing editor | Enter product details and configure the price or auction deadline. |
| Purchases and sales | Check the agreed amount and confirm handover or receipt. |
| Admin dashboard | Manage categories and review active listings. |

## Milestones

- [ ] Define the listing states, database relationships and screen layouts.
- [ ] Connect registration and login to the marketplace.
- [ ] Implement listing management, search and fixed-price orders.
- [ ] Add private counteroffers and timed auctions.
- [ ] Test simultaneous purchases, expired offers and late bids.
- [ ] Demonstrate all three sale methods and verify the resulting orders.

## Conclusion

The final demonstration will follow three items from listing to sale, one for each pricing method. For every sale, the team will verify that the correct buyer and price appear in the order and that a second buyer cannot purchase the same item.
