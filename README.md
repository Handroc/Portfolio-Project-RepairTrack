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
- [2. Team Formation Overview](#2-team-formation-overview)
- [3. Brainstorming Process](#3-brainstorming-process)
- [4. Ideas Explored](#4-ideas-explored)
- [5. Idea Evaluation](#5-idea-evaluation)
- [6. Selected MVP Concept](#6-selected-mvp-concept)
- [7. Reasons for Selection](#7-reasons-for-selection)
- [8. SMART Goals](#8-smart-goals)
- [9. Project Scope](#9-project-scope)
- [10. Risks and Mitigation](#10-risks-and-mitigation)
- [11. Conclusion](#11-conclusion)

---

## Target Users

- Individuals seeking repairs for everyday items such as bicycles, computers, household appliances and smartphones.
- Independent repair workshops looking to discover local repair opportunities and manage assigned cases.

## Core MVP Features

| # | Feature |
|:---:|:---|
| 1 | **Repair request creation, pre-estimate editing and local discovery** |
| 2 | **Estimate submission, comparison and exclusive acceptance** |
| 3 | **Repair status tracking, outcome reporting and intake details on the repair page** |

---

# Stage 1 Report Draft

## 1. Introduction

I chose **RepairTrack** for my Stage 1 portfolio project. It’s a responsive web app that helps customers find a repair workshop, compare estimates and follow the repair through to collection. I’ll use that workflow to develop and demonstrate my full-stack skills, from the request form to the database transaction that assigns the repair to a workshop.

---

## 2. Team Formation Overview

| Team member | Responsibilities |
|:---|:---|
| Andric Assani | Sole developer responsible for project planning, full-stack development, UI/UX, testing and deployment |

I’ll use **GitHub** for version control, issues and code review, **GitHub Projects** for task tracking, **Markdown** for specifications, and **Excalidraw** for wireframes.

---

## 3. Brainstorming Process

I explored three everyday decisions for the portfolio project: choosing a repair workshop, finding a job that fits around classes and using food before it expires. StudentShift would match job listings to a student's availability. PantryFlow would track what a household already has and what is about to expire.

The repair idea split in two. WorkshopDesk would help one shop organize its cases and documents. RepairTrack would start earlier, when a customer still needs to compare workshops, and follow the same request through to collection. I kept both ideas for comparison because they cover different parts of the repair process.

The mind map shows where the four ideas came from.

```mermaid
flowchart TD
    A["Portfolio Project"] --> B["Repair accessibility"]
    A --> C["Student employment"]
    A --> D["Household food waste"]
    B --> E["RepairTrack: customer-workshop platform"]
    B --> F["WorkshopDesk: internal repair management"]
    C --> G["StudentShift: schedule-compatible jobs"]
    D --> H["PantryFlow: food inventory"]
```

**Design objectives from brainstorming**

- Help customers find repair services and compare estimates.
- Make repair progress visible and reduce follow-up calls to workshops.
- Help students find jobs compatible with their schedules.
- Help households use food before it expires.

---

## 4. Ideas Explored

### Idea 1: RepairTrack — Local Repair Platform

| | |
|:---|:---|
| **Description** | A web platform for repair requests, competing estimates and repair tracking. |
| **Problem solved** | Limited visibility of local repair options, pricing, delays and ongoing repairs. |
| **Target users** | Customers and independent repair workshops. |
| **Decision** | Retained — strong technical alignment and useful multi-user workflows. |

**Main features:** request publication, local filtering, estimate comparison, exclusive acceptance, repair history and intake details on the repair page.

### Idea 2: WorkshopDesk — Repair Workshop Management

| | |
|:---|:---|
| **Description** | An internal application for managing repair cases, customer records and documents. |
| **Problem solved** | Fragmented workshop records and manual intervention tracking. |
| **Target users** | Independent repair workshops. |
| **Decision** | Not selected — easier to deliver, but less opportunity for multi-user estimate comparison and assignment. |

### Idea 3: PantryFlow — Household Food Inventory

| | |
|:---|:---|
| **Description** | An application for tracking food stock, expiry dates and shopping lists. |
| **Problem solved** | Forgotten food and avoidable household waste. |
| **Target users** | Individuals and households. |
| **Decision** | Not selected — feasible, but less aligned with the targeted transactional and authorization challenges; manual data entry may limit adoption. |

### Idea 4: StudentShift — Student Job Matching

| | |
|:---|:---|
| **Description** | A job discovery and application tracker based on students' availability. |
| **Problem solved** | Difficulty finding employment compatible with academic schedules. |
| **Target users** | Students and employers. |
| **Decision** | Not selected — reliable job listings and employer participation introduce additional dependencies. |

---

## 5. Idea Evaluation

I scored all four ideas on the same 1–5 scale using their proposed workflows. I calculated each total by multiplying each rating by its weight, dividing by five and adding the results.

I gave feasibility the largest weight (25%) because I have five weeks of feature development and will work alone. Feasibility covers effort, unfamiliar tools and external dependencies. Scope manageability (10%) covers how easily I can defer features and still have a usable demo. Potential impact (20%) reflects the value the core workflow could offer users. Technical alignment (20%) measures what I want to learn, and portfolio relevance (15%) measures what I could demonstrate to a reviewer. I gave scalability and differentiation 5% each because this stage is about choosing a first release.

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

I rate the revised scope’s feasibility at 4/5. Two roles, one optional photo and a private walkthrough keep the five development weeks focused on the customer and workshop workflow. The main technical work is enforcing access to private photos, handling competing estimate actions and testing the repair status transitions. I’ll use the technical spike to verify deployment and photo persistence, then size the work for the feature phase.

---

## 6. Selected MVP Concept

**RepairTrack** connects customers and independent repair workshops through a structured repair workflow. The initial geographical scope is France, with discovery based on postal code and repair category.

### Problem

Customers may struggle to identify suitable repair workshops, compare estimated costs and completion times, or obtain updates after handing over an item. Workshops may spend time qualifying requests without adequate information and responding to repeated status inquiries.

### Solution

RepairTrack allows customers to:

- Publish a repair request with one optional photo and edit it while it is open and no estimate has ever been submitted.
- Compare workshop estimates and accept exactly one.
- Obtain the selected workshop's contact details and arrange drop-off directly.
- View the accepted estimate and intake details on the repair page and follow the repair status through collection.

Workshops base their prices and timelines on the details they received. The first estimate therefore locks the request details and photo, even if the workshop later withdraws it. If a correction is essential, the customer can cancel the open request and post a corrected one.

Workshops can discover open requests, submit estimates and update assigned repairs until the item is returned. The customer can cancel before the workshop receives the item, including after accepting an estimate. The selected workshop can cancel after acceptance and before receipt, with a reason. Cancellation closes the request and prevents further estimate acceptance.

Once the workshop receives the item, the case follows the repair and return workflow. If the workshop cannot complete the repair under the accepted terms, it records an unsuccessful outcome and the reason, marks the item ready for collection, and closes the case after return. A completed case records the return of the item and can include either a successful or unsuccessful repair.

The accepted estimate remains unchanged in the MVP. Payment, physical handover and collection occur outside the application.

**Application type:** responsive web application with customer and workshop dashboards.

**Initial demonstration:** a public landing page and a private walkthrough using fictional customer and workshop accounts.

---

## 7. Reasons for Selection

I chose RepairTrack for the point where a customer accepts an estimate. That one action assigns the repair to a workshop, rejects the other pending estimates, and changes who can update the case. It gives me a full workflow I can explain and test from the interface through to the database.

I chose RepairTrack over WorkshopDesk because I want to build the customer’s choice of workshop as well as the repair tracking. PantryFlow focuses on inventory forms and filtering. StudentShift depends on a source of current job listings. I’ll demonstrate RepairTrack from request to collection using one fictional customer and two workshops in a private walkthrough.

---

## 8. SMART Goals

By January 15, 2027, I’ll validate the stack, deployment setup and persistent photo storage. From January 18 to the February 19 feature freeze, I’ll build accounts and permissions first, then requests and photo uploads, estimates, and repair tracking. I’ll prepare the landing page and fictional accounts for the private walkthrough. I’ll test each part as I build it.

I’ll estimate the Must-have features defined in §9 before scheduling the development work. I’ll prioritize them over the Should-have features and reserve the week after the freeze for deployment and regression checks.

**Goal 1: Repair request and discovery workflow**

By January 31, 2027, I’ll implement and test request creation, editing and workshop discovery. I’ll test publication with and without a valid photo, rejection of a second photo and invalid files, and discovery by postal code and category. I’ll also verify that only the owner can edit an open request and that a first estimate locks editing even after withdrawal.

**Goal 2: Exclusive estimate acceptance**

By February 7, 2027, I’ll implement estimate submission, comparison and acceptance and test the flow with multiple workshops. I’ll verify in PostgreSQL that only one of two concurrent acceptance attempts succeeds and that an edit submitted after the first estimate commits is rejected, leaving the request and its photo intact.

**Goal 3: Repair tracking and deployable MVP**

By the February 19, 2027 feature freeze, my target is to complete the Must-have features defined in §9. I’ll verify that cancellation is permitted only before physical receipt, that workshop cancellation requires a reason, and that an unsuccessful repair records a reason and remains traceable through collection. I’ll check that the repair page shows the accepted estimate and intake details after assignment. I’ll publish the landing page and verify the private walkthrough from request through collection using one fictional customer and two workshops.

By February 26, 2027, I’ll complete regression checks and verify HTTPS deployment and data persistence after redeployment. By March 18, 2027, I’ll finish the landing page copy and visuals and prepare a reproducible presentation demo.

---

## 9. Project Scope

| In scope — Must-have | Out of scope — MVP |
|:---|:---|
| Responsive web application | Native mobile application |
| Registration, login, logout and session handling | Social login and advanced account management |
| Customer and workshop roles | Custom roles and advanced permission management |
| Customer and workshop dashboards | Advanced analytics and reporting |
| Repair requests with one optional photo | Video uploads |
| Owner editing of an open request before any estimate has been submitted | Request versioning and editing after estimate submission |
| Postal-code and category filtering | GPS, maps and radius search |
| Estimate submission and comparison | Estimate renegotiation and versioning |
| Atomic acceptance of one estimate | Online payment and invoicing |
| Repair status, timeline and short notes | Live chat and email/SMS notifications |
| Cancellation before physical receipt and documented unsuccessful repair through return | Automated dispute resolution |
| Accepted estimate and intake details on the repair page | Electronic signature |
| Public landing page and private walkthrough with fictional accounts | Workshop ratings and reviews |

**Should-have:**

- Read-only admin dashboard for monitoring users, workshops and repair requests.
- Downloadable PDF intake summary.
- Multiple photos per repair request.
- Read-only public demo with fictional data.
- Workshop estimate history.
- Withdrawal of pending estimates.
- Basic appointment booking for item drop-off, including appointment requests, confirmation, rejection and cancellation.
- Administrative account suspension and reactivation.
- Moderation of inappropriate open repair requests.

I’ll implement Should-have features only after the mandatory workflow is complete and tested, and only within the time remaining before the February 19 feature freeze. Features that do not fit will be deferred to a later release.

Estimate withdrawal depends on the estimate history interface. Appointment booking excludes automated availability management, recurring schedules, external calendar integration and reminders. Account suspension and request moderation depend on the admin dashboard and require an audit history.

Public interactive demos with isolated sessions, quotas and cleanup are deferred to a later release.

---

## 10. Risks and Mitigation

| Risk | Impact | Mitigation |
|:---|:---|:---|
| Individual workload | Learning the stack and integrating the mandatory features compete for five development weeks. | Estimate and schedule the Must-have features first, test throughout development and defer Should-have features until the mandatory workflow passes its checks. |
| Scope creep | Loss of development time. | Maintain exclusions and enforce the February 19 feature freeze. |
| Concurrent operations | Multiple estimates or inconsistent case states. | Shared transaction locking, database constraints and concurrency tests. |
| Authorization and privacy | Exposure of private records, request photos or competitor estimates. | Role and resource checks, private storage and tests for denied access. |
| Demo data changes during rehearsal | The walkthrough can start with the wrong repair state. | Use fictional accounts in a private environment and reset the sample cases before the presentation. |
| Technical learning curve and dependencies | Stack, deployment or photo storage issues may delay work. | Validate Python 3.14, Docker, PostgreSQL and photo persistence during the technical spike. |
| Unvalidated user needs | Workshops may not adopt the proposed workflow. | Conduct exploratory interviews with potential users and document feedback. |
| Storage or hosting failure | Lost photos, data or unavailable demonstration. | Persistent volumes, backup procedures, smoke tests and a recorded fallback demo. |

---

## 11. Conclusion

In Stage 1, I defined the repair workflow, the MVP scope and the rules for editing requests and accepting estimates.

I’ll break the Must-have features into tasks, estimate the work and draw the key screens in Excalidraw. I’ll interview workshops about the details they need to quote a repair and use their feedback to refine the request form.

---

<p align="center">
  <sub>RepairTrack — Stage 1 Report Draft &nbsp;·&nbsp; Andric Assani</sub>
</p>
