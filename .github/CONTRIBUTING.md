# Contributing

Thanks for taking the time.

## Reporting a bug

Open an issue with what you ran, what you expected, and what happened. For
transcription problems, the audio format and duration usually matter — mention
them.

## Sending a pull request

1. Fork and branch from `main`.
2. Add a test that fails without your change. Tests stub the network, so they
   need no API key and cost nothing to run.
3. `python -m pytest` should pass.
4. Explain *why* in the PR description; the *what* is visible in the diff.

Small, focused changes get reviewed fastest. If you're planning something
large, open an issue first so we can agree on the shape before you spend time.

## Code style

Match the surrounding code. Comments should explain reasoning that isn't
obvious from the code — not restate it.
