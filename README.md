# Daret

A web platform that runs a rotating savings group (a *daret*, or tontine) transparently: schedule, contributions, payouts and a tamper-resistant record of who paid what.

> Status: work in progress. Design phase (v0.1). Nothing below is implemented yet; the roadmap shows what is planned and when.

## The problem

In Morocco, a daret is a group of N people. Every period (week or month) each member pays a fixed amount, and one member receives the whole pot. Today it runs on a WhatsApp group and a notebook.

What goes wrong:

- Nobody can prove who paid, how much, and when.
- Turn order is argued, or decided by a draw nobody can verify.
- A member who already received the pot stops paying, and the organizer carries the loss.
- Swapping turns or replacing a member is negotiated by message and then forgotten.

Daret records the group's money. It never holds or moves it.

## Who it is for

- **Hamid, organizer.** 45, runs a daret of 10 colleagues. He wants to stop chasing people and settle disputes with facts.
- **Salma, member.** 24, young employee. She wants to know when she receives her turn and to prove she paid.
- **Karim, treasurer.** A trusted member who confirms payments. He wants a clear list of what is pending.

## User stories

1. As an organizer, I create a group with an amount, a period, a number of members and a start date, so the cycle is defined from day one.
2. As an organizer, I invite members with a WhatsApp link.
3. As an organizer, I run a verifiable random draw for the turn order, so nobody can say it was rigged.
4. As a member, I see the schedule and my next due date.
5. As a member, I declare a payment so the treasurer can confirm it.
6. As a treasurer, I confirm or reject a declared payment, so the ledger stays correct.
7. As a member, I propose a turn swap with another member.
8. As an organizer, I see who is late and the late fees owed.

## Planned features

- Groups, invitations, turn order (manual or verifiable draw), generated schedule
- Payment declaration and confirmation, late fees, partial payments, payouts
- Turn swap and member replacement
- Append-only double-entry ledger and audit trail
- Reliability score per member
- Arabic and French interface, right-to-left support
- Roles: organizer, treasurer, member

Out of scope: moving real money, payment gateways, identity verification.

## Planned stack

TypeScript, React, Node.js, Express, PostgreSQL, Docker, Vitest, GitHub Actions.

## Roadmap

1. Design: rules, data model, state machines, static prototype
2. Domain engine in vanilla JavaScript
3. Async and TypeScript
4. Backend and database
5. React front end
6. Complete version 1
7. Version 2: security hardening
8. Deployment and pilot

## Repository layout

- `docs/`: business rules, diagrams, decision records (added this week)

## Author

Badr Eddine Zaroual, engineering student (cybersecurity), EMSI Marrakech.