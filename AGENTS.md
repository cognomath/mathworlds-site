# mathworlds-site

This project has no `test` task and no `check` task.
`./gradlew check` fails while configuring included builds, then reports that the task is missing.
Generate with `./gradlew generateSite`.
CI runs `./gradlew generateSite`.
Smoke-test this checkout with `./gradlew help`.
