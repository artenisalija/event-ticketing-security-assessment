# Event and Ticketing Company: Security Assessment

**Type:** Manual web application assessment under an authorized program
**Date:** December 2026
**Researcher:** [Artenis Alija](https://github.com/artenisalija)

> The company is not named. This page lists the procedures used and the checks that held. It is not a full account of the assessment: anything reportable goes only to the company, through its program.

---

## Overview

The business runs large events, with ticket sales, travel packages, a customer account and a mobile application. The questions were whether an ordinary customer could reach administrative functions or another customer's data.

---

## Ground Rules

- Scope and rules read before any request
- No automated vulnerability scanners, brute force or denial of service
- Researcher-owned test accounts only
- No orders, reservations or changes to stock
- Read-only requests for administrative functions

---

## Procedures and Results

| Procedure | What was checked | Result |
|---|---|---|
| Function-level authorization | Ordinary customer calling administrative read functions | Refused, or no foreign data returned |
| Mass assignment | Adding roles, permissions and tags to a profile update | Ignored; normal changes in the same request were saved |
| Registration tampering | Adding an administrator role during sign-up | Ignored; the account stayed an ordinary customer |
| Identity trust | Sending another customer's ID to the travel booking service | Ignored; the service used the signed-in identity |
| Token validation | Unsigned, altered and foreign tokens in the waiting queue and mobile service | Refused |
| Unauthenticated access | Calling staff functions without logging in | Refused on all real routes tried |

**Not covered:** Real orders and tickets, payments, staff accounts and administrative write actions.

---

## How Results Were Confirmed

- **Control first.** Where possible, the action was shown to work for its rightful owner before it was tried from elsewhere.
- **Content over status codes.** The check was whose data came back and whether anything changed.
- **Inconclusive is not secure.** Tests that proved nothing either way are left out of the table.

---

## Lessons for Similar Systems

1. Decide roles on the server, never from sign-up or profile data.
2. Take the customer identity from the session and ignore IDs sent by the browser.
3. Send a permitted change together with a forbidden one: it shows the request really was processed.

---

A short assessment cannot prove that a platform has no vulnerabilities.

*Only test systems you own or have explicit permission to test.*
