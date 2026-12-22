# Glossary

One concept — one word. The code and the API use the identifier given in parentheses.

- **Window** (`window`) — the interval in which a host accepts submissions (for example,
  Thu 15:00–18:00). Created by a teacher. Not "session", not "shift", not "appointment block".
  `Window.status` in the current contract is `open` or `cancelled` only. Cancelling a window
  (§2.5) is not the same thing as refusing a booking for another reason.
- **Booking closed (current UI)** — the slot caption used when `taken = false` and
  `bookable = false` (`design/state-map.md` §1, variant `closed`). Today that row is written
  for the 2-hour threshold (§3.4). It is not a cancelled window, and it is not a taken slot.
  A new window-level state must not reuse this caption or this variant unless the owner and
  the state map say so.
- **Slot** (`slot`) — a fixed-length part of a window (15 minutes by default) for one student. Not
  "cell", not "row".
- **Booking** (`booking`) — a student, a slot and an assignment. Statuses: `active`, `cancelled`. Not
  "reservation", not "request".
- **Active booking** (`status=active`) — a booking that has not been cancelled. A past slot with an
  active booking is still a booking with status `active`; "past" is a matter of time.
- **Assignment** (`assignment`) — a homework or lab of the course submitted in a slot. Not "task",
  not "work".
- **Host** (`host`) — the teacher or assistant assigned to the window. Not "examiner".
- **Teacher** (`role=teacher`) — the course owner; opens windows and sees everything.
- **Assistant** (`role=assistant`) — hosts in their own windows. Not "TA", not "helper".
- **Student** (`role=student`) — books a slot.
- **Attendance** (`attendance`) — the mark made after the slot starts: `attended` or `no_show`, `null`
  before it is set. Not "presence".
- **No-show** (`no_show`) — a booking marked as not attended. A cancelled booking is never a no-show.
  Not "skip".
- **No-show counter** (`noShowCount`) — the number of no-shows a student has in the course; at ≥ 2,
  self-booking is closed.
- **Day schedule** (`schedule/day`) — the slots and bookings of the day for a host. Not "journal",
  not "timetable".
- **Booking and cancellation threshold** — at least 2 hours before the slot starts, boundary inclusive
  (REG-QUEUE-2 §3.4, §4.1). Not "2 hours before" without "at least".
- **Moment of the check** (`now`) — the server time in UTC at the moment a request is handled; the
  client clock is not used.
- **Reglament edition** (`REG-QUEUE-N`) — a version of the document with `status` and
  `effective_from` metadata; the edition in force at the moment of the check applies. Not "latest
  version".
