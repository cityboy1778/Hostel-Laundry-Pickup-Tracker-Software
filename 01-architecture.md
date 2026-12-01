# Hostel Laundry Pickup Tracker — Backend Architecture

**Course:** BU-SEN 209  
**Assignment:** Second Assignment: Architectural Layers and Steps  
**Member:** Member One  
**Name:** Lameed Jimisola 
**Date:** 1 December 2026  
**File:** 01-architecture.md

## 1. What this document covers

This document describes how the backend of the Hostel Laundry Pickup Tracker will be organised. It covers the architectural style and layers, the steps involved in handling requests, the main backend components, and the reasons for choosing the technology.

The design follows the project's PRD. One laundry vendor will use the system to record clothes, issue receipts, manage hostel pickup and return windows, update cleaning progress, record payments, and confirm collection. Students will be able to see their own orders and report problems.

This is a proposed design. It does not claim that the backend has already been built or tested.

## 2. Architectural choice

The system will use a **layered modular monolith**.

A monolith means that the backend runs as one application. Modular means that its code is divided into areas such as accounts, orders, appointments, and payments. Layered means that receiving a request, applying business rules, and storing information have separate responsibilities.

For this project, one application and one relational database are enough. The first version serves one vendor, and several operations need to update related records together. For example, confirming collection must update the order, use up the collection code, and record who handed over the clothes. Keeping these operations within one application makes them easier to coordinate.

Microservices would introduce separate deployments and communication between services before the project has a need for them. The modules can still be kept separate in the code so that future changes are manageable.

### 2.1 Overall structure

The application has three deployment tiers: the student's or staff member's browser, the backend application, and the database. Inside the backend, there are three logical layers.

```text
Student / attendant / manager
             |
        Browser interface
             |
         HTTPS request
             v
+----------------------------------------+
| One backend application                |
|                                        |
| 1. API / presentation layer            |
|    Routes, validation, permissions     |
|                  |                     |
| 2. Application / business logic layer  |
|    Orders, appointments, payments      |
|                  |                     |
| 3. Data access layer                   |
|    ORM models, queries, transactions   |
+------------------|---------------------+
                   v
           PostgreSQL database
```

The arrows show the normal direction of a request. The response returns through the same application to the browser. The browser never connects directly to the database.

## 3. Architectural layers

### 3.1 API or presentation layer

This is the backend's entry point. It receives HTTP requests from the website and returns JSON responses.

Its responsibilities are to:

- Match a URL to the correct action.
- Identify the signed-in user.
- Check whether that user may request the action.
- Validate the submitted fields.
- Pass valid requests to the business logic.
- Return a clear success response or error.

For example, an order request with a negative quantity should be rejected before an order is created. A student's request to view another student's receipt must also be rejected.

Django REST Framework views, serializers, and permission classes will support this layer. A serializer converts request data into validated values and prepares response data. It does not decide all the rules of the laundry business.

### 3.2 Application and business logic layer

This layer decides whether an operation makes sense for the current order or appointment.

Examples include:

- An order becomes received only after the clothes are physically handed over.
- A ready order must have a complete checked item count.
- A payment cannot exceed the outstanding balance.
- A hostel booking cannot exceed the selected window's capacity.
- A return window must start after the expected-ready time.
- Collected means the clothes have reached the student, not merely left the shop.

These rules will live in explicit service functions, such as create_order, confirm_appointment, record_payment, and complete_collection. Both ordinary API actions and any permitted administrative actions must use these functions.

This prevents two parts of the application from handling the same operation differently.

### 3.3 Data access layer

This layer reads and writes persistent records through Django's object-relational mapper, or ORM. The ORM maps application models to database tables.

It will handle queries, database constraints, row locking, and related updates inside transactions. A transaction groups changes so they either succeed together or are rolled back together.

For example, saving an order and its item list must be one transaction. If the item list cannot be saved, the application must not leave behind a successful receipt for an incomplete order.

The database also enforces basic rules such as unique receipt numbers, valid relationships, positive quantities, and non-negative prices. Business services enforce rules that involve multiple records or workflow decisions.

## 4. Main backend components

Components describe the areas of the system. Each component can contain API code, business rules, and database models; a component is not a separate server.

| Component | What it does | Main records | PRD requirements |
|---|---|---|---|
| Accounts and access | Handles login, logout, roles, and ownership checks. | User, group, session | FR-01 |
| Orders and receipts | Records accepted items, prices, receipt numbers, and cleaning progress. | Order, OrderItem, service catalogue | FR-02 to FR-07 |
| Appointments | Manages hostel pickup and return windows, capacity, changes, and actual handovers. | Appointment, ServiceWindow, CollectionPoint, ScheduleRevision | FR-14, FR-15 |
| Payment records | Records money received outside the website and authorised reversals or refunds. | PaymentEntry | FR-03, FR-09 |
| Collection verification | Checks readiness, payment, item confirmation, and the collection code or manager override. | CollectionVerification, Order | FR-10 |
| Issues and corrections | Keeps complaints, agreed corrections, cancellation reasons, and resolution notes. | Issue, OrderEvent | FR-05, FR-11, FR-13 |
| Dashboard and reporting | Finds orders by receipt, customer, status, overdue work, and open issues. | Queries over existing records | FR-08, FR-12, FR-15 |
| Audit history | Records the actor, time, reason, and relevant old and new values for important changes. | OrderEvent, ScheduleRevision | Supports all sensitive changes |

### 4.1 Account permissions

Students can read their own orders, request appointments, acknowledge changed schedules, and submit issues. Attendants can receive clothes, update cleaning progress, record payments, and perform verified handovers. Managers can additionally authorise price or count corrections, payment reversals, cancellations, and collection overrides.

Students cannot assign themselves a staff role. Order-list queries must be filtered by ownership as well as checking individual order requests. An unpredictable order ID is useful, but it does not replace an access check.

### 4.2 Order and appointment states

The order follows:

```text
Received -> Cleaning -> Ready -> Collected
```

A manager can cancel a received order only after item return and any required refund are recorded. A manager can move ready back to cleaning for rework with an explanation. A complaint raised after collection remains a separate issue; it does not erase the collection record.

Each hostel handover appointment has a type: pickup or return. Its basic states are:

```text
Requested -> Confirmed -> Fulfilled
     |            |
 Cancelled    Cancelled / Missed
```

A missed appointment can be rescheduled while retaining its earlier history. Changes proposed after confirmation remain awaiting student acknowledgement before becoming the new agreed window.

A pickup appointment may exist before an order does. It is linked to the order when staff physically receive and count the clothes. A return appointment is linked to an existing order. A missed return leaves the laundry order ready.

Overdue is calculated from the relevant time and state. It is not a replacement for cleaning, ready, or confirmed.

### 4.3 Data relationships

- One customer can have many orders and appointments.
- One order has one or more item records.
- One order can have many payment entries, issues, and history events.
- Each appointment uses a collection point and a service window.
- A service window has a configured booking capacity.
- A completed hostel pickup links its appointment to the received order.
- Each active collection code belongs to one order and can be used once.

Money will be stored as integer kobo. The order keeps its accepted unit prices, so changing the service catalogue does not change an old receipt. Dates will be stored consistently in UTC and displayed in Africa/Lagos time.

## 5. Steps in handling a request

### 5.1 Example: creating an order at handover

1. The attendant signs in and counts the clothes with the student.
2. The browser sends the customer, items, agreed prices, expected-ready time, and handover confirmation to the API.
3. The API checks the attendant's role and validates the submitted fields.
4. The order service checks the business rules and calculates the total on the server.
5. A database transaction creates the order, item records, receipt reference, and history event. For hostel pickup, it also links and fulfils the pickup appointment.
6. The database commits the changes.
7. The API returns the receipt and current order details.
8. The browser shows success only after receiving confirmation from the server.

A retry key identifies the original submission. If a poor connection causes the same request to be sent again, the server returns the saved result instead of creating another order. Reusing that key with different data returns a conflict.

### 5.2 Example: confirming a hostel appointment

1. A student requests a pickup window at an approved common collection point.
2. The API checks the student's identity and validates the window.
3. An attendant reviews the request and confirms it if capacity remains.
4. Within one transaction, the appointment service locks the relevant service-window record, checks capacity again, and saves the confirmation and history.
5. The student sees the confirmed time on the appointment page.

All operations that reserve, cancel, or move a booking must use the same capacity-control rule. Otherwise, two attendants could each claim the last available space.

### 5.3 Example: returning the clothes

1. The attendant opens the ready order at the counter or hostel point.
2. The student supplies the collection code, and both sides check the item count.
3. The collection service locks the order and its verification record.
4. It checks the ready status, full item confirmation, zero balance, unresolved handover issues, and code validity.
5. One transaction marks the order collected, consumes the code, records the staff member and time, and fulfils the linked return appointment where applicable.
6. The API returns the updated receipt.

If a check fails, the order stays uncollected. A manager override must include a reason and an identity-check record. Codes must be protected in storage, expire, and have limited verification attempts. They must not appear on public bag labels.

## 6. Technology choices and reasons

### 6.1 Python

Python will be the backend language. The business rules involve checks and record handling that can be written clearly in Python. Functions such as checking a balance or deciding whether collection is allowed should be easy for both team members to read.

This is a proposed project choice, not a claim that the team has already implemented the system in Python.

### 6.2 Django

Django will provide the main application framework. It includes authentication, an ORM, database migrations, and administrative tools. This reduces the amount of supporting code the team has to build before working on the laundry requirements.

The admin interface can help manage service categories, collection points, and staff accounts. Sensitive order and payment actions must still use the business services; unrestricted admin edits would bypass the rules.

### 6.3 Django REST Framework

Django REST Framework will provide the JSON API. Its serializers and permission mechanisms fit the need to validate forms and control access to customer orders.

The website can use ordinary HTTP requests to check progress. The first version does not require WebSockets or a real-time messaging system because the PRD allows students to refresh their order page.

### 6.4 PostgreSQL

PostgreSQL will store the records. The data is strongly related: an item belongs to an order, an order belongs to a customer, and a payment belongs to an order.

A relational database fits those relationships and supports transactions, constraints, and row-level locking. These features matter when two attendants update the same order or try to confirm the last place in a pickup window.

PostgreSQL should also be used for integration tests involving concurrency. A different development database could hide differences in locking behaviour.

### 6.5 Sessions and a same-origin website

The website and API will be served under the same origin. Django sessions will identify signed-in users through secure, HttpOnly cookies. State-changing browser requests will require CSRF protection, including the login flow.

This is sufficient for a browser-based MVP. The project does not need a separate token service or mobile application authentication system yet.

### 6.6 Deployment and supporting tools

The first deployment will contain one Django application service behind an HTTPS endpoint and one PostgreSQL database. Secrets will be supplied through environment configuration rather than committed to GitHub. Production will use a production application server, not Django's development server.

Git and GitHub will keep the team's work versioned. Django's test tools will check permissions and business rules. Scheduled management commands will support data-retention cleanup, while database backups will follow the PRD's daily backup requirement.

Exact supported package versions will be selected and pinned when implementation begins. Redis, a message broker, and background task workers are not needed for the current scope.

## 7. Reliability and security decisions

| Concern | Design response |
|---|---|
| A student guesses another receipt ID. | Check ownership on every request and filter all student lists. |
| A retry creates two orders or payments. | Store a unique retry key with the operation and its result in the same transaction. |
| Two attendants edit one order. | Use a version field to reject stale edits, and lock records during payment and collection operations. |
| An accepted price is changed. | Require manager approval and customer acknowledgement; preserve the previous value in history. |
| A payment is entered incorrectly. | Add an authorised reversal referencing the original entry instead of deleting it. |
| A pickup window is overbooked. | Lock its capacity record while reserving or releasing a booking. |
| The internet fails. | Show unconfirmed saves clearly; reconcile numbered paper receipts once using unique fallback references. |
| Records are lost. | Take restricted daily backups and practise restoring them before the pilot. |

Application logs must not contain passwords, collection codes, or unnecessary customer details. Audit history records business changes but is not a substitute for backups. Ordinary staff cannot edit that history.

The proposed 90-day retention rule will be implemented through a scheduled cleanup process, with relevant records retained while an issue remains open. Backup expiration must follow the documented retention cycle.

## 8. Steps for implementing the architecture

1. **Set up the project:** create the Django application, connect PostgreSQL, and keep configuration separate from secrets.
2. **Build accounts and permissions:** establish student, attendant, and manager access before exposing order data.
3. **Build orders and receipts:** add item validation, server-calculated totals, unique receipts, and history.
4. **Add appointments:** support collection points, capacity, confirmations, rescheduling, and actual handover times.
5. **Add payment and collection rules:** implement transaction-safe payment records, reversals, codes, and verified return.
6. **Add complaints and operational views:** allow issue reporting, authorised corrections, overdue filters, and search.
7. **Test realistic failures:** check cross-account access, duplicate submissions, competing bookings, stale edits, and interrupted collection.
8. **Prepare the pilot:** configure HTTPS, backups, logs, retention, and the paper fallback procedure.

The main checks are whether a complete order can move through the service correctly, whether an incomplete or disputed handover is stopped, and whether simultaneous requests preserve accurate records.

## 9. Technical references consulted

- Django documentation: authentication, database transactions, and ORM behaviour.
- Django REST Framework documentation: serializers, permissions, and session authentication.

These references support the technology choices. The module boundaries, workflow rules, and project scope are design decisions based on the Hostel Laundry Pickup Tracker PRD.
