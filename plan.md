# Intended Plan

## Routes
<!-- ```TS
/api/
// Personal routes
/view-expenses
/view-expenses/:id
/create-expense
-
/debts
// These will be on one page, with a tab feature switching back and fourth
/debts/you-owe
/debts/owes-you
-
// ----------------
//Party Routes
/party
/party/create-party
/party/view-party
/party/view-parties/:id // see if I need to do anything auth wise with this cause how will the party show only for you and not the others?

/party/join
/party/:id/
/party/


// -----------------
//Auth
/api/auth/signup
/api/auth/login
/api/auth/refresh
/api/auth/logout
``` -->


POST   /api/auth/signup
POST   /api/auth/login
POST   /api/auth/refresh
POST   /api/auth/logout

GET    /api/expenses                # personal, non-party expenses
GET    /api/expenses/:id
POST   /api/expenses
PATCH  /api/expenses/:id
DELETE /api/expenses/:id

GET    /api/debts/you-owe
GET    /api/debts/owes-you

POST   /api/parties
GET    /api/parties
GET    /api/parties/:id             # 403 if requester isn't a member
POST   /api/parties/:id/join
GET    /api/parties/:id/expenses
POST   /api/parties/:id/expenses    # body includes split type + split details
POST   /api/parties/:id/payments    # settle up between two members


Users table
user_id,
email - unique,
password_hash, nullable so OAuth works without migrating users again
username


Parties Table
id,
name,
created_by,
created_at

party_members table
party_id,
user_id,
role,(planner, payer, member)
joined_at,
composite PK(party_id, user_id)

expenses table
id,
party_id(nullable so personal expenses or non party expenses work),
paid_by,(user_id)
description,
amount,
currency,
due_date, 
created_at,
location

expense_splits
expense_id,
user_id,
amount_owed,
is_paid,
paid_at,
composit PK (expense_id, user_id)
Equal split: compute amount_owed per member at creation time (handle remainder cents on the last member).
Custom split: client sends explicit per-member amounts; server validates they sum to expenses.amount.


payments (MVP-light): id, from_user_id, to_user_id, party_id, amount, expense_split_id (nullable), created_at — records a settle-up action, flips related expense_splits.is_paid.





Implementation Order
1. server/: scaffold Express + TS, Zod validation, Postgres connection, node-pg-migrate migrations for the tables above.
2. Auth module: signup/login/refresh with bcrypt + JWT; auth middleware for protected routes.
3. Parties: create/join/list/get, with membership-check middleware reused by expense routes.
4. Expenses: CRUD for personal expenses first (simplest), then party expenses with split logic (equal + custom), validated server-side.
5. Debts: aggregate query joining expense_splits + payments to compute net balances per counterpart; expose you-owe / owes-you endpoints.
6. client/: Vite React app — auth pages, party list/detail, expense create/list with split UI (toggle equal vs custom), debts tab view.
7. Shared types/ package for DTOs, imported by both server and client.
