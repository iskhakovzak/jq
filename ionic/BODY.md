Issue number: resolves #ISSUE_NUMBER

---------

## What is the current behavior?

`ion-datetime` parses an ISO 8601 `value`, `min` or `max` only when the fractional seconds have exactly three digits. A value such as `2023-03-23T20:19:33.517384` or `2023-03-23T20:19:33.5Z` logs `Unable to parse date string` and is ignored.

## What is the new behavior?

- The date-time and the time-only patterns in `parseDate()` accept one or more fractional digits.
- The fraction is still not part of the parsed `DatetimeParts`, and values that parsed before give the same result.

## Does this introduce a breaking change?

- [ ] Yes
- [x] No

## Other information

The two new cases for shorter and longer fractions in `parse.spec.ts` fail without the change; the third one makes sure that a dot without digits is still rejected. With the same change made in the published 9.1.2 build, the reproduction app from the issue opens both calendars on 23 March 2023 in Chromium. I did not run the E2E and screenshot suites.

The docs currently say that milliseconds are always three digits, so that sentence would need an update after this change.

I prepared this change with the help of an AI assistant (Claude).
