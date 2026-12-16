[English](ROADMAP.md) · [Русский](ROADMAP.ru.md) · [All roadmaps](https://github.com/MaxRust-Labs/.github/blob/main/ROADMAP.md) · [Milestone 0.2.0](https://github.com/MaxRust-Labs/max-sdks/milestone/1)

# max-sdks · 0.2.0

Release tooling for six SDKs.

Each row links to its GitHub issue. Versions are targets, not published tags.

| Version | Work | Acceptance criteria |
|---|---|---|
| [0.1.0](https://github.com/MaxRust-Labs/max-sdks/issues/1) | Create typescript, python, go, php, java and dotnet directories | Document development setup and naming for every language |
| [0.1.1](https://github.com/MaxRust-Labs/max-sdks/issues/2) | Pin the OpenAPI specification from max-server | Detect a breaking schema change in a test fixture |
| [0.1.2](https://github.com/MaxRust-Labs/max-sdks/issues/3) | Specify authorization, timeouts and HTTP errors | Define expected results for success, invalid keys and timeout |
| [0.1.3](https://github.com/MaxRust-Labs/max-sdks/issues/4) | Prepare shared scenarios for mock MaxServer | Test creation, status and deletion with a single fixture set |
| [0.1.4](https://github.com/MaxRust-Labs/max-sdks/issues/5) | Check model generation, doc templates and release rules | CI validates the schema and reproduces generation without publishing packages |
| [0.2.0](https://github.com/MaxRust-Labs/max-sdks/issues/6) | Release tooling for six SDKs | Verify the MaxServer contract and client schedule. TypeScript and Python in 0.4, Go and PHP in 0.5, Java and C# in 0.6 |

Related work · [max-server#5](https://github.com/MaxRust-Labs/max-server/issues/5)

## When MAX changes

Plan daily checks of public Mobile and Web versions and offline tests via [MAX Watch](https://github.com/MaxRust-Labs/.github/issues/3). Server changes can be silent. Verify live behavior manually before releases and after incident reports. Keep account data out of CI.

Add a regression test for each confirmed break. A critical fix takes the next free patch number on the affected project. Shift planned numbers in both roadmaps and issues, and port the fix to main. Never reuse tags.
