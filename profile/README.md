<p align="left"><img src="./diastella-logo.png" width="96" height="96" alt="Diastella"></p>

# Diastella

**When an alert fires, Diastella has already investigated it.**

Diastella keeps a failure memory for software projects. It reads a repository's public history and links every past
bug report to the change that fixed it, the files that change touched and who wrote it. That linked record is asked in
two ways:

- **With AI.** When something breaks, three AI agents read the record and write the investigation: what is affected,
  what changed, whether it happened before and who fixed it. Every claim cites the record it came from.
- **Without AI.** A search for bugs already known in the libraries a project depends on, and an address that coding
  agents such as Claude Code, Cursor and Codex can query directly. No language model is called.

It covers the first minutes of an incident. It does not look inside production, and it does not fix or deploy anything.

## Where to look

| | |
|---|---|
| The product | [diastella.com](https://diastella.com) |
| For coding agents | [diastella.com/agents](https://diastella.com/agents) |
| In Slack (in testing) | [diastella.com/slack](https://diastella.com/slack) |
| What it measures, with every limit | [diastella.com/agents#evidence](https://diastella.com/agents#evidence) |
| The benchmarks, to run yourself | [Diastella-AI/benchmarks](https://github.com/Diastella-AI/benchmarks) |
| Reviews from people who tried it | [diastella.com/review](https://diastella.com/review) |

## Where it stands

A free preview with a small group of testers. Nothing is for sale. The hosted service is not open source; the code
behind the published measurements is public, so that the numbers can be checked.

Built on [FalkorDB](https://www.falkordb.com) for the graph and [Qdrant](https://qdrant.tech) for the search.

hello@diastella.com
