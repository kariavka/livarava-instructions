---
name: LivaRava Date and Timezone Rules
description: "Use when printing, parsing, storing or sending a date or a time in any LivaRava project: the timezone a screen renders in, how a value from API v2 is read, and what a client sends back. Covers the frontend DateTime module and the serialization the API owes it."
applyTo: "**/lib/DateTime.js, **/pages/_app.js, **/components/**/*.js, **/pages/**/*.js, **/lib/**/*.js, **/livarava/**/*.py"
---
# Dates and timezones

A date has two parts that are easy to confuse: the **instant** it names, and
the **wall clock** somebody reads it as. Nearly every timezone defect in these
projects comes from one being used where the other was meant. These rules fix
which is which, in one place per project.

Related instructions: `backend/conventions.md` for field naming (`*_at`, `*_date` and
the Neo4j `Abstract` timestamp family), `frontend/api.md` for the JSON:API contract,
`frontend/tests.md` for the suite that holds these rules.

## 1) The display timezone is global, resolved once

A project never hardcodes a zone, and no component picks one of its own. One
module - `lib/DateTime.js` - resolves it and every screen inherits it:

1. the signed-in user's `timezone` profile field, as `/me` returns it;
2. the timezone the browser reports (`moment.tz.guess()`, or
   `Intl.DateTimeFormat().resolvedOptions().timeZone`), for a visitor who has
   not set one;
3. `Config.DEFAULT_TIMEZONE`, which is `'UTC'`.

`UTC` is the default on purpose: it is also what the server renders in, since a
server has no user and no browser to ask, and it is the one zone that never
moves a value it was not meant to move.

A zone that is not in the tz database is never applied, at any step: an empty,
stale or misspelled profile value falls through to the next source rather than
throwing or landing on the host's zone.

- `Europe/Kiev` hardcoded in `pages/_app.js` is the defect this rule replaces.
  It was in every frontend, and it shows every date in Kyiv time: exactly one
  hour out for a manager in CET all year, and in any zone an hour from Kyiv.
- Prefer the canonical `Europe/Kyiv` over the `Europe/Kiev` alias wherever a
  Ukrainian zone is named at all, such as a picker's option list.
- With `moment-timezone`, `setTimezone` sets moment's **default zone**, which
  every `import moment` in the bundle shares. A call site then writes plain
  `moment(value).format(...)` and needs to know nothing about zones. Where a
  project has no moment, the module exposes `Intl` formatters instead and call
  sites go through those - the resolution order above does not change.
- Reading the zone once, at module load, from the cached profile keeps the
  first paint right; re-apply it when the profile arrives from the store, so
  sign-in, a profile change and sign-out all follow.
- Formatting one value in another zone on purpose stays local and explicit:
  `moment(value).tz('Europe/Berlin')`, or the event's own `timezone` field.
  The rule is that nothing *implicitly* uses a zone other than the configured
  one.

## 2) Reading a value from API v2

API v2 serves four shapes, and some of them in the same field:

| Shape | Example | Meaning |
|---|---|---|
| offset `Z` | `2026-12-08T09:32:15.000Z` | an instant |
| explicit offset | `2026-11-22T22:07:33+00:00` | an instant |
| no zone | `2026-12-06T12:00:00` | read as **UTC** |
| date only | `2026-12-11` | a calendar date, no instant |

One function per project parses them - `parseApiDateTime(value)` - and every
screen that prints a date the API sent goes through it:

- **With an offset**: an instant. Show it in the configured timezone.
- **Without one**: read it as UTC. This is a frontend decision taken because
  the alternative is worse: reading it as the viewer's wall clock moves the
  instant by that viewer's offset, two hours in Kyiv in winter and three in
  summer. It is not a licence for the backend to keep sending such values.
- **Date only**: no instant to convert. Keep it in UTC and print the day as
  it arrived; reading it in a zone behind UTC would move it to the day before.
- Parse the zoneless shapes **strictly**, against a listed set of formats, so
  that anything else is refused rather than guessed. `moment(text)` without a
  format falls back to `new Date()`, which guesses and prints a deprecation
  warning in the console.
- Report an unreadable value as "no value" and let the screen say so. A date
  that silently becomes `1970-01-01` is worse than a dash: `new Date(null)` is
  the epoch, not an invalid date, so an absent value is refused before the
  conversion and not after it.

## 3) What a client sends

- Send an **instant with an offset**, from the one moment the user meant:
  `moment(...).toISOString()` or `.format()`. Never send a bare wall clock and
  leave the server to guess which zone it was typed in.
- A wall clock the user typed is read in the configured timezone, which is the
  zone they are reading the rest of the screen in. That is the one place a
  zoneless string legitimately means local time.
- A date-only field sends `YYYY-MM-DD` and nothing else. Do not widen it into
  a timestamp on the way out.

## 4) What the API owes the frontend

Moved to [`backend/datetime.md`](./backend/datetime.md). Sections 1 and 5-9 (display timezone, date-only controls, zone display, server rendering, tests, reference implementation) are in [`frontend/datetime.md`](./frontend/datetime.md).
