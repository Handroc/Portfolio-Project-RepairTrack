# RepairTrack — MVP & Stage 1 Report Draft

<p align="center">
  <strong>Local Repair Services &nbsp;·&nbsp; Web MVP &nbsp;·&nbsp; Repair Transparency</strong>
</p>

<p align="center">
  <code>React</code> &nbsp;·&nbsp;
  <code>TypeScript</code> &nbsp;·&nbsp;
  <code>Python 3.14</code> &nbsp;·&nbsp;
  <code>FastAPI</code> &nbsp;·&nbsp;
  <code>PostgreSQL 16</code>
</p>

---

## Overview

| | |
|:---|:---|
| **MVP name** | RepairTrack |
| **Type** | Responsive full-stack web application |
| **Purpose** | Help customers discover local repair workshops, compare estimates, and track their items until collection. |
| **Stage** | Stage 1 — Team formation, ideation, scoping |

---

## Table of Contents

- [Target Users](#target-users)
- [Core MVP Features](#core-mvp-features)
- [1. Introduction](#1-introduction)
- [2. Brainstorming Process](#2-brainstorming-process)
- [3. Ideas Explored](#3-ideas-explored)
- [4. Idea Evaluation](#4-idea-evaluation)
- [5. Selected MVP Concept](#5-selected-mvp-concept)
- [6. Reasons for Selection](#6-reasons-for-selection)
- [7. SMART Goals](#7-smart-goals)
- [8. Project Scope](#8-project-scope)
- [9. Risks and Mitigation](#9-risks-and-mitigation)
- [10. Conclusion](#10-conclusion)

---

## Target Users

- Customers seeking repairs for bicycles, electronics or household appliances.
- Independent workshops looking for local repair jobs.

## Core MVP Features

1. Publish a repair request that nearby workshops can find.
2. Compare prices and turnaround times, then accept one estimate.
3. Track the item from workshop intake through collection.

---

# Stage 1 Report Draft

## 1. Introduction

I chose RepairTrack for my portfolio because a repair involves decisions on both sides. A customer needs to choose a workshop, and the workshop needs enough information to quote the job and keep the customer informed.

## 2. Brainstorming Process

I started with three everyday problems. The repair idea split into two projects when I considered where the work begins. A workshop needs to manage items already on its bench. A customer needs help earlier, while deciding where to take an item.

```mermaid
flowchart TD
    A["Portfolio project"] --> B["Finding and managing repairs"]
    A --> C["Finding work around classes"]
    A --> D["Using food before it expires"]
    B --> E["RepairTrack"]
    B --> F["WorkshopDesk"]
    C --> G["StudentShift"]
    D --> H["PantryFlow"]
```

## 3. Ideas Explored

| Idea | Who it helps and how | Selection decision |
|:---|:---|:---|
| RepairTrack | Customers compare local estimates. Workshops quote and track repairs. | Selected for the workflow shared by customers and workshops. |
| WorkshopDesk | A workshop keeps cases, customer records and documents together. | Feasible, but offers less opportunity to build estimate comparison and assignment. |
| PantryFlow | Households track food stock, expiry dates and shopping lists. | Manual entry may discourage use. |
| StudentShift | Students find jobs that fit their availability and track applications. | Depends on current listings and employer participation. |

## 4. Idea Evaluation

I rated each idea from 1 to 5 and multiplied each rating by its weight divided by five. Feasibility carried the most weight because I’m working alone and have five weeks for core feature development before the February 19 freeze.

| Criteria | Weight | RepairTrack | WorkshopDesk | PantryFlow | StudentShift |
|:---|---:|---:|---:|---:|---:|
| Feasibility | 25% | 4 | 5 | 5 | 4 |
| Potential impact | 20% | 5 | 4 | 4 | 4 |
| Technical alignment | 20% | 5 | 4 | 3 | 4 |
| Portfolio relevance | 15% | 5 | 4 | 3 | 4 |
| Scope manageability | 10% | 4 | 5 | 5 | 3 |
| Scalability | 5% | 4 | 4 | 4 | 4 |
| Differentiation | 5% | 4 | 3 | 3 | 3 |
| **Weighted result** | **100%** | **91/100** | **86/100** | **79/100** | **77/100** |

## 5. Selected MVP Concept

RepairTrack starts in France. Customers can struggle to compare repair costs and turnaround times, then have to call for updates after drop-off. The app keeps the request, estimate and repair history together.

1. **Request.** A customer describes the item and can attach one photo. Workshops find open requests by postal code and repair category. Only the owner can edit an open request. The first estimate locks its details and photo, even after withdrawal. To correct it, the customer can cancel the open request and post a new one.
2. **Estimate.** The customer compares offers and accepts one. Acceptance assigns the repair to that workshop and rejects the other pending offers in one transaction. The customer gets the workshop’s contact details to arrange drop-off. The accepted terms stay fixed.
3. **Repair and return.** The repair page shows the accepted estimate, intake details, status and short notes. If the workshop cannot complete the repair on those terms, it records an unsuccessful outcome and the reason. The workshop marks the item ready for collection and closes the case after return, whatever the outcome.

The customer may cancel until the workshop receives the item. The selected workshop may cancel between acceptance and receipt and must give a reason. Cancellation closes the request. Payment and physical handover take place outside the app.

## 6. Reasons for Selection

Accepting an estimate gives me a full-stack problem I can demonstrate in one interaction. The customer’s choice in the interface must assign exactly one workshop in PostgreSQL, even if two offers are accepted simultaneously. That choice also determines who can update the repair.

## 7. SMART Goals

All milestones are in 2027. By January 15, I’ll validate the stack, deployment and persistent photo storage.

| Deadline | Deliverable and success check |
|:---|:---|
| January 31 | Publish requests with and without a photo, reject invalid or extra files, and find requests by postal code and category. Verify owner-only editing and the lock after the first estimate. |
| February 7 | Compare two workshops’ estimates. Verify in PostgreSQL that only one concurrent acceptance succeeds and an edit after the first estimate leaves the request and photo intact. |
| February 19 · feature freeze | Complete and test all Must-haves. Check intake details, cancellation limits and reasons, and follow an unsuccessful repair through collection. Publish the landing page and run the private walkthrough with one fictional customer and two workshops. |

By February 26, I’ll finish regression checks, verify HTTPS and confirm that data survives redeployment. By March 18, I’ll finalize the landing page copy and visuals and prepare a reproducible presentation demo.

## 8. Project Scope

| Priority | Features |
|:---|:---|
| Must-have | Responsive customer and workshop dashboards, registration, login, logout and sessions. The request, estimate and repair workflows in [§5](#5-selected-mvp-concept), including a status timeline. Public landing page and private walkthrough. |
| Should-have | PDF intake summary, multiple photos, read-only public demo with fictional data, estimate history and withdrawal, basic drop-off booking, and admin tools for monitoring, account suspension/reactivation and moderation of open requests. |
| Out of scope | Native apps, social login, advanced permissions or analytics, video, maps or radius search, request versioning, estimate renegotiation, payments and invoicing, live chat, notifications, dispute resolution, e-signatures, ratings and reviews. |

Should-haves depend on time remaining after the Must-haves pass testing and before the feature freeze. Withdrawal requires estimate history. Booking covers appointment requests, confirmation, rejection and cancellation. Account and request moderation require the admin dashboard and an audit history. An interactive public demo is deferred.

## 9. Risks and Mitigation

| Risk | Mitigation |
|:---|:---|
| Solo workload and scope growth | Estimate Must-haves first, test as I build and enforce the February 19 freeze. |
| Competing edits or acceptances | Use transaction locks, database constraints and concurrency tests. |
| Exposure of photos or competing estimates | Check roles and access to each record, store photos privately and test denied access. |
| Deployment or data loss | Test Python 3.14, Docker, PostgreSQL and persistent storage early. Back up data and check the deployment. |
| Demo starts in the wrong state | Reset fictional cases before rehearsal and keep a recorded walkthrough. |
| Workshops need different information | Interview workshops about how they quote repairs and refine the request form from their feedback. |

## 10. Conclusion

RepairTrack ranked first at **91/100**. The customer’s choice of workshop is what made it my strongest portfolio idea. Accepting an estimate looks like a single click, but one database transaction must assign the repair and reject the other pending offers, even when two acceptance attempts arrive together.

Stage 1 established the MVP scope and delivery milestones. In Stage 2, I’ll design the database transaction, wireframe the customer and workshop screens, and set up the repository.

---

<p align="center">
  <sub>RepairTrack — Stage 1 Report Draft &nbsp;·&nbsp; Andric Assani</sub>
</p>
