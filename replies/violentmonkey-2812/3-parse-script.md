I'm fine with either place. What I see when comparing them:

- The blacklist lines are an option, not a script, so they would need the same conversion where the option is saved, and their own one-time conversion.
- Here it runs once per rule, when its matcher is created (the matchers are kept in `cacheMat`), so nothing is added per URL, and what is stored stays as the script or the user wrote it.

If you and gera2ld prefer `parseScript` plus a db conversion, tell me and I'll rework it that way.
