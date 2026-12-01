# Hostel Laundry Pickup Tracker — System and Hosting Decisions

**Name:** Kobani Mitchelle
**Course:** BU-COS 209  
**Assignment:** Second Assignment: Architectural Layers and Steps  
**Member:** Member Two  
**Date:** 1 December 2026  
**File:** 02-architecture.md

## 1. Purpose

This document explains three decisions for the Hostel Laundry Pickup Tracker: the shape of the system, the database and hosting arrangement, and which parts to build or obtain from existing tools and services.

It follows the PRD and Member One's architecture. The first version serves one laundry vendor, with counter service and scheduled pickup and return at agreed hostel collection points. Students can check their orders, while staff manage receipts, appointments, payment records, and handovers.

The choices below are a development plan. No hosting service has been purchased and no application has been deployed as part of this document.

## 2. Shape-of-system decision

### 2.1 A browser-based client-server system

The product will be a mobile-friendly website. Students, attendants, and the manager will use a browser rather than install separate applications.

The browser sends requests to one backend application. That application checks permissions, applies the laundry rules, and reads or writes the database. The browser must never access the database directly.

The website and API will share one origin. This keeps session-based login straightforward and allows the same application to serve the website and its JSON endpoints.

### 2.2 A modular monolith

The backend will be one Django application, divided into modules for accounts, orders, appointments, payments, collection, and complaints. These modules are organised within one codebase and released together.

This choice fits the project for three reasons.

First, the initial scope is small: one vendor and a limited set of collection points. Running several independent services would create deployment and monitoring work that the MVP does not need.

Second, the main records depend on one another. When clothes are returned, the system must check the order, balance, item count, and collection code before recording the handover. Keeping these operations together makes it easier to save them in one database transaction.

Third, a team of two needs to understand and troubleshoot the whole system. Separate code modules provide organisation without requiring separate servers.

The trade-off is that a serious fault in the application can affect all features. Changes also need to be tested together before release. For this scope, that is a reasonable cost compared with operating several services.

### 2.3 How the system will run

```text
Student / attendant / manager
             |
      Mobile or desktop browser
             |
            HTTPS
             v
+---------------------------------------+
| Render web service                    |
| Django website + REST API             |
|                                       |
| Accounts | Orders | Appointments      |
| Payments | Collection | Complaints    |
+-------------------|-------------------+
                    |
          Internal database connection
                    v
+---------------------------------------+
| Managed PostgreSQL database           |
| Orders, items, users, payments,        |
| appointments and change history       |
+---------------------------------------+
                    |
          Scheduled backup export
                    v
         Restricted backup storage
```

The backup export will run as a scheduled maintenance task. It is not part of a student's ordinary request.

Normal operations will be synchronous: the browser sends a request and receives the result. Students refresh the order page to see changes. Automatic messages, live driver positions, a separate delivery-rider service, and route optimisation remain outside the first version.

### 2.4 Alternatives considered

| Option | Why it was not selected for the MVP |
|---|---|
| Microservices | Adds service communication, separate deployments, and cross-service consistency problems before there is a need for independent scaling. |
| Separate serverless functions for every action | Could work, but would split related workflows across functions and add connection and deployment decisions for a small team. |
| Native mobile apps | Would add app development and distribution work when the required actions can be handled in a browser. |
| A shared spreadsheet | Could support an early manual trial, but customer access, collection verification, and controlled corrections would need additional safeguards. |

If usage grows, the first response will be to measure slow queries, improve indexes, and increase application or database resources. A move to microservices should follow an observed need, not a prediction.

## 3. Database decision

### 3.1 PostgreSQL as the main database

The system will use PostgreSQL, accessed through Django's ORM. This agrees with Member One's technology choice.

Laundry records have clear relationships. An order belongs to a customer, contains items, and can have several payments, complaints, and history entries. Appointments connect a customer to a collection point and an available time window. A relational database suits this structure.

The database also needs to protect operations involving several records. For example, marking clothes collected and consuming the collection code must either both succeed or both fail. Transactions support that requirement.

PostgreSQL's constraints and locking features also help with simultaneous requests. If two attendants try to confirm the last place in a pickup window, the system must not accept both.

### 3.2 Main records and relationships

| Record | Purpose and relationship |
|---|---|
| User | Identifies a student or staff member and their access role. One student can have many orders. |
| Order | Holds the receipt reference, customer, service mode, status, accepted total, and expected-ready times. |
| OrderItem | Belongs to one order and stores the item description, quantity, service, and accepted unit price. |
| CollectionPoint | Identifies an approved counter or common hostel handover point. |
| ServiceWindow | Defines a handover time range and its booking capacity. |
| Appointment | Records a pickup or return booking, customer, window, status, and actual handover time. Pickup appointments link to an order when clothes are received. |
| ScheduleRevision | Preserves proposed changes, reasons, acknowledgement, and earlier appointment details. |
| PaymentEntry | Records an external payment, refund, or reversal against an order. A reversal references the original entry. |
| CollectionVerification | Holds the protected code details, expiry, attempt count, and use or override record. |
| Issue | Connects a complaint and its resolution to the relevant order. |
| OrderEvent | Records important changes, including who acted, when, and why. |

A separate table is not needed for every dashboard figure. Totals such as overdue orders can be calculated from existing records.

### 3.3 Rules for keeping records consistent

The following rules belong in the implementation:

- Receipt numbers must be unique.
- Item quantities must be positive whole numbers.
- Monetary amounts must use integer kobo rather than floating-point values.
- Each accepted order keeps its original unit prices; later catalogue changes must not rewrite earlier receipts.
- Related records use foreign keys so that an item or payment cannot refer to a nonexistent order.
- Order creation, payments, and collection use transactions and unique retry keys.
- Changes to an accepted count or price require the manager's reason and recorded customer acknowledgement.
- Payment corrections use reversal entries instead of silently deleting the original payment.
- Important events are not editable by ordinary staff.

The application will lock the relevant order when recording a payment or completing collection. All appointment confirmation and cancellation paths will follow the same locking rule for the affected service window. When moving between windows, locks must be acquired in a consistent order to reduce deadlock risk.

An order version number will help reject a stale edit. If another attendant has changed the order since it was opened, the second attendant must refresh rather than overwrite the newer record.

Indexes will support receipt lookup, a student's order history, open-order status filters, and appointment-window searches. Indexes will be added for actual queries rather than every field.

### 3.4 Why not a different database?

SQLite is convenient for small demonstrations, but the pilot needs concurrent staff updates and PostgreSQL-specific locking behaviour. Development and integration tests should therefore use PostgreSQL too.

A document database could store these records, but the relationships and multi-record rules are central to this project. PostgreSQL provides a straightforward fit without requiring the team to organise order, payment, and appointment consistency around a different data model.

## 4. Hosting plan

### 4.1 Render web service and managed PostgreSQL

The proposed host is Render: one web service for Django and a managed PostgreSQL instance in the same region and workspace.

Render's Django deployment guidance describes this arrangement and the use of an internal database connection. This reduces the server administration required from the team. The provider manages the hosting infrastructure, while the team remains responsible for application settings, permissions, migrations, and checking recovery procedures.

A persistent paid database plan and an appropriately sized web-service plan are the proposed choices for a real pilot. Current prices and plan limits must be checked before purchase. A temporary demonstration environment must not be treated as reliable storage for real customer orders.

### 4.2 Deployment steps

1. Keep the application in the team's GitHub repository. Select a reviewed application branch for deployment rather than deploying every member's submission branch.
2. Create the PostgreSQL instance and the Django web service in the same region and workspace.
3. Store the database connection string, Django secret key, and other secrets in the hosting service's environment settings.
4. Configure the application to use the internal database connection. Restrict external database access to authorised maintenance needs.
5. Install pinned dependencies, collect static files, and run reviewed database migrations as a controlled deployment step.
6. Start Django with a production application server such as Gunicorn. Do not use the development server for the pilot.
7. Enable the production security settings: HTTPS, secure session cookies, CSRF protection, approved hostnames, and disabled debug output.
8. Create the manager account securely, then test a student order, an appointment, a payment, and a completed handover.
9. Check logs and a simple health endpoint before inviting pilot users.

Migrations must not run independently in every web process. Before a risky schema change, take a backup and check how the application can be rolled back without assuming that a database change reverses itself.

The first version can use the provider's assigned web address. A custom domain can be purchased later if it becomes useful.

### 4.3 Backups and recovery

The PRD requires daily restricted backups and a restore test before launch. The plan is to combine the managed database's recovery features with a scheduled daily PostgreSQL export to private durable storage outside the web service's temporary filesystem.

Render documents point-in-time recovery for paid PostgreSQL databases. Recovery windows and export retention depend on the provider's current offering, so these must be checked against the project's needs.

The daily export task must log success or failure. A failed backup must be investigated rather than assumed to have succeeded. Backup credentials should grant only the access needed for the task.

Before the pilot, restore an export into a separate test database and check a sample order, its items, payments, appointments, and history. Do not test restoration by overwriting the live database.

For the pilot, the proposed recovery objectives are at most 24 hours of data loss from the independent daily export and restoration within one working day. These are targets to test, not guarantees. Paper receipts provide a way to reconcile transactions recorded during an outage.

### 4.4 Privacy and operational limits

Only the application and authorised maintenance users should access the database. Students must receive their own order information through permission-checked API requests.

The service needs a customer's name, login contact, and agreed collection point. It does not need individual hostel room numbers or copies of identity cards. Passwords, collection codes, and full database connection strings must not appear in logs or GitHub.

The PRD's proposed 90-day retention period applies after collection or cancellation, with relevant records kept while a complaint remains open. Scheduled cleanup and backup expiry must follow the documented retention policy. If an older backup is restored, expired records must be removed again before ordinary access resumes.

The team must also confirm that the selected hosting region and provider terms are acceptable before putting real student data into the pilot.

## 5. What to build and what to obtain

The main decision is to build the laundry-specific workflow and use existing tools for general infrastructure. “Obtain” includes both paid services and free, maintained open-source tools.

### 5.1 What we will build

| Part | Reason to build it |
|---|---|
| Itemised order and receipt workflow | Must reflect the agreed count, accepted prices, and physical handover in our PRD. |
| Cleaning-state rules | Must prevent invalid transitions and distinguish ready from actually returned. |
| Hostel scheduling | Must handle the vendor's windows, capacity, student acknowledgement, and missed appointments. |
| Payment-recording rules | Must support external payments and controlled corrections without pretending to process money online. |
| Collection checks | Must combine the item count, balance, code, and unresolved handover issues. |
| Complaint and correction workflow | Must keep disputes connected to the original receipt and preserve earlier values. |
| Student order page and staff dashboard | Must show the particular information each user is permitted to see. |
| Business audit events | Must explain changes to prices, counts, schedules, and handovers. |

The team will implement and test these rules even when a framework provides the underlying database or request-handling tools.

### 5.2 What we will use or pay for

| Tool or service | Decision | Reason |
|---|---|---|
| Python, Django, and Django REST Framework | Use existing open-source software. | Provides the language, application framework, ORM, validation tools, and API structure. |
| Django authentication and sessions | Use and configure. | Avoids inventing password storage and browser-session mechanisms. Project-specific permissions still need to be written. |
| PostgreSQL | Use the existing database engine. | Provides relational storage, transactions, constraints, and locking. |
| Managed application hosting | Pay for a suitable pilot plan when deployment is approved. | Reduces server setup and maintenance work. |
| Managed PostgreSQL hosting | Pay for persistent storage and an appropriate recovery plan. | Avoids operating a database server on a team member's laptop. |
| Private backup storage | Use a suitable managed storage service. | Keeps exports away from the web service's temporary filesystem. |
| Git and GitHub | Use for version control and collaboration. | Keeps changes reviewable and supports the assignment's branch submission process. |
| Physical labels or receipt stationery | Obtain basic supplies from the vendor or purchase them if needed. | A digital record still needs to match the actual clothes. |
| Custom domain | Defer. | The assigned hosting address is sufficient for the pilot. |

We will not purchase a payment gateway, messaging subscription, or live delivery-tracking service for the first version. Those features are outside the agreed scope.

### 5.3 Why not buy a complete laundry platform?

A complete platform may already provide receipts and order tracking. For the actual vendor, it should remain an option worth comparing.

For this project, the proposed build is a narrow system tied to the PRD and the learning objective of designing a backend. It gives the team control over the hostel appointment process and collection rules. This does not prove that custom software would be cheaper or better for every vendor.

If the vendor already has an effective platform, the team should not replace it merely to introduce another system. A classroom prototype can be assessed separately from a decision to use it with real orders.

## 6. Main trade-offs and review points

| Decision | Benefit | Cost or risk to review |
|---|---|---|
| One modular application | Easier deployment and consistent business transactions. | A serious application fault can affect the entire service. |
| PostgreSQL | Strong fit for related records and concurrent updates. | Requires careful migrations, queries, and connection management. |
| Managed hosting | Less infrastructure work for a small team. | Recurring cost, provider limits, and dependence on the provider. |
| Build the core workflow | Direct control over the PRD's rules. | The team must maintain, secure, and test it. |
| Use framework authentication | Reuses established mechanisms. | Incorrect configuration or missing ownership checks can still expose data. |

Before deployment, the team needs a vendor willing to participate, an agreed operating budget, a tested backup restore, and working permission and concurrency checks. If the budget is unavailable, the project can remain a local demonstration using synthetic records until a suitable pilot environment is funded.

## 7. Documentation consulted

- Render documentation: Deploy a Django App on Render.
- Render documentation: Create and Connect to Render Postgres.
- Render documentation: Render Postgres Recovery and Backups.
- Project documents: PRD.md and 01-architecture.md.

Hosting documentation was checked on 1 December 2026. Provider features, prices, and limits should be checked again when deployment begins.
