---
name: LivaRava Frontend Date and Timezone Rules
description: "Use when rendering a date or a time in a LivaRava frontend: the display timezone module lib/DateTime.js, date-only controls, showing the zone, server rendering and timezone tests. Continues ../datetime.md."
applyTo: "**/lib/DateTime.js, **/pages/_app.js, **/components/**/*.js, **/pages/**/*.js, **/lib/**/*.js"
---
# Frontend dates and timezones

Continues [`../datetime.md`](../datetime.md), which keeps the instant/wall-clock model and the API v2 reading and sending contract (sections 2 and 3). Sections keep their numbers.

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

## 5) Crossing to a date-only control

A `<input type='date'>`, a calendar or a range picker speaks plain `Date`
objects and reads them through the **browser's** calendar fields, which are
not the configured timezone. Carry a day across that boundary deliberately:
the configured timezone decides which day "today" is, the control then shows
and returns that same day. Two helpers in `lib/DateTime.js` own it
(`toPickerDate`, `toCalendarDate`); formatting a picker's `Date` with a zone
is what silently shifts a filter by one day.

## 6) Showing the zone

Where a screen prints an absolute time in a tooltip or a read-only field, name
the zone with it - `2026-12-11 14:00:00 (EET)`. It costs one format token and
it ends the question of which zone the reader is looking at. A relative time
(`2 hours ago`) is zone-independent and needs nothing.

That difference is also the first diagnostic for a report of a wrong time: if
the relative text is right and only the absolute one is off, the display zone
is wrong; if both are off, the instant itself was parsed or stored wrong.

## 7) Server rendering

Server-side rendering has no user and no browser, so it renders in
`Config.DEFAULT_TIMEZONE`. Where a page prints an absolute date during SSR,
render it behind a client-ready guard, as `livarava-business` does on the
integrations page, or the server's text and the client's will differ and React
will report a hydration mismatch.

## 8) Tests

The rules above are decisions, so they are covered by a suite and not by
inspection. A timezone suite controls its own inputs - it passes the detected
zone in rather than reading the host's - and restores the global zone after
each case, or it changes the result of every suite that runs after it. Cover
both a zone ahead of UTC and one behind it, and both sides of a DST boundary:
a fixed offset standing in for a zone is the defect these tests exist to
catch.

## 9) Reference implementation

`livarava-business` `lib/DateTime.js`, with `tests/DateTime.test.mjs`
(2026-12-11): the resolution order of section 1, `parseApiDateTime` of
section 2, the picker helpers of section 5, 30 tests. Copy it into a project
rather than writing a second one, and keep `Config.DEFAULT_TIMEZONE` as the
only knob.

`livarava-www` carries two older, narrower modules that predate this file and
still work: `lib/UserDateTime.js` formats with `Intl` from `me` passed in per
call site, and `lib/ZonedTime.js` reads an event's own `timezone` for values
that are genuinely wall clocks. When `www` adopts the module above, fold the
first into it; the second stays, because an event's local time is the
deliberate local case of section 1.
