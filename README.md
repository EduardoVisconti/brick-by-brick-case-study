# Brick by Brick: case study

**An offline-first training app for people who lift, run and race HYROX, and want all of it in one place.**
iOS and web, in English and Brazilian Portuguese. Designed and built alone by Eduardo Visconti since March 2026.

<p>
  <img alt="Expo SDK 54" src="https://img.shields.io/badge/Expo-SDK%2054-000?logo=expo&logoColor=fff">
  <img alt="React Native 0.81" src="https://img.shields.io/badge/React%20Native-0.81-61dafb?logo=react&logoColor=000">
  <img alt="TypeScript strict" src="https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=fff">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-Postgres%20%2B%20RLS-3ecf8e?logo=supabase&logoColor=fff">
</p>

**Site:** [getbrickbybrick.com](https://getbrickbybrick.com) · **Web app:** [app.getbrickbybrick.com](https://app.getbrickbybrick.com) · **iOS:** TestFlight beta, App Store release in progress

<table>
  <tr>
    <td><img src="images/01-today.jpg" width="250" alt="Today screen with the day's planned workout, a how-are-you check-in, the week and habits"></td>
    <td><img src="images/02-program.jpg" width="250" alt="An eight-week HYROX program in its third week, with today's session and the week's plan"></td>
    <td><img src="images/03-session.jpg" width="250" alt="Workout in progress: a timed rounds block with reps, load and time per round"></td>
  </tr>
</table>

> This repository is a write-up. It holds **no product source code**: Brick by Brick is a commercial
> product under a proprietary license. What follows is how it is built and why.

---

## At a glance

- **Role:** sole engineer and designer, from architecture and interface to CI and the App Store.
- **Stack:** Expo and React Native, TypeScript in strict mode, Zustand, Supabase (Auth, Postgres with row-level security, Edge Functions).
- **Scale of the codebase:** 1,200+ test files, 60+ database migrations, 17 architecture decision records, 3,000+ commits.
- **Platforms:** iOS (with Apple Health, Apple Watch and Live Activities) and a web app from the same code. Android comes later.

---

## The constraint that shaped everything

People train in basements, in gyms with no signal and on trails. An app that needs the network in the
middle of a workout fails at the exact moment it is being used.

So the phone is the **source of truth**. Every write lands on the device first, and the server is a
copy that catches up in the background. Most of the decisions below follow from that one.

```mermaid
flowchart LR
  UI[Screens] --> H[Hooks]
  H --> S[Services]
  S --> L[(Local storage<br/>source of truth)]
  L --> Q[Serial sync queue]
  Q <-->|pull, then push| DB[(Postgres<br/>row-level security)]
  DB --- T[Triggers reject<br/>stale writes]
```

Sync runs on sign-in, when the app returns to the foreground and when the network comes back. A
burst of local writes collapses into one push, and a serial queue keeps pull and push from crossing.

---

## Problems worth writing about

### 1. Deletion is the hard half of sync

Last-write-wins on updates is easy. Deletion is where it breaks. If a delete means "the row is gone",
any device that still has the row syncs it back, and the record comes back to life. The user deletes
a workout, reopens the app, and it is there again.

Here a deletion is a **tombstone**: a record that says "deleted, at this time". It goes through the
same last-write-wins rule as every other write, compared on each row's update time, so it only beats a version older than itself. The
rule holds in four places at once: the client merge, the push, the pull and a Postgres trigger that
refuses a write older than what the server already has. Property-based tests simulate two devices with
skewed clocks.

### 2. A test suite that runs in UTC cannot see date bugs

A training log lives on "today", and "today" is a local-time question. CI runs in UTC, where the local
day and the UTC day are the same, so no test can tell them apart. Every off-by-one-day bug passes.

The day-boundary tests therefore run a second time outside UTC: under Tokyo, where the two days
differ, and under New York for the daylight-saving changes. Code that swaps a local date for a UTC one
fails there instead of shipping.

### 3. Rules that a machine checks

Screens may not import services or the database client, and features stay inside their own folders.
A rule like that, written in a document, decays within a month. Here a structure audit fails the
pull request that breaks it, and the same idea runs through the repository: custom lint rules, a
file-size ceiling, an i18n audit that checks both languages, and tests for every one of those checks.

### 4. A merge gate that runs on my machine

The whole merge gate is one local command, so it does not depend on a CI provider. That paid off in
November 2026, when the free CI minutes ran out and nothing got merged without checks. It runs lint, types, the full test
suite, the time-zone tests, security checks, semgrep, gitleaks and a visual check, in order, and
stops at the first failure.

The main branch requires three green statuses. When CI cannot run, a signed run of the local gate
executes on a clean checkout of the exact commit and publishes those statuses, stating that they came
from the local gate. It never overwrites a status that CI already set. When CI runs again, the rules
stay the same.

### 5. Screens you can photograph

A demo mode renders every screen with seeded data and no account. The gate exports it
to the web, photographs each screen at 375 and 320 pixels wide and fails when a word gets split across two
lines, which matters in an app that ships in two languages with very different word lengths. The
App Store screenshots in this README are built from it.

---

## Decisions, and why

Each one is recorded as an ADR in the private repository.

| Decision | Instead of | Why |
|---|---|---|
| Expo and React Native | Native Swift and Kotlin | One codebase for iOS, web and later Android, in the React and TypeScript I already knew well |
| Local storage as the source of truth | Online-first with a cache | Training happens where the signal is worst |
| Keep a simple key-value store | The local database first planned for later | The move was deferred until the product proved itself, and sync was built on the simple store |
| Supabase | A backend of my own | Postgres, auth and storage free to start, with row-level security and triggers that enforce sync rules on the server |
| Own sync engine with last-write-wins and tombstones | The sync of the planned local database | The rules are few and strict, and owning them let deletion be fixed by construction |
| Feature folders with strict layers | Folders by file type | A change stays inside one domain, and the layering can be checked by a script |
| Workouts made of blocks (sets, rounds, AMRAP, EMOM, intervals, cardio) | A flat list of exercises | HYROX and functional training do not fit a flat list |
| Own fatal-error handler | The error SDK's default handler | In release builds, the default path turned every fatal JavaScript error into a native crash that hid the real error |

---

## Security and privacy

- Every table has row-level security with **both** `USING` and `WITH CHECK` bound to the signed-in
  user. `USING` alone is the common mistake: it filters reads and still lets a user write rows in
  someone else's name. Server-side tests check that one user cannot reach another's data.
- The user id on every row sent to the server comes from the session, never from the row.
- Only the public anonymous key reaches the client. Build and deploy secrets live only in CI.
- Account deletion is inside the app, removes every row in cascade and revokes Sign in with Apple.
- Error reports strip personal data before they leave the device.

---

## What is in the product

- **Workouts built from blocks**, each with its own clock during the session: sets, rounds for time,
  AMRAP, EMOM, intervals and cardio, with warm-up, failure and drop sets and supersets.
- **Programs and plans** that end on race day: multi-week HYROX and strength programs, running plans
  from a first 5K to the marathon, and weekly splits, with paces taken from recent runs.
- **HYROX:** a predicted finish time against your goal, and the stations where you lose time.
- **Progress:** personal records marked during the session, estimated 1RM, sets per muscle, and one
  load scale for strength, running and HYROX together.
- **Apple Health and Apple Watch:** watch workouts come in with heart-rate zones, planned workouts go
  to the wrist, and the session shows on the Lock Screen and in the Dynamic Island.
- Habits, water, body weight and measurements, achievements, CSV import and export, and Sign in with Apple.

<table>
  <tr>
    <td><img src="images/04-hyrox.jpg" width="190" alt="HYROX race prediction with goal, range and where time is lost"></td>
    <td><img src="images/05-weekly-summary.jpg" width="190" alt="Weekly summary with streak, sessions, volume and hybrid load"></td>
    <td><img src="images/06-sets-per-muscle.jpg" width="190" alt="Sets per muscle this week against a target range"></td>
    <td><img src="images/07-workout-done.jpg" width="190" alt="Workout summary with duration, volume, new records and heart rate zones"></td>
  </tr>
  <tr>
    <td><img src="images/08-records.jpg" width="190" alt="Personal records for lifts, runs and blocks, with the date each was set"></td>
    <td><img src="images/09-running-plan.jpg" width="190" alt="A 5K running plan that offers to set paces from a recent run"></td>
    <td><img src="images/10-apple-health.jpg" width="190" alt="Apple Health and Apple Watch settings"></td>
  </tr>
</table>

---

## Where it is going

Brick by Brick is for people who train across strength, running and HYROX, and it ships in Brazil and
the United States from the first release. Next up: the App Store release, a morning note with the
day's planned workout, onboarding that reads training history from Apple Health, multi-week plans for
cycling, swimming and brick sessions, and faster loading for long training histories.

---

*Contact: [LinkedIn](https://www.linkedin.com/in/eduardo-visconti/).*
