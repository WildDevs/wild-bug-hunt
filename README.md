# Wild Bug Hunt

<div align="center">

<img src="docs/assets/hero-hub.svg" alt="Wild Bug Hunt: one hunt, four languages" width="900">

<p><strong>One hunt. Four languages. Thirty-six bugs to find.</strong></p>

<a href="#the-four-tracks"><img src="https://img.shields.io/badge/tracks-4-F4512B" alt="4 tracks"></a>
<a href="spec/challenges.json"><img src="https://img.shields.io/badge/challenges-36-2EA44F" alt="36 challenges"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
<a href="https://discord.wild-devs.net"><img src="https://img.shields.io/badge/Discord-join%20the%20community-5865F2?logo=discord&logoColor=white" alt="Discord"></a>

</div>

Wild Bug Hunt is a hands-on debugging playground for IT learners. Every track
contains nine small projects with one realistic bug and a failing test. Read the
failure, form a hypothesis, change the smallest amount of code, and run the test
again. The failing test is the lesson.

The same nine challenges are available in JavaScript, Python, Java and C#. Each
track is an independent repository with its own native tooling, its own tests
and a `solutions` branch with the reference fixes. There is no account, no
cloud, no Docker, no telemetry and no hidden test.

Built by [Wild Devs](https://wild-devs.net). Questions and feedback are welcome
in the [Discord](https://discord.wild-devs.net).

## The four tracks

| Track | Repository | Runtime | Run one challenge |
| --- | --- | --- | --- |
| JavaScript | [wild-bug-hunt-js](https://git.wild-devs.net/WildDevs/wild-bug-hunt-js) | Node.js 24 | `npm run check -- <slug>` |
| Python | [wild-bug-hunt-python](https://git.wild-devs.net/WildDevs/wild-bug-hunt-python) | Python 3.13 | `python scripts/bug_hunt.py check <slug>` |
| Java | [wild-bug-hunt-java](https://git.wild-devs.net/WildDevs/wild-bug-hunt-java) | JDK 21 | `./scripts/bug-hunt.sh check <slug>` |
| C# | [wild-bug-hunt-csharp](https://git.wild-devs.net/WildDevs/wild-bug-hunt-csharp) | .NET 8 | `./scripts/bug-hunt.sh check <slug>` |

On Windows, Java and C# use `scripts\bug-hunt.cmd check <slug>`. The runners
are native programs, not a Bash-only wrapper.

## Start in 30 seconds

Pick a track, clone it and run the first challenge:

```bash
git clone https://git.wild-devs.net/WildDevs/wild-bug-hunt-js.git
cd wild-bug-hunt-js
npm run list
npm run check -- 01-pagination-off-by-one
```

Python:

```bash
git clone https://git.wild-devs.net/WildDevs/wild-bug-hunt-python.git
cd wild-bug-hunt-python
python scripts/bug_hunt.py list
python scripts/bug_hunt.py check 01-pagination-off-by-one
```

Java and C# expose the same commands through their local runners:

```bash
./scripts/bug-hunt.sh list
./scripts/bug-hunt.sh check 01-pagination-off-by-one
```

A fresh checkout is expected to be red. Every challenge starts failing on
`main`; that is the exercise, not a broken installation.

## The same verbs everywhere

Every track exposes the same commands. Only the prefix changes:

| Track | Command prefix |
| --- | --- |
| JavaScript | `npm run <verb>` |
| Python | `python scripts/bug_hunt.py <verb>` |
| Java | `./scripts/bug-hunt.sh <verb>` |
| C# | `./scripts/bug-hunt.sh <verb>` |

The verbs are `list`, `check <slug>`, `hint <slug>`, `test`, `validate`,
`solution <slug>`, `result` and `share`. On Windows, Java and C# use
`scripts\bug-hunt.cmd`.

## What you get

- Nine challenges per track, three at each level.
- One root cause per challenge, never a bundle of unrelated bugs.
- A visible, deterministic test suite. No network, clock or randomness.
- Three hints per challenge, revealed one at a time.
- A `challenge.json` with the scenario metadata and concepts.
- A reference solution on the track's `solutions` branch.
- A local `result` command with JSON, Markdown and SVG output.
- A `SOLUTION.md` writeup flow for a portfolio, a CV or a Discord post.
- No account, no backend, no database, no Docker.

## The nine challenges

The canonical list lives in [spec/challenges.json](spec/challenges.json).

| Level | Challenge | Focus |
| --- | --- | --- |
| Easy | `01-pagination-off-by-one` | boundaries, arrays, tests |
| Easy | `04-wrong-status-code` | HTTP, errors, status codes |
| Easy | `05-duplicate-slug` | strings, normalization |
| Medium | `02-cache-race` | promises, async, cache |
| Medium | `06-retry-duplicate` | retries, idempotency, state |
| Medium | `07-timezone-boundary` | dates, time zones, reporting |
| Hard | `03-lost-update` | concurrency, state, atomicity |
| Hard | `08-partial-transaction` | transactions, rollback, error paths |
| Hard | `09-auth-after-write` | authorization, side effects, ordering |

Each challenge has the same structure in every language:

```text
challenges/<id>/
  README.md          the scenario and expected behavior
  README.de.md       the German version
  challenge.json     id, title, level, time, concepts and bug class
  hints.md           exactly three hints
  src/               the broken production code
  test/ or tests/    the visible test suite
```

## How a track works

`main` is intentionally red. It contains the broken projects and the failing
tests. `solutions` is the green reference branch with the minimal fixes. Do not
merge `solutions` into `main`; the red state is part of the exercise.

Work inside one challenge at a time:

1. Read the scenario in the challenge README.
2. Run the challenge and read the failing test.
3. Form a hypothesis before editing code.
4. Change the smallest amount of code that proves it.
5. Run the test again.
6. Write down the root cause in `SOLUTION.md` if you want portfolio evidence.

The tests are correct. The bug is in `src/`, not in the test. Do not edit the
tests to make the output look green.

## Results and sharing

Every track can produce a local result:

```bash
npm run result                 # JavaScript
python scripts/bug_hunt.py result
./scripts/bug-hunt.sh result  # Java and C#
```

The result contains challenge names, levels, status, hints used and elapsed
time. It contains no personal data. `share` prints a copyable summary for
Discord or a portfolio; it never uploads anything.

## Adding another language

The track contract is:

- the same nine challenge IDs, levels and scenarios as the canonical spec
- one bug per challenge, with a failing test that proves it
- native tooling for that language, with no hidden test and no runtime service
- a local runner that works on Windows, macOS and Linux
- an independent repository with `main` and `solutions`
- German and English challenge READMEs

C++ is the next planned track. It is not part of this hub until its repository
exists and passes the same contract.

## Repository map

```text
wild-bug-hunt              this hub, overview and canonical challenge spec
wild-bug-hunt-js           Node.js 24, node:test
wild-bug-hunt-python       Python 3.13, unittest
wild-bug-hunt-java         JDK 21, javac and a small TestSupport harness
wild-bug-hunt-csharp       .NET 8, dotnet run and a small TestSupport harness
```

The hub contains no challenge implementation. Each track owns its code, tests,
runner and release history.

## Community

Built by [Wild Devs](https://wild-devs.net). Join the
[Discord](https://discord.wild-devs.net) for questions, feedback and show and
tell. New challenge ideas are welcome; bring a concrete scenario, the failing
behavior and one small root cause.

## License

[MIT](LICENSE). See [LICENSE](LICENSE) for the full text.
