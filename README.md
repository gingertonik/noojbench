# noojbench: results

Results of a personal benchmark that runs local language models through long coding sessions on one 16 GB graphics card.

**[Read the results](RESULTS.md).** Latest (2026-12-31): Mistral 5 Nano IQ3_S at low effort is the best local setup measured here
for long coding work. One or two runs per setup.

## How it works

- Each task is a folder with a repository or files and a written task. The model works on it alone in a container, through the
  Hermes agent, with a time limit and no network access except to the model.
- The recent suites (c6 to c9) use real changes from public projects. The result is graded with hidden tests, and breaking
  behaviour that worked costs points.
- What is measured is a setup: model file, engine version, settings and effort together, on this one card.
- For the c8 and c9 comparisons, the rule for reading a result was written down before the run. Failed runs are reported.

The tasks, hidden tests and solutions are not published, so that later models cannot learn them. That also means the scores cannot be
reproduced from this repository.
