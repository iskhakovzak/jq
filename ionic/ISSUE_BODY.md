### Prerequisites

- [x] I have read the [Contributing Guidelines](https://github.com/ionic-team/ionic-framework/blob/main/docs/CONTRIBUTING.md#creating-an-issue).
- [x] I agree to follow the [Code of Conduct](https://ionicframework.com/code-of-conduct).
- [x] I have searched for [existing issues](https://github.com/ionic-team/ionic-framework/issues) that already report this problem, without success.

### Ionic Framework Version

v8.x, v9.x

### Current Behavior

`ion-datetime` parses an ISO 8601 string only when its fractional seconds have exactly three digits (`2023-03-23T20:19:33.517`). With any other number of digits the value is ignored:

```html
<ion-datetime value="2023-03-23T20:19:33.517384"></ion-datetime>
```

The console shows `[Ionic Warning]: [ion-datetime] - Unable to parse date string: 2023-03-23T20:19:33.517384. Please provide a valid ISO 8601 datetime string.` and the calendar opens on May 2021 with no day selected. `min` and `max` go through the same parser.

Timestamps with six fractional digits are common in API responses, for example from Python's `datetime.isoformat()`, and `new Date()` accepts them.

The [docs](https://ionicframework.com/docs/api/datetime) do say that milliseconds are "always three-digits". They also say that second and millisecond values are ignored, so I did not expect a longer fraction to make the component drop the date and time as well.

### Expected Behavior

The value should be parsed like the three-digit form: March 2023 with day 23 selected. ISO 8601 does not limit the number of fractional digits, and the [W3C note](https://www.w3.org/TR/NOTE-datetime) linked in the docs describes the fraction as "one or more digits".

### Steps to Reproduce

1. Run the linked app with `npm install` and `npm run dev`.
2. The first `ion-datetime` (3 fractional digits) opens on 23 March 2023.
3. The second one (same time, 6 fractional digits) opens on May 2021, and the warning is in the console.

### Code Reproduction URL

https://github.com/iskhakovzak/ionic-framework/tree/repro-datetime-fractional-seconds

### Ionic Info

The app uses `@ionic/core` directly, without the Ionic CLI project files.

```
Ionic:

   Ionic CLI   : 7.2.1
   @ionic/core : 9.1.2 (same result with 8.8.22)

System:

   NodeJS : v22.24.0
   npm    : 10.9.9
   OS     : Linux 6.18
```

### Additional Information

The patterns are `ISO_8601_REGEXP` and `TIME_REGEXP` in `core/src/components/datetime/utils/parse.ts`: both use `(?:\.(\d{3}))?` for the fraction. I have a small fix with tests and will open a PR. If you accept it, the "always three-digits" sentence in the docs would need an update too. I can send that as well.

I found this with the help of an AI assistant (Claude).
