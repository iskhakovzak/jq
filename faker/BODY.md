<!-- Please run `pnpm run preflight` before opening a Pull Request to ensure that your code fulfills the minimal requirements for our project. -->

<!-- Please first read https://github.com/faker-js/faker/blob/next/CONTRIBUTING.md -->

<!-- Help us by writing a correct PR title following this guide: https://fakerjs.dev/contributing/submit-a-pull-request#the-pull-request-title -->

56 of the 416 `uz_UZ_latin` last names are not well-formed Uzbek surnames, so generated names look wrong to Uzbek readers. They add "-yev"/"-yeva" to a given name that ends in a consonant: `Anvaryev`, `Botiryeva`, `Jasuryev`. These names take "-ov"/"-ova", as 316 other entries of the same list do; "-yev"/"-yeva" follows a vowel (`Aliyev`).

This changes them in place to `Anvarov`, `Botirova`, `Jasurov` and so on. No entry is added or removed.

18 entries built on "-ulloh" names (`Asadullohyev`) have the same problem. I left them, because both `Asadullohov` and `Asadullayev` are possible and I would rather not guess. `location/street_name_part.ts` contains some of the same surnames and is not changed here.

I prepared this with the help of an AI assistant (Claude). Most of the new forms can be found as real surnames online; a few rare ones (`Mavdudov`, `Munifov`, `Rafidov`, `Raifov`, `Safirov`) only follow the pattern. No native speaker has checked them.
