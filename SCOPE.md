# Boxing Coach App — Scope (v1 / MVP)

## One-sentence purpose
A coach creates a boxing workout for a client; the client opens it, runs the
round timer, and logs a note; the coach sees the result.

## Product goal
A simplified Trainerize-style tool for boxing coaches — focused on one job:
assigning structured round-based workouts and tracking completion. Built as a
portfolio project to demonstrate end-to-end product thinking and React Native
development.

## Target users
- **Coach** — manages a small roster of clients, assigns boxing workouts.
- **Client** — an athlete who receives a workout, runs it, and logs the result.

---

## In scope (v1)

### Authentication
- [ ] Email/password sign up and log in
- [ ] Role selection at sign up: "Coach" or "Client"
- [ ] After login, route to the correct experience based on role

### Coach
- [ ] See a list of their clients
- [ ] Create a workout:
  - title
  - number of rounds
  - round duration (seconds)
  - rest duration (seconds)
  - optional coach notes (e.g. "focus on footwork")
- [ ] Assign the workout to a specific client
- [ ] View a client's completed session history (read-only)

### Client
- [ ] See "Today" — the most recent assigned, not-yet-completed workout
- [ ] Run an interval timer that automatically cycles:
  round → rest → round → ... → done
- [ ] On finish, add a short note and mark the workout completed
- [ ] View their own session history

### Data
- [ ] Persist users, workouts, and completion notes (backend TBD in Step 2)

---

## Out of scope (v1) — explicitly deferred
- Payments / subscriptions
- Meal plans, habit tracking
- In-app chat or messaging
- Push notifications
- Video punch tutorials or demos
- Multi-coach organizations / teams
- Offline mode
- Social features, sharing, leaderboards
- Analytics dashboards

> Rule: if a feature does not serve the one-sentence purpose above, it is out of
> scope for v1.

---

## Screens (6 total)
1. Login / Sign up
2. Coach — Client list
3. Coach — Create workout
4. Coach — Client history
5. Client — Today / Timer
6. Client — Own history

Navigation map: Login → (role branch) → Coach flow OR Client flow.

---

## Data model (draft — refined in Step 2)
