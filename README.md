# ShiftChange

**A shift-swap platform for train crews: post the shift you want to give away, find a colleague who wants it, and get notified the moment someone accepts.**

On-board crews at a rail operator swapped shifts through group chats and phone calls. Offers got lost, swaps were agreed twice, and nobody could see at a glance who was free on a given day. ShiftChange puts every offer and request in one place, matched against each person's real roster.

> Built and pitched to senior management at a rail operator. Six weeks later, the company rolled out the equivalent module from its rostering vendor.

*The code is private. It is available on request for hiring processes.*

## What it does

- **Calendar of your own shifts**, loaded from the company's rostering system, so nobody types their roster by hand.
- **Offer or request a swap** for a given day, and see the offers that fit your schedule.
- **Swap requests** with accept and reject, and a clear status for each one.
- **Notifications** the moment something happens: push notifications on the phone, plus email and team-chat alerts.
- **Installable on Android and iOS** as a progressive web app (PWA), with no app-store release needed.
- Accounts with registration, login and role-specific data for each crew member.

## Architecture

```mermaid
flowchart LR
    Crew["Crew member<br/>PWA on Android / iOS"] --> FE["Frontend<br/>React, TypeScript, Tailwind"]
    FE -- "REST + JWT" --> API["Backend API<br/>Node.js, Express"]
    API --> DB[("MongoDB")]
    API -- "roster sync" --> Roster["Company rostering system"]
    API -- "push" --> Push["Push notifications"]
    API -- "alerts" --> Mail["Email / team chat"]
```

| Part | Stack |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind, shadcn/ui, TanStack Query, React Hook Form, Zod; installable PWA |
| Backend | Node.js, Express, MongoDB (Mongoose, soft delete), JWT, bcrypt, express-validator, Swagger/OpenAPI docs |
| Security | Helmet, rate limiting, CORS, request validation on every endpoint |
| Notifications | Push notifications (first Firebase, later OneSignal), email, team-chat webhooks |
| Tests | Jest and Supertest |

## Key technical decisions

1. **A PWA instead of two native apps.** One codebase reaches both Android and iOS, and crews install it from the browser. No app-store review was needed for an internal tool.
2. **Rosters come from the real system.** Swaps only make sense against the shifts people actually have, so the backend syncs each crew member's roster instead of asking them to type it in.
3. **Integration without an official API.** The rostering vendor offered no API to the company at the time, so the sync had to work from what crew members could already see. It worked, but it was the most fragile part of the system: the vendor's own module, built on its internal API, was naturally more robust.
4. **Validation and limits at the edge.** Every endpoint validates its input, and rate limiting and secure headers are on by default, because the app handled personal schedules.
5. **Documented API.** The backend publishes its OpenAPI (Swagger) documentation, so the frontend and future integrations work from the same contract.

## My role

Designed and built the whole product on my own, from the backend and the roster integration to the frontend and notifications, and presented it to the company's senior management.

## What happened next

The platform never reached production. After the presentation, the company enabled the equivalent module from its rostering vendor, about six weeks later. The project showed the need and a working solution; the vendor's version had something mine could not: direct access to its own API.

## Known limitations

- The roster sync depended on the rostering system's pages, not on an API, so a change on their side could break it.
- It was tested with a small group of colleagues, never at company scale.

## Access

The code is private; available on request for hiring processes. All rights reserved.

